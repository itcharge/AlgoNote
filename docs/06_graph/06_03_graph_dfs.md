把图存好之后，第一件要学的事就是**怎么把它完整地走一遍**。DFS 的思路最贴近直觉：走到一个点，先挑一条没走过的路一直钻下去，钻不动了再退回上一个分叉点换条路。它不只是「遍历」工具——数连通块、判环、拓扑排序、回溯搜索，底层都是这一套「深入 + 回退」。这一篇先用递归和显式栈两种写法把 DFS 写对，再用两道经典题（岛屿数量、克隆图）练手。

## 1. 深度优先搜索简介

> **深度优先搜索算法（Depth First Search，简称 DFS）**：是一种用于遍历或搜索树、图等结构的经典算法。其核心思想是「沿一条路径尽可能深入」，遇到无法继续的节点时再回溯到上一个分叉点，继续探索其他路径，直到遍历完整个结构或找到目标为止。

深度优先的含义，就是每次优先选择一条路径一直走到底，只有在无法继续时才回退，尝试其他分支。

在 DFS 的遍历过程中，我们通常需要暂存当前节点 $u$ 的相邻节点，以便回溯时继续访问未遍历的节点。由于遍历顺序具有「后进先出」的特性，DFS 可以通过递归（系统栈）或显式使用栈结构来实现。

## 2. 深度优先搜索算法步骤

下面以无向图为例，简要梳理深度优先搜索的基本流程：

1. 选定起始节点 $u$，将其标记为已访问。
2. 判断当前节点 $u$ 是否为目标节点（具体依据题目要求）。
3. 如果 $u$ 为目标节点，直接返回结果。
4. 如果 $u$ 不是目标节点，则遍历 $u$ 的所有未被访问的邻接节点。
5. 对每一个未访问的邻接节点 $v$，递归地从 $v$ 继续进行深度优先搜索。
6. 如果 $u$ 没有未访问的邻接节点，则回溯到上一个节点，继续探索其他分支。
7. 重复步骤 $2 \sim 6$，直到遍历完整个图或找到目标节点为止。

::: tabs#DFS

@tab <1>

