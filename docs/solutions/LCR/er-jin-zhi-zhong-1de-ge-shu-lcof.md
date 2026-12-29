# [LCR 133. 位 1 的个数](https://leetcode.cn/problems/er-jin-zhi-zhong-1de-ge-shu-lcof/)

- 标签：位运算
- 难度：简单

## 题目链接

- [LCR 133. 位 1 的个数 - 力扣](https://leetcode.cn/problems/er-jin-zhi-zhong-1de-ge-shu-lcof/)

## 题目大意

**描述**：给定一个无符号整数 `n`。

**要求**：统计其对应二进制表达式中 `1` 的个数。

## 解题思路

### 思路 1：循环按位计算

对整数 n 的每一位进行按位与运算，并统计结果。

### 思路 2：改进位运算

利用 $n \text{ \& } (n-1)$ 。这个运算刚好可以将 n 的二进制中最低位的 $1$ 变为 $0$。 比如 $n = 6$ 时，$6 = (110)_2$，$6 - 1 = (101)_2$，$(110)_2 \text{ \& } (101)_2 = (100)_2$ 。

利用这个位运算，不断的将 $n$ 中最低位的 $1$ 变为 $0$，直到 $n$ 变为 $0$ 即可，其变换次数就是我们要求的结果。

### 思路 1：代码

```python
class Solution:
    def hammingWeight(self, n: int) -> int:
        ans = 0
        while n:
            ans += (n & 1)
            n = n >> 1
        return ans
```

### 思路 1：复杂度分析

- **时间复杂度**：$O(32)$，其中 32 为整数的二进制位数，逐位右移统计 1 的个数（也可视为 $O(1)$）。
- **空间复杂度**：$O(1)$，只使用常数个变量。

### 思路 2：代码

```python
class Solution:
    def hammingWeight(self, n: int) -> int:
        ans = 0
        while n:
            n &= n-1
            ans += 1
        return ans
```

### 思路 2：复杂度分析

- **时间复杂度**：$O(k)$，其中 $k$ 为 $n$ 的二进制表示中 1 的个数；每轮 `n & (n - 1)` 消去最低位的 1。
- **空间复杂度**：$O(1)$，只使用常数个变量。
