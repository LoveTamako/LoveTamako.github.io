# 附近的商户

## 概述

打开首页时，用户希望看到附近有哪些店，并且离得越近的排得越前。这是典型的 LBS（Location Based Service，基于位置的服务）需求：既要知道每个店铺的坐标，又要能按用户当前位置做距离筛选与排序。

MySQL 里经纬度只是两个 `double` 字段，按距离查询只能全表扫描、逐行套用球面距离公式，数据量一大就不可行。本章借助 Redis 的 GEO，把二维坐标编码成一维整数，利用 SortedSet 的有序性完成“附近搜索”，并在没有坐标时退回普通分页。

**主要功能模块：**

1. **GEO 基础**：理解 GeoHash 如何把经纬度压缩成 52 位整数，掌握 `GEOADD`、`GEOSEARCH` 等命令
2. **附近商户搜索**：把 `tb_shop` 中的店铺坐标按类型导入 Redis，按距离升序检索并在内存中分页，同时处理无坐标时的降级查询

## GEO 数据结构

GEO 是 Geolocation 的简写形式，代表地理坐标。Redis 在 3.2 版本中加入了对 GEO 的支持，允许存储地理坐标信息，帮助我们根据经纬度来检索数据。

### 常见命令

| 命令 | 语法 | 说明 | 返回值 |
|------|------|------|--------|
| GEOADD | `GEOADD key longitude latitude member` | 写入成员的经纬度 | 新添加的成员数量，仅更新坐标不计入 |
| GEODIST | `GEODIST key member1 member2` | 计算两个成员之间的距离，默认单位为米 | 距离值，成员不存在时为 nil |
| GEOHASH | `GEOHASH key member` | 返回成员坐标对应的 GeoHash 字符串 | GeoHash 字符串列表 |
| GEOPOS | `GEOPOS key member` | 返回成员保存的经纬度 | 坐标列表，受编码精度影响存在误差 |
| GEORADIUS | `GEORADIUS key longitude latitude radius unit` | 以指定坐标为中心、按半径搜索，并按距离排序，6.2 起废弃 | 成员列表，可附带距离 |
| GEOSEARCH | `GEOSEARCH key FROMLONLAT longitude latitude BYRADIUS radius unit` | 在圆形或矩形范围内搜索，并按距离排序，需 6.2 及以上 | 成员列表，可附带距离 |
| GEOSEARCHSTORE | `GEOSEARCHSTORE destination source FROMLONLAT longitude latitude BYRADIUS radius unit` | 与 GEOSEARCH 相同，但把结果写入指定 key | 写入的成员数量 |

使用命令时有几点需要注意：

- 经度范围是 `[-180, 180]`，纬度范围是 `[-85.05112878, 85.05112878]`，超出范围会直接报错
- `GEOSEARCH` 的 `BYRADIUS` 表示圆形范围，`BYBOX` 表示矩形范围
- 排序参数 `ASC`、`DESC` 控制距离排序，`WITHDIST` 让结果附带距离，`COUNT` 限制返回条数
- 经纬度顺序固定为“经度在前、纬度在后”，与 `Point(x, y)` 的写法一致

### 命令示例

下面用几个火车站作为示例数据，依次演示添加、测距和范围搜索：

```bash
# 1. 添加车站数据，member 为车站名
GEOADD stations 116.378248 39.865275 beijing-south  # 北京南站
GEOADD stations 116.42803 39.903738 beijing         # 北京站
GEOADD stations 116.322287 39.893729 beijing-west   # 北京西站

# 2. 计算北京西站到北京站的距离，单位 km
GEODIST stations beijing-west beijing km

# 3. 以天安门为圆心，查询 10km 内的车站，按距离升序返回并附带距离
GEOSEARCH stations FROMLONLAT 116.397904 39.909005 BYRADIUS 10 km ASC WITHDIST
```

三条命令分别返回写入的成员数量、两站之间的距离，以及按距离从近到远排列的 member 和对应距离。天安门只是查询的圆心，不需要作为成员写入。

### 底层原理

#### GeoHash 编码

`GEOADD` 并不会直接保存经纬度，而是先通过 GeoHash 将二维坐标转换成一个 52 位整数，再将这个整数作为 SortedSet 的 score。

编码时先对经度和纬度分别做二分：取值区间每次对半切分，坐标落在左半记 `0`、右半记 `1`，各得到 26 位二进制串。二分的过程相当于把地图切成一层层矩形网格，格子越细、编码越长；最后把两个串按位交错，拼成一个 52 位整数。

```text
经度：101010...（26 位）
纬度：011001...（26 位）
交错：100111001100...（52 位）
```

这种编码方式有两个特点：

