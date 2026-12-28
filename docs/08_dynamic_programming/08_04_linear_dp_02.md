上一篇的单串线性 DP 只处理一个序列，状态是 $dp[i]$。这一篇把输入扩成两个：两个数组或两个字符串（比如两个单词）。最典型的问题是「两个字符串的最长公共子序列有多长」和「把一个单词改成另一个最少几步」。这时一个下标不够用了，需要 $dp[i][j]$：一维表示「第一个序列看到前 $i$ 个」，另一维表示「第二个序列看到前 $j$ 个」。整张 $dp$ 表就是一张二维网格，每个格子只需要看它的上方、左方、左上角三个邻居就能算出来。本篇先用最长公共子序列把「这张表怎么填」讲透，再看要求「必须连续」的最长重复子数组，最后用编辑距离收尾。建议先读完 8.3 的单串线性 DP 再来。

## 1. 双串线性 DP 问题简介

> **双串线性 DP 问题**：指输入为两个数组或两个字符串的线性动态规划问题。常见的状态定义为 $dp[i][j]$，其含义主要有以下三种方式：
>
> 1. 以 $nums1[i]$ 结尾的子数组（$nums1[0]$ 到 $nums1[i]$，$1 \leq i \leq n$）与以 $nums2[j]$ 结尾的子数组（$nums2[0]$ 到 $nums2[j]$，$1 \leq j \leq m$）之间的相关解。
> 2. 以 $nums1[i - 1]$ 结尾的子数组（$nums1[0]$ 到 $nums1[i - 1]$，$1 \leq i \leq n$）与以 $nums2[j - 1]$ 结尾的子数组（$nums2[0]$ 到 $nums2[j - 1]$，$1 \leq j \leq m$）之间的相关解。
> 3. 由前 $i$ 个元素组成的 $nums1$ 子数组（$nums1[0]$ 到 $nums1[i - 1]$，$1 \leq i \leq n$）与前 $j$ 个元素组成的 $nums2$ 子数组（$nums2[0]$ 到 $nums2[j - 1]$，$1 \leq j \leq m$）之间的相关解。

这三种状态定义的主要区别在于下标的取值范围，以及是否包含当前元素 $nums1[i]$ 或 $nums2[j]$。

- 第 1 种：子数组长度为 $i + 1$ 或 $j + 1$，不允许为空。
- 第 2、3 种：子数组长度为 $i$ 或 $j$，允许为空（当 $i = 0$ 或 $j = 0$ 时表示空数组），便于初始化和边界处理。

三种写法没有对错之分，只是「下标是否带 1」的差别。本书后续统一采用第 3 种「前 $i$ 个元素 / 前 $j$ 个元素」的写法：把 $i = 0$ 或 $j = 0$ 当作空串（空数组），边界值天然是 $0$（编辑距离这类题目则是 $i$ 或 $j$），循环从 $1$ 开始写，不容易越界。

### 1.1 拿到双串 DP 题，怎么定状态

1. **看题目问的是子序列还是子数组**：允许跳字符的，用「前 $i$ 个 / 前 $j$ 个」这种宽松定义，答案可以继承；要求连续的，用「以 $i$、$j$ 结尾」这种严格定义，不相等就归零。
2. **看题目要最值还是方案数**：最长、最少取 $\max$ 或 $\min$；方案数则把不同来源的方案数相加。
3. **看返回值写在哪**：状态是「前 $i$ 个、前 $j$ 个」时，答案通常是 $dp[n][m]$；状态是「以 $i$、$j$ 结尾」时，最长的那一段可能停在任意位置，答案要在全表中取最大值。

## 2. 双串线性 DP 问题经典题目

### 2.1 经典例题：最长公共子序列

双串线性 DP 问题中最经典的问题就是「最长公共子序列（Longest Common Subsequence，简称 LCS）」。

#### 2.1.1 题目链接

