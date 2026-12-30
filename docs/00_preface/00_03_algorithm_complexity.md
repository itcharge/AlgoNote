这一篇只讲一件事：**怎样衡量一个算法跑得快不快、占内存多不多**。你会认识大 $O$ 记号，学会估算一段代码的时间和空间开销，并读懂常见的 $O(1)$、$O(\log n)$、$O(n)$、$O(n \log n)$、$O(n^2)$、$O(2^n)$、$O(n!)$ 谁快谁慢。这是后面所有章节的「通用语言」，建议读慢一点，顺手算一遍。

## 1. 算法复杂度简介

> **算法复杂度（Algorithm complexity）**： 用来衡量算法在输入规模为 $n$ 时需要多少时间和空间资源。

这里的 **问题规模 $n$** 指算法要处理的数据量，不同算法里 $n$ 指的东西不一样：

- 排序算法：待排序元素的个数；
- 查找算法：查找范围的大小（比如数组长度、字符串长度）；
- 图论算法：顶点数或边数，看具体问题；
- 二进制相关算法：二进制的位数。

输入规模越大，计算成本一般也越大。分析算法主要看运行时间和空间占用，办法有两种：

- **事后统计**： 把不同算法写出来跑一跑，实测时间和内存再比较。
- **预先估算**： 设计阶段就按算法步骤，从理论上估出时间和空间开销。

我们更常用预先估算。事后统计费事，换个语言、换台机器结果可能差很多；预先估算不看这些外部条件，只看开销随规模 $n$ 增长的趋势。

## 2. 时间复杂度

### 2.1 时间复杂度简介

> **时间复杂度（Time Complexity）**： 衡量算法跑完要花多少时间，输入规模记为 $n$ 时通常写作 $T(n)$。

时间复杂度本质上是在统计 **基本操作** 执行了多少次：时间与基本操作次数成正比。

- **基本操作**： 在常数时间内就能做完的语句，执行时间和操作数大小无关。

比如两个小整数相加，不管数字是几花的时间都差不多，这就是基本操作；如果操作数是很大的整数，加法时间会随位数变长，那就得把「每一位的加法」当成基本操作。

看个具体的例子：

```python
def find_max(arr):
    max_val = arr[0]           # 1 次操作
    for i in range(len(arr)):  # n 次循环
        if arr[i] > max_val:   # n 次比较
            max_val = arr[i]   # 最多 n 次赋值
    return max_val             # 1 次操作
```


这段代码里，基本操作一共执行了 $1 + n + n + n + 1 = 3 \times n + 2$ 次，记作 $f(n) = 3 \times n + 2$。怎么从它得到时间复杂度？

- $n$ 足够大时，$3n$ 占大头，常数 $2$ 可以忽略；
- 我们关心的是增长趋势，系数 $3$ 也省掉；
- 所以它的时间复杂度是 $O(n)$。这里的 $O$ 是渐近符号，表示 $f(n)$ 和 $n$ 成正比。

### 2.2 渐近符号

时间复杂度通常记作 $T(n) = O(f(n))$，叫 **渐近时间复杂度（Asymptotic Time Complexity）**，描述 $n$ 趋于无穷大时运行时间的增长趋势。常用的渐近符号有三个：$O$、$\Omega$、$\Theta$，它们只盯主导项，忽略常数和低阶项。

> **渐近符号（Asymptotic Symbol）**： 一类数学符号，用来看函数（比如运行时间、空间开销）随输入规模变大的变化速度。

