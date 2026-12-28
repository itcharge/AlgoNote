如果 DFS 是「一条路走到黑」，BFS 就是「一圈一圈往外扩」：先把离起点 1 步的点走完，再走 2 步的，再到 3 步的……这个按距离由近及远的访问顺序，让 BFS 能回答 DFS 答不了的一类问题——**最少走几步**（无权图的最短路）。实现上它只需要一个队列：先进队的点先出队。这一篇讲清 BFS 的遍历步骤、「第一次到达即最短」的原因，以及一个最容易写错的细节（什么时候标记 `visited`），再用克隆图、岛屿最大面积两道题练手。

## 1. 广度优先搜索简介

> **广度优先搜索算法（Breadth First Search，简称 BFS）**：是一种用于遍历或搜索树、图等结构的经典算法。BFS 从起始节点出发，按照层级逐步向外扩展，优先访问距离起点较近的节点，再访问距离较远的节点，直到遍历完整个结构或找到目标节点。

由于 BFS 的遍历顺序具有「先进先出」的特性，因此通常借助「队列」来实现。

## 2. 广度优先搜索算法步骤

下面以无向图为例，简要梳理广度优先搜索的基本流程：

1. 将起始节点 $u$ 加入队列，并标记为已访问。
2. 当队列不为空时，重复以下操作：
   1. 从队列头部取出一个节点 $x$，访问该节点。
   2. 遍历 $x$ 的所有未被访问的邻接节点 $v$，将它们加入队列并标记为已访问，避免重复访问。
3. 如果在遍历过程中找到目标节点，可提前结束；否则直到队列为空为止。

> **什么时候标记「已访问」？** 上面的步骤强调「加入队列的同时就标记」。如果等节点出队时才标记，同一个节点可能在被出队之前，被好几个邻居分别塞进队列，队列里会出现大量重复元素，时间复杂度也会失控。记住：**进队即标记**（DFS 则是进函数即标记）。

::: tabs#BFS

@tab <1>