- **空间局部性**：地理位置相近的点通常具有相同或相近的 GeoHash 前缀，可以利用编码范围缩小搜索范围；但编码数值相近，并不代表实际地理距离一定相近
- **编码精度**：编码位数越多，划分的网格越细，坐标精度越高；Redis 使用 52 位编码，在精度与存储之间取得平衡

::: tip 网格边界问题
GeoHash 会将地理区域划分成多个网格。如果两个位置恰好位于网格边界两侧，即使实际距离很近，也可能得到不同的 GeoHash 编码。

例如搜索某个位置周围 1 公里内的地点时，符合条件的地点可能分布在多个网格中。如果只搜索中心位置所在的网格，就会遗漏其他网格中的地点。为此，Redis 在执行 `GEOSEARCH` 时会自动覆盖搜索范围涉及的相邻网格，业务侧只需传入中心点和半径。
:::

#### SortedSet 存储

Redis GEO 的底层就是一个 SortedSet，并没有引入新的数据结构：member 存成员标识，score 存 GeoHash 编码得到的 52 位整数。

```bash
# 一次写入三个车站
GEOADD stations \
  116.378248 39.865275 beijing-south \
  116.428030 39.903738 beijing \
  116.322287 39.893729 beijing-west
```

底层可以简化理解为：

| Member | Score |
|--------|-------|
| beijing-south | GeoHash 编码值 |
| beijing | GeoHash 编码值 |
| beijing-west | GeoHash 编码值 |

GEO 底层使用 SortedSet 实现，这带来两点便利：

* **地理搜索**：GeoHash 编码作为 score 存入 ZSet，搜索时先按编码范围筛出候选成员，再计算它们与搜索中心的实际距离，排除超出半径的成员，最后按距离排序返回
* **命令复用**：底层同为 ZSet，因此可以直接用 `ZCARD`、`ZREM`、`ZRANGE`、`ZSCAN` 等命令操作 GEO 数据

::: warning 不要手动修改 score
`ZADD` 会直接修改成员的 score，而 GEO 的 score 存储的是 GeoHash 编码值。一旦被修改，地理位置信息就被破坏，`GEOPOS`、`GEODIST`、`GEOSEARCH` 等命令将无法正确获取坐标或计算距离。
:::

## 附近商户搜索

用户打开首页后选择店铺类型，前端会把当前位置的经纬度一并传来，后端返回该类型下附近的店铺，并按距离从近到远排序。如果没有传坐标（例如用户从分类入口浏览，或未授权定位），则退化为按类型分页查询，保证功能仍可用。

### 接口说明

按类型和用户当前位置查询附近店铺，返回按距离升序排列的店铺列表。

| 项目 | 内容 |
|------|------|
| 请求方式 | GET |
| 请求路径 | `/shop/of/type` |
| 请求参数 | `typeId`（店铺类型）、`current`（页码）、`x`、`y`（当前经纬度，可为空） |
| 返回结果 | `Result` 对象，`data` 为 `List<Shop>`，每条结果中的 `distance` 为距离（米） |

### 实体结构

`Shop` 中与本章相关的字段如下：

```java
@Data
@TableName("tb_shop")
public class Shop {

    @TableId(type = IdType.AUTO)
    private Long id;
    private String name;
    private Long typeId;
    private Double x;          // 经度
    private Double y;          // 纬度
    // ... 其余字段省略

    @TableField(exist = false)
    private Double distance;   // 距当前用户的距离，单位：米
}
```

`x`、`y` 对应 `tb_shop` 的经纬度字段，导入 GEO 时直接读取；`distance` 标注了 `@TableField(exist = false)`，不参与数据库映射，只用于在返回结果中携带距离。

### 数据准备

坐标导入的目标，是让每个店铺类型对应一个 ZSet，同一类型的店铺写入同一个 key。

```java
@Test
void loadShopData() {
    // 1. 查询所有店铺
    List<Shop> list = shopService.list();

    // 2. 按类型分组，同一类型的店铺写入同一个 key
    Map<Long, List<Shop>> map = list.stream()
            .collect(Collectors.groupingBy(Shop::getTypeId));

    // 3. 逐组写入 Redis
    for (Map.Entry<Long, List<Shop>> entry : map.entrySet()) {
        Long typeId = entry.getKey();
        // RedisConstants.SHOP_GEO_KEY = "shop:geo:"
        String key = RedisConstants.SHOP_GEO_KEY + typeId;

        // 3.1 把同类型的店铺转换为 GEO 位置：member 为店铺 ID，坐标为经纬度
        List<RedisGeoCommands.GeoLocation<String>> locations = new ArrayList<>();
        for (Shop shop : entry.getValue()) {
            locations.add(new RedisGeoCommands.GeoLocation<>(
                    shop.getId().toString(),
                    new Point(shop.getX(), shop.getY())
            ));
        }

        // 3.2 批量写入 GEOADD
        stringRedisTemplate.opsForGeo().add(key, locations);
    }
}
```

