# UV 统计

## 概述

网站通常用两个指标衡量流量：

- **UV**（Unique Visitor，独立访客量）：通过互联网访问、浏览网页的自然人，一天内同一用户多次访问只记 1 次
- **PV**（Page View，页面访问量或点击量）：用户每访问一个页面记录 1 次，多次打开则记录多次，常用来衡量网站流量

其中 PV 直接累加即可，UV 需要去重——同一个用户一天内访问十次，也只算一个访客。

难点在于，每次访问都要先判断该用户今天是否已经统计过，这要求把已统计的用户信息保存下来。若用 Set 存下当天的所有用户 ID，访客越多占用越大；用 BitMap 则以用户 ID 作为 offset，ID 一大空间就失控。数据量增长后的内存压力，正是 HyperLogLog 要解决的问题：它用固定的 12KB 估算基数，以约 0.81% 的误差换取极低的内存占用。

**主要功能模块：**

1. **HyperLogLog 基础**：理解基数统计的原理，掌握 `PFADD`、`PFCOUNT`、`PFMERGE` 等命令
2. **百万数据测试**：用单元测试写入 100 万条数据，验证统计效果与内存占用

## HyperLogLog

HyperLogLog（HLL）是一种基于概率统计的基数估计算法，由 LogLog 算法发展而来，主要用于估算大规模集合中不重复元素的数量（即基数，Cardinality）。

与 Set 不同，HyperLogLog 不存储具体元素，而是通过统计元素哈希值的特征来估算基数。Redis 中的 HyperLogLog 基于 String 对象实现，采用稀疏编码和密集编码两种存储方式，密集编码下占用约 12 KB 内存，最大不超过 16 KB，标准误差约为 0.81%。

因此，HyperLogLog 适用于不需要获取具体元素、只关心数量的统计场景，例如网站 UV、独立 IP 数量、去重后的搜索词数量等。如果业务要求精确计数或需要判断元素是否存在，则应使用 Set 等精确集合结构。

::: tip 算法原理
[HyperLogLog 原理](https://juejin.cn/post/6844903785744056333#heading-0)
:::

### 常用命令

| 命令 | 语法 | 说明 | 返回值 |
|------|------|------|--------|
| PFADD | `PFADD key element [element ...]` | 向 HyperLogLog 中添加一个或多个元素 | 如果内部寄存器发生变化，返回 1，否则返回 0 |
| PFCOUNT | `PFCOUNT key [key ...]` | 估算一个或多个 HyperLogLog 合并后的基数 | 估算出的基数 |
| PFMERGE | `PFMERGE destkey sourcekey [sourcekey ...]` | 将多个 HyperLogLog 合并到目标 key 中 | OK |

## 测试百万数据

利用单元测试向 HyperLogLog 写入 100 万条用户数据，观察统计结果与内存占用：

```java
@Test
void testHyperLogLog() {
    // 准备数组，装用户数据
    String[] users = new String[1000];
    // 数组下标
    int index = 0;
    for (int i = 1; i <= 1000000; i++) {
        // 赋值
        users[index++] = "user_" + i;
        // 每 1000 条发送一次
        if (i % 1000 == 0) {
            index = 0;
            stringRedisTemplate.opsForHyperLogLog().add("hll1", users);
        }
    }
    // 统计数量
    Long size = stringRedisTemplate.opsForHyperLogLog().size("hll1");
    System.out.println("size = " + size);
}
```

**代码说明：**

- `users` 数组长度为 1000，攒满 1000 个用户 ID 才调用一次 `add`，把 100 万次写入合并成 1000 次请求，避免频繁的网络往返
- `PFADD` 本身支持一次添加多个元素，对应 `opsForHyperLogLog().add(key, values...)` 的可变参数
- 循环结束后 `size("hll1")` 即执行 `PFCOUNT hll1`，拿到估算的基数

**结果分析：**

运行测试后，`size` 输出的是一个接近 1000000 的估算值，误差在 0.81% 以内。再在 redis-cli 中执行 `MEMORY USAGE hll1` 查看内存占用，结果在 12KB 左右——写入 100 条还是 100 万条，占用几乎不变。

## 总结

UV 统计的核心是对用户进行去重，而 HyperLogLog 正是为大规模基数统计设计的概率数据结构。相比 Set 需要存储所有用户 ID，HyperLogLog 不保存具体元素，只通过哈希值特征估算不重复元素的数量，因此能够以固定且较小的内存开销处理海量数据。

Redis 提供了 `PFADD`、`PFCOUNT` 和 `PFMERGE` 三个常用命令，分别用于添加元素、统计基数和合并多个 HyperLogLog。通过百万数据测试可以看到，即使写入 100 万条用户数据，HyperLogLog 仍只占用约 12 KB 内存，但统计结果存在约 0.81% 的标准误差。

因此，HyperLogLog 适合网站 UV、独立 IP 等对内存敏感、允许一定统计误差的场景；如果业务要求精确计数或需要获取具体元素，则应使用 Set 等精确数据结构。