![广度优先搜索 1](https://qcdn.itcharge.cn/images/20230905152316.svg)

@tab <2>

![广度优先搜索 2](https://qcdn.itcharge.cn/images/20230905152327.svg)

@tab <3>

![广度优先搜索 3](https://qcdn.itcharge.cn/images/20231009141628.svg)

@tab <4>

![广度优先搜索 4](https://qcdn.itcharge.cn/images/20230905152401.svg)

@tab <5>

![广度优先搜索 5](https://qcdn.itcharge.cn/images/20230905152420.svg)

@tab <6>

![广度优先搜索 6](https://qcdn.itcharge.cn/images/20230905152433.svg)

@tab <7>

![广度优先搜索 7](https://qcdn.itcharge.cn/images/20230905152445.svg)

:::

## 3. 基于队列实现的广度优先搜索

### 3.1 基于队列实现的广度优先搜索算法步骤

1. 定义 $graph$ 为无向图的邻接表，$visited$ 为已访问节点的集合，$queue$ 为队列，$u$ 为起始节点。实现函数 `def bfs(graph, u):`。
2. 将起始节点 $u$ 加入 $visited$ 集合，并入队到 $queue$。
3. 当 $queue$ 非空时，循环执行以下操作：
   1. 弹出队首节点 $u$，访问该节点，并进行相应处理（如打印、判定等，视题目要求）。
   2. 遍历 $u$ 的所有邻接节点 $v$，如果 $v$ 未被访问，则将 $v$ 加入 $visited$ 集合，并入队到 $queue$。
4. 重复上述过程，直到队列为空，遍历结束。

### 3.2 基于队列实现的广度优先搜索实现代码

```python
import collections

class Solution:
    def bfs(self, graph, u):
        visited = set()                     # 使用 visited 标记访问过的节点
        queue = collections.deque([])       # 使用 queue 存放临时节点
        
        visited.add(u)                      # 将起始节点 u 标记为已访问
        queue.append(u)                     # 将起始节点 u 加入队列中
        
        while queue:                        # 队列不为空
            u = queue.popleft()             # 取出队头节点 u
            print(u)                        # 访问节点 u
            for v in graph[u]:              # 遍历节点 u 的所有未访问邻接节点 v
                if v not in visited:        # 节点 v 未被访问
                    visited.add(v)          # 将节点 v 标记为已访问
                    queue.append(v)         # 将节点 v 加入队列中
                

graph = {
    "1": ["2", "3"],
    "2": ["1", "3", "4"],
    "3": ["1", "2", "4", "5"],
    "4": ["2", "3", "5", "6"],
    "5": ["3", "4"],
    "6": ["4", "7"],
    "7": []
}

# 基于队列实现的广度优先搜索
Solution().bfs(graph, "1")
```

两个实现细节：

- **为什么用 `collections.deque` 而不是普通 `list`？** 普通列表的 `pop(0)` 要把后面所有元素前移，是 $O(n)$；`deque` 的 `popleft()` 和 `append()` 都是 $O(1)$。数据量大时差别非常明显。
- **复杂度**：每个节点最多入队、出队各一次，每条边在无向图中被检查至多两次，所以时间 $O(n + m)$；`visited` 和队列最多存 $n$ 个节点，空间 $O(n)$。

> **BFS 和 DFS 的选择**：两者都能「遍历整张图」，复杂度也一样。区别在于搜索顺序：BFS 按距离一层层扩，适合求无权图最短路、最少操作次数；DFS 一条路走到底，适合判断连通性、枚举所有路径、回溯。

## 4. 广度优先搜索应用

### 4.1 克隆图

#### 4.1.1 题目链接

- [133. 克隆图 - 力扣（LeetCode）](https://leetcode.cn/problems/clone-graph/)

#### 4.1.2 题目大意

**描述**：以每个节点的邻接列表形式（二维列表）给定一个无向连通图，其中 $adjList[i]$ 表示值为 $i + 1$ 的节点的邻接列表，$adjList[i][j]$ 表示值为 $i + 1$ 的节点与值为 $adjList[i][j]$ 的节点有一条边。

**要求**：返回该图的深拷贝。

**说明**：

- 节点数不超过 $100$。
- 每个节点值 $Node.val$ 都是唯一的，$1 \le Node.val \le 100$。
- 无向图是一个简单图，这意味着图中没有重复的边，也没有自环。
- 由于图是无向的，如果节点 $p$ 是节点 $q$ 的邻居，那么节点 $q$ 也必须是节点 $p$ 的邻居。
- 图是连通图，你可以从给定节点访问到所有节点。

**示例**：

![克隆图的两个示例：节点与邻接表](https://qcdn.itcharge.cn/images/fig-6-01.svg)

- 示例 1：`输入：adjList = [[2,4],[1,3],[2,4],[1,3]]`，输出 `[[2,4],[1,3],[2,4],[1,3]]`。图中有 4 个节点：节点 1 的邻居是 2 和 4，节点 2 的邻居是 1 和 3，节点 3 的邻居是 2 和 4，节点 4 的邻居是 1 和 3。
- 示例 2：`输入：adjList = [[2],[1]]`，输出 `[[2],[1]]`。

#### 4.1.3 解题思路

##### 思路 1：广度优先搜索

1. 使用哈希表 $visited$ 记录原图节点与其克隆节点的映射关系，键为原图节点，值为对应的克隆节点。使用队列 $queue$ 辅助实现广度优先遍历。
2. 首先根据起始节点 $node$ 创建其克隆节点，并加入哈希表：`visited[node] = Node(node.val, [])`，同时将 $node$ 入队：`queue.append(node)`。
3. 当队列不为空时，循环执行以下操作：
   1. 弹出队首节点 $node_u$，遍历其所有邻居 $node_v$。
   2. 如果 $node_v$ 尚未被访问（即不在 $visited$ 中），则为其创建克隆节点，加入哈希表，并入队：`visited[node_v] = Node(node_v.val, [])`，`queue.append(node_v)`。
   3. 将 $node_v$ 的克隆节点加入 $node_u$ 的克隆节点的邻居列表：`visited[node_u].neighbors.append(visited[node_v])`。
4. 队列为空时，广度优先遍历结束，返回起始节点的克隆节点 `visited[node]` 即可。

和 6.3 节的 DFS 版思路完全一样，只是把「递归」换成了「队列」：每弹出一个原节点，就把它的邻居的克隆挂到自己克隆的 `neighbors` 上。同样要守住那条顺序——**新建克隆节点后立刻写进哈希表并入队**，否则环上的节点会被反复新建。

##### 思路 1：代码

```python
class Solution:
    def cloneGraph(self, node: 'Node') -> 'Node':
        if not node:
            return node
        
        visited = dict()
        queue = collections.deque()

        visited[node] = Node(node.val, [])
        queue.append(node)

        while queue:
            node_u = queue.popleft()
            for node_v in node_u.neighbors:
                if node_v not in visited:
                    visited[node_v] = Node(node_v.val, [])
                    queue.append(node_v)
                visited[node_u].neighbors.append(visited[node_v])
        
        return visited[node]
```

##### 思路 1：复杂度分析

- **时间复杂度**：$O(n)$。其中 $n$ 为图中节点数量。
- **空间复杂度**：$O(n)$。

### 4.2 岛屿的最大面积

#### 4.2.1 题目链接

- [695. 岛屿的最大面积 - 力扣（LeetCode）](https://leetcode.cn/problems/max-area-of-island/)

#### 4.2.2 题目大意

**描述**：给定一个只包含 $0$、$1$ 元素的二维数组，$1$ 代表岛屿，$0$ 代表水。一座岛的面积就是上下左右相邻的 $1$ 所组成的连通块的数目。

**要求**：计算出最大的岛屿面积。

**说明**：

- $m == grid.length$。
- $n == grid[i].length$。
- $1 \le m, n \le 50$。
- $grid[i][j]$ 为 $0$ 或 $1$。

**示例**：

- 示例 1：

![岛屿的最大面积示例：在网格中找最大的连通块](https://qcdn.itcharge.cn/images/fig-6-02.svg)

```python
输入：grid = [[0,0,1,0,0,0,0,1,0,0,0,0,0],[0,0,0,0,0,0,0,1,1,1,0,0,0],[0,1,1,0,1,0,0,0,0,0,0,0,0],[0,1,0,0,1,1,0,0,1,0,1,0,0],[0,1,0,0,1,1,0,0,1,1,1,0,0],[0,0,0,0,0,0,0,0,0,0,1,0,0],[0,0,0,0,0,0,0,1,1,1,0,0,0],[0,0,0,0,0,0,0,1,1,0,0,0,0]]
输出：6
解释：答案不应该是 11 ，因为岛屿只能包含水平或垂直这四个方向上的 1 。
```

- 示例 2：

```python
输入：grid = [[0,0,0,0,0,0,0,0]]
输出：0
```

#### 4.2.3 解题思路

##### 思路 1：广度优先搜索

1. 定义变量 $ans$ 用于记录当前找到的最大岛屿面积。
2. 遍历整个二维数组，对于每个值为 $1$ 的格子：
   1. 将该格子置为 $0$，并将其坐标加入队列 $queue$，同时用 $temp\_ans$ 记录当前岛屿的面积（初始为 1）。
   2. 当队列 $queue$ 非空时，取出队首元素 $(i, j)$，遍历其上下左右四个方向的相邻格子。如果相邻格子为 $1$，则将其置为 $0$（避免重复访问），并加入队列，同时 $temp\_ans$ 加一。
   3. 重复上述过程，直到队列为空，表示当前岛屿已全部遍历完毕。
   4. 用 $ans = \max(ans, temp\_ans)$ 更新最大岛屿面积。
3. 遍历结束后，返回 $ans$ 作为最大岛屿面积。

> 代码里每次把格子**加入队列之前**就先改成 `0`（相当于标记已访问）。如果等到出队时才改，同一块陆地的不同方向会把同一个格子反复塞进队列，面积就会被重复计算。这和上面 BFS 的「进队即标记」是同一个道理。

##### 思路 1：代码

```python
import collections

class Solution:
    def maxAreaOfIsland(self, grid: List[List[int]]) -> int:
        directs = [(0, 1), (0, -1), (1, 0), (-1, 0)]
        rows, cols = len(grid), len(grid[0])
        ans = 0
        for i in range(rows):
            for j in range(cols):
                if grid[i][j] == 1:
                    grid[i][j] = 0
                    temp_ans = 1
                    queue = collections.deque([(i, j)])
                    while queue:
                        i, j = queue.popleft()
                        for direct in directs:
                            new_i = i + direct[0]
                            new_j = j + direct[1]
                            if new_i < 0 or new_i >= rows or new_j < 0 or new_j >= cols or grid[new_i][new_j] == 0:
                                continue
                            grid[new_i][new_j] = 0
                            queue.append((new_i, new_j))
                            temp_ans += 1

                    ans = max(ans, temp_ans)
        return ans
```

##### 思路 1：复杂度分析

- **时间复杂度**：$O(n \times m)$，其中 $m$ 和 $n$ 分别为行数和列数。
- **空间复杂度**：$O(n \times m)$。

## 练一练

### 0463. 岛屿的周长

（简单）｜[力扣原题](https://leetcode.cn/problems/island-perimeter/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0400-0499/island-perimeter.md)

- **题意**：网格中 `1` 是陆地、`0` 是水，岛屿只有一个且没有湖，求这座岛屿的周长。
- **提示**：不用遍历整张图：对每个陆地格子检查它的上下左右四条边，邻居越界或是 `0`，这条边就贡献 1 的周长；邻居也是陆地，这条边被两格共用，不计入。也可以 BFS 数格子：每格先算 4 条边，每碰到一个相邻陆地就减 2。

### 0752. 打开转盘锁

（中等）｜[力扣原题](https://leetcode.cn/problems/open-the-lock/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0700-0799/open-the-lock.md)

- **题意**：4 位数字转盘锁初始为 `"0000"`，每次可以把任意一位向上或向下转一格；不能转到 `deadends` 里的数字，求打开 `target` 的最少次数，无法打开返回 `-1`。
- **提示**：把每个 4 位字符串看成一个状态，转一位得到的 8 个新字符串就是相邻状态——这是一张无权图，求 `"0000"` 到 `target` 的最短路，标准 BFS。`deadends` 和已访问状态都放进集合去重；数据范围大时可用「从起点、终点同时 BFS」的双向 BFS 优化。

### 0279. 完全平方数

（中等）｜[力扣原题](https://leetcode.cn/problems/perfect-squares/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0200-0299/perfect-squares.md)

- **题意**：给定正整数 $n$，求最少用几个完全平方数（$1, 4, 9, \ldots$）的和来表示 $n$。
- **提示**：把 $0 \sim n$ 每个整数看成节点，$x$ 与 $x - k^2$（$k^2 \le x$）之间连边，问题就变成从 $n$ 走到 $0$ 的最少步数，BFS 按层扩展即可。它也可以写成第 8 章的完全背包 DP：$dp[i] = 1 + \min dp[i - k^2]$。

### 0542. 01 矩阵

（中等）｜[力扣原题](https://leetcode.cn/problems/01-matrix/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0500-0599/01-matrix.md)

- **题意**：给定 $m \times n$ 的 `0 / 1` 矩阵，对每个格子求它到最近的 `0` 的曼哈顿距离（上下左右移动的步数）。
- **提示**：对每个 `1` 单独 BFS 会超时。把**所有 `0` 同时**作为起点放入队列做多源 BFS：第一层是 `0`，第二层是距离为 1 的格子，第三层是距离为 2 的格子……每个格子第一次被访问时所在的层数就是答案，所有格子只入队一次，时间 $O(mn)$。

### 0322. 零钱兑换

（中等）｜[力扣原题](https://leetcode.cn/problems/coin-change/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0300-0399/coin-change.md)

- **题意**：给定不同面额的硬币和总金额 `amount`，求凑出 `amount` 所需的最少硬币个数，凑不出返回 `-1`。
- **提示**：把 $0 \sim amount$ 看成节点，金额 $x$ 与 $x + coin$ 之间连一条无权边，从 $0$ 出发 BFS，第一次到达 $amount$ 的步数就是最少硬币数。这正是「无权图最短路」；第 8 章会用完全背包 DP 再写一遍，两种视角对照着看很有意思。

### LCR 130. 衣橱整理

（中等）｜[力扣原题](https://leetcode.cn/problems/ji-qi-ren-de-yun-dong-fan-wei-lcof/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/LCR/ji-qi-ren-de-yun-dong-fan-wei-lcof.md)

- **题意**：$m$ 行 $n$ 列的衣橱，从 $(0, 0)$ 出发每次只能向下或向右走一格，只能进入「行号 + 列号的数位和 $\le cnt$」的格子，求最多能到达多少个格子。
- **提示**：从 $(0, 0)$ 开始 BFS，只向右、向下两个方向扩展；行、列的数位和之和不大于 `cnt` 的格子才入队。注意数位和并不是单调的（比如 $9 \to 10$ 反而从 9 掉到 1），不要用「某格不合法就整行/整列停止」的提前终止，把能走到的格子老老实实搜完即可。

- [广度优先搜索题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E5%B9%BF%E5%BA%A6%E4%BC%98%E5%85%88%E6%90%9C%E7%B4%A2%E9%A2%98%E7%9B%AE)

## 参考资料

- 【文章】[广度优先搜索 - LeetBook - 力扣（LeetCode）](https://leetcode.cn/leetbook/read/bfs/e69rh1/)

