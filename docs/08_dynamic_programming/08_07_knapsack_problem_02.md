上一篇的 0-1 背包里，每件物品只有「不拿」或「拿一件」两种选择。这一篇把限制放开：如果每种物品都有**无限多件**，随便拿多少件都行，问题该怎么解？这就是**完全背包问题**。看起来只是多了「多拿几件」的可能，实际上只改动了状态转移方程里的一个下标——把「上一行」换成「当前行」，一维写法里则只需把容量的遍历方向从倒序改成正序。也正因如此，完全背包的代码和 0-1 背包几乎一模一样，理解「为什么方向反了含义就变了」，比背模板重要得多。

## 1. 完全背包问题简介

> **完全背包问题**：给定 $n$ 种物品和一个最大承重为 $W$ 的背包。每种物品的重量为 $weight[i]$，价值为 $value[i]$，且每种物品的数量不限。请问在不超过背包承重上限的前提下，背包内可获得的最大总价值是多少？

![完全背包问题](https://qcdn.itcharge.cn/images/20240514111640.svg)

和 0-1 背包的唯一区别：每种物品的数量不限（图上「物品件数」那一行是无限件）。因此同一种物品可以选多次，最优解里甚至可能只由一种物品组成。

## 2. 完全背包问题的基本思路

> **完全背包问题的核心特性**：每种物品可以选取任意多次（数量无限）。

完全背包问题与 0-1 背包问题的状态定义和基本思路类似，不同之处在于每种物品可以被多次选择。对于容量为 $w$ 的背包，第 $i - 1$ 种物品最多可以选择 $\left\lfloor \frac{w}{weight[i - 1]} \right\rfloor$ 件。因此，可以在动态规划的基础上增加一层循环，枚举第 $i - 1$ 种物品的选取数量 $k$（$0 \leq k \leq \left\lfloor \frac{w}{weight[i - 1]} \right\rfloor$），从而把「第 $i - 1$ 种物品拿几件」这件事一次性枚举清楚。

这种「枚举件数」的写法最好想，但多了一层循环；后面第 3 节会把它优化成两重循环。

#### 思路 1：动态规划 + 二维数组基础解法

###### 1. 阶段划分

以物品种类序号和当前背包剩余容量作为阶段。

###### 2. 定义状态

设 $dp[i][w]$ 表示前 $i$ 种物品，放入容量不超过 $w$ 的背包时可获得的最大价值。

其中 $i$ 表示考虑前 $i$ 种物品，$w$ 表示当前背包容量。

###### 3. 状态转移方程

由于每种物品可以选取任意多次，$dp[i][w]$ 可以通过枚举第 $i - 1$ 种物品的选取数量 $k$ 得到：

- 选 $0$ 件第 $i - 1$ 种物品：$dp[i - 1][w]$
- 选 $1$ 件第 $i - 1$ 种物品：$dp[i - 1][w - weight[i - 1]] + value[i - 1]$
- 选 $2$ 件第 $i - 1$ 种物品：$dp[i - 1][w - 2 \times weight[i - 1]] + 2 \times value[i - 1]$
- ...
- 选 $k$ 件第 $i - 1$ 种物品：$dp[i - 1][w - k \times weight[i - 1]] + k \times value[i - 1]$

其中 $0 \leq k \leq \left\lfloor \frac{w}{weight[i-1]} \right\rfloor$。

因此，状态转移方程为：

$$
dp[i][w] = \max_{0 \leq k \leq \left\lfloor \frac{w}{weight[i-1]} \right\rfloor} \left\{ dp[i-1][w - k \times weight[i-1]] + k \times value[i-1] \right\}
$$

###### 4. 初始条件

- 对所有 $0 \leq i \leq size$，$dp[i][0] = 0$，即背包容量为 $0$ 时最大价值为 $0$。
- 对所有 $0 \leq w \leq W$，$dp[0][w] = 0$，即没有物品时最大价值为 $0$。

###### 5. 最终结果

最终答案为 $dp[size][W]$，即用前 $size$ 种物品、背包容量为 $W$ 时能获得的最大价值。

#### 思路 1：代码

```python
class Solution:
    # 思路 1：动态规划 + 二维数组（枚举选取件数）
    def completePackMethod1(self, weight: List[int], value: List[int], W: int) -> int:
        size = len(weight)
        dp = [[0] * (W + 1) for _ in range(size + 1)]

        # 枚举前 i 种物品
        for i in range(1, size + 1):
            # 枚举背包装载重量
            for w in range(W + 1):
                # 枚举第 i - 1 种物品选取的件数 k
                for k in range(w // weight[i - 1] + 1):
                    dp[i][w] = max(
                        dp[i][w],
                        dp[i - 1][w - k * weight[i - 1]] + k * value[i - 1]
                    )

        return dp[size][W]
```

#### 思路 1：复杂度分析

- **时间复杂度**：最坏 $O(n \times W^2)$。外层枚举 $n$ 种物品，中间枚举 $W + 1$ 个容量，最内层枚举件数最多 $O(W)$ 次（物品重量为 1 时取到），三项相乘即为 $O(n \times W^2)$。
- **空间复杂度**：$O(n \times W)$。

## 3. 完全背包问题的状态转移方程优化

在前面的解法中，对于每种物品，我们都需要枚举所有可能的选取数量 $k$，这导致时间复杂度较高。

实际上，我们可以对状态转移方程进行优化，从而显著降低算法的时间复杂度。

原始的状态转移方程为：

$$
dp[i][w] = \max_{0 \leq k \leq \left\lfloor \frac{w}{weight[i-1]} \right\rfloor} \left\{ dp[i-1][w - k \times weight[i-1]] + k \times value[i-1] \right\}
$$

将其展开，可以得到：

$$(1)\quad dp[i][w] = \max \begin{cases}
dp[i-1][w] \\
dp[i-1][w - weight[i-1]] + value[i-1] \\
dp[i-1][w - 2 \times weight[i-1]] + 2 \times value[i-1] \\
\cdots \\
dp[i-1][w - k \times weight[i-1]] + k \times value[i-1]
\end{cases},\quad 0 \leq k \leq \left\lfloor \frac{w}{weight[i-1]} \right\rfloor$$

再来看 $dp[i][w - weight[i-1]]$ 的展开：

$$(2)\quad dp[i][w - weight[i-1]] = \max \begin{cases}
dp[i-1][w - weight[i-1]] \\
dp[i-1][w - 2 \times weight[i-1]] + value[i-1] \\
dp[i-1][w - 3 \times weight[i-1]] + 2 \times value[i-1] \\
\cdots \\
dp[i-1][w - k \times weight[i-1]] + (k-1) \times value[i-1]
\end{cases}$$

对比 $(1)$ 和 $(2)$ 可以发现：

1. $(1)$ 共有 $k + 1$ 项：第一项 $dp[i-1][w]$ 对应「一件都不拿」，其余 $k$ 项对应「拿 $1 \sim k$ 件」；
2. $(2)$ 共有 $k$ 项，恰好与 $(1)$ 的后 $k$ 项一一对应，只是每一项都少了一个 $value[i-1]$：例如 $(1)$ 的第 2 项是 $dp[i-1][w - weight[i-1]] + value[i-1]$，而 $(2)$ 的第 1 项是 $dp[i-1][w - weight[i-1]]$。

因此，把 $(2)$ 式的每一项都加上 $value[i-1]$，就得到 $(1)$ 的第 2 项到第 $k + 1$ 项；再和 $(1)$ 的第 1 项 $dp[i-1][w]$ 一起取最大值，就得到优化后的状态转移方程：

$$(3)\quad dp[i][w] = \max \left\{ dp[i-1][w],\ dp[i][w - weight[i-1]] + value[i-1] \right\},\quad w \geq weight[i-1]$$

这个式子的含义其实很直白：

- **不拿第 $i$ 种物品**：答案是 $dp[i-1][w]$；
- **至少拿一件第 $i$ 种物品**：先拿走一件（用掉 $weight[i-1]$ 容量、得到 $value[i-1]$ 价值），剩下的容量 $w - weight[i-1]$ 里**还能继续拿第 $i$ 种物品**，所以要看 $dp[i][\,w - weight[i-1]\,]$——注意这是第 $i$ 行，而不是上一行。

这样原本的三重循环就降成了两重。

> 注意：当 $w < weight[i-1]$ 时，$dp[i][w] = dp[i-1][w]$，即当前物品无法放入背包。

因此，最终的状态转移方程为：

$$
dp[i][w] = 
\begin{cases}
dp[i-1][w] & w < weight[i-1] \\
\max\left\{ dp[i-1][w],\ dp[i][w - weight[i-1]] + value[i-1] \right\} & w \geq weight[i-1]
\end{cases}
$$

可以看到，这个状态转移方程与 0-1 背包问题的状态转移方程非常相似。

> 唯一的区别在于：
>
> 1. 0-1 背包问题中，转移用的是 $dp[i-1][w - weight[i-1]] + value[i-1]$，即上一阶段的状态；
> 2. 完全背包问题中，转移用的是 $dp[i][w - weight[i-1]] + value[i-1]$，即当前阶段的状态。

#### 思路 2：动态规划 + 状态转移方程优化

###### 1. 阶段划分

按照物品种类的序号、当前背包的载重上限进行阶段划分。

###### 2. 定义状态

定义状态 $dp[i][w]$ 表示为：前 $i$ 种物品放入一个最多能装重量为 $w$ 的背包中，可以获得的最大价值。

状态 $dp[i][w]$ 是一个二维数组，其中第一维代表「当前正在考虑的物品种类」，第二维表示「当前背包的载重上限」，二维数组值表示「可以获得的最大价值」。

###### 3. 状态转移方程

$$
dp[i][w] = \begin{cases}
dp[i - 1][w], & w < weight[i - 1] \\
\max\{dp[i - 1][w],\ dp[i][w - weight[i - 1]] + value[i - 1]\}, & w \ge weight[i - 1]
\end{cases}
$$

###### 4. 初始条件

- 如果背包载重上限为 $0$，则无论选取什么物品，可以获得的最大价值一定是 $0$，即 $dp[i][0] = 0, 0 \le i \le size$。
- 无论背包载重上限是多少，前 $0$ 种物品所能获得的最大价值一定为 $0$，即 $dp[0][w] = 0, 0 \le w \le W$。

###### 5. 最终结果

根据我们之前定义的状态，$dp[i][w]$ 表示为：前 $i$ 种物品放入一个最多能装重量为 $w$ 的背包中，可以获得的最大价值。则最终结果为 $dp[size][W]$，其中 $size$ 为物品的种类数，$W$ 为背包的载重上限。

#### 思路 2：代码

```python
class Solution:
    # 思路 2：动态规划 + 状态转移优化
    def completePackMethod2(self, weight: List[int], value: List[int], W: int) -> int:
        size = len(weight)
        dp = [[0] * (W + 1) for _ in range(size + 1)]

        # 枚举前 i 种物品
        for i in range(1, size + 1):
            # 枚举背包装载重量
            for w in range(W + 1):
                if w < weight[i - 1]:
                    # 第 i - 1 种物品装不下
                    dp[i][w] = dp[i - 1][w]
                else:
                    # 不拿第 i - 1 种物品（看上一行），或拿 1 件（剩下的容量还能继续拿，看当前行）
                    dp[i][w] = max(dp[i - 1][w], dp[i][w - weight[i - 1]] + value[i - 1])

        return dp[size][W]
```

#### 思路 2：复杂度分析

- **时间复杂度**：$O(n \times W)$，其中 $n$ 为物品种类数量，$W$ 为背包的载重上限。
- **空间复杂度**：$O(n \times W)$。

## 4. 完全背包问题的滚动数组优化

观察「思路 2」中的状态转移方程：

$$
dp[i][w] = \begin{cases}
dp[i - 1][w], & w < weight[i - 1] \\
\max\{dp[i - 1][w],\ dp[i][w - weight[i - 1]] + value[i - 1]\}, & w \ge weight[i - 1]
\end{cases}
$$

其中只用到当前行（第 $i$ 行）的 $dp[i][w]$、$dp[i][w - weight[i - 1]]$，以及上一行（第 $i - 1$ 行）的 $dp[i - 1][w]$。所以没必要保存所有阶段的状态，只需使用一个一维数组 $dp[w]$ 来滚动保存状态（去掉动态规划状态的第一维）。

> 压缩之后，同一个 $dp[w]$ 在两个时刻含义不同：**更新前**它是上一行的 $dp[i - 1][w]$，**更新后**它变成当前行的 $dp[i][w]$。而转移要用到的 $dp[w - weight[i - 1]]$ 是「当前行」的值——它到底有没有被这一轮更新过，完全取决于 $w$ 的遍历方向。这正是下面「正序 / 倒序」之争的根源。

#### 思路 3：动态规划 + 滚动数组优化

###### 1. 阶段划分

外层按物品种类依次处理，内层按当前背包容量 $w$ 从小到大推进。

###### 2. 定义状态

定义状态 $dp[w]$ 表示为：将物品装入最多能装重量为 $w$ 的背包中，可以获得的最大价值。

###### 3. 状态转移方程

$$
dp[w] = \begin{cases}
dp[w], & w < weight[i - 1] \\
\max\{dp[w],\ dp[w - weight[i - 1]] + value[i - 1]\}, & w \ge weight[i - 1]
\end{cases}
$$

> 注意：这里的 $dp[w - weight[i - 1]]$ 是第 $i$ 轮计算之后的「第 $i$ 阶段的状态值」。

因为在计算 $dp[w]$ 时，我们需要用到第 $i$ 轮计算之后的 $dp[w - weight[i - 1]]$，所以我们需要按照「从 $0 \sim W$ 正序递推的方式」递推 $dp[w]$，这样才能得到正确的结果。

![0-1 背包与完全背包的遍历方向对比](https://qcdn.itcharge.cn/images/fig-8-06.svg)

因为 $w < weight[i - 1]$ 时，$dp[w]$ 只能取上一阶段的 $dp[w]$，其值相当于没有变化，这部分可以不做处理。所以我们在正序递推 $dp[w]$ 时，只需从 $weight[i - 1]$ 开始遍历即可。

###### 4. 初始条件

- 无论背包载重上限为多少，只要不选择物品，可以获得的最大价值一定是 $0$，即 $dp[w] = 0, 0 \le w \le W$。

###### 5. 最终结果

根据我们之前定义的状态， $dp[w]$ 表示为：将物品装入最多能装重量为 $w$ 的背包中，可以获得的最大价值。则最终结果为 $dp[W]$，其中 $W$ 为背包的载重上限。

#### 思路 3：代码

```python
class Solution:
    # 思路 3：动态规划 + 滚动数组优化
    def completePackMethod3(self, weight: List[int], value: List[int], W: int) -> int:
        size = len(weight)
        dp = [0] * (W + 1)

        # 枚举前 i 种物品
        for i in range(1, size + 1):
            # 正序枚举容量：dp[w - weight] 已是本轮更新后的值
            for w in range(weight[i - 1], W + 1):
                dp[w] = max(dp[w], dp[w - weight[i - 1]] + value[i - 1])

        return dp[W]
```

> 对比「0-1 背包滚动数组」和「完全背包滚动数组」两份代码，唯一的区别在于：
>
> 1. 0-1 背包采用「从 $W$ 到 $weight[i - 1]$ **逆序**递推」；
> 2. 完全背包采用「从 $weight[i - 1]$ 到 $W$ **正序**递推」。
>
> 可以记成一句话：**同一个转移式，逆序是 0-1，正序是完全**。如果给完全背包用了逆序，它会退化成 0-1 背包（每件最多拿一次）；如果给 0-1 背包用了正序，同一件物品会被重复拿，算出的答案就和完全背包一样了。

#### 思路 3：复杂度分析

- **时间复杂度**：$O(n \times W)$，其中 $n$ 为物品种类数量，$W$ 为背包的载重上限。
- **空间复杂度**：$O(W)$。

## 练一练

### 0279. 完全平方数

（中等）｜[力扣原题](https://leetcode.cn/problems/perfect-squares/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0200-0299/perfect-squares.md)

- **题意**：给定正整数 $n$，求和为 $n$ 的完全平方数（如 1、4、9、16……）的最少个数。
- **提示**：把 $1, 4, 9, \dots, \lfloor\sqrt{n}\rfloor^2$ 看作物品，重量是平方数本身，价值统一为「1 个」，求容量恰好为 $n$ 时的最小值。`dp[w]` 表示凑出 $w$ 的最少个数：初始 `dp[0] = 0`、其余为正无穷；对每个平方数 $x$，`w` 从 $x$ 正序到 $n$：`dp[w] = min(dp[w], dp[w - x] + 1)`。

### 0322. 零钱兑换

（中等）｜[力扣原题](https://leetcode.cn/problems/coin-change/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0300-0399/coin-change.md)

- **题意**：给定不同面额的硬币 `coins` 和总金额 `amount`，每种硬币数量不限，求凑出 `amount` 所需的最少硬币个数；凑不出来返回 -1。
- **提示**：完全背包求最小值：`dp[w]` 表示凑出金额 $w$ 的最少硬币数，`dp[0] = 0`、其余为 `inf`。对每枚硬币 `coin`，`w` 从 `coin` 正序到 `amount`：`dp[w] = min(dp[w], dp[w - coin] + 1)`。最后 `dp[amount]` 为 `inf` 就返回 -1。

### 0518. 零钱兑换 II

（中等）｜[力扣原题](https://leetcode.cn/problems/coin-change-ii/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0500-0599/coin-change-ii.md)

- **题意**：给定不同面额的硬币 `coins` 和总金额 `amount`，每种硬币数量不限，求凑出 `amount` 的硬币组合数（不同顺序算同一种组合）。
- **提示**：完全背包计数：`dp[0] = 1`，其余为 0。**外层枚举硬币、内层正序枚举金额**：`dp[w] += dp[w - coin]`。外层固定了硬币的种类顺序，所以不会把 `[1, 2]` 和 `[2, 1]` 算成两种方案。

### 0377. 组合总和 Ⅳ

（中等）｜[力扣原题](https://leetcode.cn/problems/combination-sum-iv/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0300-0399/combination-sum-iv.md)

- **题意**：给定由不同正整数组成的数组 `nums` 和目标正整数 `target`，返回总和为 `target` 的元素组合个数（顺序不同算不同组合）。
- **提示**：和 0518 只差循环顺序：**外层正序枚举金额 `w`、内层枚举每个数 `num`**，`dp[w] += dp[w - num]`（`dp[0] = 1`）。外层枚举金额相当于「最后一步选哪个数」，所以 `(1, 2)` 和 `(2, 1)` 会分别被计数——这就是排列数和组合数的区别。

### 0139. 单词拆分

（中等）｜[力扣原题](https://leetcode.cn/problems/word-break/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/word-break.md)

- **题意**：给定字符串 `s` 和字符串列表 `wordDict`，判断 `s` 能否被拆分成 `wordDict` 中的一个或多个单词（字典中的单词可以重复使用）。
- **提示**：把单词看成物品、字符串长度看成容量：`dp[i]` 表示 `s` 的前 $i$ 个字符能否拆分。枚举结束位置 $i$ 和起始位置 $j$：若 `dp[j]` 为 `True` 且 `s[j:i]` 在字典中，则 `dp[i] = True`。可以用集合存字典做到 $O(1)$ 查找（进阶可用字典树优化）。

- [完全背包问题题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E5%AE%8C%E5%85%A8%E8%83%8C%E5%8C%85%E9%97%AE%E9%A2%98%E9%A2%98%E7%9B%AE)

## 参考资料

- 【资料】[背包九讲 - 崔添翼](https://github.com/tianyicui/pack)
- 【文章】[背包 DP - OI Wiki](https://oi-wiki.org/dp/knapsack/)
- 【文章】[背包问题 第四讲 - 宫水三叶的刷题日记](https://juejin.cn/post/7003243733604892685)
- 【题解】[『 套用完全背包模板 』详解完全背包（含数学推导） - 完全平方数 - 力扣](https://leetcode.cn/problems/perfect-squares/solution/by-flix-sve5/)
- 【题解】[『 一文搞懂完全背包问题 』从0-1背包到完全背包，逐层深入+推导 - 零钱兑换 - 力扣](https://leetcode.cn/problems/coin-change/solution/by-flix-su7s/)