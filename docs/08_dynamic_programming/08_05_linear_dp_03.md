前面两篇的输入都是一条线性序列，这一篇换个形状：输入是一张二维网格（矩阵），从左上角走到右下角，问怎么走代价最小。看起来像另一类题，但内核没变——$dp[i][j]$ 表示「走到格子 $(i, j)$ 时的最优解」，而走到 $(i, j)$ 只能从上方或左方过来，于是转移方程就是「从两个邻居里挑更好的，再加上当前格子的代价」。本篇还会讲矩阵 DP 的另一种常见问法「以 $(i, j)$ 为右下角的最大正方形」，以及输入连数组都没有的「无串线性 DP」——整数拆分和只有两个键的键盘。

## 1. 矩阵线性 DP 问题简介

> **矩阵线性 DP 问题**：是指输入为二维矩阵的动态规划问题。常见的状态定义为 $dp[i][j]$，表示从起点「$(0, 0)$」到达「$(i, j)$」的最优解（如最小路径和、最大路径和等）。

矩阵 DP 的状态定义主要有两种套路：

- **路径型**：$dp[i][j]$ 是从起点走到 $(i, j)$ 的最优解，答案通常落在终点 $dp[rows - 1][cols - 1]$，比如最小路径和。
- **结构型**：$dp[i][j]$ 是「以 $(i, j)$ 为右下角（或结尾）的某种结构的大小」，答案要在全表中取最大值，比如最大正方形。

无论哪种，填表顺序都要保证「用到的格子已经算过」：路径型从左上往右下按行填，结构型同样按行填即可。

## 2. 矩阵线性 DP 问题经典题目

### 2.1 经典例题：最小路径和

#### 2.1.1 题目链接