**关键实现点：**

1. **Stream 分组**：`Collectors.groupingBy(Shop::getTypeId)` 把店铺按类型聚成 `Map<Long, List<Shop>>`，一次完成分组，省去手写循环逐条判断
2. **GeoLocation 封装**：每个店铺用 `GeoLocation<>(member, Point)` 表示，member 为店铺 ID，`Point` 为经纬度坐标；批量收集后交给 `add`，对应的就是一次 `GEOADD`
3. **批量写入**：一次 `GEOADD` 提交多个成员，比循环单条写入少很多网络往返

导入完成后，Redis 中的数据结构如下：key 为 `shop:geo:{typeId}`，member 为店铺 ID，score 为 GeoHash 编码值。

| Key | Member | Score |
|-----|--------|-------|
| `shop:geo:1` | `1001` | 52 位 GeoHash 整数 |
| `shop:geo:1` | `1002` | 52 位 GeoHash 整数 |
| `shop:geo:2` | `2001` | 52 位 GeoHash 整数 |
| `shop:geo:2` | `2002` | 52 位 GeoHash 整数 |

::: warning 数据同步
上面的代码是一次性初始化脚本。真实环境中店铺会新增、修改，坐标变化后必须同步更新 GEO，否则搜索结果与数据库不一致。可以在店铺增删改时维护对应 key，并配合定时任务做全量校准。
:::

### 实现思路

1. 如果没有传坐标，退化为数据库分页查询，保持原来的逻辑
2. 传了坐标时，先算出当前页在结果中的区间：`from = (current - 1) * size`，`end = current * size`
3. 用 `GEOSEARCH` 查询该类型的 key，半径 5 公里，按距离升序，附带距离，最多取 `end` 条
4. 结果条数不足 `from + 1` 条，说明已经翻到底，直接返回空列表
5. 从结果中跳过前 `from` 条，收集店铺 ID 和对应距离
6. 按 ID 批量查询店铺，保持顺序，并把距离回填到 `distance` 字段

### 代码实现

以下代码省略常规 import，沿用 [短信登录](./sms-login.md) 中的 `UserHolder`、`Result` 以及项目里的 `SystemConstants`。

::: tip Spring Data Redis 版本差异
不同版本对 GEO 的支持并不一致，示例代码在旧版本上可能直接编译失败：

- **批量写入**：`opsForGeo().add(key, locations)` 需要较新的版本；早期版本只提供 `add(key, point, member)`，此时改为循环单条写入
- **范围搜索**：`GEOSEARCH` 对应的 `search(...)` 从 Spring Data Redis 2.6 起提供，更早的版本只有基于 `GEORADIUS` 的 `radius(...)`；3.x 又把参数改为 `Circle` 等 `GeoSearchShape` 类型，写法与 2.6 不同

遇到编译不通过或运行时报 `NoSuchMethodError` 时，先确认 `spring-data-redis` 的版本，再对照文档调整 API。
:::

**Controller 层：**

```java
@RestController
@RequestMapping("/shop")
public class ShopController {

    @Resource
    private IShopService shopService;

    /**
     * 根据类型和坐标查询附近店铺
     */
    @GetMapping("/of/type")
    public Result queryShopByType(
            @RequestParam("typeId") Integer typeId,
            @RequestParam(value = "current", defaultValue = "1") Integer current,
            @RequestParam(value = "x", required = false) Double x,
            @RequestParam(value = "y", required = false) Double y) {
        return shopService.queryShopByType(typeId, current, x, y);
    }
}
```

这里 `typeId` 必须传，`current` 缺省为 `1`；`x`、`y` 设为 `required = false`，因为前端并非只在“附近”场景调用这个接口：用户从分类入口浏览时只关心类型，没有定位坐标，请求仍应正常返回，由 Service 层退化为按类型分页，而不是在参数绑定阶段直接返回 400。

**Service 接口：**

```java
Result queryShopByType(Integer typeId, Integer current, Double x, Double y);
```

**Service 层：**

