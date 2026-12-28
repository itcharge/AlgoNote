一个大问题原封不动地硬算，往往又慢又难写；但如果能把它切成两个规模减半的小问题，分别求解再拼起来，复杂度常常能从 $O(n^2)$ 降到 $O(n \log n)$。这就是**分治**——「分而治之」。归并排序、二分查找、快速幂、合并 K 个链表都是它的代表作。这一篇讲清分治的三个步骤与四个适用条件，学会用递推式和递归树估算它的复杂度，再用归并排序和二分查找两个例子把模板真正落地。

## 1. 分治算法简介

### 1.1 分治算法的定义

> **分治算法（Divide and Conquer）**：即「分而治之」，把一个复杂问题拆分成多个相同或相似的子问题，递归分解，直到子问题足够简单可以直接解决，最后将子问题的解合并得到原问题的解。

简而言之，分治算法就是：**把大问题不断拆小，直到可以直接求解，再合并结果**。

![分治算法的基本思想](https://qcdn.itcharge.cn/images/20220413153059.svg)

### 1.2 分治算法与递归算法的关系

分治和递归都强调「拆分问题」，但两者的关系容易混：递归是一种**实现手段**（函数自己调用自己），分治是一种**解题策略**（拆开—求解—合并）。

- 分治通常用递归写，因为拆出来的子问题和原问题同构；
- 但**递归不一定是分治**：遍历一棵树打印所有节点也会递归，却没有「合并子结果」这一步；
- 分治也**不一定非要递归**：二分查找的迭代写法、自底向上的非递归归并排序，都是分治思想的迭代实现。

所以更准确的说法是：递归是分治最常见的实现方式，而不是分治的父集。

![分治算法的实现方式](https://qcdn.itcharge.cn/images/20240513162133.svg)

下面先介绍分治算法的适用条件，再讲基本步骤。

### 1.3 分治算法的适用条件

分治算法适用于满足以下 4 个条件的问题：

1. **可分解**：原问题能拆分为若干规模更小、结构相同的子问题。
2. **子问题独立**：各子问题互不影响，无重叠部分。
3. **有终止条件**：子问题足够小时可直接解决。
4. **可合并**：子问题的解能高效合并为原问题的解，且合并过程不能太复杂。

## 2. 分治算法的基本步骤

分治算法通常包括以下三个核心步骤：

1. **分解**：将原问题拆分为若干个规模更小、结构相同且相互独立的子问题。
2. **求解**：递归地解决每个子问题。
3. **合并**：将各子问题的解按照原问题的要求逐层合并，最终得到整体问题的解。

在第 $1$ 步分解时，建议将问题划分为规模尽量相等的 $k$ 个子问题，这样可以保持递归树的平衡，提升算法效率。实际应用中，$k = 2$ 是最常见的选择。子问题规模均衡，通常比不均衡的划分方式更优。

第 $2$ 步的递归求解，意味着对子问题继续应用相同的分治策略，直到子问题足够简单，可以直接用常数时间解决为止。

完成递归求解后，最小子问题的解可直接获得。随后，按照递归回归的顺序，自底向上逐步合并子问题的解，最终得到原问题的答案。

在实际编写分治算法时，代码结构也应严格遵循上述 $3$ 个步骤，便于理解和维护。伪代码如下：

下面是伪代码，`divide`、`solve`、`merge` 需要按具体问题自行实现：

```python
def divide_and_conquer(problem_n):
    """
    分治算法通用模板
    :param problem_n: 问题规模
    :return: 原问题的解
    """
    # 1. 递归终止条件：当问题规模足够小时，直接解决
    if problem_n < d:  # d 为可直接求解的最小规模
        return solve(problem_n)  # 直接求解

    # 2. 分解：将原问题分解为 k 个子问题
    problems_k = divide(problem_n)  # divide 函数返回 k 个子问题的列表

    # 3. 递归求解每个子问题
    res = []
    for sub_problem in problems_k:
        sub_res = divide_and_conquer(sub_problem)  # 递归求解子问题
        res.append(sub_res)  # 收集每个子问题的解

    # 4. 合并：将 k 个子问题的解合并为原问题的解
    ans = merge(res)
    return ans  # 返回原问题的解
```

## 3. 分治算法分析

分治算法的核心在于：将大问题递归拆分为更小的子问题，直到子问题足够简单（通常可直接用常数时间解决），然后合并子问题的解。实际的时间复杂度主要由「分解」和「合并」两个过程决定。

一般情况下，分治算法会把原问题拆成 $a$ 个规模为 $n/b$ 的子问题，递归式为：

$$
T(n) = 
\begin{cases}
\Theta(1) & n = 1 \\
a \times T(n/b) + f(n) & n > 1
\end{cases}
$$

其中，$a$ 表示子问题个数，$n/b$ 是每个子问题的规模，$f(n)$ 是分解和合并的总耗时。

求解分治算法复杂度，常用两种方法：递推法和递归树法。

### 3.1 递推法

以归并排序为例，其递归式为：

$$
T(n) = 
\begin{cases}
O(1) & n = 1 \\
2T(n/2) + O(n) & n > 1
\end{cases}
$$

递推展开如下：

$$
\begin{aligned}
T(n) &= 2T(n/2) + O(n) \\
     &= 2[2T(n/4) + O(n/2)] + O(n) \\
     &= 4T(n/4) + 2O(n/2) + O(n) \\
     &= 4T(n/4) + O(n) + O(n) \\
     &= 8T(n/8) + 3O(n) \\
     &\dots \\
     &= 2^x T(n/2^x) + xO(n)
\end{aligned}
$$

当 $n = 2^x$，$x = \log_2 n$，最终：

$$
T(n) = n \cdot T(1) + \log_2 n \cdot O(n) = O(n \log n)
$$

则归并排序的时间复杂度为 $O(n \log n)$。

### 3.2 递归树法

递归树法可以直观展示每层的分解和合并成本。以归并排序为例：

- 每层分解为 2 个子问题，总共 $\log_2 n$ 层。
- 每层合并的总耗时为 $O(n)$。

总复杂度为：

$$
\begin{aligned}
\text{总耗时} &= \underbrace{n \cdot O(1)}_{\text{叶子节点}} + \underbrace{O(n) \cdot \log_2 n}_{\text{每层合并}} \\
             &= O(n) + O(n \log n) \\
             &= O(n \log n)
\end{aligned}
$$

下图为归并排序的递归树示意：

![归并排序算法的递归树](https://qcdn.itcharge.cn/images/20220414171458.svg)

## 4. 分治算法的应用

### 4.1 经典例题：归并排序

#### 4.1.1 题目链接

- [912. 排序数组 - 力扣（LeetCode） ](https://leetcode.cn/problems/sort-an-array/)

#### 4.1.2 题目大意

**描述**：给定一个整数数组 $nums$。

**要求**：对该数组升序排列。

**说明**：

- $1 \le nums.length \le 5 * 10^4$。
- $-5 * 10^4 \le nums[i] \le 5 * 10^4$。

**示例**：

```python
输入    nums = [5,2,3,1]
输出    [1,2,3,5]
```

#### 4.1.3 解题思路

本题采用归并排序算法求解，其步骤如下：

1. **分解**：将待排序数组递归地一分为二，分别划分为左右两个子数组，每个子数组大致包含 $\frac{n}{2}$ 个元素。
2. **递归排序**：对左右两个子数组分别递归进行归并排序，直到子数组长度为 $1$，此时视为有序。
3. **合并**：将两个有序子数组合并为一个有序数组，逐层向上合并，最终得到整体有序的结果。

下图展示了归并排序对数组排序的具体过程：

![归并排序算法对数组排序的过程](https://qcdn.itcharge.cn/images/20220414204405.svg)

合并是整个算法的关键：每次比较左右两个有序序列的队首，把较小者放进结果数组，这样一趟就能把两个有序序列并成一个有序序列。每层合并总共处理 $n$ 个元素，共 $\log_2 n$ 层，因此总时间为 $O(n \log n)$，额外空间为合并时新建的数组 $O(n)$（递归栈只占 $O(\log n)$）。

#### 4.1.4 代码

```python
class Solution:
    def merge(self, left_arr, right_arr):           # 合并两个有序数组
        arr = []
        i = j = 0
        while i < len(left_arr) and j < len(right_arr):
            if left_arr[i] <= right_arr[j]:         # 相等时取左边，保证排序稳定
                arr.append(left_arr[i])             # 取左子序列队首
                i += 1
            else:
                arr.append(right_arr[j])            # 取右子序列队首
                j += 1
        arr.extend(left_arr[i:])                    # 左子序列剩余部分直接接上
        arr.extend(right_arr[j:])                   # 右子序列剩余部分直接接上
        return arr                                  # 返回合并后的有序数组

    def mergeSort(self, arr):                       # 分解
        if len(arr) <= 1:                           # 数组元素个数小于等于 1 时，直接返回原数组
            return arr

        mid = len(arr) // 2                         # 将数组从中间位置分为左右两个数组
        left_arr = self.mergeSort(arr[:mid])        # 递归将左子序列进行分解和排序
        right_arr = self.mergeSort(arr[mid:])       # 递归将右子序列进行分解和排序
        return self.merge(left_arr, right_arr)      # 把左右两个有序子序列合并为一个有序数组

    def sortArray(self, nums: List[int]) -> List[int]:
        return self.mergeSort(nums)
```

> **为什么不用 `list.pop(0)`？** `pop(0)` 会把后面所有元素整体前移一位，一次就是 $O(n)$；把它写在合并循环里，单层合并退化成 $O(n^2)$，整个归并排序也就失去意义了。用两个下标 `i`、`j` 往后扫（或者改用 `collections.deque` 的 `popleft()`），才能保证每层合并是 $O(n)$、总时间 $O(n \log n)$。

### 4.2 经典例题：二分查找

#### 4.2.1 题目链接

- [704. 二分查找 - 力扣（LeetCode）](https://leetcode.cn/problems/binary-search/)

#### 4.2.2 题目大意

**描述**：给定一个含有 $n$ 个元素有序的（升序）整型数组 $nums$ 和一个目标值 $target$。

**要求**：返回 $target$ 在数组 $nums$ 中的位置，如果找不到，则返回 $-1$。

**说明**：

- 假设 $nums$ 中的所有元素是不重复的。
- $n$ 将在 $[1, 10000]$ 之间。
- $-9999 \le nums[i] \le 9999$。

**示例**：

```python
输入    nums = [-1,0,3,5,9,12], target = 9
输出    4
解释    9 出现在 nums 中并且下标为 4
```

#### 4.2.3 解题思路

本题采用分治思想进行求解。与典型的分治问题不同，二分查找无需对子问题的结果进行合并，最小子问题的解即为原问题的解；每次只保留一半，递归式为 $T(n) = T(n/2) + O(1)$，解得 $O(\log n)$。

具体步骤如下：

1. **分解**：将当前数组划分为左右两个子区间，每个子区间大致包含 $\frac{n}{2}$ 个元素。
2. **处理**：选取中间元素 $nums[mid]$，并与目标值 $target$ 进行比较：
   1. 如果 $nums[mid] == target$，则直接返回该元素下标；
   2. 如果 $nums[mid] < target$，则在右侧子区间递归查找；
   3. 如果 $nums[mid] > target$，则在左侧子区间递归查找。

下图展示了二分查找的分治过程。

![二分查找的分治算法过程](https://qcdn.itcharge.cn/images/20211223115032.svg)

#### 4.2.4 代码

二分查找问题的非递归实现的分治算法代码如下：

```python
class Solution:
    def search(self, nums: List[int], target: int) -> int:
        left = 0
        right = len(nums) - 1
        # 在区间 [left, right] 内查找 target
        while left < right:
            # 取区间中间节点
            mid = left + (right - left) // 2
            # nums[mid] 小于目标值，排除掉不可能区间 [left, mid]，在 [mid + 1, right] 中继续搜索
            if nums[mid] < target:
                left = mid + 1 
            # nums[mid] 大于等于目标值，目标元素可能在 [left, mid] 中，在 [left, mid] 中继续搜索
            else:
                right = mid
        # 判断区间剩余元素是否为目标元素，不是则返回 -1
        return left if nums[left] == target else -1
```

这段迭代写法始终保持一个循环不变量：**答案（第一个大于等于 `target` 的位置）一定落在闭区间 `[left, right]` 内**。`nums[mid] < target` 说明 `mid` 及其左边都不可能是答案，`left = mid + 1`；否则答案在 `mid` 左边或就是 `mid`，`right = mid`。区间每次至少缩短一半，循环在 `left == right` 时结束，最后检查这个唯一剩下的位置即可。

> `mid = left + (right - left) // 2` 和 `(left + right) // 2` 在 Python 里结果一样，但前者能避免 `left + right` 在超大下标时溢出，是更推荐的写法。

## 5. 总结

分治是一种「拆分—求解—合并」的通用思维范式：将大问题拆为若干规模更小且相互独立的同构子问题，递归（或迭代）求解到足够小的基例，最后自底向上合并结果。是否适合分治，取决于子问题是否独立、规模能否尽量均衡、以及合并是否足够高效。

实践中要关注三个要点：

1. 明确且正确的递归基与边界，避免无穷递归与越界；
2. 尽量使子问题独立、规模均衡，必要时调整划分策略；
3. 评估合并代价，如果合并过重或子问题高度重叠，应考虑动态规划、记忆化或改用其他范式。

合理运用这些原则，分治能在排序、查找、几何与数值计算等领域提供简洁而高效的解法。

## 练一练

### 0050. Pow(x, n)

（中等）｜[力扣原题](https://leetcode.cn/problems/powx-n/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/powx-n.md)

- **题意**：实现 `pow(x, n)`，计算 $x$ 的 $n$ 次幂，$n$ 可以是负数或 $0$。
- **提示**：快速幂就是分治：$x^n = (x^{n/2})^2$（$n$ 为偶数），$x^n = x \cdot (x^{\lfloor n/2 \rfloor})^2$（$n$ 为奇数）。每层指数减半，只需 $O(\log n)$ 次乘法；$n < 0$ 时先算 $x^{|n|}$ 再取倒数。若用 C++/Java，注意 $n = -2^{31}$ 时取相反数会溢出，需要先转 `long` 处理（Python 整数不会溢出）。

### 0169. 多数元素

（简单）｜[力扣原题](https://leetcode.cn/problems/majority-element/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/majority-element.md)

- **题意**：数组中某个元素出现的次数超过数组长度的一半，称它为多数元素，返回这个元素。
- **提示**：分治做法：把数组从中间一分为二，分别求出左右两半的多数元素 `left`、`right`；整段的多数元素只可能是这两个之一，合并时统计它们在整个区间里各自出现的次数，取多的那个。时间 $O(n \log n)$。哈希计数 $O(n)$、Boyer-Moore 投票法 $O(n)$ 时间 $O(1)$ 空间也可以做。

### 0053. 最大子数组和

（中等）｜[力扣原题](https://leetcode.cn/problems/maximum-subarray/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/maximum-subarray.md)

- **题意**：给定整数数组，找出一个和最大的连续子数组（至少包含一个元素），返回这个最大和。
- **提示**：分治思路：最大子数组要么全在左半段、要么全在右半段、要么**跨过中点**。前两种递归求解；跨中点的情况，从中点向左累加求最大后缀和、向右累加求最大前缀和，两者相加即可。三者取最大，时间 $O(n \log n)$。（第 8 章的 Kadane 算法线性 DP 可做到 $O(n)$。）

### 0932. 漂亮数组

（中等）｜[力扣原题](https://leetcode.cn/problems/beautiful-array/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0900-0999/beautiful-array.md)

- **题意**：对于数组中的每个 $i < j$，都不存在 $k$ 满足 $i < k < j$ 且 `nums[k] * 2 == nums[i] + nums[j]`，这样的数组叫漂亮数组。给定 $n \le 1000$，返回任意一个由 $1 \sim n$ 组成的漂亮数组。
- **提示**：关键观察：把数组分成「左半全奇数、右半全偶数」。跨左右取 $i < k < j$ 时，`nums[i] + nums[j]` 是奇数，而 `2 * nums[k]` 是偶数，不可能相等；两半内部各自递归构造。具体地，左半放 `2 * x - 1`、右半放 `2 * x`（其中 `x` 是规模减半后的漂亮数组），递归下去即可。

### 0241. 为运算表达式设计优先级

（中等）｜[力扣原题](https://leetcode.cn/problems/different-ways-to-add-parentheses/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0200-0299/different-ways-to-add-parentheses.md)

- **题意**：给定只含 `+`、`-`、`*` 的表达式字符串，可以任意加括号改变运算顺序，返回所有可能的结果（任意顺序）。
- **提示**：分治：枚举表达式里的每个运算符作为「最后算的那一个」，把字符串切成左右两个子表达式，递归求左右所有可能结果，再用这个运算符两两组合。枚举所有运算符就是回溯；数字直接返回自身。同一个子串的答案会被重复计算，加一层记忆化会快很多。

### 0023. 合并 K 个升序链表

（困难）｜[力扣原题](https://leetcode.cn/problems/merge-k-sorted-lists/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/merge-k-sorted-lists.md)

- **题意**：给定 $k$ 个升序链表，把它们合并成一个升序链表。
- **提示**：分治合并：把 $k$ 个链表两两配对，合并成 $\lceil k/2 \rceil$ 个链表，再继续两两配对，共 $\log k$ 轮。两个有序链表合并是经典的双指针操作，总时间 $O(n \log k)$（$n$ 是节点总数）。另一种思路是用小根堆维护每条链表当前的头节点，每次取出最小值，时间同样是 $O(n \log k)$。

- [分治算法题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E5%88%86%E6%B2%BB%E7%AE%97%E6%B3%95%E9%A2%98%E7%9B%AE)

## 参考资料

- 【书籍】趣学算法 - 陈小玉 著
- 【书籍】算法之道 - 邹恒铭 著
- 【书籍】算法图解 - 袁国忠 译
- 【书籍】算法训练营 陈小玉 著
- 【博文】[从合并排序算法看“分治法” - 船长&CAP - 博客园](https://www.cnblogs.com/liuning8023/archive/2012/06/25/2562747.html)
- 【博文】[递归、迭代、分治、回溯、动态规划、贪心算法 - 力扣](https://leetcode.cn/circle/article/yXFal5/)
- 【博文】[递归 & 分治 - OI Wiki](https://oi-wiki.org/basic/divide-and-conquer/)
- 【博文】[漫画：5分钟弄懂分治算法！它和递归算法的关系！](https://mp.weixin.qq.com/s/0Z1tiqWTO410jYTJ4K0Ihg)