![三种渐近符号：f(n) 与 g(n) 的位置关系](https://qcdn.itcharge.cn/images/202109092356694.svg)

| 符号 | 一句话理解 | 数学定义 | 例子 |
| --- | --- | --- | --- |
| $O$（渐近上界） | 最多花多久，增长不会更快 | 存在正数 $c$ 和 $n_0$，当 $n \geq n_0$ 时 $T(n) \leq c \cdot f(n)$ | $3n^2 + 2n + 1$ 是 $O(n^2)$，$2n + 5$ 是 $O(n)$ |
| $\Omega$（渐近下界） | 至少花多久，增长不会更慢 | 存在正数 $c$ 和 $n_0$，当 $n \geq n_0$ 时 $T(n) \geq c \cdot f(n)$ | 同理，$n^3$ 也满足 $\Omega(n^2)$ |
| $\Theta$（渐近紧确界） | 上下界在同一量级 | 存在正数 $c_1, c_2$ 和 $n_0$，当 $n \geq n_0$ 时 $c_1 \cdot f(n) \leq T(n) \leq c_2 \cdot f(n)$ | $n \log n + n$ 是 $\Theta(n \log n)$ |

写作时，$T(n) = O(f(n))$、$T(n) = \Omega(f(n))$、$T(n) = \Theta(f(n))$ 分别表示对应的上界、下界和紧确界。

### 2.3 时间复杂度计算

$O$、$\Omega$、$\Theta$ 都能描述增长趋势，分析时通常用 $O$ 表示上界，因为实际更关心最坏情况。具体分三步：

1. **确定基本操作**： 找出执行次数最多的语句，通常是最内层循环里的核心操作。
2. **估算执行次数**： 只留最高阶项，忽略常数系数和低阶项。
3. **写成大 $O$**： 把得到的数量级写成 $O$ 的形式。

还要记住两条原则：

> **加法原则**： 多段代码顺序执行时，总复杂度取其中最大的那个。

如果 $T_1(n) = O(f_1(n))$，$T_2(n) = O(f_2(n))$，那么 $T(n) = T_1(n) + T_2(n) = O(\max(f_1(n), f_2(n)))$。

> **乘法原则**： 循环嵌套时，总复杂度等于各层复杂度的乘积。

如果 $T_1(n) = O(f_1(n))$，$T_2(n) = O(f_2(n))$，那么 $T(n) = T_1(n) \times T_2(n) = O(f_1(n) \times f_2(n))$。

![加法原则与乘法原则：顺序执行取最大，循环嵌套相乘](https://qcdn.itcharge.cn/images/fig-0-09.svg)

下面把常见复杂度一个个算过去。

#### 2.3.1 常数时间 $O(1)$

没有循环和递归，只做常数次操作：

```python
def get_first_element(arr):
    return arr[0]  # 直接返回第一个元素

def add_two_numbers(a, b):
    return a + b   # 简单的加法运算
```


两个函数都只做了常数次运算，时间复杂度是 $O(1)$。

#### 2.3.2 线性时间 $O(n)$

单层循环遍历 $n$ 个元素：

```python
def find_max(arr):
    max_val = arr[0]
    for num in arr:        # 遍历数组中的每个元素
        if num > max_val:
            max_val = num
    return max_val

def sum_array(arr):
    total = 0
    for num in arr:        # 遍历数组中的每个元素
        total += num
    return total
```


每个函数都把数组扫了一遍，所以是 $O(n)$。

#### 2.3.3 平方时间 $O(n^2)$

两层嵌套循环，每层都跑 $n$ 次：

```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):           # 外层循环
        for j in range(n - 1):   # 内层循环
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]

def find_all_pairs(arr):
    pairs = []
    for i in range(len(arr)):    # 外层循环
        for j in range(len(arr)): # 内层循环
            pairs.append((arr[i], arr[j]))
    return pairs
```


两个函数都套了两层 $n$ 次循环，操作次数是 $n^2$ 量级，记作 $O(n^2)$。

#### 2.3.4 对数时间 $O(\log n)$

每次操作都把问题规模缩小一半，比如二分查找：

```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1

def power_of_two(n):
    count = 0
    while n > 1:
        n = n // 2    # 每次除以2
        count += 1
    return count
```


每次循环规模都减半，循环次数是 $\log_2 n$，所以是 $O(\log n)$。

#### 2.3.5 线性对数时间 $O(n \log n)$

线性对数常见于排序算法：归并排序、快速排序、堆排序都是这个量级。

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])   # 递归处理左半部分
    right = merge_sort(arr[mid:])  # 递归处理右半部分
    
    return merge(left, right)      # 合并两个有序数组

