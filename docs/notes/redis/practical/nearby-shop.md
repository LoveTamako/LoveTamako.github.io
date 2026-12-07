# 附近的商户

## 概述

打开首页时，用户希望看到“附近有哪些店”，并且离得越近的排得越前。这是一个典型的 LBS（Location Based Service，基于位置的服务）需求：既要知道每个店铺的坐标，又要能按用户当前位置做距离筛选与排序。

MySQL 里把经纬度存成两个 `double` 字段，计算距离需要全表扫描并逐行套用球面距离公式，数据量一大就不可行。本章借助 Redis 的 GEO 数据结构，把二维坐标编码成一维整数，利用 SortedSet 的有序性完成“附近搜索”。

**主要功能模块：**

1. **GEO 基础**：理解 GeoHash 如何把经纬度压缩成 52 位整数，掌握 `GEOADD`、`GEOSEARCH` 等命令
2. **数据准备**：把 `tb_shop` 中的店铺坐标按类型分组写入 Redis
3. **附近商户搜索**：按距离升序检索附近店铺，在内存中完成分页，并补充距离字段

## GEO 基础

### GeoHash 编码

GEO 的核心是 GeoHash：把经纬度分别按二分法编码成二进制串，经度取 26 位、纬度取 26 位，再交错合并成 52 位整数。这个整数就是 SortedSet 中的 score。

编码之后有两个直接结果：

- **相邻的点编码相近**：同一区域的店铺 score 落在连续区间内，范围查询退化为对 ZSet 的区间扫描，不需要遍历全部数据
- **精度由位数决定**：52 位编码的误差约 0.6 米，足以满足“附近搜索”的需求

代价是边界问题：恰好落在不同区块交界处的两个点，编码可能相差很远。因此 Redis 执行搜索时并不会只查一个区块，而是检查目标点周围的多个区块再合并结果，这一步由命令内部完成。

### 常用命令

| 命令 | 作用 | 示例 |
|------|------|------|
| `GEOADD` | 添加位置的经度和纬度 | `GEOADD shop:geo:1 116.397 39.908 1` |
| `GEOPOS` | 查询成员的坐标 | `GEOPOS shop:geo:1 1` |
| `GEODIST` | 计算两个成员的距离 | `GEODIST shop:geo:1 1 2 km` |
| `GEOHASH` | 返回成员的 GeoHash 字符串 | `GEOHASH shop:geo:1 1` |
| `GEOSEARCH` | 按半径或矩形范围搜索成员 | `GEOSEARCH shop:geo:1 FROMLONLAT 116.397 39.908 BYRADIUS 5 km ASC WITHDIST` |

命令使用时有几点需要注意：

- 经度范围是 `[-180, 180]`，纬度范围是 `[-85.05112878, 85.05112878]`，超出范围会直接报错
- `GEOSEARCH` 从 Redis 6.2 开始提供，用于替代 `GEORADIUS`；`BYRADIUS` 表示圆形范围，`BYBOX` 表示矩形范围
- 排序参数 `ASC`、`DESC` 控制距离排序，`WITHDIST` 让结果附带距离，`COUNT` 限制返回条数
- 经纬度顺序固定为“经度在前、纬度在后”，与 `Point(x, y)` 的写法一致

:::: tip GEO 底层就是 SortedSet
`GEOADD` 写入的 key 实际是一个 ZSet：member 是店铺 ID，score 是 52 位 GeoHash 整数。因此可以用 `ZCARD` 统计数量、`ZREM` 删除成员；但不要用 `ZADD` 手动改 score，那样坐标会失效。
::::

## 数据准备

### 表结构与实体

`tb_shop` 用 `x`、`y` 两个 `double` 字段保存经纬度，写入 Redis 时直接读取这两个字段。搜索结果还需要展示距离，而距离不属于数据库字段，因此在 `Shop` 实体中增加一个标记为非表字段的属性：

```java
@Data
@TableName("tb_shop")
public class Shop {

    @TableId(type = IdType.AUTO)
    private Long id;
    private String name;
    private Long typeId;
    private String images;
    private String area;
    private String address;
    private Double x;          // 经度
    private Double y;          // 纬度
    // ... 其余字段省略

    @TableField(exist = false)
    private Double distance;   // 距当前用户的距离，单位：米
}
```

### 导入店铺坐标

搜索时一般会按店铺类型筛选，因此把坐标按 `typeId` 分组存储，key 为 `shop:geo:{typeId}`，member 为店铺 ID：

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

其中 key 前缀沿用 `RedisConstants` 的风格定义：

```java
public static final String SHOP_GEO_KEY = "shop:geo:";
```

**关键实现点：**

1. **按类型分组**：查询时能直接定位到一个 key，避免所有店铺挤在同一个大集合里
2. **member 用店铺 ID**：搜索结果只返回 ID 和距离，再按 ID 回表查询店铺详情
3. **批量写入**：一次 `GEOADD` 提交多个成员，比循环单条写入少很多网络往返

:::: warning 数据同步
上面的代码是一次性初始化脚本。真实环境中店铺会新增、修改，坐标变化后必须同步更新 GEO，否则搜索结果与数据库不一致。可以在店铺增删改时维护对应 key，并配合定时任务做全量校准。
::::

## 附近商户搜索

### 接口说明

按类型和用户当前位置查询附近店铺，返回按距离升序排列的店铺列表。

| 项目 | 内容 |
|------|------|
| 请求方式 | GET |
| 请求路径 | `/shop/of/type` |
| 请求参数 | `typeId`（店铺类型）、`current`（页码）、`x`、`y`（当前经纬度，可为空） |
| 返回结果 | `Result` 对象，`data` 为店铺列表，每条结果中的 `distance` 为距离（米） |

