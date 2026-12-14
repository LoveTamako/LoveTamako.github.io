# 用户签到

## BitMap 原理

### 数据库存储的局限

最直观的做法是建一张签到表，用户每签一次就插入一行，再用 `(user_id, sign_date)` 的唯一索引保证一天只有一条。这种方式能准确记录签到行为，但有两个绕不开的问题。

一是数据量膨胀得快。1000 万用户每天签到，一年就是 36.5 亿行；即便每行只算几十字节，单表也会达到上百 GB，加上索引与备份，维护成本很高。

二是统计并不方便。“截至今天连续签到几天”需要先按用户取出近期的签到记录，再在应用层按日期倒序逐条比对，签到历史越长，查询越重。

而签到本身只关心“签了 / 没签”，并不需要记录具体时间、地点。每天的信息量只有一位，这正是位图擅长表达的场景：一天一个 bit，一个月最多 31 个 bit。

### 位图的本质

Redis 没有独立的 BitMap 类型，它是 String 的按位操作：String 底层是字节数组，每个字节 8 个 bit，`SETBIT`、`GETBIT` 直接读写其中某一位。

由于按位存储，一条签到记录只占 1 bit，这是它相比“每天一行”最大的优势；代价是只能表达 0 和 1 两种状态。

### 常用命令

| 命令 | 语法 | 说明 | 返回值 |
|------|------|------|--------|
| SETBIT | `SETBIT key offset value` | 设置指定偏移量的位值（0 或 1） | 该位原来的值 |
| GETBIT | `GETBIT key offset` | 获取指定偏移量的位值 | 0 或 1 |
| BITCOUNT | `BITCOUNT key [start end]` | 统计指定范围内值为 1 的位数 | 数量 |
| BITPOS | `BITPOS key bit [start end]` | 查找第一个值为指定 bit 的位置 | 偏移量，找不到返回 -1 |
| BITFIELD | `BITFIELD key GET type offset` | 按位段读取整数，type 形如 `u8`、`i16` | 结果列表 |

命令使用时有两点需要注意：

- `offset` 从 0 开始计数，最大为 `2^32 - 1`，对应 String 上限 512MB
- `BITFIELD` 读取多个位时会组合成一个整数，**最高位对应起始 offset，最低位对应结束 offset**，统计连续签到时依赖这一点

### 空间估算

按月分片后，每个用户每月最多 31 个 bit，约 4 个字节：

- 1000 万用户一个月约 39MB
- 1 亿用户一个月约 388MB

同样的数据如果按“一天一条记录”存储，仅主键和用户 ID 就远超这个量级。

## 签到功能

### 接口说明

用户点击签到按钮时调用，记录当天已签到。

| 项目 | 内容 |
|------|------|
| 请求方式 | POST |
| 请求路径 | `/user/sign` |
| 请求参数 | 无，用户身份从登录状态获取 |
| 返回结果 | `Result` 对象，操作成功即可 |

### 实现思路

1. 从 `UserHolder` 获取当前登录用户 ID
2. 拼接 key：`sign:{userId}:{yyyyMM}`，按月分片
3. 取今天是本月的第几天，作为位图的偏移量（从 0 开始，需要减 1）
4. 用 `SETBIT` 把该位设为 1

### 代码实现

以下代码省略常规 import，沿用 [短信登录](./sms-login.md) 中的 `UserHolder`、`Result` 以及项目里的 `RedisConstants`。

**Controller 层：**

在 `UserController` 中增加以下方法：

```java
/**
 * 用户签到
 */
@PostMapping("/sign")
public Result sign() {
    return userService.sign();
}
```

**Service 接口：**

在 `IUserService` 中增加方法声明：

```java
Result sign();
```

**Service 层：**

