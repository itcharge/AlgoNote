前面 6.7、6.8 讲的都是「一个源点出发」。这一节讨论「多源」：它其实包含两件不同的事——一是**同时从多个起点出发**（比如地图上多个着火点同时蔓延，问每个格子最早什么时候被烧到；或者多个仓库同时发货，求每个城市离最近仓库的距离），二是**一次性求出任意两点之间**的最短距离（所有点对最短路，All-Pairs Shortest Path）。两种问题在中文里都被叫作「多源最短路径」，但算法完全不同：前者是多源 BFS / 多源 Dijkstra 的舞台，后者有 Floyd-Warshall、Johnson 和「对每个点各跑一次 Dijkstra」三种做法。做题时第一件事就是看清题目问的是哪一种。

## 1. 多源最短路径的两种含义

### 1.1 含义一：多个起点同时出发

> **多个源点的最短路**：给定源点集合 $S = \{s_1, s_2, \dots, s_k\}$，对图中每个顶点 $v$，求 $\min_{s \in S} \operatorname{dist}(s, v)$，也就是 $v$ 到**最近**那个源点的距离；当图是网格时，常问「所有点到最近源点的最大距离」（覆盖整个区域需要多久）。

典型场景：

- 多个消防站/仓库/充电桩同时服务，求每个地点到最近服务点的距离；
- 网格中所有「腐烂的橘子」「陆地」「0」同时向外扩散，求扩散完需要多少时间；
- 从若干个起点出发，求走到某目标的最少步数（把多个起点都入队，第一次到达就是最少）。

### 1.2 含义二：任意两点之间的最短距离

> **任意两点最短路（All-Pairs Shortest Path，APSP）**：求图中每一对顶点 $(i, j)$ 之间的最短路径长度，输出通常是一个 $n \times n$ 的距离矩阵。

典型场景：城市之间的交通距离表、并通过这些距离做统计（如「有多少城市间距离不超过阈值」）、判断任意两点是否连通（传递闭包）。

下面先讲含义一（第 2、3 节），再讲含义二（第 4 节）。

## 2. 多源 BFS：无权图与网格

### 2.1 核心思想：虚拟超级源点

多源 BFS 的做法简单到只有一句话：**把所有源点同时放进队列、距离都设为 0，然后做普通的 BFS**。

为什么正确？可以假装图中多了一个「虚拟超级源点」$S$，它向每个源点连一条权为 0 的边。那么「$v$ 到最近源点的距离」就正好等于「$S$ 到 $v$ 的最短距离」。而从 $S$ 出发做 BFS，第一步到达的就是所有源点——这与「一开始就把所有源点都放进队列」完全等价。