- [64. 最小路径和 - 力扣](https://leetcode.cn/problems/minimum-path-sum/)

#### 2.1.2 题目大意

**描述**：给定一个包含非负整数的 $m \times n$ 的网格 $grid$。

**要求**：找出一条从左上角到右下角的路径，使得路径上的数字总和为最小。

**说明**：

- 每次只能向下或者向右移动一步。
- $m == grid.length$。
- $n == grid[i].length$。
- $1 \le m, n \le 200$。
- $0 \le grid[i][j] \le 100$。

**示例**：

- 示例 1：

![最小路径和示例](https://qcdn.itcharge.cn/images/fig-8-03.svg)

```python
输入：grid = [[1,3,1],[1,5,1],[4,2,1]]
输出：7
解释：因为路径 1→3→1→1→1 的总和最小。
```

- 示例 2：

```python
输入：grid = [[1,2,3],[4,5,6]]
输出：12
```

#### 2.1.3 解题思路

##### 思路 1：动态规划

###### 1. 阶段划分

以路径终点的位置（即二维坐标 $(i, j)$）作为阶段。

###### 2. 定义状态

设 $dp[i][j]$ 表示从左上角 $(0, 0)$ 出发，到达 $(i, j)$ 的最小路径和。

###### 3. 状态转移方程

当前位置 $(i, j)$ 只能从左边 $(i, j - 1)$ 或上方 $(i - 1, j)$ 转移过来。为了保证路径和最小，应选择这两者中较小的路径和，再加上当前格子的值 $grid[i][j]$。

则状态转移方程为：$dp[i][j] = \min(dp[i][j - 1], dp[i - 1][j]) + grid[i][j]$。

###### 4. 初始条件

- 当 $i = 0, j = 0$ 时，$dp[0][0] = grid[0][0]$。
- 当 $i > 0, j = 0$ 时，只能从上方到达，$dp[i][0] = dp[i - 1][0] + grid[i][0]$。
- 当 $i = 0, j > 0$ 时，只能从左侧到达，$dp[0][j] = dp[0][j - 1] + grid[0][j]$。

前两条其实是「边界」：第 0 列只能从上面一路走下来，第 0 行只能从左边一路走过来，没有第二条路可选，所以直接把沿途的格子累加起来。循环从 $i = 1$、$j = 1$ 开始，也就不存在「上 / 左越界」的问题。

###### 5. 最终结果

最终答案为 $dp[rows - 1][cols - 1]$，即从左上角到右下角的最小路径和。其中 $rows$ 和 $cols$ 分别为 $grid$ 的行数和列数。

##### 思路 1：代码

```python
class Solution:
    def minPathSum(self, grid: List[List[int]]) -> int:
        rows, cols = len(grid), len(grid[0])
        dp = [[0 for _ in range(cols)] for _ in range(rows)]

        dp[0][0] = grid[0][0]
        for i in range(1, rows):
            dp[i][0] = dp[i - 1][0] + grid[i][0]
        for j in range(1, cols):
            dp[0][j] = dp[0][j - 1] + grid[0][j]

        for i in range(1, rows):
            for j in range(1, cols):
                dp[i][j] = min(dp[i][j - 1], dp[i - 1][j]) + grid[i][j]

        return dp[rows - 1][cols - 1]
```

##### 思路 1：复杂度分析

- **时间复杂度**：$O(m * n)$，其中 $m$、$n$ 分别为 $grid$ 的行数和列数。
- **空间复杂度**：$O(m * n)$。

##### 思路 1：空间优化（了解即可）

每个格子只依赖「上一行同一列」和「当前行左边一格」，所以可以只用一个长度为 $n$ 的一维数组 `dp`：更新 `dp[j]` 之前，它存的是上一行的值（上方）；而 `dp[j - 1]` 已经被当前行更新过了（左方）。

```python
class Solution:
    def minPathSum(self, grid: List[List[int]]) -> int:
        m, n = len(grid), len(grid[0])
        dp = [0] * n
        for i in range(m):
            for j in range(n):
                if i == 0 and j == 0:
                    dp[j] = grid[0][0]
                elif i == 0:  # 第一行：只能从左边来
                    dp[j] = dp[j - 1] + grid[i][j]
                elif j == 0:  # 第一列：只能从上面来
                    dp[j] = dp[j] + grid[i][j]
                else:
                    dp[j] = min(dp[j], dp[j - 1]) + grid[i][j]
        return dp[n - 1]
```

空间降为 $O(n)$，时间不变。

### 2.2 经典例题：最大正方形

#### 2.2.1 题目链接

- [221. 最大正方形 - 力扣](https://leetcode.cn/problems/maximal-square/)

#### 2.2.2 题目大意

**描述**：给定一个由 `'0'` 和 `'1'` 组成的二维矩阵 $matrix$。

**要求**：找到只包含 `'1'` 的最大正方形，并返回其面积。

**说明**：

- $m == matrix.length$。
- $n == matrix[i].length$。
- $1 \le m, n \le 300$。
- $matrix[i][j]$ 为 `'0'` 或 `'1'`。

**示例**：

- 示例 1：

![最大正方形示例](https://qcdn.itcharge.cn/images/fig-8-04.svg)

```python
输入：matrix = [["1","0","1","0","0"],["1","0","1","1","1"],["1","1","1","1","1"],["1","0","0","1","0"]]
输出：4
```

- 示例 2：

```python
输入：matrix = [["0","1"],["1","0"]]
输出：1
```

#### 2.2.3 解题思路

##### 思路 1：动态规划

###### 1. 阶段划分

以正方形的右下角坐标 $(i, j)$ 作为阶段。

###### 2. 定义状态

令 $dp[i][j]$ 表示以 $(i, j)$ 为右下角、且全部为 $1$ 的最大正方形的边长。

###### 3. 状态转移方程

仅当 $matrix[i][j] == 1$ 时，$(i, j)$ 位置才能作为正方形的右下角：

- 如果 $matrix[i][j] == 0$，则 $dp[i][j] = 0$；
- 如果 $matrix[i][j] == 1$，则 $dp[i][j] = \min(dp[i - 1][j - 1], dp[i - 1][j], dp[i][j - 1]) + 1$，即取其上方、左方、左上方的最小值加 $1$。

> 为什么是「三者取最小再加 1」？假设左上、上、左三个格子的 $dp$ 值分别是 $3, 5, 2$。取最小值 $2$ 意味着这三个方向里，只有最小的那一块能保证放下边长为 $2$ 的全 $1$ 正方形；把它和当前格拼起来，就得到边长为 $3$ 的正方形。如果硬要用 $5$，左边那块边长只有 $2$，拼不满。

> 同一份 $dp$ 定义还能直接回答 1277. 统计全为 1 的正方形子矩阵：把所有 $dp[i][j]$ 累加起来，就是全 $1$ 正方形子矩阵的总个数（以 $(i, j)$ 为右下角、边长为 $1 \sim dp[i][j]$ 的正方形各算一个）。

###### 4. 初始条件

初始时，令所有 $dp[i][j] = 0$，即默认以 $(i, j)$ 为右下角的最大正方形边长为 $0$。

###### 5. 最终结果

遍历所有 $dp[i][j]$，取最大值即为只包含 $1$ 的最大正方形的边长，面积为其平方。

##### 思路 1：代码

```python
class Solution:
    def maximalSquare(self, matrix: List[List[str]]) -> int:
        rows, cols = len(matrix), len(matrix[0])
        dp = [[0 for _ in range(cols)] for _ in range(rows)]
        max_size = 0
        for i in range(rows):
            for j in range(cols):
                if matrix[i][j] == '1':
                    if i == 0 or j == 0:
                        dp[i][j] = 1
                    else:
                        dp[i][j] = min(dp[i - 1][j - 1], dp[i - 1][j], dp[i][j - 1]) + 1
                    max_size = max(max_size, dp[i][j])
        return max_size * max_size
```

##### 思路 1：复杂度分析

- **时间复杂度**：$O(m \times n)$，其中 $m$、$n$ 分别为二维矩阵 $matrix$ 的行数和列数。
- **空间复杂度**：$O(m \times n)$。

同样可以滚动数组压到 $O(n)$：`dp[j]` 依赖上一行的 `dp[j]`、`dp[j - 1]` 和左上角的 `dp[j - 1]` 旧值，用一个变量存下左上角的旧值即可。

## 3. 无串线性 DP 问题简介

> **无串线性 DP 问题**：问题的输入不是显式的数组或字符串，但依然可分解为若干子问题的线性 DP 问题。

这类题虽然没有数组，但「规模」本身就是一个天然的阶段：整数拆分里规模是数字 $n$ 的大小（$dp[i]$ 表示 $i$ 的答案），只有两个键的键盘里规模是当前 `'A'` 的个数（$dp[i]$ 表示凑出 $i$ 个 `'A'` 的最少步数）。只要「求 $i$ 的答案」能由「求更小的 $j$ 的答案」推出来，就能按 $i = 1, 2, 3, \dots, n$ 从小到大填表。

## 4. 无串线性 DP 问题经典题目

### 4.1 经典例题：整数拆分

#### 4.1.1 题目链接

- [343. 整数拆分 - 力扣](https://leetcode.cn/problems/integer-break/)

#### 4.1.2 题目大意

**描述**：给定一个正整数 $n$，将其拆分为 $k (k \ge 2)$ 个正整数的和，并使这些整数的乘积最大化。

**要求**：返回可以获得的最大乘积。

**说明**：

- $2 \le n \le 58$。

**示例**：

- 示例 1：

```python
输入: n = 2
输出: 1
解释: 2 = 1 + 1, 1 × 1 = 1。
```

- 示例 2：

```python
输入: n = 10
输出: 36
解释: 10 = 3 + 3 + 4, 3 × 3 × 4 = 36。
```

#### 4.1.3 解题思路

##### 思路 1：动态规划

###### 1. 阶段划分

以正整数 $i$ 为阶段，从小到大依次考虑每个 $i$。

###### 2. 定义状态

设 $dp[i]$ 表示将正整数 $i$ 至少拆分成两个正整数之和后，所得的最大乘积。

###### 3. 状态转移方程

对于每个 $i \ge 2$，枚举第一个拆分出的正整数 $j$，其中 $1 \le j < i$。此时有两种选择：

1. 将 $i$ 拆分为 $j$ 和 $i - j$，如果 $i - j$ 不再继续拆分，则乘积为 $j \times (i - j)$；
2. 将 $i$ 拆分为 $j$ 和 $i - j$，如果 $i - j$ 继续拆分，则乘积为 $j \times dp[i - j]$；

> 为什么把 $i$ 拆成 $j$ 和 $i - j$ 就能覆盖所有拆法？因为任何拆法的第一刀都是把 $i$ 分成某个 $j$ 和剩下的 $i - j$；剩下的部分要么不再拆（第一种），要么继续按最优方式拆（第二种，答案已经存在 $dp[i - j]$ 里）。

最终 $dp[i]$ 取上述两种情况的最大值，即：

$$
dp[i] = \max_{1 \le j < i} \left\{ \max\left(j \times (i-j),\ j \times dp[i-j]\right) \right\}
$$

###### 4. 初始条件

- $dp[0] = 0, dp[1] = 0$，因为 $0$ 和 $1$ 无法拆分。

###### 5. 最终结果

最终答案为 $dp[n]$，即将正整数 $n$ 拆分为至少两个正整数之和后所得的最大乘积。

##### 思路 1：代码

```python
class Solution:
    def integerBreak(self, n: int) -> int:
        dp = [0 for _ in range(n + 1)]
        for i in range(2, n + 1):
            for j in range(1, i):
                dp[i] = max(dp[i], j * (i - j), j * dp[i - j])
        return dp[n]
```

##### 思路 1：复杂度分析

- **时间复杂度**：$O(n^2)$。
- **空间复杂度**：$O(n)$。

> 拓展：本题还有更快的数学 / 贪心做法——把 $n$ 尽量拆成 $3$ 的乘积（剩下 $2$ 或 $4$ 单独处理），可以做到 $O(n)$ 甚至 $O(\log n)$。不过作为 DP 入门题，枚举 $j$ 的写法最直观，也最能体现「大问题拆成小问题」的思路。

### 4.2 经典例题：只有两个键的键盘

#### 4.2.1 题目链接

- [650. 只有两个键的键盘](https://leetcode.cn/problems/2-keys-keyboard/)

#### 4.2.2 题目大意

**描述**：最初记事本上只有一个字符 `'A'`。你每次可以对这个记事本进行两种操作：

- **Copy All（复制全部）**：复制这个记事本中的所有字符（不允许仅复制部分字符）。
- **Paste（粘贴）**：粘贴上一次复制的字符。

现在，给定一个数字 $n$，需要使用最少的操作次数，在记事本上输出恰好 $n$ 个 `'A'` 。

**要求**：返回能够打印出 $n$ 个 `'A'` 的最少操作次数。

**说明**：

- $1 \le n \le 1000$。

**示例**：

- 示例 1：

```python
输入：3
输出：3
解释：
最初，只有一个字符 'A'。
第 1 步, 使用 Copy All 操作。
第 2 步, 使用 Paste 操作来获得 'AA'。
第 3 步, 使用 Paste 操作来获得 'AAA'。
```

- 示例 2：

```python
输入：n = 1
输出：0
```

#### 4.2.3 解题思路

##### 思路 1：动态规划

###### 1. 阶段划分

以当前记事本上字符 `'A'` 的个数 $i$ 作为阶段。

###### 2. 定义状态

设 $dp[i]$ 表示通过若干次「复制全部」和「粘贴」操作，得到恰好 $i$ 个字符 `'A'` 所需的最少操作次数。

###### 3. 状态转移方程

对于每个 $i$，我们可以枚举 $i$ 的所有因子 $j$（$1 \leq j < i$ 且 $i \bmod j = 0$）。如果 $i$ 可以由 $j$ 通过若干次粘贴得到，即 $i = j \times k$，那么可以先通过 $dp[j]$ 步得到 $j$ 个 `'A'`，再执行一次「复制全部」和 $k - 1$ 次「粘贴」，共 $dp[j] + k$ 步。由于 $k = i / j$，因此状态转移为 $dp[i] = \min(dp[i], dp[j] + i / j)$。

这里 $k = i / j$ 是整数，所以 $j$ 必须是 $i$ 的因子；反过来说，枚举 $i$ 的所有因子 $j$ 就能覆盖所有「从 $j$ 个 `'A'` 粘贴到 $i$ 个」的方案。由于 $j$ 和 $i / j$ 都是 $i$ 的因子，二者至少有一个不大于 $\sqrt{i}$，因此只需枚举 $j$ 从 $1$ 到 $\sqrt{i}$，并同时考虑 $j$ 和 $i / j$ 两种分解方式：

$$
dp[i] = \min\left(dp[i],\ dp[j] + \frac{i}{j},\ dp[\frac{i}{j}] + j\right)
$$

###### 4. 初始条件

- $dp[1] = 0$，即初始只有一个 `'A'` 时不需要任何操作。

###### 5. 最终结果

最终答案为 $dp[n]$，即得到 $n$ 个字符 `'A'` 所需的最少操作次数。

##### 思路 1：动态规划代码

```python
import math

class Solution:
    def minSteps(self, n: int) -> int:
        dp = [0 for _ in range(n + 1)]
        for i in range(2, n + 1):
            dp[i] = i  # 最差情形：复制 1 次 + 粘贴 i - 1 次
            for j in range(1, int(math.sqrt(i)) + 1):
                if i % j == 0:
                    dp[i] = min(dp[i], dp[j] + i // j, dp[i // j] + j)
        return dp[n]
```

##### 思路 1：复杂度分析

- **时间复杂度**：$O(n \sqrt{n})$。外层循环遍历的时间复杂度是 $O(n)$，内层循环遍历的时间复杂度是 $O(\sqrt{n})$，所以总体时间复杂度为 $O(n \sqrt{n})$。
- **空间复杂度**：$O(n)$。用到了一维数组保存状态，所以总体空间复杂度为 $O(n)$。

> 为什么内层只枚举到 $\sqrt{i}$ 还不够，还要同时看 $i / j$？因为因子是成对出现的：枚举 $j = 2$ 时能算出「先得到 2 个 `'A'`，再粘贴到 $i = 12$」，但「先得到 6 个 `'A'`，再粘贴 1 次到 12」对应的 $j = i / j = 6$ 不在 $1 \sim \sqrt{12}$ 里，所以要在同一个循环里把两种角色都试一次。

## 5. 小结

- **路径型矩阵 DP**：先处理第 0 行、第 0 列（只有一条路），再从 $(1, 1)$ 按行填到终点，答案是 $dp[rows - 1][cols - 1]$。
- **结构型矩阵 DP**：$dp[i][j]$ 是「以 $(i, j)$ 为右下角的结构大小」，答案取全表最大值；取 $\min$ 还是 $\max$ 取决于结构怎么拼。
- **无串线性 DP**：把「规模」当阶段，$dp[i]$ 表示规模为 $i$ 的答案，枚举最后一步的拆分方式做转移。

## 练一练

### 0064. 最小路径和

（中等）｜[力扣原题](https://leetcode.cn/problems/minimum-path-sum/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/minimum-path-sum.md)

- **题意**：给定非负整数网格 `grid`，从左上角走到右下角，每次只能向下或向右，求路径上数字总和的最小值。
- **提示**：本篇 2.1 例题。`dp[i][j] = min(dp[i - 1][j], dp[i][j - 1]) + grid[i][j]`；第 0 行只能一路向右累加，第 0 列只能一路向下累加。滚动数组可把空间降到 $O(n)$。

### 0063. 不同路径 II

（中等）｜[力扣原题](https://leetcode.cn/problems/unique-paths-ii/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/unique-paths-ii.md)

- **题意**：机器人从网格左上角走到右下角，每次只能向下或向右，网格中有障碍物（`obstacleGrid[i][j] == 1`）的格子不能进入，求不同路径数。
- **提示**：把 0064 的「取最小」换成「求和」：障碍格 `dp[i][j] = 0`，其余 `dp[i][j] = dp[i - 1][j] + dp[i][j - 1]`。初始第一行 / 第一列时，一旦遇到障碍，后面的格子都是 0。

### 0120. 三角形最小路径和

（中等）｜[力扣原题](https://leetcode.cn/problems/triangle/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/triangle.md)

- **题意**：给定三角形 `triangle`，从顶部出发，每次可以移动到下一行相邻的两个位置，求自顶到底的最小路径和。
- **提示**：自顶向下：`dp[i][j] = min(dp[i - 1][j - 1], dp[i - 1][j]) + triangle[i][j]`，每行最左只能从左上角来、最右只能从正上方来，答案是最后一行的最小值。更推荐自底向上原地修改 `triangle`，空间 $O(1)$。

### 0931. 下降路径最小和

（中等）｜[力扣原题](https://leetcode.cn/problems/minimum-falling-path-sum/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0900-0999/minimum-falling-path-sum.md)

- **题意**：在 $n \times n$ 的矩阵中，从第一行任意位置出发走到最后一行，每次可以走到下一行「正下方、左下方、右下方」三个位置之一，求下降路径的最小和。
- **提示**：`dp[i][j] = min(dp[i - 1][j - 1], dp[i - 1][j], dp[i - 1][j + 1]) + matrix[i][j]`，越界的方向忽略；第一行 `dp[0][j] = matrix[0][j]`；答案为最后一行的最小值。

### 0221. 最大正方形

（中等）｜[力扣原题](https://leetcode.cn/problems/maximal-square/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0200-0299/maximal-square.md)

- **题意**：给定只含 `'0'` 和 `'1'` 的二维矩阵，求只包含 `'1'` 的最大正方形的面积。
- **提示**：本篇 2.2 例题。`dp[i][j]` 表示以 $(i, j)$ 为右下角的全 1 正方形最大边长：格为 `'1'` 时 `min(左上, 上, 左) + 1`，为 `'0'` 时为 0；答案边长为全表最大值，面积是边长的平方。

### 1277. 统计全为 1 的正方形子矩阵

（中等）｜[力扣原题](https://leetcode.cn/problems/count-square-submatrices-with-all-ones/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1200-1299/count-square-submatrices-with-all-ones.md)

- **题意**：给定 $m \times n$ 的 0 / 1 矩阵，统计其中全为 1 的正方形子矩阵的个数。
- **提示**：用和 0221 完全相同的 `dp[i][j]`（以 $(i, j)$ 为右下角的全 1 正方形最大边长）。它的含义是「以 $(i, j)$ 为右下角、边长 $1 \sim dp[i][j]$ 的正方形各有 $dp[i][j]$ 个」，所以答案就是所有 `dp[i][j]` 的和。

### 0343. 整数拆分

（中等）｜[力扣原题](https://leetcode.cn/problems/integer-break/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0300-0399/integer-break.md)

- **题意**：把正整数 $n$ 拆成至少两个正整数的和，使这些数的乘积最大，返回最大乘积。
- **提示**：本篇 4.1 例题。`dp[i]` 是 $i$ 拆分后的最大乘积，枚举 `j` 从 $1$ 到 $i - 1$，`dp[i] = max(dp[i], j * (i - j), j * dp[i - j])`：要么剩下的 $i - j$ 不拆，要么继续拆。答案 `dp[n]`。

### 0650. 只有两个键的键盘

（中等）｜[力扣原题](https://leetcode.cn/problems/2-keys-keyboard/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0600-0699/2-keys-keyboard.md)

- **题意**：初始记事本里只有 1 个 `'A'`，每次可以「复制全部」或「粘贴上一次复制的内容」，求得到恰好 $n$ 个 `'A'` 的最少操作次数。
- **提示**：本篇 4.2 例题。`dp[i]` 表示得到 $i$ 个 `'A'` 的最少操作数，枚举 $i$ 的因子 $j$：从 $j$ 个「复制全部一次 + 粘贴 $i / j - 1$ 次」共 $dp[j] + i / j$ 步，即 `dp[i] = min(dp[i], dp[j] + i // j)`。只需枚举到 $\sqrt{i}$ 并同时用 $i / j$ 作为因子更新，复杂度 $O(n \sqrt{n})$。

- [矩阵线性 DP 问题题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E7%9F%A9%E9%98%B5%E7%BA%BF%E6%80%A7-dp-%E9%97%AE%E9%A2%98)
- [无串线性 DP 问题题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E6%97%A0%E4%B8%B2%E7%BA%BF%E6%80%A7-dp-%E9%97%AE%E9%A2%98)

## 参考资料

- 【书籍】算法竞赛进阶指南
- 【文章】[动态规划概念和基础线性DP | 潮汐朝夕](https://chengzhaoxi.xyz/1a4a2483.html)
