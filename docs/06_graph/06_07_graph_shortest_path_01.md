前一章 BFS 能在「每条边代价都一样」的图里求最少步数；可一旦边有了不同的长度（路费、耗时、网络延迟），「步数最少」就不等于「代价最小」了。带权图的单源最短路问的是：从源点出发，到其余每个点的最小总权值分别是多少。这一篇的主角是 Dijkstra 算法——它把「每次先处理离源点最近的点」这一贪心策略用到极致，还有用堆加速的版本。更重要的是理解它**为什么要求边权非负**——想通这一点，后面学 Bellman-Ford 和 SPFA 就顺了。

## 1. 单源最短路径简介

> **单源最短路径（Single Source Shortest Path）**：在一个带权图 $G = (V, E)$ 中，给定一个起点（源点）$v$，找到从这个源点出发，到图中其他所有顶点的最短路径长度。这里的「最短路径」指的是路径上所有边的权重之和最小。

简单来说，单源最短路径问题就是：从一个点出发，如何走到其他所有点，并且让每条路径的总权重最小。

这个问题在实际生活中非常常见，比如：

- 地图导航（如何从一个城市到其他城市距离最短）  
- 网络路由（数据包如何选择最快的路径传输）  
- 通信网络优化等

常用的单源最短路径算法有：

1. **Dijkstra 算法**：一种贪心算法，适用于所有边权都为非负数的图。每次选择当前距离源点最近的未处理节点，并用它来更新其它节点的最短距离。
2. **Bellman-Ford 算法**：可以处理有负权边的图。它通过多次遍历所有边，不断尝试用更短的路径更新节点距离，逐步逼近最短路径。
3. **SPFA 算法**：是 Bellman-Ford 的队列优化版本。每次只处理那些距离被更新过的节点，通常效率更高。

不同算法适用于不同类型的图。根据实际问题的特点，选择合适的算法，才能高效地求解单源最短路径问题。

在看具体算法之前，先记住贯穿全文的动作——**松弛（relax）**：已知源点到 $u$ 的当前最短距离为 $dist[u]$，而 $u$ 有一条权值为 $w$ 的边指向 $v$，那么「先到 $u$ 再到 $v$」的长度就是 $dist[u] + w$。如果它比目前记录的 $dist[v]$ 更小，就把 $dist[v]$ 更新为 $dist[u] + w$。所有最短路算法本质上都在反复做这一件事，区别只在于「按什么顺序挑点来松弛」。

## 2. Dijkstra 算法

### 2.1 Dijkstra 算法的核心思想

> **Dijkstra 算法核心思想**：每次选出距离起点最近、最短路尚未确定的节点，用它去尝试更新其它节点的最短距离，逐步扩展，直到所有节点的最短路径都确定。

Dijkstra 算法是解决单源最短路径的经典方法，适用于所有边权为非负数的图。它的流程很简单：每次从未确定最短路的节点中，选出距离起点最近的那个，把它的最短距离「锁定」，并用它去更新其它节点的距离。重复这个过程，直到所有节点的最短路径都被确定。

本质上，Dijkstra 算法是一种贪心策略：每一步都相信当前能确定的最短距离，认为已经确定的节点最短路不会再被更优路径更新。这样一步步扩展，最终得到从起点到所有节点的最短路径。

需要注意的是，Dijkstra 算法 **不能处理有负权边的图**。问题就出在「锁定」上：算法认定一旦选出了当前 $dist$ 最小的点，它的最短距离以后就不可能再变小。如果存在负权边，这个前提就不成立。例如 $1 \to 2$ 权 $1$、$1 \to 3$ 权 $2$、$3 \to 2$ 权 $-10$：算法先选中 2（$dist = 1$）并锁定它，但之后从 3 走过去得到 $1 \to 3 \to 2 = 2 + (-10) = -8$，比 1 还小——已经被锁定的答案错了。遇到负权边，应改用下一篇的 Bellman-Ford 或 SPFA。

### 2.2 Dijkstra 算法的实现步骤

1. 初始化距离数组 $dist$：将起点 $source$ 的距离设为 $0$，其余所有节点的距离设为无穷大。
2. 准备一个访问集合 $visited$，用于记录哪些节点的最短路径已经确定。
3. 每次从未访问的节点中，选出距离起点最近的节点，将其加入 $visited$。
4. 用这个节点尝试更新所有相邻节点的最短距离。
5. 重复步骤 3 和 4，直到所有节点都被访问。
6. 最终，距离数组中即为起点到所有节点的最短路径长度。如果某些节点无法到达，距离仍为无穷大。