```java
@Override
public Result sign() {
    // 1. 获取当前登录用户
    Long userId = UserHolder.getUser().getId();

    // 2. 拼接 key：sign:{userId}:{yyyyMM}，按月分片
    LocalDateTime now = LocalDateTime.now();
    String key = RedisConstants.USER_SIGN_KEY + userId
            + now.format(DateTimeFormatter.ofPattern(":yyyyMM"));

    // 3. 今天是本月的第几天，位图偏移量从 0 开始，因此要减 1
    int dayOfMonth = now.getDayOfMonth();

    // 4. 把对应位设为 1
    stringRedisTemplate.opsForValue().setBit(key, dayOfMonth - 1, true);

    return Result.ok();
}
```

### 关键实现点

1. **偏移量要减 1**：`offset` 从 0 开始，1 号对应 0，31 号对应 30
2. **按月建 key**：不按月分片，位图会随使用时间无限增长，且无法按月做统计
3. **操作天然幂等**：重复签到只是把已经是 1 的位再设一次，`SETBIT` 返回旧值，可以据此判断本月是否首次签到

## 连续签到统计

### 接口说明

查询截至今天的连续签到天数，供前端展示“已连续签到 N 天”。

| 项目 | 内容 |
|------|------|
| 请求方式 | GET |
| 请求路径 | `/user/sign/count` |
| 请求参数 | 无，用户身份从登录状态获取 |
| 返回结果 | `Result` 对象，`data` 为连续签到天数（`Integer`） |

### 实现思路

1. 用与签到相同的规则拼出当月的 key
2. 用 `BITFIELD` 一次性取出 1 号到今天的所有位，组合成一个无符号整数
3. 该整数的最低位对应今天，从最低位开始逐位检查，遇到 0 就停止
4. 统计连续为 1 的位数即为连续签到天数

### 代码实现

**Controller 层：**

在 `UserController` 中增加以下方法：

```java
/**
 * 统计连续签到天数
 */
@GetMapping("/sign/count")
public Result signCount() {
    return userService.signCount();
}
```

**Service 接口：**

在 `IUserService` 中增加方法声明：

```java
Result signCount();
```

**Service 层：**

```java
@Override
public Result signCount() {
    // 1. 获取当前登录用户
    Long userId = UserHolder.getUser().getId();

    // 2. 拼接本月签到记录的 key
    LocalDateTime now = LocalDateTime.now();
    String key = RedisConstants.USER_SIGN_KEY + userId
            + now.format(DateTimeFormatter.ofPattern(":yyyyMM"));
    int dayOfMonth = now.getDayOfMonth();

    // 3. 取出 1 号到今天的所有位，组合成一个无符号整数
    //    最低位对应今天，最高位对应 1 号
    List<Long> result = stringRedisTemplate.opsForValue().bitField(
            key,
            BitFieldSubCommands.create()
                    .get(BitFieldSubCommands.BitFieldType.unsigned(dayOfMonth))
                    .valueAt(0)
    );

    // 4. 本月没有任何签到记录，直接返回 0
    if (result == null || result.isEmpty()) {
        return Result.ok(0);
    }
    Long num = result.get(0);
    if (num == null) {
        return Result.ok(0);
    }

    // 5. 从最低位开始检查，遇到 0 说明断签，停止统计
    int count = 0;
    while (true) {
        if ((num & 1) == 0) {
            break;
        }
        count++;
        num >>>= 1;
    }

    return Result.ok(count);
}
```

### 关键实现点

1. **一次取多位而非逐位查询**：`BITFIELD` 一次拿到整段位，避免对每一天调用一次 `GETBIT`
2. **位序决定统计方向**：`BITFIELD` 返回的整数最低位对应今天，所以从 `num & 1` 开始就相当于“从今天往回数”
3. **今天没签到直接为 0**：最低位是 0，循环第一次就退出，符合“断签归零”的业务语义
4. **注意无符号类型**：用 `unsigned(dayOfMonth)` 目的是避免最高位被当作符号位，取到的始终是非负数