```java
@Override
public Result queryShopByType(Integer typeId, Integer current, Double x, Double y) {
    // 1. 没有坐标（分类入口或未授权定位），退化为按类型分页查询
    if (x == null || y == null) {
        Page<Shop> page = query()
                .eq("type_id", typeId)
                .page(new Page<>(current, SystemConstants.DEFAULT_PAGE_SIZE));
        return Result.ok(page.getRecords());
    }

    // 2. GEO 命令不支持 offset，先算出当前页在有序结果中的区间 [from, end)
    int from = (current - 1) * SystemConstants.DEFAULT_PAGE_SIZE;
    int end = current * SystemConstants.DEFAULT_PAGE_SIZE;

    // 3. 查询 Redis：以用户位置为圆心搜索 5km 内的店铺，按距离升序并附带距离
    String key = RedisConstants.SHOP_GEO_KEY + typeId;
    GeoResults<RedisGeoCommands.GeoLocation<String>> results = stringRedisTemplate.opsForGeo()
            .search(
                    key,
                    GeoReference.fromCoordinate(x, y),
                    new Distance(5000),
                    RedisGeoCommands.GeoSearchCommandArgs.newGeoSearchArgs()
                            .includeDistance()
                            .limit(end)
            );

    // 4. 检查查询结果
    // 4.1 没有搜到任何店铺，直接返回空列表
    if (results == null) {
        return Result.ok(Collections.emptyList());
    }
    List<GeoResult<RedisGeoCommands.GeoLocation<String>>> list = results.getContent();
    // 4.2 结果条数不超过 from，说明当前页已经越界，返回空列表
    if (list.size() <= from) {
        return Result.ok(Collections.emptyList());
    }

    // 5. 截取当前页并解析结果
    List<Long> ids = new ArrayList<>(list.size());
    Map<String, Distance> distanceMap = new HashMap<>(list.size());
    list.stream().skip(from).forEach(result -> {
        // 5.1 取出店铺 ID，这里 member 存的就是 ID
        String shopId = result.getContent().getName();
        ids.add(Long.valueOf(shopId));
        // 5.2 记录店铺距离，后续回填到实体
        distanceMap.put(shopId, result.getDistance());
    });

    // 6. 按 ID 批量查询店铺详情
    // 6.1 拼接逗号分隔的 ID 字符串，供 ORDER BY FIELD 使用
    String idStr = StrUtil.join(",", ids);
    // 6.2 Redis 已按距离排好序，这里用 ORDER BY FIELD 保持相同顺序
    List<Shop> shops = query()
            .in("id", ids)
            .last("ORDER BY FIELD(id," + idStr + ")")
            .list();

    // 7. 把距离回填到实体，供前端直接展示
    for (Shop shop : shops) {
        Distance distance = distanceMap.get(shop.getId().toString());
        shop.setDistance(distance.getValue());
    }

    return Result.ok(shops);
}
```

**关键实现点：**
1. **双路查询**：根据用户是否提供经纬度选择查询方式——没有定位信息时用 MySQL 按店铺类型普通分页，有定位信息时用 Redis GEO 做附近搜索
2. **GEO 附近搜索**：以用户经纬度为圆心搜索 5km 内的店铺，通过 `includeDistance()` 获取距离，并按距离升序排列
3. **模拟偏移分页**：GEO 不支持 `OFFSET`，先用 `limit(end)` 取最近的前 `end` 条，再用 `skip(from)` 截出当前页
4. **Redis + MySQL 协作**：Redis 只做位置检索，返回店铺 ID 和距离；MySQL 按 ID 批量查询完整信息，避免 N+1 查询
5. **保持距离排序**：`IN` 查询不保证顺序，用 `ORDER BY FIELD(id, ...)` 按 Redis 返回的 ID 顺序重排
6. **距离回填**：用 `Map` 保存 ID 与距离的映射，把距离写回 MySQL 查出的实体

::: tip 深分页问题
GEO 命令本身不支持 `offset`，所以示例采用“先取前 `end` 条、再跳过 `from` 条”的方式在内存中分页。这种写法只适合浅分页：页码越深，单次查询返回、解析的数据越多，而真正用到的只有一页。

数据量较大时，可以把分页改成距离游标：记录上一页最后一条的距离，下一页以“距离大于该值”为条件继续取。由于 GEO 不直接支持距离游标，通常的做法是配合 `COUNT` 多取一部分，再在应用层过滤。
:::

## 总结

**GEO 的定位**

GEO 不是新的数据类型，而是 SortedSet 之上的一层封装：score 承载 GeoHash 编码，二分得到的网格决定了哪些成员落在同一区域。理解这一点，就能复用 ZSet 的统计、删除能力，也不会误用手写 score 这种破坏坐标的操作。

**坐标导入**

坐标按业务查询维度分组，key 用 `shop:geo:{typeId}`，member 用店铺 ID，既缩小了单次搜索的范围，也让 Redis 与 MySQL 通过 ID 对齐。导入本身只是一次性初始化动作，真正的难点在于之后的增量同步。

**双路查询与分页**

有坐标时走 GEO，按距离升序取出当前页；没有坐标时退回 MySQL 分页，保证分类入口同样可用。GEO 只负责“找谁”和“排序”，店铺详情仍需回表，并用 `ORDER BY FIELD` 还原距离顺序。浅分页用“多取一页再截断”足够，深分页则要把依据从“第几条”换成“距离多少”，与 Feed 流用时间戳做游标的思路一致。