![深度优先搜索 1](https://qcdn.itcharge.cn/images/202309042321406.svg)

@tab <2>

![深度优先搜索 2](https://qcdn.itcharge.cn/images/202309042323911.svg)

@tab <3>

![深度优先搜索 3](https://qcdn.itcharge.cn/images/202309042324370.svg)

@tab <4>

![深度优先搜索 4](https://qcdn.itcharge.cn/images/202309042325587.svg)

@tab <5>

![深度优先搜索 5](https://qcdn.itcharge.cn/images/202309042325689.svg)

@tab <6>

![深度优先搜索 6](https://qcdn.itcharge.cn/images/202309042325770.svg)

:::

## 3. 基于递归的深度优先搜索

### 3.1 基于递归的深度优先搜索算法步骤

深度优先搜索（DFS）可以通过递归方式实现。其基本递归流程如下：

1. 设 $graph$ 为无向图的邻接表，$visited$ 为已访问节点的集合，$u$ 为当前节点。定义递归函数 `def dfs_recursive(graph, u, visited):`。
2. 将起始节点 $u$ 标记为已访问（`visited.add(u)`）。
3. 判断当前节点 $u$ 是否为目标节点（具体依据题目要求）。
4. 如果 $u$ 为目标节点，直接返回结果。
5. 如果 $u$ 不是目标节点，则遍历 $u$ 的所有未访问的邻接节点 $v$。
6. 对每个未访问的邻接节点 $v$，递归调用 `dfs_recursive(graph, v, visited)` 继续搜索。
7. 如果 $u$ 没有未访问的邻接节点，则自动回溯到上一个节点，继续探索其他分支。
8. 重复步骤 $3 \sim 7$，直到遍历完整个图或找到目标节点为止。

### 3.2 基于递归的深度优先搜索实现代码

```python
class Solution:
    def dfs_recursive(self, graph, u, visited):
        """
        递归实现深度优先搜索（DFS）
        :param graph: 字典表示的邻接表，key为节点，value为邻接节点列表
        :param u: 当前访问的节点
        :param visited: 已访问节点的集合
        """
        print(u)                        # 访问当前节点 u
        visited.add(u)                  # 标记节点 u 已访问

        # 遍历所有邻接节点
        for v in graph[u]:
            if v not in visited:        # 如果邻接节点 v 未被访问
                # 递归访问邻接节点 v
                self.dfs_recursive(graph, v, visited)
        

# 示例图（邻接表形式，节点为字符串，边为无向边）
graph = {
    "1": ["2", "3"],
    "2": ["1", "3", "4"],
    "3": ["1", "2", "4", "5"],
    "4": ["2", "3", "5", "6"],
    "5": ["3", "4"],
    "6": ["4", "7"],
    "7": []
}

# 初始化已访问节点集合
visited = set()
# 从节点 "1" 开始进行深度优先搜索
Solution().dfs_recursive(graph, "1", visited)
```

有两个细节值得留意：

- **进入节点时就立刻标记 `visited`**，不要等到遍历它的邻居时才标记。否则在带环的图上，同一个节点可能在「被标记」之前又被别的邻居递归进来，轻则重复访问，重则无限递归。
- **所有分支共用同一个 `visited` 集合**（这里通过参数一路传下去），这样一条分支走过的节点，其他分支就不会再走。

复杂度：每个节点进入一次，每条边至多被检查两次（无向图两端各一次），所以时间 $O(n + m)$；`visited` 占 $O(n)$，递归调用栈最深可达 $n$ 层，空间也是 $O(n)$。

> **递归深度限制**：Python 默认递归深度约为 $1000$。图比较深时（例如 $n = 10^5$ 的一条链）会抛出 `RecursionError`，要么用 `sys.setrecursionlimit(...)` 放宽上限，要么改写成第 4 节的显式栈版本——栈由我们自己维护，不占函数调用栈。

## 4. 基于堆栈的深度优先搜索

### 4.1 基于堆栈的深度优先搜索算法步骤

除了递归方式，深度优先搜索（DFS）还可以用显式的栈结构实现。为避免重复访问同一节点，栈中不仅存储当前节点，还记录下一个待访问的邻接节点下标。这样每次出栈时，可以直接定位下一个邻接节点，无需遍历全部邻接点。

基于堆栈的 DFS 步骤如下：

1. 设 $graph$ 为无向图的邻接表，$visited$ 为已访问节点集合，$stack$ 为辅助栈。
2. 选择起始节点 $u$，检查当前节点 $u$ 是否为目标节点（看具体题目要求）。
3. 如果 $u$ 是目标节点，直接返回结果。
4. 如果 $u$ 不是目标节点，将 $[u, 0]$（节点 $u$ 及其下一个邻接节点下标 $0$）压入栈，并将 $u$ 标记为已访问：`stack.append([u, 0])`，`visited.add(u)`。
5. 当栈非空时，弹出栈顶元素 $[u, i]$，其中 $i$ 表示下一个待访问的邻接节点下标。
6. 如果 $i$ 小于 $graph[u]$ 的邻接节点数，则取出 $v = graph[u][i]$。
7. 将 $[u, i + 1]$ 压回栈中，表示下次将访问 $u$ 的下一个邻接节点。
8. 如果 $v$ 未被访问，则对 $v$ 进行相关操作（如打印、判定等），并将 $[v, 0]$ 压入栈，同时标记 $v$ 已访问。
9. 重复步骤 $5 \sim 8$，直到栈为空或找到目标节点为止。

这种实现方式可以模拟递归调用过程，且便于控制递归深度，适合递归层数较深或需手动管理回溯的场景。

为什么栈里要存 `[u, i]` 两个值，而不是只存节点 $u$？因为从 $u$ 的某个邻居退回来后，必须记得「上次遍历到 $u$ 的第几个邻居了」，才能接着访问下一个；这个下标 $i$ 就相当于递归版本里「函数执行到第几行」的位置信息。同样，每个节点最多入栈一次、每条边最多被检查一次，时间复杂度仍是 $O(n + m)$。

### 4.2 基于堆栈实现的深度优先搜索实现代码

```python
class Solution:
    def dfs_stack(self, graph, u):
        """
        基于显式栈的深度优先搜索（DFS），适用于无向图/有向图的邻接表表示。
        :param graph: dict，邻接表，key为节点，value为邻接节点列表
        :param u: 起始节点
        """
        visited = set()         # 记录已访问节点，防止重复遍历
        stack = []              # 显式栈，模拟递归过程

        stack.append([u, 0])    # 入栈：节点u及其下一个待访问邻接节点的下标 0
        visited.add(u)          # 标记起始节点已访问
        print(u)                # 访问起始节点

        while stack:
            cur, idx = stack.pop()  # 取出当前节点及其下一个邻接节点下标
            neighbors = graph[cur]  # 当前节点的所有邻接节点

            # 如果还有未遍历的邻接节点
            if idx < len(neighbors):
                v = neighbors[idx]      # 取出下一个邻接节点
                stack.append([cur, idx + 1])  # 当前节点下标 + 1，回溯时继续遍历下一个邻接点

                if v not in visited:
                    print(v)           # 访问新节点
                    visited.add(v)     # 标记为已访问
                    stack.append([v, 0])   # 新节点入栈，准备遍历其邻接节点

        # 也可以返回 visited 集合，便于后续处理
        # return visited

# 示例图（邻接表形式，节点为字符串，边为无向边）
graph = {
    "1": ["2", "3"],
    "2": ["1", "3", "4"],
    "3": ["1", "2", "4", "5"],
    "4": ["2", "3", "5", "6"],
    "5": ["3", "4"],
    "6": ["4", "7"],
    "7": []
}

# 从节点 "1" 开始进行深度优先搜索
Solution().dfs_stack(graph, "1")
```

## 5. 深度优先搜索应用

### 5.1 岛屿数量

#### 5.1.1 题目链接

- [200. 岛屿数量 - 力扣（LeetCode）](https://leetcode.cn/problems/number-of-islands/)

#### 5.1.2 题目大意

**描述**：给定一个由字符 `'1'`（陆地）和字符 `'0'`（水）组成的二维网格 `grid`。

**要求**：计算网格中岛屿的数量。

**说明**：

- 岛屿总是被水包围，并且每座岛屿只能由水平方向和/或竖直方向上相邻的陆地连接形成。
- 此外，你可以假设该网格的四条边均被水包围。
- $m == grid.length$。
- $n == grid[i].length$。
- $1 \le m, n \le 300$。
- $grid[i][j]$ 的值为 `'0'` 或 `'1'`。

**示例**：

- 示例 1：

```python
输入：grid = [
  ["1","1","1","1","0"],
  ["1","1","0","1","0"],
  ["1","1","0","0","0"],
  ["0","0","0","0","0"]
]
输出：1
```

- 示例 2：

```python
输入：grid = [
  ["1","1","0","0","0"],
  ["1","1","0","0","0"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]
输出：3
```

#### 5.1.3 解题思路

本题实质是统计二维网格中「上下左右」相连的 `'1'` 组成的连通块数量，即岛屿的个数。

可以采用深度优先搜索（DFS）或广度优先搜索（BFS）来实现。

##### 思路 1：深度优先搜索

1. 遍历整个 $grid$ 网格。
2. 当遇到字符为 `'1'` 的格子时，说明发现了新的岛屿，执行深度优先搜索（DFS）：
   - 将当前格子标记为 `'0'`，避免重复访问。
   - 递归访问其上下左右四个相邻格子（即 $(i - 1, j)$、$(i + 1, j)$、$(i, j - 1)$、$(i, j + 1)$）。
   - 如果递归过程中遇到越界或当前格子为 `'0'`，则直接返回。
3. 每当一次完整的 DFS 结束，岛屿计数加一。
4. 最终 DFS 执行的次数即为岛屿的总数。

##### 思路 1：代码

```python
class Solution:
    def dfs(self, grid, i, j):
        n = len(grid)
        m = len(grid[0])
        if i < 0 or i >= n or j < 0 or j >= m or grid[i][j] == '0':
            return 0
        grid[i][j] = '0'
        self.dfs(grid, i + 1, j)
        self.dfs(grid, i, j + 1)
        self.dfs(grid, i - 1, j)
        self.dfs(grid, i, j - 1)

    def numIslands(self, grid: List[List[str]]) -> int:
        count = 0
        for i in range(len(grid)):
            for j in range(len(grid[0])):
                if grid[i][j] == '1':
                    self.dfs(grid, i, j)
                    count += 1
        return count
```

##### 思路 1：复杂度分析

- **时间复杂度**：$O(m \times n)$。其中 $m$ 和 $n$ 分别为行数和列数。
- **空间复杂度**：$O(m \times n)$，最坏情况下整片陆地连在一起，递归栈深度可达 $m \times n$。

> **提交时容易踩的坑**：网格最大 $300 \times 300$，如果所有陆地连成一片，DFS 深度可达 $9 \times 10^4$，而 Python 默认递归深度只有约 $1000$，直接递归很可能报 `RecursionError`。两种处理方式：
>
> 1. 在代码开头加 `import sys` 和 `sys.setrecursionlimit(1000000)`；
> 2. 把递归改成显式栈：把待访问的格子压栈，弹出时标记并把上下左右四个未访问的格子压进去。时间、空间复杂度不变，但没有递归深度限制。

### 5.2 克隆图

#### 5.2.1 题目链接

- [133. 克隆图 - 力扣（LeetCode）](https://leetcode.cn/problems/clone-graph/)

#### 5.2.2 题目大意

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

#### 5.2.3 解题思路

所谓深拷贝，就是构建一张与原图结构、值均一样的图，但是所用的节点不再是原图节点的引用，即每个节点都要新建。

可以用深度优先搜索或者广度优先搜索来做。

##### 思路 1：深度优先搜索

1. 使用哈希表 $visitedDict$ 记录原图节点与其对应的克隆节点，键为原图节点，值为克隆节点。
2. 从给定节点出发，采用深度优先搜索遍历原图：
   1. 如果当前节点已在哈希表中，直接返回对应的克隆节点，避免重复克隆。
   2. 如果当前节点未被访问，则新建一个克隆节点，并将其加入哈希表。
   3. 遍历当前节点的所有邻居，对每个邻居递归调用克隆函数，并将返回的克隆节点加入当前克隆节点的邻居列表。
3. 递归返回当前节点的克隆节点。

> **为什么一新建节点就立刻登记进哈希表？** 图里有环：节点 1 的邻居 2 会顺着边又走回 1。如果等递归返回后再登记，`dfs(1)` 会被再次进入并再新建一个节点，最终无限递归。先把 `visitedDict[node] = clone_node` 记上，环上的回边一查哈希表就直接返回已有克隆，这是所有「图上的 DFS」都必须守住的顺序。
>
> 另外，克隆的核心不是复制节点的值，而是复制**边**：对每个邻居递归拿到它的克隆，再把这个克隆加进 `clone_node.neighbors`，这样新图里每个引用都指向新图的节点，而不是原图节点。

##### 思路 1：代码

```python
class Solution:
    def cloneGraph(self, node: 'Node') -> 'Node':
        if not node:
            return node
        visitedDict = dict()

        def dfs(node: 'Node') -> 'Node':
            if node in visitedDict:
                return visitedDict[node]

            clone_node = Node(node.val, [])
            visitedDict[node] = clone_node
            for neighbor in node.neighbors:
                clone_node.neighbors.append(dfs(neighbor))
            return clone_node

        return dfs(node)
```

##### 思路 1：复杂度分析

- **时间复杂度**：$O(n)$。其中 $n$ 为图中节点数量。
- **空间复杂度**：$O(n)$。

## 练一练

### 0200. 岛屿数量

（中等）｜[力扣原题](https://leetcode.cn/problems/number-of-islands/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0200-0299/number-of-islands.md)

- **题意**：$m \times n$ 的网格由 `'1'`（陆地）和 `'0'`（水）组成，上下左右相邻的陆地连成一座岛，求岛屿数量。
- **提示**：就是本篇 5.1 的例题。遇到 `'1'` 就做一次 DFS，把碰到的陆地都改成 `'0'` 当访问标记，每次 DFS 计一座岛。也可以改用 BFS 或并查集（把每块陆地与四周合并，最后数根）。

### 0133. 克隆图

（中等）｜[力扣原题](https://leetcode.cn/problems/clone-graph/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/clone-graph.md)

- **题意**：给定连通无向图中一个节点的引用，返回整张图的深拷贝。
- **提示**：本篇 5.2 的例题。哈希表记录「原节点 → 克隆节点」，新建节点后**先登记再递归邻居**。每个节点只会新建一次，时间 $O(n)$；把递归换成队列就是 BFS 写法。

### 0494. 目标和

（中等）｜[力扣原题](https://leetcode.cn/problems/target-sum/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0400-0499/target-sum.md)

- **题意**：给数组 `nums` 和目标 `target`，在每个数前面添加 `+` 或 `-`，问有多少种方案让表达式的值等于 `target`。
- **提示**：把每个位置看成一个分叉：选 `+` 或选 `-` 就是两条边，这构成一棵深度为 $n$ 的二叉树。DFS 走到叶子时判断当前和是否等于 `target`。`n <= 20`，最多 $2^{20}$ 条路径可以接受；想更快可以转成第 8 章的 0-1 背包计数。

### 0841. 钥匙和房间

（中等）｜[力扣原题](https://leetcode.cn/problems/keys-and-rooms/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0800-0899/keys-and-rooms.md)

- **题意**：`rooms[i]` 是进入房间 $i$ 后能拿到的钥匙列表，钥匙编号就是它能打开的房间号。从 0 号房间出发，问能否进入所有房间。
- **提示**：房间是节点，房间里的钥匙是有向边，从 0 号点做一次 DFS，用 `visited` 记录到过的房间，最后看 `visited` 的长度是否等于 $n$。这是「单源可达性」的标准模板。

### 0695. 岛屿的最大面积

（中等）｜[力扣原题](https://leetcode.cn/problems/max-area-of-island/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0600-0699/max-area-of-island.md)

- **题意**：网格中上下左右相连的 `1` 组成岛屿，求面积最大的岛屿的面积（没有岛屿返回 0）。
- **提示**：和 0200 一样遍历网格，对每块未访问的陆地做 DFS；让 DFS 返回「从当前格子出发能收集到的陆地格数」，把所有返回值取最大值。访问过的 `1` 改成 `0` 或另开 `visited` 都行。

### 0130. 被围绕的区域

（中等）｜[力扣原题](https://leetcode.cn/problems/surrounded-regions/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/surrounded-regions.md)

- **题意**：把被 `'X'` 完全包围的 `'O'` 区域全部改成 `'X'`；贴着边界的 `'O'` 以及与它连通的 `'O'` 不能被改。
- **提示**：正着判断「这块 `O` 有没有碰到边界」很麻烦，反过来做：从四条边界上的每个 `'O'` 出发做 DFS，把与边界连通的 `'O'` 临时标成 `'#'`；最后把剩下的 `'O'` 全部改成 `'X'`，再把 `'#'` 还原成 `'O'`。这是「逆向思维 + 从边界出发」的经典套路。

### 0417. 太平洋大西洋水流问题

（中等）｜[力扣原题](https://leetcode.cn/problems/pacific-atlantic-water-flow/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0400-0499/pacific-atlantic-water-flow.md)

- **题意**：$m \times n$ 的岛屿，左、上边界邻太平洋，右、下边界邻大西洋；水只能从高处流向低处或等高流，求哪些格子的水既能流到太平洋又能流到大西洋。
- **提示**：从每个格子往下搜会超时。反过来从两片大洋的边界出发，沿「地势不降低」的方向往高处做 DFS，分别标记太平洋和大西洋能到达的格子，最后取两个标记的交集。两次多源 DFS。

### 1020. 飞地的数量

（中等）｜[力扣原题](https://leetcode.cn/problems/number-of-enclaves/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1000-1099/number-of-enclaves.md)

- **题意**：网格中 `1` 是陆地、`0` 是水，求无法通过若干次上下左右移动到达网格边界的陆地格数（即被水包住的陆地）。
- **提示**：和 0130 同一套路：先从四条边界上的 `1` 出发 DFS，把所有能走到边界的陆地都标记掉；再统计还剩多少个 `1`。从边界反向搜，剩下的就是被包围的。

### 1254. 统计封闭岛屿的数目

（中等）｜[力扣原题](https://leetcode.cn/problems/number-of-closed-islands/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1200-1299/number-of-closed-islands.md)

- **题意**：网格中 `0` 表示陆地、`1` 表示水（注意和 0200 相反），四周完全被水围住的陆地叫封闭岛屿，求封闭岛屿的数目。
- **提示**：按 0200 的方式遍历每块陆地做 DFS，同时判断这块陆地有没有碰到边界：碰到边界就不算封闭岛屿，计数不加。DFS 可以返回一个布尔值表示「是否到达过边界」。

- [深度优先搜索题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E6%B7%B1%E5%BA%A6%E4%BC%98%E5%85%88%E6%90%9C%E7%B4%A2%E9%A2%98%E7%9B%AE)

## 参考资料

- 【文章】[深度优先搜索 - LeetBook - 力扣（LeetCode）](https://leetcode.cn/leetbook/read/dfs/egx6xc/)
- 【文章】[算法数据结构：深度优先搜索（DFS） - 掘金](https://juejin.cn/post/6864348493721387021)
- 【文章】[Python 图的 BFS 与 DFS - 黄蜜桃的博客 - CSDN 博客](https://blog.csdn.net/qq_37738656/article/details/83027943)
- 【文章】[图的深度优先遍历（递归、非递归；邻接表，邻接矩阵）_zjq_smile 的博客 - CSDN博客](https://blog.csdn.net/zscfa/article/details/75947816)
- 【题解】[200. 岛屿数量（DFS / BFS） - 岛屿数量 - 力扣（LeetCode）](https://leetcode.cn/problems/number-of-islands/solution/number-of-islands-shen-du-you-xian-bian-li-dfs-or-/)