def merge(left, right):
    result = []
    i = j = 0
    
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    
    result.extend(left[i:])
    result.extend(right[j:])
    return result
```


`merge_sort` 每次把数组一分为二，递归深度是 $\log_2 n$ 层，每一层合起来处理 $n$ 个元素，所以总复杂度为 $O(n \log n)$。

#### 2.3.6 指数时间 $O(2^n)$

每一步都有两种选择、递归分支成倍增长的算法，比如递归求斐波那契数、枚举所有子集：

```python
def fibonacci_recursive(n):
    if n <= 1:
        return n
    return fibonacci_recursive(n-1) + fibonacci_recursive(n-2)

def generate_subsets(arr):
    def backtrack(start, current):
        result.append(current[:])
        for i in range(start, len(arr)):
            current.append(arr[i])
            backtrack(i + 1, current)
            current.pop()
    
    result = []
    backtrack(0, [])
    return result
```


`fibonacci_recursive` 每递归一次就分成两个子问题，递归树的节点总数是 $2^n$ 量级；`generate_subsets` 里每个元素都有「选」或「不选」两种可能，子集共 $2^n$ 个。两者都是 $O(2^n)$。

#### 2.3.7 阶乘时间 $O(n!)$

要枚举所有排列或组合的算法可能是 $O(n!)$，比如求全排列、旅行商问题的暴力解法。$n$ 稍微大一点，计算量就大得没法接受。

```python
def generate_permutations(arr):
    def backtrack(start):
        if start == len(arr):
            result.append(arr[:])
            return
        
        for i in range(start, len(arr)):
            arr[start], arr[i] = arr[i], arr[start]  # 交换
            backtrack(start + 1)                     # 递归
            arr[start], arr[i] = arr[i], arr[start]  # 恢复
    
    result = []
    backtrack(0)
    return result
```


`generate_permutations` 用回溯枚举所有排列：第 1 层有 $n$ 种选择，第 2 层有 $n - 1$ 种，依此类推，一共 $n!$ 种，所以是 $O(n!)$。

#### 2.3.8 时间复杂度对比

常见时间复杂度从小到大排：$O(1)$ < $O(\log n)$ < $O(n)$ < $O(n \log n)$ < $O(n^2)$ < $O(n^3)$ < $O(2^n)$ < $O(n!)$ < $O(n^n)$。

把数据规模 $n$ 当横轴、操作次数当纵轴画出来，差距更直观：$n$ 刚变大一点，$O(n^2)$ 和 $O(2^n)$ 的曲线就冲到上面去了。

![常见复杂度增长曲线：n 变大时各时间复杂度的操作次数差距](https://qcdn.itcharge.cn/images/fig-0-03.svg)

| 时间复杂度 | 输入规模 $n=10$ | $n=100$ | $n=1000$ | 实际应用 |
|------------|---------------|-------|--------|----------|
| $O(1)$     | $1$             | $1$     | $1$      | 数组访问、哈希表查找 |
| $O(\log n)$| $3$             | $7$     | $10$     | 二分查找、平衡树操作 |
| $O(n)$     | $10$            | $100$   | $1000$   | 线性搜索、数组遍历 |
| $O(n \log n)$ | $33$        | $664$   | $9966$   | 快速排序、归并排序 |
| $O(n^2)$   | $100$           | $10000$ | $1000000$ | 冒泡排序、选择排序 |
| $O(2^n)$   | $1024$          | $1.3 \times 10^{30}$ | $1.1 \times 10^{301}$ | 递归斐波那契 |
| $O(n!)$    | $3628800$       | $9.3 \times 10^{157}$ | $4.0 \times 10^{2567}$ | 全排列 |

### 2.4 最佳、最坏、平均时间复杂度

同一段算法，输入不同表现可能差很多，通常从三个角度看：

- **最佳时间复杂度**： 最理想输入下的复杂度。
- **最坏时间复杂度**： 最差输入下的复杂度。
- **平均时间复杂度**： 随机输入下的期望复杂度。

**示例**： 在数组里找目标值

```python
def find(nums, val):
    for i in range(len(nums)):
        if nums[i] == val:
            return i
    return -1
