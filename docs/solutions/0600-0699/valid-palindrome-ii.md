# [0680. 验证回文串 II](https://leetcode.cn/problems/valid-palindrome-ii/)

- 标签：贪心、双指针、字符串
- 难度：简单

## 题目链接

- [0680. 验证回文串 II - 力扣](https://leetcode.cn/problems/valid-palindrome-ii/)

## 题目大意

**描述**：给定一个非空字符串 `s`。

**要求**：判断如果最多从字符串中删除一个字符能否得到一个回文字符串。

## 解题思路

### 思路 1：双指针

题目要求在最多删除一个字符的情况下是否能得到一个回文字符串。最直接的思路是遍历各个字符，判断将该字符删除之后，剩余字符串是否是回文串。但是这种思路的时间复杂度是 $O(n^2)$，解答的话会超时。

我们可以通过双指针 + 贪心算法来减少时间复杂度。具体做法如下：

- 使用两个指针变量 `left`、`right` 分别指向字符串的开始和结束位置。

- 判断 `s[left]` 是否等于 `s[right]`。
  - 如果等于，则 `left` 右移、`right`左移。
  - 如果不等于，则判断 `s[left: right - 1]` 或 `s[left + 1, right]` 是为回文串。
    - 如果是则返回 `True`。
    - 如果不是则返回 `False`，然后继续判断。
- 如果 `right >= left`，则说明字符串 `s` 本身就是回文串，返回 `True`。

### 思路 1：代码

```python
class Solution:
    def checkPalindrome(self, s: str, left: int, right: int):
        i, j = left, right
        while i < j:
            if s[i] != s[j]:
                return False
            i += 1
            j -= 1
        return True

    def validPalindrome(self, s: str) -> bool:
        left, right = 0, len(s) - 1
        while left < right:
            if s[left] == s[right]:
                left += 1
                right -= 1
            else:
                return self.checkPalindrome(s, left + 1, right) or self.checkPalindrome(s, left, right - 1)
        return True
```

### 思路 1：复杂度分析

- **时间复杂度**：$O(n)$，其中 $n$ 为字符串长度；双指针扫描一遍，遇到不匹配时最多再检查两个子串各一遍。
- **空间复杂度**：$O(1)$，只使用常数个变量。
