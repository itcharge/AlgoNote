上一节的线段树能解决几乎所有区间问题，但代码要维护上百行、常数也不小。如果题目只需要「单点修改 + 求前缀和 / 区间和」这种最朴素的需求，其实有一个更轻巧的武器：**树状数组（Binary Indexed Tree，也叫 Fenwick 树）**。它整份实现不到 20 行，空间只要 $n + 1$，却同样能做到每次修改、每次查询 $O(\log n)$。它的构造非常巧妙——完全利用下标的二进制性质，让 `tree[i]` 负责一段长度恰为 `lowbit(i)` 的小区间，修改时一路往上跳、查询时一路往下拆。这一节我们先把 `tree[i]` 到底管哪一段、为什么 `i += lowbit(i)` 和 `i -= lowbit(i)` 能分别完成修改与查询讲透，再来看它的四个典型用途：单点更新 + 区间求和、区间更新 + 单点求值、求逆序对，以及用两个树状数组实现「区间加 + 区间和」。最后会把它和线段树摆在一起对比，告诉你什么时候用谁。

## 1. 树状数组简介

### 1.1 树状数组的定义

> **树状数组（Binary Indexed Tree）**：也因其发明者命名为 Fenwick 树，最早由 Peter M. Fenwick 于 1994 年以 *A New Data Structure for Cumulative Frequency Tables* 为题发表在 *SOFTWARE PRACTICE AND EXPERIENCE*。其初衷是解决数据压缩里的累积频率（Cumulative Frequency）的计算问题，现多用于高效计算数列的前缀和、区间和。它可以以 $O(\log n)$ 的时间得到任意前缀和 $\sum_{i=1}^{j} A[i]$（$1 \le j \le n$），并同时支持在 $O(\log n)$ 时间内动态修改单点值，空间复杂度为 $O(n)$。

和线段树「把每个区间都存下来」不同，树状数组只开一个长度为 $n + 1$ 的数组 `tree`（下标从 $1$ 开始），并约定：

> **`tree[i]` 存储原数组 $a$ 中区间 $(i - lowbit(i), i]$ 的和**，也就是 $a[i - lowbit(i) + 1] + \dots + a[i]$ 这 `lowbit(i)` 个连续元素的和。

其中 $lowbit(i)$ 表示 $i$ 的二进制表示中最低位的 $1$ 所对应的值，即 $lowbit(i) = i \& (-i)$。例如：

| $i$ | 二进制 | $lowbit(i)$ | `tree[i]` 负责的区间 | 区间长度 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 0001 | 1 | $[1, 1]$ | 1 |
| 2 | 0010 | 2 | $[1, 2]$ | 2 |
| 3 | 0011 | 1 | $[3, 3]$ | 1 |
| 4 | 0100 | 4 | $[1, 4]$ | 4 |
| 5 | 0101 | 1 | $[5, 5]$ | 1 |
| 6 | 0110 | 2 | $[5, 6]$ | 2 |
| 7 | 0111 | 1 | $[7, 7]$ | 1 |
| 8 | 1000 | 8 | $[1, 8]$ | 8 |

下图把这份对应关系画了出来：上半部分是原数组 $a = [1, 2, 3, 4, 5, 6, 7, 8]$，下半部分每条横条就是对应 `tree[i]` 覆盖的区间和；右侧则是两个基本操作在下标上的跳转路线。