![多源 BFS：所有源点同时入队，每个格子第一次被访问的步数就是到最近源点的距离](https://qcdn.itcharge.cn/images/fig-6-08.svg)

如上图，三个源点（橙色 0）同时在每一层向外扩展：距离 1 的格子是「紧挨着某个源点」的格子，距离 2 的是「离最近源点两步」的格子……每个格子第一次被访问时的步数，就是它到最近源点的距离。最远的格子距离为 5，意味着如果这是「着火点同时蔓延」的网格，需要 5 轮才能烧遍全图。

### 2.2 实现步骤

1. 创建一个距离矩阵或距离数组，初始全为 `-1`（表示未访问）。
2. 遍历全图，把所有源点的距离设为 `0`，并**一次性全部入队**。
3. 当队列非空时，弹出队首 $u$：
   - 枚举 $u$ 的所有邻居 $v$；
   - 若 $v$ 未被访问，则 `dist[v] = dist[u] + 1`，把 $v$ 入队。
4. 队列为空时，`dist` 中就是每个点到最近源点的距离（`-1` 表示不可达）。

### 2.3 代码实现

下面以「网格中把所有值为 `1` 的格子当作源点，求每个格子到最近源点的步数」为例：

```python
from collections import deque


def multi_source_bfs(grid):
    """
    多源 BFS：grid 中值为 1 的格子是源点，所有格子都可通行。
    返回 dist 矩阵：dist[i][j] 是 (i, j) 到最近源点的最短步数，不可达为 -1。
    """
    m, n = len(grid), len(grid[0])
    dist = [[-1] * n for _ in range(m)]
    q = deque()

    # 1. 所有源点同时入队，距离都是 0
    for i in range(m):
        for j in range(n):
            if grid[i][j] == 1:
                dist[i][j] = 0
                q.append((i, j))

    # 2. 之后与普通 BFS 完全一样：谁先出队，谁把未访问的邻居标成 d + 1
    while q:
        x, y = q.popleft()
        for dx, dy in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nx, ny = x + dx, y + dy
            if 0 <= nx < m and 0 <= ny < n and dist[nx][ny] == -1:
                dist[nx][ny] = dist[x][y] + 1
                q.append((nx, ny))

    return dist


if __name__ == "__main__":
    grid = [[1, 0, 1],
            [0, 0, 0],
            [1, 0, 1]]
    dist = multi_source_bfs(grid)
    for row in dist:
        print(row)
    # 输出:
    # [0, 1, 0]
    # [1, 2, 1]
    # [0, 1, 0]
    # 最远的海洋格子到最近陆地的距离为 2（正是「地图分析」这题的答案）
```

**为什么第一次到达就是最近？** BFS 按层扩展：第 1 层是距离 1 的所有点，第 2 层是距离 2 的所有点……并且队列里最初放的是全部源点，所以每个格子被访问时，一定是被「离它最近的某个源点」以最短步数访问到的；一个格子一旦被赋值，就不会再被更短的路径改小（如果有更短的路径，它会在更早的层就被访问）。这也说明：**不需要给每个源点各跑一遍 BFS 再取最小值**，一趟就够。

### 2.4 算法分析

- **时间复杂度**：$O(V + E)$，每个顶点入队一次，每条边被检查一次；在 $m \times n$ 网格上是 $O(mn)$。与源点的个数无关。
- **空间复杂度**：$O(V)$（距离数组 + 队列）；网格上是 $O(mn)$。
- 对比「对每个源点各做一次 BFS 再取最小」：那是 $O(k(V + E))$，源点多时会慢很多。

## 3. 多源 Dijkstra：带权图上的多个起点

### 3.1 做法

如果边权不是 1（比如路费、时间各不相同），把 BFS 换成堆优化 Dijkstra 即可，改动同样只有一处：**把所有源点的 `dist` 设为 0 并一起放进堆**，之后正常做 Dijkstra。

这同样等价于「虚拟超级源点 + 单源 Dijkstra」：新加的超级源点到每个源点连 0 权边，跑一次单源 Dijkstra，就得到每个点到最近源点的最短距离。常见应用是多仓库配送、多医院急救：求每个居民点到最近服务点的距离。

### 3.2 代码实现

```python
import heapq


def multi_source_dijkstra(n, graph, sources):
    """
    多源 Dijkstra：graph 为邻接表 graph[u] = [(v, w), ...]，sources 为源点列表。
    返回 dist 数组：dist[v] 是 v 到最近源点的最短距离（不可达为 inf）。
    """
    INF = float('inf')
    dist = [INF] * n
    pq = []

    # 所有源点距离为 0，一起入堆
    for s in sources:
        dist[s] = 0
        heapq.heappush(pq, (0, s))

    while pq:
        d, u = heapq.heappop(pq)
        if d > dist[u]:
            continue
        for v, w in graph[u]:
            nd = d + w
            if nd < dist[v]:
                dist[v] = nd
                heapq.heappush(pq, (nd, v))

    return dist


if __name__ == "__main__":
    # 4 个点：0→1 代价 1，1→2 代价 2，2→3 代价 1，0→3 代价 10
    # 假设仓库在 0 和 2，求每个点到最近仓库的代价
    graph = [[(1, 1), (3, 10)], [(2, 2)], [(3, 1)], []]
    print(multi_source_dijkstra(4, graph, [0, 2]))
    # 输出: [0, 1, 0, 1]
    # 点 3 离仓库 2 只有 1 步，而离仓库 0 要 10 步，取较小的 1
```

**注意**：多源 Dijkstra 仍然要求**边权非负**。如果图里有负权边，就需要用 6.8 节的 Bellman-Ford/SPFA 变体——把所有源点的初始距离设为 0（同样是「超级源点连 0 权边」的思路）。

### 3.3 算法分析

- **时间复杂度**：$O((V + E)\log V)$，与单源 Dijkstra 相同——只跑了一次，与源点个数无关。
- **空间复杂度**：$O(V + E)$（邻接表 + 距离数组 + 堆）。

## 4. 任意两点之间的最短路（All-Pairs）

现在转向第二种含义：输出 $n \times n$ 的距离矩阵。常用三种做法：

| 做法 | 时间复杂度 | 能否负权边 | 适用场景 |
| --- | --- | --- | --- |
| Floyd-Warshall | $O(V^3)$ | 能（不能有负权环） | $V$ 不大（几百以内）、图比较稠密、代码要短 |
| 每个点各跑一次 Dijkstra | $O(V(V + E)\log V)$ | 不能 | 边权非负的稀疏图 |
| Johnson | $O(VE\log V)$ | 能（不能有负权环） | 稀疏图且含负权边 |

### 4.1 Floyd-Warshall 算法

> **Floyd-Warshall 算法**：一种基于动态规划的方法，通过逐步「放开」可以使用的中间顶点，来求出任意两点之间的最短路径。

#### 4.1.1 核心思想

定义 $f_k(i, j)$ 表示「从 $i$ 到 $j$、**中间只允许经过**编号 $0 \sim k$ 的顶点」时的最短距离。那么：

$$
f_k(i, j) = \min\bigl(\underbrace{f_{k-1}(i, j)}_{\text{不经过 } k},\ \underbrace{f_{k-1}(i, k) + f_{k-1}(k, j)}_{\text{经过 } k}\bigr)
$$

- 不经过 $k$：答案就是只放开 $0 \sim k-1$ 的旧结果；
- 经过 $k$：先从 $i$ 走到 $k$（中间只允许用 $0 \sim k-1$），再从 $k$ 走到 $j$（同样只允许用 $0 \sim k-1$）；
- 初始 $f_{-1}(i, j)$ 就是「不经过任何中间点」的直连边权（无边为无穷大，$i = j$ 为 0）；最终 $f_{n-1}(i, j)$ 就是答案。

这个递推的第三维 $k$ 可以滚动掉：直接在二维矩阵上原地更新即可。**但有一个硬性要求：枚举中间点 $k$ 的循环必须放在最外层。**

为什么？因为第 $k$ 轮更新 $i \to j$ 时，需要用到 `dist[i][k]` 和 `dist[k][j]` 的「上一轮值」。而 $i \to k$ 的路径再绕一次 $k$ 不会变短（`dist[k][k] = 0`），$k \to j$ 同理，所以这两个值在第 $k$ 轮中不会被改小，可以安全地原地读。但如果把 $k$ 放到里层，就会变成「这一轮刚学会用 $k$ 中转的路径，立刻又被拿去当别的中转的一部分」，等价于允许重复使用某些中间点，结果可能错乱（特别是带负权边时）。

#### 4.1.2 实现步骤

1. 初始化 $n \times n$ 的距离矩阵 `dist`：对角线 `dist[i][i] = 0`；有边 $(u, v, w)$ 时 `dist[u][v] = min(dist[u][v], w)`（重边取最小）；其余为无穷大。
2. 枚举中间点 $k = 0, 1, \dots, n - 1$（**最外层**）：
   - 枚举起点 $i$，跳过 `dist[i][k]` 为无穷大的情况；
   - 枚举终点 $j$，若 `dist[i][k] + dist[k][j] < dist[i][j]`，就更新 `dist[i][j]`。
3. 循环结束后，`dist[i][j]` 即为 $i$ 到 $j$ 的最短距离。

#### 4.1.3 代码实现

```python
def floyd_warshall(n, edges):
    """
    Floyd-Warshall 算法：计算所有点对之间的最短距离。
    参数:
        n: 节点数（编号 0 ~ n-1）
        edges: 边列表 [(u, v, w), ...]（有向边；无向图需正反各加一条）
    返回:
        n x n 的距离矩阵 dist，dist[i][j] 为 i 到 j 的最短距离，不可达为 inf
    """
    INF = float('inf')
    dist = [[INF] * n for _ in range(n)]
    for i in range(n):
        dist[i][i] = 0                  # 自己到自己为 0
    for u, v, w in edges:
        if w < dist[u][v]:              # 处理重边：只保留最小的边权
            dist[u][v] = w

    for k in range(n):                  # 中转点 k 必须在最外层
        dk = dist[k]
        for i in range(n):
            dik = dist[i][k]
            if dik == INF:              # i 到不了 k，就没法借 k 中转
                continue
            di = dist[i]
            for j in range(n):
                nd = dik + dk[j]
                if nd < di[j]:
                    di[j] = nd

    return dist


if __name__ == "__main__":
    edges = [(0, 1, 3), (1, 2, -2), (2, 3, 2), (0, 3, 10)]
    for row in floyd_warshall(4, edges):
        print(row)
    # 输出:
    # [0, 3, 1, 3]
    # [inf, 0, -2, 0]
    # [inf, inf, 0, 2]
    # [inf, inf, inf, 0]
```

看结果：`dist[0][2] = 1` 是走了 $0 \to 1 \to 2$（$3 + (-2) = 1$）；`dist[0][3] = 3` 是走了 $0 \to 1 \to 2 \to 3$（$3 - 2 + 2 = 3$），比直连的 10 短得多；`dist[1][3] = 0` 是 $1 \to 2 \to 3$（$-2 + 2 = 0$）。

#### 4.1.4 复杂度分析

- **时间复杂度**：$O(V^3)$。三重循环分别枚举 $k$、$i$、$j$，各 $V$ 次。$V = 400$ 时约 $6.4 \times 10^7$ 次基本操作，在 Python 里偏慢但能过；$V = 100$ 时非常轻松。
- **空间复杂度**：$O(V^2)$，即距离矩阵本身。
- **负权环检测**：跑完 Floyd 后，如果存在 `dist[i][i] < 0`，说明存在负权环（此时最短路无意义）。另外，如果某条 $i \to i$ 在更新后变成负数，也可以直接判定。
- **优点**：代码短、常数小、实现就是三重循环；能处理负权边；还能顺便求「传递闭包」（把 `min`/`+` 换成 `or`/`and` 判断两点是否连通）。
- **缺点**：$O(V^3)$ 对 $V > 500$ 就很吃力；只能给出距离，若要输出具体路径还需另开 `next[i][j]` 数组记录「从 $i$ 到 $j$ 的第一步经过哪个点」并在更新时同步修改。

### 4.2 对每个点各跑一次 Dijkstra

在边权非负的稀疏图上，对每个起点各跑一次堆优化 Dijkstra，总时间 $O(V(V + E)\log V)$。当 $E$ 远小于 $V^2$ 时，它比 Floyd 的 $O(V^3)$ 更划算；而且它复用单源最短路的代码，实现不难。局限性也很明显：不能处理负权边。

**什么时候选哪个？** 大致可以记：

- $V \le 400$、图稠密、带负权边、或只需要「两点是否到达」→ Floyd；
- $V$ 较大（上千）、边稀疏、边权非负、或者只关心某几个起点 → 每个点各跑一次 Dijkstra（甚至只需对需要的起点跑）；
- 稀疏图、带负权边、$V$ 上千 → Johnson。

### 4.3 Johnson 算法

> **Johnson 算法**：结合 Bellman-Ford 和 Dijkstra 的多源最短路径算法，能处理负权边，但不能处理负权环。

**问题**：稀疏图上 Dijkstra 快，可它偏偏不能处理负权边；而 Bellman-Ford 在稀疏图上每个点跑一次是 $O(V^2E)$，太慢。

**思路**：先给所有边「重新赋权」，保证所有权重变成非负，但任意两点间的最短路径**走向不变**；然后在重赋权后的图上对每个点跑 Dijkstra；最后把距离还原回去。

关键是怎么安全地把权重变非负。做法分四步：

1. **加超级源点**：新增一个点 $s$，从 $s$ 向原图每个顶点连一条权为 0 的有向边。
2. **求势能 $h$**：用 Bellman-Ford 求 $s$ 到每个顶点的最短距离 $h(v)$。因为有 0 权边，所有 $h(v) \le 0$，且满足对每条边 $(u, v, w)$ 都有 $h(v) \le h(u) + w$。
3. **重赋权**：令 $w'(u, v) = w(u, v) + h(u) - h(v)$。由上面的不等式，$w'(u, v) \ge 0$，于是可以用 Dijkstra 了。
4. **还原**：在重赋权图上求出 $d'(u, v)$ 后，原图距离为 $d(u, v) = d'(u, v) - h(u) + h(v)$。

**为什么重赋权不改变最短路？** 沿着任意一条路径 $u = v_0 \to v_1 \to \dots \to v_k = v$，把新权重加起来：

$$
\sum_{i=1}^{k} \bigl(w(v_{i-1}, v_i) + h(v_{i-1}) - h(v_i)\bigr) = \sum_{i=1}^{k} w(v_{i-1}, v_i) + h(u) - h(v)
$$

中间那些 $+h(v_i) - h(v_i)$ 全部抵消（裂项相消），只多出一个与路径无关的常数 $h(u) - h(v)$。所以**任意两条 $u \to v$ 的路径在新权重下的长短关系，与在原权重下完全一致**，最短路自然也是同一条。

**为什么第 2 步用 Bellman-Ford？** 因为原图有负权边，Dijkstra 不适用；而这次 Bellman-Ford 只需要跑一次（源点是新加的超级源点），成本 $O(VE)$，比逐个点跑快得多。

#### 4.3.1 代码实现

```python
import heapq


def johnson(n, edges):
    """
    Johnson 算法：求任意两点之间的最短路，支持负权边。
    参数:
        n: 节点数（编号 0 ~ n-1）
        edges: 边列表 [(u, v, w), ...]（有向边，可含负权）
    返回:
        n x n 的距离矩阵；如果存在负权环返回 None
    """
    INF = float('inf')

    # 1. 加超级源点 n，向所有点连 0 权边，用 Bellman-Ford 求势能 h
    all_edges = list(edges) + [(n, v, 0) for v in range(n)]
    h = [INF] * (n + 1)
    h[n] = 0
    for _ in range(n):                     # 共 n + 1 个点，做 n 轮松弛
        updated = False
        for u, v, w in all_edges:
            if h[u] != INF and h[u] + w < h[v]:
                h[v] = h[u] + w
                updated = True
        if not updated:
            break

    # 2. 检查负权环
    for u, v, w in all_edges:
        if h[u] != INF and h[u] + w < h[v]:
            return None

    # 3. 重新赋权：w' = w + h[u] - h[v] >= 0
    graph = [[] for _ in range(n)]
    for u, v, w in edges:
        graph[u].append((v, w + h[u] - h[v]))

    # 4. 每个点做一次 Dijkstra，再还原距离
    ans = [[INF] * n for _ in range(n)]
    for src in range(n):
        dist = [INF] * n
        dist[src] = 0
        pq = [(0, src)]
        while pq:
            d, u = heapq.heappop(pq)
            if d > dist[u]:
                continue
            for v, wp in graph[u]:
                nd = d + wp
                if nd < dist[v]:
                    dist[v] = nd
                    heapq.heappush(pq, (nd, v))
        for v in range(n):
            if dist[v] != INF:
                ans[src][v] = dist[v] - h[src] + h[v]

    return ans


if __name__ == "__main__":
    edges = [(0, 1, 3), (1, 2, -2), (2, 3, 2), (0, 3, 10)]
    for row in johnson(4, edges):
        print(row)
    # 输出与 floyd_warshall 完全一致
```

#### 4.3.2 复杂度分析

- **时间复杂度**：$O(VE + VE\log V) = O(VE\log V)$。一次 Bellman-Ford 是 $O(VE)$，之后 $V$ 次 Dijkstra 每次 $O(E\log V)$。
- **空间复杂度**：$O(V + E)$（不存最终矩阵的话）；若返回完整矩阵则为 $O(V^2)$。
- 当图稀疏（$E \ll V^2$）且有负权边时，Johnson 的 $O(VE\log V)$ 明显优于「$V$ 次 Bellman-Ford」的 $O(V^2E)$，也比 Floyd 的 $O(V^3)$ 好。

## 5. 常见易错点

**多源 BFS / 多源 Dijkstra**

1. **所有源点要一次性全部入队**：不要「先对一个源点做完 BFS，再对下一个源点做」，那样既慢，又容易在覆盖旧距离时出错。
2. **源点可能有很多个甚至重复**：多源 Dijkstra 里如果 `sources` 有重复点，`dist[s] = 0` 后重复入堆不影响正确性，但最好先去重。
3. **多源 BFS 的初始值**：所有源点距离为 0、其余为 `-1`；不要把非源点误设为 0。
4. **只跑一次，复杂度与源点数无关**：如果发现自己写了「对每个源点循环一次 BFS」，就该想想是不是可以直接多源入队。
5. **带权图不能直接用 BFS**：边权不是 1 时必须用堆优化 Dijkstra（或按题目把边权转换成层数）。

**Floyd-Warshall**

6. **$k$ 必须是最外层循环**：把 $k$ 写到里层是初学者最常犯的错误，样例可能过，但复杂图（尤其有负权边）会算错。
7. **重边取最小、对角线置 0**：初始化时 `dist[u][v]` 可能被多条边重复赋值，要取 `min`；`dist[i][i] = 0` 别忘。
8. **`INF` 的处理**：在 `dist[i][k] == INF` 时跳过去，避免 `INF + 负数` 之类的无效计算；如果用整数 `INF = 10**18`，两个 `INF` 相加可能仍比 `INF` 大而不会误更新，但用 `float('inf')` 更省心。
9. **负权环**：跑完检查 `dist[i][i] < 0`；有负权环时「最短距离」不存在，应报告而不是返回某个中间结果。
10. **无向图要建双向边**：Floyd 的输入边列表里，无向边 $(u, v, w)$ 要写成 $(u, v, w)$ 和 $(v, u, w)$ 两条。

**Johnson**

11. **还原公式的符号**：$d(u, v) = d'(u, v) - h(u) + h(v)$，$u$ 的势能是减、$v$ 的势能是加，和重赋权时的 $+h(u) - h(v)$ 正好相反，写反会得到错误答案。
12. **负权环的检测位置**：在 Bellman-Ford 阶段完成；一旦检测到就要返回失败，后面的 Dijkstra 没有意义。

## 6. 总结

「多源最短路径」有两种含义，做题前先分清：

- **多个源点同时出发**（求每个点到最近源点的距离）：
   - 无权图 / 网格 → **多源 BFS**：所有源点距离设 0 一起入队，复杂度 $O(V + E)$，与源点数无关；
   - 带权图（非负权）→ **多源 Dijkstra**：所有源点距离设 0 一起入堆，复杂度 $O((V + E)\log V)$；
   - 两者都等价于「引入虚拟超级源点，连 0 权边到所有源点，再跑单源算法」。
- **任意两点之间的最短距离**（全源，All-Pairs）：
   - **Floyd-Warshall**：动态规划，$O(V^3)$ 时间、$O(V^2)$ 空间，能处理负权边、能测负权环，$V$ 不大时最省事；记住 $k$ 在最外层；
   - **每个点各跑一次 Dijkstra**：$O(V(V + E)\log V)$，适合非负权的稀疏图；
   - **Johnson**：Bellman-Ford 一次求势能 → 重赋权让边权非负 → 每个点 Dijkstra → 还原距离，$O(VE\log V)$，适合带负权边的稀疏图。

## 练一练

### 1162. 地图分析

（中等）｜[力扣原题](https://leetcode.cn/problems/as-far-from-land-as-possible/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1100-1199/as-far-from-land-as-possible.md)

- **题意**：给定 $n \times n$ 的网格 `grid`，`0` 表示海洋、`1` 表示陆地。对每个海洋格子，求它到最近陆地的曼哈顿距离，返回这些距离中的最大值；如果全是陆地或全是海洋，返回 `-1`。
- **提示**：把所有陆地格子当作源点，直接套本篇 `multi_source_bfs`（`grid` 中值为 1 的正是源点）；最后在 `dist` 里只统计海洋格子的最大值。若没有任何源点或没有海洋格子，按题意返回 `-1`。

### 0994. 腐烂的橘子

（中等）｜[力扣原题](https://leetcode.cn/problems/rotting-oranges/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0900-0999/rotting-oranges.md)

- **题意**：网格中 `0` 是空格、`1` 是新鲜橘子、`2` 是腐烂橘子；每分钟，腐烂橘子会使上下左右相邻的新鲜橘子腐烂。求所有橘子都腐烂需要的最少分钟数，如果有橘子永远无法腐烂返回 `-1`。
- **提示**：把所有腐烂橘子（值为 2）作为源点同时入队，做多源 BFS 并按层记录时间（源点时间为 0，每扩展一层时间 +1）；结束后检查是否还有值为 1 的格子，若有则返回 `-1`，否则返回最大时间。

### 0542. 01 矩阵

（中等）｜[力扣原题](https://leetcode.cn/problems/01-matrix/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0500-0599/01-matrix.md)

- **题意**：给定只含 `0` 和 `1` 的矩阵 `mat`，输出同样大小的矩阵，其中每个位置的值是该位置到最近的 `0` 的距离（相邻格子之间距离为 1）。
- **提示**：和 1162 正好相反——这次 **源点是所有的 `0`**（它们的距离本来就是 0），把所有 0 一起入队做多源 BFS，其余格子第一次被访问时的步数就是答案。注意原地更新时不要破坏输入或重复统计。

### 0934. 最短的桥

（中等）｜[力扣原题](https://leetcode.cn/problems/shortest-bridge/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0900-0999/shortest-bridge.md)

- **题意**：二维 0/1 网格中恰好有两个岛（两片四连通、由 `1` 组成的区域）；可以把 `0` 变成 `1`，求连接两岛所需修改的最少格子数。
- **提示**：先用 DFS/BFS 找出第一座岛的全部格子，把它们**整座岛**当作源点（dist = 0）做多源 BFS，每向外扩一层代价 +1；第一次碰到第二座岛的 `1` 时，扩展的层数就是答案。体会「源点可以是一整片区域」而不是单个点。

### 0815. 公交路线

（困难）｜[力扣原题](https://leetcode.cn/problems/bus-routes/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0800-0899/bus-routes.md)

- **题意**：`routes[i]` 是第 `i` 辆公交车的循环路线（经过的所有站点），你可以从 `source` 站出发，求到达 `target` 站最少需要乘坐几辆公交车。
- **提示**：把「路线」当作 BFS 的节点：起点是**所有经过 `source` 的路线**（多源入队，初始乘车数为 1）；两条路线只要共用某个站点就能互相换乘。每次换乘相当于在路线图上走一步，第一次到达一条经过 `target` 的路线时的层数就是答案。用站点到路线的映射来建图，避免重复处理。

### 1334. 阈值距离内邻居最少的城市

（中等）｜[力扣原题](https://leetcode.cn/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1300-1399/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance.md)

- **题意**：`n` 个城市（编号 `1` ~ `n`）和若干带权无向边 `edges`，给定阈值 `distanceThreshold`；对每个城市统计与它最短距离不超过阈值的**其他**城市个数，返回邻居数最少的城市（并列时取编号最大者）。
- **提示**：这是「任意两点最短路（All-Pairs）」的练习：$n \le 100$，直接用本篇的 `floyd_warshall` 算距离矩阵最省事；也可以对每个城市跑一次 Dijkstra。注意输入城市编号从 1 开始，下标要统一减 1，统计时排除自己（`dist[i][i] = 0` 不计入邻居）。

- [多源最短路径题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E5%A4%9A%E6%BA%90%E6%9C%80%E7%9F%AD%E8%B7%AF%E5%BE%84%E9%A2%98%E7%9B%AE)