第 3 步是整套算法的心脏：在所有未确定的点中挑出 $dist$ 最小的 $u$，此时 $dist[u]$ 一定就是最终答案。因为边权都非负，任何从源点绕到 $u$ 的其他走法，前半段不可能比 $dist[u]$ 更短，再往下走非负的边只会更长。所以「选中即锁定」，之后不必再回头修改它。

下面用代码中的示例图把每一轮走一遍：

![Dijkstra 算法的执行示例](https://qcdn.itcharge.cn/images/fig-6-04.svg)

### 2.3 Dijkstra 算法的实现代码

```python
class Solution:
    def dijkstra(self, graph, n, source):
        """
        Dijkstra 算法求解单源最短路径
        :param graph: 邻接表表示的有向图，graph[u] = {v: w, ...}
        :param n: 节点总数（节点编号从 1 到 n）
        :param source: 源点编号
        :return: dist 数组，dist[i] 表示源点到 i 的最短距离
        """
        # 距离数组，初始化为无穷大
        dist = [float('inf')] * (n + 1)
        dist[source] = 0  # 源点到自身距离为 0

        visited = set()  # 已确定最短路的节点集合

        while len(visited) < n:
            # 在所有未访问的节点中，选择距离源点最近的节点
            current_node = -1
            min_distance = float('inf')
            for i in range(1, n + 1):
                if i not in visited and dist[i] < min_distance:
                    min_distance = dist[i]
                    current_node = i

            # 如果没有可处理的节点（说明剩下的节点不可达），提前结束
            if current_node == -1:
                break

            visited.add(current_node)  # 标记当前节点为已访问

            # 遍历当前节点的所有邻居，尝试更新最短距离
            for neighbor, weight in graph.get(current_node, {}).items():
                if neighbor not in visited:
                    if dist[current_node] + weight < dist[neighbor]:
                        dist[neighbor] = dist[current_node] + weight

        return dist

# 使用示例
# 构建一个有向图，邻接表表示
graph = {
    1: {2: 2, 3: 4},
    2: {3: 1, 4: 7},
    3: {4: 3},
    4: {}
}
n = 4  # 节点数量
source = 1  # 源点

dist = Solution().dijkstra(graph, n, source)
print("从节点", source, "到其他节点的最短距离：")
for i in range(1, n + 1):
    if dist[i] == float('inf'):
        print(f"到节点 {i} 的距离：不可达")
    else:
        print(f"到节点 {i} 的距离：{dist[i]}")
```

运行这段代码会输出 `dist[1..4] = [0, 2, 3, 6]`，和上图最后一列一致。说明两点：`visited` 里的点后续不会再更新；`float('inf')` 表示「暂时到不了」，输出前要单独判断，避免把无穷大当普通距离打印。`graph.get(current_node, {})` 则兼容了「某个节点没有出边、甚至没出现在字典里」的情况。

### 2.4 Dijkstra 算法复杂度分析

- **时间复杂度**：$O(V^2)$。
   - 外层循环每次选择一个未访问且距离最小的节点，共进行 $O(V)$ 次。  
   - 每次选择最小距离节点时，需要遍历所有未访问节点，复杂度为 $O(V)$。  
   - 因此整体时间复杂度为 $O(V^2)$。
- **空间复杂度**：$O(V)$。 
   - 主要空间消耗在距离数组 $dist$ 和访问集合 $visited$，各占 $O(V)$。  
   - 总空间复杂度为 $O(V)$。

> 朴素版的时间花在「每轮线性扫描所有点找最小」上。当图很稠密（$E$ 接近 $V^2$）或 $V$ 很小时，$O(V^2)$ 完全可以接受，写法也简单；但 $V$ 到 $10^5$ 级别就必须换下面的堆优化。

## 3. 堆优化 Dijkstra 算法

### 3.1 堆优化 Dijkstra 算法思想

> **堆优化 Dijkstra 算法**：用优先队列（小根堆）维护待处理节点的当前距离，每次从堆顶取出距离最小的节点；某个节点的距离变小时，把新距离入堆。这样就不必每轮线性扫描所有节点。

传统 Dijkstra 每轮都要遍历所有未访问节点找最小者，一轮 $O(V)$、总共 $O(V^2)$。堆优化把这份查找工作交给小根堆：入堆、出堆各 $O(\log V)$，总复杂度降到 $O(E \log V)$，在稀疏图上优势非常明显。

堆优化 Dijkstra 算法的核心思想如下：

1. 用优先队列实时维护所有待处理节点的最短距离；
2. 每次弹出距离最小的节点进行松弛操作；
3. 如果发现更短路径，则更新距离并将新距离入队；
4. 依靠堆的性质，始终保证每次处理的都是当前距离最小的节点。

### 3.2 堆优化 Dijkstra 算法实现步骤

1. 初始化距离数组，源点距离设为 $0$，其余节点设为无穷大。
2. 创建优先队列，将源节点及其距离 $(0, source)$ 入队。
3. 当优先队列非空时，重复以下操作：
   - 弹出队首（距离最小）节点；
   - 如果该节点的距离已大于当前最短距离，跳过；
   - 否则，遍历其所有邻居，尝试松弛：
      - 如果通过当前节点到邻居的距离更短，则更新距离并将新距离入队。
4. 队列为空时结束，返回所有节点的最短距离数组。

### 3.3 堆优化 Dijkstra 算法实现代码

```python
import heapq

class Solution:
    def dijkstra(self, graph, n, source):
        """
        堆优化 Dijkstra 算法，计算单源最短路径
        :param graph: 邻接表，graph[u] = {v: w, ...}
        :param n: 节点总数（节点编号从 1 到 n）
        :param source: 源点编号
        :return: dist[i] 表示源点到 i 的最短距离
        """
        # 距离数组，初始化为无穷大
        dist = [float('inf')] * (n + 1)
        dist[source] = 0  # 源点到自身距离为 0

        # 小根堆，存储 (距离, 节点) 元组
        priority_queue = [(0, source)]

        while priority_queue:
            current_distance, current_node = heapq.heappop(priority_queue)
            # 如果弹出的节点距离不是最短的，说明已被更新，跳过
            if current_distance > dist[current_node]:
                continue

            # 遍历当前节点的所有邻居
            for neighbor, weight in graph.get(current_node, {}).items():
                new_distance = current_distance + weight
                # 如果找到更短路径，则更新并入堆
                if new_distance < dist[neighbor]:
                    dist[neighbor] = new_distance
                    heapq.heappush(priority_queue, (new_distance, neighbor))

        return dist

# 使用示例
# 构建一个有向图，邻接表表示
graph = {
    1: {2: 2, 3: 4},
    2: {3: 1, 4: 7},
    3: {4: 3},
    4: {}
}
n = 4  # 节点数量
source = 1  # 源点编号

dist = Solution().dijkstra(graph, n, source)
print("从节点", source, "到其他节点的最短距离：")
for i in range(1, n + 1):
    if dist[i] == float('inf'):
        print(f"到节点 {i} 的距离：不可达")
    else:
        print(f"到节点 {i} 的距离：{dist[i]}")
```

`if current_distance > dist[current_node]: continue` 这一行是堆优化版的关键：同一个节点可能在距离被多次更新，堆里会留下它的好几条「旧记录」。弹出时发现这条记录的距离已经比当前 `dist` 大，说明它过期了，直接跳过即可。这种「不主动删除旧记录，等它出堆再丢弃」的技巧叫**惰性删除**，省去了修改堆中元素的操作。

### 3.4 堆优化 Dijkstra 算法复杂度分析

- **时间复杂度**：$O(E \log V)$（也常写作 $O((V + E) \log V)$）。
   - 每条边最多触发一次成功松弛，即最多一次入堆，入堆代价 $O(\log V)$（堆中最多 $O(E)$ 条记录，而 $\log E \le 2\log V$）。
   - 注意：**并不是每个节点只出堆一次**——节点可能带着旧距离重复出堆，只是过期记录会被 $O(1)$ 跳过。总弹出次数与总入堆次数同阶，因此弹出总代价同样是 $O(E \log V)$。
   - 所以总时间复杂度为 $O(E \log V)$，其中 $E$ 为边数、$V$ 为节点数。
- **空间复杂度**：$O(V + E)$。  
   - `dist` 数组占 $O(V)$；优先队列里最多堆积 $O(E)$ 条记录（包括已经过期的），所以不能简单写成 $O(V)$。

## 4. 几种最短路算法怎么选

| 算法 | 适用图 | 时间复杂度 | 处理负权边 | 检测负环 |
| --- | --- | --- | --- | --- |
| Dijkstra（朴素） | 非负权，稠密图或小图 | $O(V^2)$ | 不能 | 不能 |
| Dijkstra（堆优化） | 非负权，稀疏图 | $O(E \log V)$ | 不能 | 不能 |
| Bellman-Ford | 任意权值 | $O(VE)$ | 能 | 能 |
| SPFA（队列优化的 BF） | 任意权值 | 平均较快，最坏 $O(VE)$ | 能 | 能 |

刷题时的经验法则：

- 边权都是非负数、节点数大 → **堆优化 Dijkstra**；
- 图很小、边很密 → 朴素 Dijkstra 反而更简单；
- 存在负权边 → Bellman-Ford 或 SPFA（下一篇展开）；
- 如果题目限制「最多经过 $k$ 站 / $k$ 条边」，普通 Dijkstra 的贪心前提就失效了，要把「走了几条边」也当作状态（分层图），或者用 Bellman-Ford 的思想做 $k$ 轮松弛（见练习 0787）。

## 练一练

### 0743. 网络延迟时间

（中等）｜[力扣原题](https://leetcode.cn/problems/network-delay-time/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0700-0799/network-delay-time.md)

- **题意**：$n$ 个节点，`times[i] = (u, v, w)` 表示信号从 $u$ 传到 $v$ 需要 $w$ 时间；从节点 $k$ 发出信号，求所有节点都收到信号所需的最短时间，有节点收不到返回 `-1`。
- **提示**：从 $k$ 出发跑堆优化 Dijkstra，答案是所有 `dist` 的最大值（信号要等最慢的那个节点收到）；如果某个节点 `dist` 仍是无穷大就返回 `-1`。注意边是有向的。

### 0787. K 站中转内最便宜的航班

（中等）｜[力扣原题](https://leetcode.cn/problems/cheapest-flights-within-k-stops/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0700-0799/cheapest-flights-within-k-stops.md)

- **题意**：$n$ 个城市，`flights[i] = (from, to, price)`，求从 `src` 到 `dst` 最多经过 $k$ 站中转的最低票价，到不了返回 `-1`。
- **提示**：「最多 $k$ 站中转」等于「最多 $k + 1$ 条边」，多了边数限制，不能直接套普通 Dijkstra。两种做法：① 把「城市 + 已走边数」当成状态，在分层图上跑 Dijkstra / BFS；② 用 Bellman-Ford 的 DP 思想，$dp[s][v]$ 表示至多走 $s$ 条边到达 $v$ 的最小花费，滚动 $k + 1$ 轮。

### 1631. 最小体力消耗路径

（中等）｜[力扣原题](https://leetcode.cn/problems/path-with-minimum-effort/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1600-1699/path-with-minimum-effort.md)

- **题意**：$m \times n$ 的网格，格子值是高度；从左上角走到右下角，一条路径的消耗是相邻格子高度差绝对值的最大值，求所有路径里最小的消耗。
- **提示**：把每个格子看成节点、相邻格子的边权为高度差绝对值，问题变成「让路径上最大边权尽量小」的瓶颈路径。它不满足边权相加，但 Dijkstra 的贪心依然成立：把 `dist` 定义为「到达该格子的最小可能最大边权」，松弛时用 `max(dist[u], w)` 代替 `dist[u] + w`。

### 1514. 概率最大的路径

（中等）｜[力扣原题](https://leetcode.cn/problems/path-with-maximum-probability/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1500-1599/path-with-maximum-probability.md)

- **题意**：无向带权图，每条边有「通过成功的概率」，求从起点到终点所有路径中，边权乘积最大的概率。
- **提示**：改一改 Dijkstra：`dist` 存「最大成功概率」，初始 `dist[start] = 1`；每次选概率最大的点，松弛条件从「和更小」换成「乘积更大」(`dist[u] * w > dist[v]`)。概率都在 $[0, 1]$ 之间，乘法不会让结果变大，所以「当前最优就不会再被超越」的贪心前提仍然成立。

- [单源最短路径题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E5%8D%95%E6%BA%90%E6%9C%80%E7%9F%AD%E8%B7%AF%E5%BE%84%E9%A2%98%E7%9B%AE)