- [1143. 最长公共子序列 - 力扣](https://leetcode.cn/problems/longest-common-subsequence/)

#### 2.1.2 题目大意

**描述**：给定两个字符串 $text1$ 和 $text2$。

**要求**：返回两个字符串的最长公共子序列的长度。如果不存在公共子序列，则返回 $0$。

**说明**：

- **子序列**：原字符串在不改变字符的相对顺序的情况下删除某些字符（也可以不删除任何字符）后组成的新字符串。
- **公共子序列**：两个字符串所共同拥有的子序列。
- $1 \le text1.length, text2.length \le 1000$。
- $text1$ 和 $text2$ 仅由小写英文字符组成。

**示例**：

- 示例 1：

```python
输入：text1 = "abcde", text2 = "ace" 
输出：3  
解释：最长公共子序列是 "ace"，它的长度为 3。
```

- 示例 2：

```python
输入：text1 = "abc", text2 = "abc"
输出：3
解释：最长公共子序列是 "abc"，它的长度为 3。
```

#### 2.1.3 解题思路

##### 思路 1：动态规划

###### 1. 阶段划分

以两个字符串的结尾下标作为阶段。

###### 2. 状态定义

令 $dp[i][j]$ 表示 $text1$ 的前 $i$ 个字符与 $text2$ 的前 $j$ 个字符的最长公共子序列长度。

###### 3. 状态转移方程

遍历 $text1$ 和 $text2$ 的所有前缀，状态转移分为两种情况：

- 如果 $text1[i - 1] == text2[j - 1]$，说明当前字符相同，则最长公共子序列长度在 $dp[i - 1][j - 1]$ 基础上加 $1$，即 $dp[i][j] = dp[i - 1][j - 1] + 1$。
- 如果 $text1[i - 1] \ne text2[j-1]$，则当前字符不同，$dp[i][j]$ 取 $dp[i - 1][j]$ 和 $dp[i][j - 1]$ 的较大值，即 $dp[i][j] = \max(dp[i - 1][j], dp[i][j - 1])$。

> 为什么字符不同时不必再看左上角 $dp[i - 1][j - 1]$？因为前缀越长，公共子序列不会变短，所以 $dp[i - 1][j] \ge dp[i - 1][j - 1]$ 且 $dp[i][j - 1] \ge dp[i - 1][j - 1]$，左上角一定不会比上、左更大。

下面以 `text1 = "abcde"`、`text2 = "ace"` 为例，把整张表填一遍：

![最长公共子序列填表](https://qcdn.itcharge.cn/images/fig-8-02.svg)

###### 4. 初始条件

- $dp[0][j] = 0$，即 $text1$ 为空时，与 $text2$ 任意前缀的最长公共子序列长度为 $0$。
- $dp[i][0] = 0$，即 $text2$ 为空时，与 $text1$ 任意前缀的最长公共子序列长度为 $0$。

###### 5. 结果表示

最终答案为 $dp[size1][size2]$，即 $text1$ 与 $text2$ 的最长公共子序列长度，其中 $size1$、$size2$ 分别为 $text1$、$text2$ 的长度。

##### 思路 1：代码

```python
class Solution:
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:
        size1 = len(text1)
        size2 = len(text2)
        dp = [[0 for _ in range(size2 + 1)] for _ in range(size1 + 1)]
        for i in range(1, size1 + 1):
            for j in range(1, size2 + 1):
                if text1[i - 1] == text2[j - 1]:
                    dp[i][j] = dp[i - 1][j - 1] + 1
                else:
                    dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

        return dp[size1][size2]
```

##### 思路 1：复杂度分析

- **时间复杂度**：$O(n \times m)$，其中 $n$、$m$ 分别是字符串 $text1$、$text2$ 的长度。两重循环遍历的时间复杂度是 $O(n \times m)$，所以总的时间复杂度为 $O(n \times m)$。
- **空间复杂度**：$O(n \times m)$。用到了二维数组保存状态，所以总体空间复杂度为 $O(n \times m)$。

##### 思路 1：空间优化（了解即可）

如果只要长度、不需要还原出具体子序列，二维表可以压成一维：让 `dp[j]` 表示当前这一行第 `j` 列的值。每算一个新格子前，先用临时变量 `prev` 存下「上一行、上一列」的值（也就是左上角），再用 `tmp` 把 `dp[j]` 的旧值（上一行的同一列）存起来，留给下一轮当左上角。

```python
class Solution:
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:
        m = len(text2)
        dp = [0] * (m + 1)
        for i in range(1, len(text1) + 1):
            prev = 0  # 左上角：上一行的 dp[i - 1][j - 1]
            for j in range(1, m + 1):
                tmp = dp[j]  # 旧值：上一行的 dp[i - 1][j]
                if text1[i - 1] == text2[j - 1]:
                    dp[j] = prev + 1
                else:
                    dp[j] = max(dp[j], dp[j - 1])
                prev = tmp
        return dp[m]
```

空间从 $O(n \times m)$ 降到 $O(m)$，时间仍是 $O(n \times m)$。注意滚动数组不能随便把 `prev` 和 `dp[j - 1]` 混用，写完后一定要用小样例对拍一遍。

### 2.2 经典例题：最长重复子数组

本节介绍与 LCS（最长公共子序列）类似的「最长重复子数组」问题。两者主要区别在于：

- LCS 求最长公共「子序列」，可不连续；
- 最长重复子数组要求最长公共「子数组」，必须连续。

两者的状态定义和转移类似，但最长重复子数组只有当前元素相等时才能从左上角转移，否则状态归零。

> 为什么不能像 LCS 那样继承上 / 左的答案？因为公共子数组必须连续。只要 `nums1[i - 1] != nums2[j - 1]`，就不可能存在「同时以这两个位置结尾」的公共子数组，这个状态的答案只能是 $0$。

#### 2.2.1 题目链接

- [718. 最长重复子数组 - 力扣](https://leetcode.cn/problems/maximum-length-of-repeated-subarray/)

#### 2.2.2 题目大意

**描述**：给定两个整数数组 $nums1$、$nums2$。

**要求**：计算两个数组中公共的、长度最长的子数组长度。

**说明**：

- $1 \le nums1.length, nums2.length \le 1000$。
- $0 \le nums1[i], nums2[i] \le 100$。

**示例**：

- 示例 1：

```python
输入：nums1 = [1,2,3,2,1], nums2 = [3,2,1,4,7]
输出：3
解释：长度最长的公共子数组是 [3,2,1] 。
```

- 示例 2：

```python
输入：nums1 = [0,0,0,0,0], nums2 = [0,0,0,0,0]
输出：5
```

#### 2.2.3 解题思路

##### 思路 1：动态规划

###### 1. 阶段划分

以两个数组的结尾位置 $(i, j)$ 作为阶段。

###### 2. 定义状态

设 $dp[i][j]$ 表示以 $nums1$ 的第 $i - 1$ 个元素和 $nums2$ 的第 $j - 1$ 个元素结尾的最长公共子数组长度。

注意关键字是「**以……结尾**」：它强制这两个位置已经被选中，而不是「前 $i$ 个里最长」。这是它与 LCS 状态定义唯一的区别。

###### 3. 状态转移方程

- 如果 $nums1[i - 1] == nums2[j - 1]$，则当前元素可以作为公共子数组的延续：$dp[i][j] = dp[i - 1][j - 1] + 1$。
- 如果 $nums1[i - 1] \ne nums2[j - 1]$，则无法延续公共子数组：$dp[i][j] = 0$。

###### 4. 初始条件

- $dp[0][j] = 0$，表示 $nums1$ 为空时，公共子数组长度为 0；
- $dp[i][0] = 0$，表示 $nums2$ 为空时，公共子数组长度为 0。

###### 5. 最终结果

- 在遍历过程中，用 $res$ 记录所有 $dp[i][j]$ 的最大值，最终 $res$ 即为所求答案。
- 注意答案不是 $dp[size1][size2]$：最长公共子数组可能停在任意一个位置，所以要边填表边记最大值。

##### 思路 1：代码

```python
class Solution:
    def findLength(self, nums1: List[int], nums2: List[int]) -> int:
        size1 = len(nums1)
        size2 = len(nums2)
        dp = [[0 for _ in range(size2 + 1)] for _ in range(size1 + 1)]
        res = 0
        for i in range(1, size1 + 1):
            for j in range(1, size2 + 1):
                if nums1[i - 1] == nums2[j - 1]:
                    dp[i][j] = dp[i - 1][j - 1] + 1
                if dp[i][j] > res:
                    res = dp[i][j]

        return res
```

##### 思路 1：复杂度分析

- **时间复杂度**：$O(n \times m)$。其中 $n$ 是数组 $nums1$ 的长度，$m$ 是数组 $nums2$ 的长度。
- **空间复杂度**：$O(n \times m)$。

同样可以压成一维：`dp[j]` 只依赖上一行的 `dp[j - 1]`，所以内层把 $j$ 从 $m$ 倒着遍历即可；不相等时必须把 `dp[j]` 置 $0$，不能留着上一行的旧值。

```python
class Solution:
    def findLength(self, nums1: List[int], nums2: List[int]) -> int:
        m = len(nums2)
        dp = [0] * (m + 1)
        res = 0
        for i in range(1, len(nums1) + 1):
            for j in range(m, 0, -1):
                if nums1[i - 1] == nums2[j - 1]:
                    dp[j] = dp[j - 1] + 1
                else:
                    dp[j] = 0
                res = max(res, dp[j])
        return res
```

### 2.3 经典例题：编辑距离

双串线性 DP 问题中除了经典的最长公共子序列问题之外，还包括字符串的模糊匹配问题。

#### 2.3.1 题目链接

- [72. 编辑距离 - 力扣](https://leetcode.cn/problems/edit-distance/)

#### 2.3.2 题目大意

**描述**：给定两个单词 $word1$、$word2$。

对一个单词可以进行以下三种操作：

- 插入一个字符
- 删除一个字符
- 替换一个字符

**要求**：计算出将 $word1$ 转换为 $word2$ 所使用的最少操作数。

**说明**：

- $0 \le word1.length, word2.length \le 500$。
- $word1$ 和 $word2$ 由小写英文字母组成。

**示例**：

- 示例 1：

```python
输入：word1 = "horse", word2 = "ros"
输出：3
解释：
horse -> rorse (将 'h' 替换为 'r')
rorse -> rose (删除 'r')
rose -> ros (删除 'e')
```

- 示例 2：

```python
输入：word1 = "intention", word2 = "execution"
输出：5
解释：
intention -> inention (删除 't')
inention -> enention (将 'i' 替换为 'e')
enention -> exention (将 'n' 替换为 'x')
exention -> exection (将 'n' 替换为 'c')
exection -> execution (插入 'u')
```

#### 2.3.3 解题思路

##### 思路 1：动态规划

###### 1. 阶段划分

以两个字符串的结尾位置作为阶段进行划分。

###### 2. 定义状态

设 $dp[i][j]$ 表示将 $word1$ 的前 $i$ 个字符（记为 $str1$）转换为 $word2$ 的前 $j$ 个字符（记为 $str2$）所需的最少操作次数。

###### 3. 状态转移方程

- 如果当前字符相同（$word1[i - 1] == word2[j - 1]$），则无需操作：$dp[i][j] = dp[i - 1][j - 1]$。
- 如果当前字符不同（$word1[i - 1] \ne word2[j - 1]$），则有三种操作可选，取最小值：
  1. 替换：$dp[i - 1][j - 1] + 1$
  2. 插入：$dp[i][j - 1] + 1$
  3. 删除：$dp[i - 1][j] + 1$

这三种操作分别对应二维表上的三个方向，别记反：

- **替换**看左上角 $dp[i - 1][j - 1]$：前 $i - 1$ 个已经变成前 $j - 1$ 个，最后一位不同，替换一次即可。
- **删除**看上方 $dp[i - 1][j]$：先把 $word1$ 前 $i - 1$ 个变成 $word2$ 前 $j$ 个，再删掉 $word1$ 多出来的第 $i$ 个字符。
- **插入**看左方 $dp[i][j - 1]$：先把 $word1$ 前 $i$ 个变成 $word2$ 前 $j - 1$ 个，再在末尾插入一个字符去匹配 $word2[j - 1]$。

因此，状态转移方程为：

$$
dp[i][j] = 
\begin{cases}
dp[i - 1][j - 1] & \text{如果 } word1[i - 1] == word2[j - 1] \\ \min
\left(
\begin{array}{l}
dp[i - 1][j - 1], \\
dp[i][j - 1], \\
dp[i - 1][j] \\
\end{array} 
\right) + 1 & \text{否则}
\end{cases}
$$

###### 4. 初始条件

- $dp[0][j] = j$：将空串变为 $word2$ 的前 $j$ 个字符，需要插入 $j$ 次。
- $dp[i][0] = i$：将 $word1$ 的前 $i$ 个字符变为空串，需要删除 $i$ 次。

###### 5. 最终结果

最终答案为 $dp[size1][size2]$，即将 $word1$ 转换为 $word2$ 所需的最少操作次数，其中 $size1$ 和 $size2$ 分别为 $word1$ 和 $word2$ 的长度。

##### 思路 1：代码

```python
class Solution:
    def minDistance(self, word1: str, word2: str) -> int:
        size1 = len(word1)
        size2 = len(word2)
        dp = [[0 for _ in range(size2 + 1)] for _ in range(size1 + 1)]

        for i in range(size1 + 1):
            dp[i][0] = i
        for j in range(size2 + 1):
            dp[0][j] = j
        for i in range(1, size1 + 1):
            for j in range(1, size2 + 1):
                if word1[i - 1] == word2[j - 1]:
                    dp[i][j] = dp[i - 1][j - 1]
                else:
                    dp[i][j] = min(dp[i - 1][j - 1], dp[i - 1][j], dp[i][j - 1]) + 1
        return dp[size1][size2]
```

##### 思路 1：复杂度分析

- **时间复杂度**：$O(n \times m)$，其中 $n$、$m$ 分别是字符串 $word1$、$word2$ 的长度。两重循环遍历的时间复杂度是 $O(n \times m)$，所以总的时间复杂度为 $O(n \times m)$。
- **空间复杂度**：$O(n \times m)$。用到了二维数组保存状态，所以总体空间复杂度为 $O(n \times m)$。

> 记不住转移方向时，只问一句「最后一步做了什么」：替换、删除还是插入，对应哪个邻居就清楚了。编辑距离和 LCS 其实是同一张二维表上的两种问法——如果只允许删除操作，两个字符串变得相同的最少删除次数就是 $n + m - 2 \times \text{LCS}$（对应 583. 两个字符串的删除操作）。

## 3. 小结：三种双串 DP 对比

| 题目 | 状态含义 | 字符 / 元素相等时 | 不相等时 |
| --- | --- | --- | --- |
| 最长公共子序列 | 前 $i$ 个与前 $j$ 个的 LCS 长度 | 左上角 $+ 1$ | 取上、左的较大值 |
| 最长重复子数组 | 以 $i - 1$、$j - 1$ 结尾的公共子数组长度 | 左上角 $+ 1$ | 归零 |
| 编辑距离 | 前 $i$ 个变成前 $j$ 个的最少操作数 | 左上角（不操作） | 三个邻居取最小 $+ 1$ |

共同点：先填第 0 行和第 0 列，再按行（或按列）从 $1$ 到 $n$、从 $1$ 到 $m$ 依次填。每个格子只依赖已经算好的格子，所以「填表顺序」就是「状态转移顺序」。

## 练一练

### 0392. 判断子序列

（简单）｜[力扣原题](https://leetcode.cn/problems/is-subsequence/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0300-0399/is-subsequence.md)

- **题意**：给定字符串 `s` 和 `t`，判断 `s` 是否为 `t` 的子序列（只删除 `t` 中的某些字符、不改变剩余字符相对位置能否得到 `s`）。
- **提示**：贪心双指针 $O(n + m)$ 就能过：一个指针扫 `t`，匹配到 `s[p]` 就让 `p` 右移，最后看 `p` 是否走完 `s`。想练双串 DP，可以用本篇的 LCS：`dp[len(s)][len(t)] == len(s)` 即成立；也可以定义 `dp[i][j]` 表示 `s` 前 $i$ 个是否为 `t` 前 $j$ 个的子序列。

### 1143. 最长公共子序列

（中等）｜[力扣原题](https://leetcode.cn/problems/longest-common-subsequence/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1100-1199/longest-common-subsequence.md)

- **题意**：给定两个字符串 `text1`、`text2`，返回它们最长公共子序列的长度；不存在公共子序列返回 0。
- **提示**：本篇 2.1 例题。字符相同取左上角 $+ 1$，不同取上、左的较大值，第 0 行第 0 列全为 0。时间 $O(n \times m)$，用滚动数组可把空间降到 $O(m)$。

### 1035. 不相交的线

（中等）｜[力扣原题](https://leetcode.cn/problems/uncrossed-lines/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1000-1099/uncrossed-lines.md)

- **题意**：两条水平线上各有 `nums1`、`nums2` 的点，可以把 `nums1[i]` 与 `nums2[j]` 相连（要求值相等），任意两条连线不能相交，求最多能连多少条。
- **提示**：点按顺序排好后，「连线不相交」等价于「选出的配对下标都递增」，也就是在两个数组里找一个最长的公共子序列。答案就是 `nums1` 与 `nums2` 的 LCS 长度，直接套 1143 的代码。

### 0718. 最长重复子数组

（中等）｜[力扣原题](https://leetcode.cn/problems/maximum-length-of-repeated-subarray/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0700-0799/maximum-length-of-repeated-subarray.md)

- **题意**：返回两个整数数组 `nums1`、`nums2` 的最长公共子数组（必须连续）的长度。
- **提示**：本篇 2.2 例题。`dp[i][j]` 表示以 `nums1[i - 1]`、`nums2[j - 1]` 结尾的公共子数组长度：相等时 `dp[i][j] = dp[i - 1][j - 1] + 1`，不等时为 0；答案要边填表边取最大值，不能直接返回 `dp[n][m]`。

### 0583. 两个字符串的删除操作

（中等）｜[力扣原题](https://leetcode.cn/problems/delete-operation-for-two-strings/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0500-0599/delete-operation-for-two-strings.md)

- **题意**：每次可以在任意一个字符串中删掉一个字符，求把 `word1` 和 `word2` 变成同一个字符串所需的最少步数。
- **提示**：设两串的 LCS 长度为 $l$，最优做法是留下这 $l$ 个公共字符、其余字符全删掉，答案是 $n + m - 2l$。也可以直接做双串 DP：`dp[i][j]` 表示让 `word1` 前 $i$ 个与 `word2` 前 $j$ 个相同的最少删除次数，字符相同取 `dp[i - 1][j - 1]`，不同取 `min(dp[i - 1][j], dp[i][j - 1]) + 1`。

### 0072. 编辑距离

（困难）｜[力扣原题](https://leetcode.cn/problems/edit-distance/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/edit-distance.md)

- **题意**：对 `word1` 可以插入、删除、替换一个字符，求把它变成 `word2` 所需的最少操作数。
- **提示**：本篇 2.3 例题。字符相同时 `dp[i][j] = dp[i - 1][j - 1]`；不同时 `min(dp[i - 1][j - 1], dp[i][j - 1], dp[i - 1][j]) + 1`（分别对应替换、插入、删除）；初始化 `dp[i][0] = i`、`dp[0][j] = j`。

### 0115. 不同的子序列

（困难）｜[力扣原题](https://leetcode.cn/problems/distinct-subsequences/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/distinct-subsequences.md)

- **题意**：给定字符串 `s` 和 `t`，统计 `s` 的子序列中有多少个等于 `t`（相同字符按下标不同选取算不同方案）。
- **提示**：`dp[i][j]` 表示 `s` 前 $i$ 个字符里能凑出 `t` 前 $j$ 个字符的方案数，初始化 `dp[i][0] = 1`、`dp[0][j] = 0`（$j > 0$）。若 `s[i - 1] == t[j - 1]`，`dp[i][j] = dp[i - 1][j - 1] + dp[i - 1][j]`（用这个字符匹配 + 不用它）；否则 `dp[i][j] = dp[i - 1][j]`。这里是求和不是取最值，题目保证答案在 32 位整数范围内。

- [双串线性 DP 问题题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E5%8F%8C%E4%B8%B2%E7%BA%BF%E6%80%A7-dp-%E9%97%AE%E9%A2%98)