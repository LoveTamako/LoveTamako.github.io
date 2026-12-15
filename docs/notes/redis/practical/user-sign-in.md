# 用户签到

## 概述

签到是常见的促活手段：用户每天点一次，连续签到可以获得积分或奖励。业务上有两个基本诉求：记录某个用户某天是否签到，以及统计截至今天的连续签到天数。

最直接的做法是往 MySQL 里每天写一条记录，但数据量会随用户规模和天数迅速膨胀，统计连续签到也要取出记录逐条比对。本章改用 Redis 的 BitMap 存储签到状态：一天一位、按月组织，既压缩了存储，也让连续签到统计简化为位运算。

**主要功能模块：**

1. **BitMap 基础**：理解位图为何适合签到场景，掌握 `SETBIT`、`BITFIELD` 等命令
2. **签到功能**：把当天对应的位置为 1，同一用户同一天只记一次
3. **连续签到统计**：取出本月至今的整段位，从今天向前数连续签到天数

## BitMap

BitMap（位图）是一种利用 bit 位表示数据状态的数据结构。每个 bit 只有 0 和 1 两种取值，因此可以表示两种不同的状态。

由于每个数据只需要占用 1 bit，BitMap 特别适合存储大量具有二值特征的数据，例如用户签到状态、用户在线状态、商品是否售出等。

### 数据库存储的局限

假设使用 MySQL 表存储用户签到记录：

