# [0258. 各位相加](https://leetcode.cn/problems/add-digits/)

- 标签：数学、数论、模拟
- 难度：简单

## 题目链接

- [0258. 各位相加 - 力扣](https://leetcode.cn/problems/add-digits/)

## 题目大意

**描述**：给定一个非负整数  num，反复将各个位上的数字相加，直到结果为一位数。

## 解题思路

### 思路 1：数学

根据题意，循环模拟累加即可。

### 思路 1：代码

```python
class Solution:
    def addDigits(self, num: int) -> int:
        while num >= 10:
            cur = 0
            while num:
                cur += num % 10
                num //= 10
            num = cur
        return num
```

### 思路 1：复杂度分析

- **时间复杂度**：$O(\log n)$，其中 $n$ 为输入整数；每轮按位求和后数位位数下降，总循环次数为 $O(\log n)$。
- **空间复杂度**：$O(1)$，只使用常数个变量。