### 实现思路

1. 如果没有传坐标，退化为数据库分页查询，保持原来的逻辑
2. 传了坐标时，先算出当前页在结果中的区间：`from = (current - 1) * size`，`end = current * size`
3. 用 `GEOSEARCH` 查询该类型的 key，半径 5 公里，按距离升序，附带距离，最多取 `end` 条
4. 结果条数不足 `from + 1` 条，说明已经翻到底，直接返回空列表
5. 从结果中跳过前 `from` 条，收集店铺 ID 和对应距离
6. 按 ID 批量查询店铺，保持顺序，并把距离回填到 `distance` 字段

### 代码实现

以下代码省略常规 import，沿用 [短信登录](./sms-login.md) 中的 `UserHolder`、`Result` 以及项目里的 `SystemConstants`。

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

**Service 接口：**

```java
Result queryShopByType(Integer typeId, Integer current, Double x, Double y);
```

**Service 层：**

```java
@Override
public Result queryShopByType(Integer typeId, Integer current, Double x, Double y) {
    // 1. 没有坐标，直接按数据库分页查询
    if (x == null || y == null) {
        Page<Shop> page = query()
                .eq("type_id", typeId)
                .page(new Page<>(current, SystemConstants.DEFAULT_PAGE_SIZE));
        return Result.ok(page.getRecords());
    }

    // 2. 计算分页区间
    int from = (current - 1) * SystemConstants.DEFAULT_PAGE_SIZE;
    int end = current * SystemConstants.DEFAULT_PAGE_SIZE;

    // 3. 按距离升序查询，最多取 end 条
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

    // 4. 没有结果或已无下一页，返回空列表
    if (results == null) {
        return Result.ok(Collections.emptyList());
    }
    List<GeoResult<RedisGeoCommands.GeoLocation<String>>> list = results.getContent();
    if (list.size() <= from) {
        return Result.ok(Collections.emptyList());
    }

    // 5. 截取当前页，记录店铺 ID 与距离
    List<Long> ids = new ArrayList<>(list.size());
    Map<String, Distance> distanceMap = new HashMap<>(list.size());
    list.stream().skip(from).forEach(result -> {
        String shopId = result.getContent().getName();
        ids.add(Long.valueOf(shopId));
        distanceMap.put(shopId, result.getDistance());
    });

    // 6. 按 ID 批量查询店铺，并保持距离顺序
    String idStr = StrUtil.join(",", ids);
    List<Shop> shops = query()
            .in("id", ids)
            .last("ORDER BY FIELD(id," + idStr + ")")
            .list();

    // 7. 回填距离
    for (Shop shop : shops) {
        Distance distance = distanceMap.get(shop.getId().toString());
        shop.setDistance(distance.getValue());
    }

    return Result.ok(shops);
}
```

### 关键实现点

1. **Redis 只负责筛和排**：GEO 中保存的是店铺 ID 和坐标，店铺的详细信息仍然以 MySQL 为准，两者通过 ID 关联
2. **顺序由 Redis 决定**：`ASC` 加 `includeDistance()` 后，返回结果本身就是按距离升序的，前端无需再排序
3. **顺序要在 MySQL 中还原**：`IN` 查询不保证顺序，必须用 `ORDER BY FIELD` 按 Redis 给出的 ID 顺序输出，否则前端看到的距离会忽大忽小
4. **距离单位**：`new Distance(5000)` 默认单位为米，`getValue()` 返回的也是米；需要公里时再除以 1000
5. **半径按业务调整**：示例固定 5 公里，实际可以根据城市规模或店铺密度动态传入

### 分页的局限

GEO 命令本身不支持 `offset`，所以示例采用“先取前 `end` 条、再跳过 `from` 条”的方式在内存中分页。这种写法只适合浅分页：页码越深，单次查询返回、解析的数据越多，而真正用到的只有一页。

数据量较大时，可以把分页改成距离游标：记录上一页最后一条的距离，下一页以“距离大于该值”为条件继续取。由于 GEO 不直接支持距离游标，通常的做法是配合 `COUNT` 多取一部分，再在应用层过滤。

:::: tip Spring Data Redis 版本差异
批量写入和范围搜索的 API 在不同版本中差异较大。较早的 2.6 版本使用 `GeoReference` 配合 `GeoSearchCommandArgs`，3.x 则改为 `Circle`、`GeoSearchShape` 与 `GeoSearchCommandArgs`，升级时需要同步调整代码。如果 `opsForGeo().add(key, locations)` 编译失败，说明当前版本不支持批量添加，改为循环单条 `add(key, point, member)` 即可。
::::

## 总结

**GEO 的定位**

GEO 不是新的数据类型，而是 SortedSet 之上的一层封装：score 承载 GeoHash 编码，命令负责编码、解码和区块合并。理解这一点，就能自然地复用 ZSet 的统计、删除能力，也不会误用手写 score 这种破坏坐标的操作。

**数据准备的原则**

坐标按业务查询维度分组，key 用 `shop:geo:{typeId}`，member 用店铺 ID，既缩小了单次搜索的范围，也让 Redis 与 MySQL 通过 ID 对齐。坐标导入属于初始化动作，真正的难点在于之后的增量同步。

**搜索与分页**

`GEOSEARCH` 解决“找谁”和“排序”，分页解决“取哪一段”。前者由 Redis 完成，后者只能退到应用层实现。浅分页用“多取一页再截断”足够，深分页则需要把分页依据从“第几条”换成“距离多少”，与 Feed 流用时间戳做游标的思路一致。