```


- **最佳情况**： 目标值就在数组开头，$O(1)$。
- **最坏情况**： 目标值不存在，要把整个数组遍历完，$O(n)$。
- **平均情况**： 假设目标值等概率出现在每个位置，平均是 $O(n)$。

> **实际应用**： 通常拿 **最坏时间复杂度** 当衡量标准，它给出了算法在任何输入下的性能上限。只有不同情况差了好几个数量级时，才需要分开说。

## 3. 空间复杂度

### 3.1 空间复杂度简介

> **空间复杂度（Space Complexity）**： 在问题输入规模为 $n$ 时，算法占用的空间大小，记作 $S(n)$。衡量时一般只看 **算法的辅助空间**。

它也写成 $S(n) = O(f(n))$，表示空间占用随规模 $n$ 的增长趋势。这里指算法运行时 **额外** 占用的空间，输入数据本身不算。空间复杂度比时间复杂度好算，主要看两块：局部变量占的空间、递归栈占的空间。

### 3.2 空间复杂度计算

#### 3.2.1 常数空间 $O(1)$

```python
def algorithm(n):
    a = 1
    b = 2
    res = a * b + n
    return res
```


代码只用了固定数量的变量（`a`、`b`、`res`），不管 $n$ 多大占的空间都不变，所以是 $O(1)$。

#### 3.2.2 线性空间 $O(n)$

```python
def algorithm(n):
    if n <= 0:
        return 1
    return n * algorithm(n - 1)
```


函数递归调用自己，每层都要存下局部变量和返回位置，递归深度为 $n$，需要 $O(n)$ 的栈空间。

![递归调用栈：每层调用压一格，深度 n 就占 O(n) 空间](https://qcdn.itcharge.cn/images/fig-0-10.svg)

#### 3.2.3 常见空间复杂度

空间复杂度从低到高：$O(1)$ < $O(\log n)$ < $O(n)$ < $O(n^2)$ < $O(2^n)$。

## 4. 总结

**算法复杂度** 包括 **时间复杂度** 和 **空间复杂度**，用渐近符号描述算法在输入规模 $n$ 变大时消耗的资源及增长趋势。

常见时间复杂度有 $O(1)$、$O(\log n)$、$O(n)$、$O(n \log n)$、$O(n^2)$、$O(n^3)$、$O(2^n)$、$O(n!)$；常见空间复杂度有 $O(1)$、$O(\log n)$、$O(n)$、$O(n^2)$。

## 参考资料

- 【书籍】数据结构（C++ 语言版）- 邓俊辉 著
- 【书籍】算法导论 第三版（中文版）- 殷建平等 译
- 【书籍】算法艺术与信息学竞赛 - 刘汝佳、黄亮 著
- 【书籍】数据结构（C 语言版）- 严蔚敏 著
- 【书籍】趣学算法 - 陈小玉 著
- 【文章】[复杂度分析 - 数据结构与算法之美 王争](https://time.geekbang.org/column/intro/126)
- 【文章】[算法复杂度（时间复杂度+空间复杂度）](https://www.biancheng.net/algorithm/complexity.html)
- 【文章】[算法基础 - 复杂度 - OI Wiki](https://oi-wiki.org/basic/complexity/)
- 【文章】[图解算法数据结构 - 算法复杂度 - LeetBook - 力扣](https://leetcode.cn/leetbook/read/illustration-of-algorithm/r84gmi/)