```sql
CREATE TABLE `tb_sign` (
    `id` bigint unsigned NOT NULL AUTO_INCREMENT COMMENT '主键',
    `user_id` bigint unsigned NOT NULL COMMENT '用户 ID',
    `year` year NOT NULL COMMENT '签到的年',
    `month` tinyint NOT NULL COMMENT '签到的月',
    `date` date NOT NULL COMMENT '签到的日期',
    `is_backup` tinyint unsigned DEFAULT NULL COMMENT '是否补签',
    PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

每次签到都会产生一条记录。随着用户规模和签到频率增长，数据量持续累积，主要存在两个问题：

- **存储开销**：假设 1000 万用户平均每年签到 10 次，一年就会产生 1 亿条记录。除业务字段外，InnoDB 还需要维护记录头、事务信息及索引等额外数据
- **统计开销**：查询签到次数可以通过 SQL 聚合完成，但计算连续签到天数需要根据日期判断记录是否连续，涉及数据查询和额外计算

而签到数据恰好只有“已签到 / 未签到”两种状态：一个月最多 31 天，用 31 bit（约 4 字节）就能表示整月的签到情况。Redis BitMap 正是把每天的签到状态映射到一个 bit，并通过位运算完成统计。

::: tip 注意
BitMap 只能记录签到状态，无法完整保存签到时间、补签信息等业务明细。如果业务需要这些信息，仍应由 MySQL 保存完整记录。
:::

### 底层实现

Redis 没有独立的 BitMap 类型，而是基于 String 提供位操作命令：String 底层是字节数组，每个字节 8 个 bit；单个 String 最大支持 512MB，即 2³² 个 bit（约 43 亿位），通过偏移量（offset）即可定位和修改其中某一位。

例如，把一个月每天映射到一个 bit，按日期顺序排列：

```text
张三 2022/01（1 号 → 31 号）
1 1 1 0 1 1 1 0 1 1 1 0 1 1 1 0 1 1 1 1 1 1 1 1 0 1 1 1 1 1 1
```

其中 1 表示已签到，0 表示未签到。查询某天是否签到，读取对应位置的 bit；完成签到，把对应位置设为 1。

### 常用命令

| 命令 | 语法 | 说明 | 返回值 |
|------|------|------|--------|
| SETBIT | `SETBIT key offset value` | 设置指定位置的位值（0 或 1） | 该位原来的值 |
| GETBIT | `GETBIT key offset` | 获取指定位置的位值 | 0 或 1 |
| BITCOUNT | `BITCOUNT key [start end]` | 统计指定范围内值为 1 的位数 | 数量 |
| BITFIELD | `BITFIELD key GET\|SET\|INCRBY type offset` | 按位段查询、修改或自增，type 形如 `u8`、`i16`；读取结果组合为十进制整数，高位对应起始 offset | 十进制结果列表 |
| BITFIELD_RO | `BITFIELD_RO key GET type offset` | BITFIELD 的只读版本，只允许 GET | 十进制结果列表 |
| BITOP | `BITOP AND\|OR\|XOR\|NOT destkey key [key ...]` | 对一个或多个 key 做位运算，结果存入 destkey | 结果字符串的长度（字节） |
| BITPOS | `BITPOS key bit [start end]` | 查找指定范围内第一个 0 或 1 的位置 | 偏移量，找不到返回 -1 |

使用时需要注意，`offset` 从 0 开始计数，最大为 `2^32 - 1`，对应 String 上限 512MB。

## 签到功能

用户点击签到按钮后，后端把当天标记为已签到。业务规则有两点：同一用户同一天只算一次，重复点击不应产生重复记录；签到结果要按“用户 + 月份”组织存放，方便后续统计连续签到天数。

### 接口说明

按当前登录用户记录当天的签到状态。

| 项目 | 内容 |
|------|------|
| 请求方式 | POST |
| 请求路径 | `/user/sign` |
| 请求参数 | 无，用户身份从登录状态获取 |
| 返回结果 | `Result` 对象，`data` 为 `null`，仅表示操作是否成功 |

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

**关键实现点**

1. **偏移量要减 1**：`offset` 从 0 开始，1 号对应 0，31 号对应 30
2. **按月建 key**：不按月分片，位图会随使用时间无限增长，且无法按月做统计
3. **操作天然幂等**：重复签到只是把已经是 1 的位再设一次，`SETBIT` 返回旧值，可以据此判断本月是否首次签到
4. **底层是 String，共用命令**：该 key 的 `TYPE` 仍是 `string`，`GET`、`STRLEN`、`DEL` 这类 String 与通用命令同样可以操作它；但不要用 `SET` 覆盖整个位图

## 连续签到统计

用户希望看到自己已经连续签到多少天。这里的“连续”指截至今天的连续天数：从今天对应的位开始往前数，遇到未签到就停止，今天没签到则结果为 0。示例只查询当月的位图，连续签到跨月时会从月初重新计算。

### 接口说明

读取当前用户当月 key 中截至今天的连续签到天数。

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

    // 3. 取出 1 号到今天的所有位，组合成一个十进制整数，最低位对应今天
    List<Long> result = stringRedisTemplate.opsForValue().bitField(
            key,
            BitFieldSubCommands.create()
                    .get(BitFieldSubCommands.BitFieldType.unsigned(dayOfMonth))
                    .valueAt(0)
    );

    // 4. 兜底判断：正常情况下 key 不存在时 GET 也会得到 0，
    //    这里仍对 null、空列表做防御，统一返回 0
    if (result == null || result.isEmpty()) {
        return Result.ok(0);
    }
    Long num = result.get(0);
    // 4.1 实际不会为 null（BITFIELD 返回的每条结果都是非 null 的 Long），
    //     保留判空仅作防御，避免参与位运算拆箱时抛出 NPE
    if (num == null) {
        return Result.ok(0);
    }

    // 5. 从最低位开始检查，统计连续为 1 的位数
    int count = 0;
    while (true) {
        // 5.1 当前位为 0，说明这一天未签到，断签停止
        if ((num & 1) == 0) {
            break;
        }
        // 5.2 当前位为 1，已签到，计数加一
        count++;
        // 5.3 右移一位，继续检查前一天对应的位
        num >>>= 1;
    }

    return Result.ok(count);
}
```

### 关键实现点

1. **一次读取整段位**：用 `BITFIELD ... GET u{dayOfMonth} 0` 一次取回 1 号到今天的位，无需逐天调用 `GETBIT`；无符号类型保证最高位不被当作符号位
2. **`bitField` 返回的是列表**：返回类型为 `List<Long>`，每个子命令对应一个元素，这里只有一个 `GET`，因此 `result.get(0)` 即组合出的整数；key 不存在时读到的是 `[0]`，判空属于防御性写法
3. **用位运算统计**：返回的整数最低位对应今天，`num & 1` 判断当天是否签到，`num >>>= 1` 右移后继续检查前一天，直到遇到 0

## 总结

本章用 Redis BitMap 实现用户签到功能。BitMap 用 bit 位表示二值状态，相比 MySQL 每天存一条签到记录，能显著减少存储开销。

在实现上，以用户 ID 和年月作为 key，把每月每天映射到一个 bit：用 `SETBIT` 完成签到，用 `BITFIELD` 一次读取当月截至今天的签到数据，再通过位运算统计连续签到天数。

需要注意的是，BitMap 只适合存储二值状态；涉及签到时间、补签记录等业务明细时，仍需结合 MySQL 使用。