![树状数组结构与操作示意图](https://qcdn.itcharge.cn/images/fig-5-07.svg)

### 1.2 树状数组的原理

树状数组的核心思想是利用二进制数的特性，将前缀和分解成多个子区间的和。具体来说：

1. 每个节点 `tree[i]` 存储的是原数组中以 $i$ 结尾、长度为 $lowbit(i)$ 的一段区间和；
2. 对于任意下标 $x$，其二进制表示中最低位的 $1$ 的位置决定了它负责的区间有多长；
3. 通过位运算 `x & -x` 可以快速找到「父节点」与「下一段」，从而快速完成修改与查询。

先从**查询前缀和**说起。要求 $S(x) = a[1] + a[2] + \dots + a[x]$，可以不断执行：

```text
S(x) = tree[x] + tree[x - lowbit(x)] + tree[x - lowbit(x) - lowbit(x - lowbit(x))] + ...
```

直到下标变成 $0$。以 $x = 7$ 为例：

- 先取 `tree[7]`，它负责 $[7, 7]$，剩下要求 $[1, 6]$；
- $7 - lowbit(7) = 7 - 1 = 6$，取 `tree[6]`，它负责 $[5, 6]$，剩下要求 $[1, 4]$；
- $6 - lowbit(6) = 6 - 2 = 4$，取 `tree[4]`，它负责 $[1, 4]$，恰好覆盖剩余的整个前缀；
- $4 - lowbit(4) = 0$，结束。

于是 $S(7) = tree[7] + tree[6] + tree[4]$，三段区间 $[7,7]$、$[5,6]$、$[1,4]$ **互不重叠、正好拼成 $[1, 7]$**。为什么一定不重不漏？因为每次减去 `lowbit(x)` 就相当于把 $x$ 二进制里最低位的那个 $1$ 变成 $0$，下面的位保持为 $0$：比如 $7 = 111_2 \to 6 = 110_2 \to 4 = 100_2 \to 0$。每减一次，二进制里就少一个 $1$，所以最多执行 $\log n$ 次；并且每一次 `tree[x]` 负责的正是当前尚未覆盖的那一截后缀，所以拼起来恰好是 $[1, x]$。

再来看**修改一个元素**。若要把 $a[i]$ 加上 $\Delta$，所有「区间包含 $i$」的 `tree` 节点都必须加上 $\Delta$。这些节点是谁？从 $i$ 出发不断执行 $i \leftarrow i + lowbit(i)$ 就能依次遇到它们。以 $i = 3$ 为例：

- 先改 `tree[3]`（它管 $[3,3]$）；
- $3 + lowbit(3) = 3 + 1 = 4$，改 `tree[4]`（它管 $[1,4]$，包含 $3$）；
- $4 + lowbit(4) = 4 + 4 = 8$，改 `tree[8]`（它管 $[1,8]$，包含 $3$）；
- $8 + lowbit(8) = 16 > n$，越界，停止。

下标 $3 \to 4 \to 8$ 的跳跃，本质上是在把 $i$ 二进制里当前最低位的 $1$ 向高位「进位」：$3 = 011_2 \to 4 = 100_2 \to 8 = 1000_2$，每次进位都会让末尾多出一串 $0$，所以同样最多执行 $O(\log n)$ 次。容易验证，这些节点恰好是所有覆盖位置 $i$ 的 `tree` 节点：任何管到 $a[i]$ 的区间，其右端点都是通过不断给更小的位置加 `lowbit` 得到的，因此不会漏、也不会多改。

## 2. 树状数组的基本操作

下面所有的 `tree` 下标都从 $1$ 开始：`tree[0]` 不用，`tree[i]` 对应原数组的第 $i$ 个元素（如果输入数据是下标从 $0$ 开始的列表，记得统一 `+1`）。

### 2.1 树状数组的建立

先定义全局的 `lowbit` 辅助函数，再给出 `BinaryIndexedTree` 类的初始化与建树代码：

```python
def lowbit(x):
    """返回 x 的二进制表示中最低位的 1 所对应的值。"""
    return x & (-x)


class BinaryIndexedTree:
    def __init__(self, n):
        self.n = n
        self.tree = [0] * (n + 1)     # 下标 0 不用，用到 1..n

    def build(self, nums):
        """用长度不超过 n 的列表 nums 原地建立树状数组，O(n)。"""
        for i, val in enumerate(nums, start=1):
            self.tree[i] = val
        # 自左向右把每个节点的值累加到它的「父节点」上
        for i in range(1, self.n + 1):
            j = i + lowbit(i)
            if j <= self.n:
                self.tree[j] += self.tree[i]
```

`build` 的做法是：先把 `tree[i]` 直接设成 $a[i]$，再从左到右让每个 `i` 把自己当前的区间和加到 `i + lowbit(i)` 上去。由于父节点下标一定大于子节点下标，等循环到父节点时它已经收齐了自己负责区间内所有「直接子段」的和，最终恰好等于该区间的总和。整个建树过程每个位置只被处理常数次，复杂度为 $O(n)$。

当然，也可以偷懒用 $n$ 次单点更新来建树（每次 $O(\log n)$，总共 $O(n \log n)$），写法更简单：

```python
bit = BinaryIndexedTree(n)
for i, val in enumerate(nums, start=1):
    bit.add(i, val)
```

数据量大时推荐前面的 $O(n)$ 写法。

### 2.2 树状数组的修改

```python
def add(self, i, delta):
    """单点修改：把原数组的第 i 个元素（1-indexed）加上 delta。"""
    while i <= self.n:
        self.tree[i] += delta      # 所有管到位置 i 的 tree 节点都要加上 delta
        i += lowbit(i)             # 跳到下一个管到 i 的「父节点」
```

`delta` 可以为负数，所以「减去一个数」也调用同一个方法。一次 `add` 下标不断加上 `lowbit(i)` 向上跳，最多 $O(\log n)$ 步。

注意这里修改的是**增量**：`add(i, delta)` 的效果是 $a[i] \mathrel{+}= delta$，而不是「把 $a[i]$ 赋值成 delta」。如果题目要求改成某个新值 `val`，需要先知道旧值，再 `add(i, val - old)`。

### 2.3 树状数组的求和

```python
def prefix_sum(self, i):
    """查询前缀和：返回 a[1] + a[2] + ... + a[i]。"""
    res = 0
    while i > 0:
        res += self.tree[i]
        i -= lowbit(i)             # 去掉二进制最低位的 1，继续拆剩下的前缀
    return res

def range_sum(self, left, right):
    """查询区间和：返回 a[left] + ... + a[right]（1-indexed，闭区间）。"""
    return self.prefix_sum(right) - self.prefix_sum(left - 1)
```

前缀和最多 $O(\log n)$ 步，区间和 $= S(right) - S(left - 1)$，也是 $O(\log n)$。到这里，一个支持「单点加 + 区间求和」的树状数组已经完整了——整份代码只有初始化、建树、修改、前缀和、区间和这几个短方法。

## 3. 树状数组的应用

### 3.1 单点更新 + 区间求值

这是树状数组最基本的应用，可以高效地：

1. 修改某个位置的值（加上一个增量）；
2. 查询任意区间的和。

时间复杂度：

- 单点更新：$O(\log n)$；
- 区间查询：$O(\log n)$（分别调用两次前缀和查询）；
- 建树：$O(n)$（线性建树）。

完整使用示例如下：

```python
arr = [1, 2, 3, 4, 5]
n = len(arr)

bit = BinaryIndexedTree(n)
bit.build(arr)              # tree = [0, 1, 3, 3, 10, 5]

bit.add(3, 2)               # 把第 3 个元素加 2：数组变成 [1, 2, 5, 4, 5]
print(bit.range_sum(2, 4))  # 2 + 5 + 4 = 11
print(bit.prefix_sum(5))    # 1 + 2 + 5 + 4 + 5 = 17
```

执行 `add(3, 2)` 后，`tree[3]`、`tree[4]`、`tree[8]`（不存在，越界停止）依次加 $2$，所以 `tree` 变为 `[0, 1, 3, 5, 12, 5]`；`range_sum(2, 4) = prefix_sum(4) - prefix_sum(1) = 12 - 1 = 11`。

### 3.2 区间更新 + 单点求值

利用差分数组的思想，可以让树状数组支持「区间更新、单点查询」：

1. 区间更新：将区间 $[l, r]$ 的所有值加上 $val$；
2. 单点查询：查询某个位置的值。

设差分数组 $d[1] = a[1]$，$d[i] = a[i] - a[i-1]$（$i \ge 2$）。那么：

- 给 $[l, r]$ 每个元素加上 $val$，只会改变两个差分值：$d[l] \mathrel{+}= val$，$d[r+1] \mathrel{-}= val$（若 $r + 1 \le n$）；
- 而某个位置的值 $a[i] = d[1] + d[2] + \dots + d[i]$，恰好是差分数组的前缀和。

于是只需要在差分数组上建树状数组：区间更新变成两次单点 `add`，单点查询变成一次 `prefix_sum`，复杂度都是 $O(\log n)$。

```python
class RangeUpdatePointQueryBIT:
    """区间加 + 单点查询：对差分数组维护树状数组。下标均从 1 开始。"""

    def __init__(self, n):
        self.n = n
        self.tree = [0] * (n + 2)      # 多开 1 位，方便处理 r + 1 == n + 1

    def _add(self, i, delta):
        while i <= self.n + 1:
            self.tree[i] += delta
            i += lowbit(i)

    def range_add(self, l, r, delta):
        """把区间 [l, r] 的每个元素加上 delta。"""
        self._add(l, delta)            # d[l] += delta
        self._add(r + 1, -delta)       # d[r + 1] -= delta（越界也无妨，多开了一位）

    def point_query(self, i):
        """返回位置 i 当前的值 a[i] = 差分数组的前缀和。"""
        res = 0
        while i > 0:
            res += self.tree[i]
            i -= lowbit(i)
        return res


bit = RangeUpdatePointQueryBIT(5)   # 一开始数组为 [0, 0, 0, 0, 0]
bit.range_add(2, 4, 3)              # 数组变成 [0, 3, 3, 3, 0]
print(bit.point_query(3))           # 3
print(bit.point_query(5))           # 0
```

这里「区间加」和「单点查」成对出现时只需要一棵树；如果还需要**区间求和**，单靠差分数组不够，要再用一棵树状数组，见 3.4 节。

### 3.3 求逆序对数

逆序对是这样一个经典问题：给定数组 $a$，数出有多少对 $(i, j)$ 满足 $i < j$ 且 $a[i] > a[j]$。朴素两两比较是 $O(n^2)$，用树状数组可以做到 $O(n \log n)$：

1. 对数组做离散化处理：把每个值映射成 $1 \dots m$ 的排名（重复值映射到同一排名）；
2. 从右向左遍历数组。树状数组维护的是「右侧已经扫过的元素中，每个排名出现了多少次」；
3. 遍历到当前元素 $x$（排名为 $r$）时，右侧严格比它小的元素个数就是「右侧已出现元素中排名在 $1 \dots r-1$ 之间的个数」，即 `prefix_sum(r - 1)`，把它累加进答案；
4. 然后把当前元素的排名插入树状数组：`add(r, 1)`。

每个逆序对恰好由它左边的那个元素在扫描到它时被统计一次，因此这样数出来不重不漏。时间复杂度 $O(n \log n)$（离散化排序 $O(n \log n)$，$n$ 次查询与更新各 $O(\log n)$），空间 $O(n)$。

具体实现：

```python
def count_inversions(arr):
    """返回 arr 中的逆序对个数（i < j 且 arr[i] > arr[j]）。"""
    if not arr:
        return 0

    sorted_vals = sorted(set(arr))                # 离散化：去重排序
    rank = {v: i + 1 for i, v in enumerate(sorted_vals)}
    bit = BinaryIndexedTree(len(sorted_vals))

    count = 0
    for x in reversed(arr):                       # 从右往左扫描
        r = rank[x]
        count += bit.prefix_sum(r - 1)            # 右侧严格小于 x 的元素个数
        bit.add(r, 1)                             # 把 x 的出现次数加入树状数组

    return count


print(count_inversions([5, 2, 6, 1, 3]))          # 6
```

数组 $[5, 2, 6, 1, 3]$ 中的 $6$ 个逆序对分别是 $(5,2)$、$(5,1)$、$(5,3)$、$(2,1)$、$(6,1)$、$(6,3)$。注意重复元素不算逆序对（要求严格大于），所以查询的是 `rank - 1` 而不是 `rank`。

### 3.4 扩展：区间加 + 区间求和（两个树状数组）

如果既要做「区间加」，又要做「区间求和」，可以用**两个树状数组**来维护差分。推导如下：

设差分数组 $d[i] = a[i] - a[i-1]$，那么前缀和

$$
\sum_{i=1}^{x} a[i] = \sum_{i=1}^{x} \sum_{j=1}^{i} d[j] = \sum_{j=1}^{x} d[j] \cdot (x - j + 1) = x \cdot \sum_{j=1}^{x} d[j] - \sum_{j=1}^{x} d[j] \cdot (j - 1)
$$

也就是说，只要维护好两个前缀和 $S_1(x) = \sum_{j \le x} d[j]$ 和 $S_2(x) = \sum_{j \le x} d[j] \cdot (j-1)$，那么

$$
prefix\_sum(x) = x \cdot S_1(x) - S_2(x)
$$

给区间 $[l, r]$ 加 $v$ 时，差分数组只有两处变化：$d[l] \mathrel{+}= v$、$d[r+1] \mathrel{-}= v$。对应到两棵树状数组上：

- $B_1$（维护 $d[j]$）：`add(l, v)`、`add(r + 1, -v)`；
- $B_2$（维护 $d[j] \cdot (j-1)$）：`add(l, v * (l - 1))`、`add(r + 1, -v * r)`。

```python
class RangeAddRangeSumBIT:
    """区间加 + 区间求和：用两棵树状数组维护差分数组 d。下标从 1 开始。"""

    def __init__(self, n):
        self.n = n
        self.b1 = [0] * (n + 2)        # 维护 d[i]
        self.b2 = [0] * (n + 2)        # 维护 d[i] * (i - 1)

    def _add(self, bit, i, delta):
        while i <= self.n + 1:
            bit[i] += delta
            i += lowbit(i)

    def _sum(self, bit, i):
        res = 0
        while i > 0:
            res += bit[i]
            i -= lowbit(i)
        return res

    def _prefix(self, x):
        """返回 a[1] + ... + a[x]。"""
        return x * self._sum(self.b1, x) - self._sum(self.b2, x)

    def range_add(self, l, r, delta):
        """把区间 [l, r] 的每个元素加上 delta。"""
        self._add(self.b1, l, delta)
        self._add(self.b2, l, delta * (l - 1))
        self._add(self.b1, r + 1, -delta)
        self._add(self.b2, r + 1, -delta * r)

    def range_sum(self, l, r):
        """返回 a[l] + ... + a[r]。"""
        return self._prefix(r) - self._prefix(l - 1)


bit = RangeAddRangeSumBIT(5)           # 初始 a = [0, 0, 0, 0, 0]
bit.range_add(2, 4, 3)                 # a 变成 [0, 3, 3, 3, 0]
print(bit.range_sum(1, 5))             # 9
print(bit.range_sum(2, 4))             # 9
print(bit.range_sum(2, 2))             # 3
```

时间复杂度和前面一样：每次更新 / 查询都是 $O(\log n)$，只是常数变成了两棵树。能和 5.5 节的线段树对照看：两者能做到的事有重叠，但线段树的写法更通用，能维护最值、区间赋值、最大连续段等树状数组做不了的信息。

## 4. 树状数组与线段树对比

| 对比项 | 树状数组（BIT） | 线段树 |
| :--- | :--- | :--- |
| 代码量与常数 | 约 20 行，常数很小 | 约 100 行，常数较大 |
| 空间 | $n + 1$ | $4n$ |
| 单点修改 + 前缀和 / 区间和 | 支持，$O(\log n)$ | 支持，$O(\log n)$ |
| 区间加 + 单点查询 | 支持（差分，一棵树） | 支持（懒标） |
| 区间加 + 区间求和 | 支持（差分，两棵树） | 支持（懒标） |
| 区间最值 / 区间赋值 / 区间合并信息 | 一般不支持（$\max$ 没有逆运算，无法相减拆前缀） | 支持 |
| 动态开点 / 可持久化 | 可以，但不如线段树自然 | 动态开点、主席树等成熟套路 |

选择建议：

- 只要「单点加 + 区间和」或「区间加 + 单点查」这类**加减可逆**的需求，优先树状数组，短、快、不易写错；
- 一旦题目要维护**最大值、最小值、区间赋值、最长连续段**，或者需要合并自定义信息，直接上 5.5 / 5.6 节的线段树；
- 树状数组确实可以做「前缀最大值 + 只增不减的点更新」（用 `tree[i] = max(tree[i], val)` 直接覆盖），但**带修改的任意区间最值不能**用树状数组做，不要硬套。

## 5. 常见易错点

1. **下标从 $0$ 开始 / 用了 0 下标**：树状数组规定下标从 $1$ 开始；`lowbit(0)` 等于 $0$，如果在 `while i <= n` 里传入 $i = 0$，会陷入死循环。把输入数组第 $i$ 个元素映射到下标 $i + 1$ 即可。
2. **`lowbit` 写错**：正确的写法是 `x & (-x)`（保留最低位的 $1$ 及其后面的 $0$，即取出最低位 $1$ 的值）；`x & (x - 1)` 是「清除最低位的 $1$」，两者别混。Python 中负数按补码参与位运算，`x & -x` 对正整数是正确可用的。
3. **区间和写成 `prefix(right) - prefix(left)`**：闭区间 $[l, r]$ 的和应该是 `prefix(r) - prefix(l - 1)`，漏掉 `- 1` 会把 $a[l]$ 多减掉。
4. **把 `add` 当成赋值**：`add(i, delta)` 是「加上增量」；若要把 $a[i]$ 改成 `val`，需要先知道旧值，调用 `add(i, val - old)`。需要频繁「查询旧值」时，可以另存一份原数组，或者用「区间更新 + 单点查询」模型。
5. **差分区间加时 `r + 1` 越界**：区间 $[l, r]$ 的右端若是 $n$，`r + 1` 就会是 $n + 1$。常用的处理是数组多开一位（`tree` 长度开 `n + 2`，循环上界写到 `n + 1`），或者判断 `if r + 1 <= n` 再更新。
6. **逆序对没处理重复值 / 没离散化**：逆序对要求严格大于，查询必须是 `prefix(rank - 1)`，不能把相等值也算进去；值域很大或包含负数时必须先离散化，直接用值当下标会越界。
7. **逆序对方向搞反**：3.3 节是「从右往左扫，查询右侧严格小于当前值的个数」；如果从左往右扫，则应查询「已扫过（左侧）严格大于当前值的个数」= 已扫元素总数 $- \text{prefix}(rank)$，写成 `prefix(rank)` 就会把等于当前值和自己都算进去。
8. **线性建树循环方向写反**：`for i in range(1, n + 1): tree[i + lowbit(i)] += tree[i]` 必须**从小到大**遍历 $i$，这样父节点才能在轮到它之前收齐所有孩子的值；倒序累加会漏掉部分贡献。
9. **拿树状数组去维护最大值**：带任意修改的区间最大值、区间赋值、最大连续段等，树状数组做不了（或很难做对），应改用线段树。

## 6. 总结

- **结构**：`tree[i]` 负责原数组区间 $(i - lowbit(i), i]$ 的和，其中 $lowbit(i) = i \& (-i)$；本质是把前缀和按二进制拆分后存到了若干「段」上。
- **两个核心循环**：
  - 修改：`i += lowbit(i)` 往上跳到所有覆盖该位置的节点，$O(\log n)$；
  - 查询：`i -= lowbit(i)` 去掉最低位的 $1$，把前缀拆成若干个不重叠的段，$O(\log n)$。
- **建树**：线性建树 $O(n)$（先放原值，再让每个节点把值累加到 `i + lowbit(i)`）。
- **用途**：
  - 单点加 + 区间和：直接一棵树，$range\_sum(l, r) = prefix(r) - prefix(l - 1)$；
  - 区间加 + 单点查：对差分数组建树，$d[l] \mathrel{+}= v$、$d[r+1] \mathrel{-}= v$；
  - 逆序对：离散化后从右往左扫，$count += prefix(rank - 1)$；
  - 区间加 + 区间和：两棵树维护差分，$prefix(x) = x \cdot S_1(x) - S_2(x)$。
- **与线段树的关系**：树状数组是「为前缀和量身定做」的轻量结构，代码短、常数小；线段树是通用区间结构，能维护最值、赋值、区间合并等更复杂的信息。先判断题目要维护的信息「能不能相减」，再决定用谁。

## 练一练

### 1109. 航班预订统计

（中等）｜[力扣原题](https://leetcode.cn/problems/corporate-flight-bookings/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1100-1199/corporate-flight-bookings.md)

- **题意**：有 $n$ 个航班，编号 $1$ 到 $n$。`bookings[i] = [first_i, last_i, seats_i]` 表示从航班 `first_i` 到 `last_i`（含两端）每个航班都预订了 `seats_i` 个座位。返回长度为 $n$ 的数组，第 $k$ 项是航班 $k$ 的总预订数。
- **提示**：每条预订就是对区间 $[first_i, last_i]$ 加上 `seats_i`，最后要求每个位置的值——正好是「区间加 + 单点查询」。可以直接用差分数组做完所有区间加，最后求一次前缀和，$O(n + m)$；也可以套本篇 3.2 节的树状数组，每条预订做一次 `range_add`，最后对每个位置 `point_query`。航班编号从 $1$ 开始，正好直接当下标；注意每条预订的区间是**闭区间**，右端 `last_i` 要包含在内。

### 0315. 计算右侧小于当前元素的个数

（困难）｜[力扣原题](https://leetcode.cn/problems/count-of-smaller-numbers-after-self/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0300-0399/count-of-smaller-numbers-after-self.md)

- **题意**：给定整数数组 `nums`，返回数组 `counts`，其中 `counts[i]` 是 `nums[i]` 右侧严格小于 `nums[i]` 的元素个数。
- **提示**：把 3.3 节的逆序对统计「按位置拆开」：从右往左遍历 `nums`，树状数组维护右侧已出现元素各排名的出现次数；对当前位置 $i$，`counts[i] = prefix_sum(rank[i] - 1)`，然后把 `rank[i]` 插入树状数组。区别是逆序对只需要累加总数，而这里要把每一步的查询结果写回原下标 `counts[i]`。注意离散化只针对 `nums` 排序去重，查询必须用 `rank - 1`（相等不算严格小于）。

### 0493. 翻转对

（困难）｜[力扣原题](https://leetcode.cn/problems/reverse-pairs/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0400-0499/reverse-pairs.md)

- **题意**：给定数组 `nums`，如果 $i < j$ 且 `nums[i] > 2 * nums[j]`，则称 $(i, j)$ 为一个翻转对。返回翻转对的总数。
- **提示**：和 0315 同样从右往左扫 + 树状数组计数，只是条件从 `nums[j] < nums[i]` 变成了 `2 * nums[j] < nums[i]`。把 `nums` 排序去重得到 `sorted_vals`（下标从 1 开始编号），再构造 `doubled = [2 * v for v in sorted_vals]`：对当前 `nums[i]`，用 `k = bisect_left(doubled, nums[i])` 求出「满足 `2 * v < nums[i]` 的取值个数」，因为 `sorted_vals` 与 `doubled` 同样递增，所以这 $k$ 个值正好是排名 `1..k`，右侧满足条件的元素个数就是 `prefix_sum(k)`。全部用整数比较，避免浮点误差。也可以改用归并排序：合并两个有序半区时，对左半每个元素统计右半有多少个元素的两倍严格小于它（双指针即可），同样能算出答案。

### 0327. 区间和的个数

（困难）｜[力扣原题](https://leetcode.cn/problems/count-of-range-sum/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0300-0399/count-of-range-sum.md)

- **题意**：给你一个整数数组 `nums` 和两个整数 `lower`、`upper`，返回满足 `lower <= sum(nums[i..j]) <= upper` 的区间 `[i, j]`（$0 \le i \le j < n$）的个数。
- **提示**：先求前缀和 $P[0] = 0$、$P[k] = nums[0] + \dots + nums[k-1]$，区间和条件等价于 `lower <= P[j] - P[i] <= upper`（$i < j$），即 `P[j] - upper <= P[i] <= P[j] - lower`。从左到右遍历 $j$，用树状数组统计**之前出现过**的前缀和落在该数值区间内的个数：把所有前缀和排序去重，用 `bisect_left` / `bisect_right` 把数值区间换算成排名区间 $[lo, hi]$，答案加上 `prefix_sum(hi) - prefix_sum(lo - 1)`，再把 $P[j]$ 插入树状数组。这相当于「查询值在某个区间内的逆序对」，和 0315 一脉相承，也可以用归并排序统计。

- [树状数组题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E6%A0%91%E7%8A%B6%E6%95%B0%E7%BB%84%E9%A2%98%E7%9B%AE)

## 参考资料

- 【书籍】ACM-ICPC 程序设计系列 - 算法设计与实现 - 陈宇 吴昊 主编
- 【书籍】算法训练营 陈小玉 著
- 【博文】[聊聊树状数组 Binary Indexed Tree - halfrost](https://halfrost.com/binary_indexed_tree/)
- 【博文】[树状数组学习笔记 - AcWing](https://www.acwing.com/blog/content/80/)
