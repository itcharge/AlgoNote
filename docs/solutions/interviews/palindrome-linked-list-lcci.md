# [面试题 02.06. 回文链表](https://leetcode.cn/problems/palindrome-linked-list-lcci/)

- 标签：栈、递归、链表、双指针
- 难度：简单

## 题目链接

- [面试题 02.06. 回文链表 - 力扣](https://leetcode.cn/problems/palindrome-linked-list-lcci/)

## 题目大意

**描述**：给定一个链表的头节点 `head`。

**要求**：判断该链表是否为回文链表。

## 解题思路

### 思路 1：双指针

利用数组，将链表元素依次存入。然后再使用两个指针，一个指向数组开始位置，一个指向数组结束位置，依次判断首尾对应元素是否相等，如果都相等，则为回文链表。如果不相等，则不是回文链表。

### 思路 1：代码

```python
class Solution:
    def isPalindrome(self, head: ListNode) -> bool:
        nodes = []
        p1 = head
        while p1 != None:
            nodes.append(p1.val)
            p1 = p1.next
        return nodes == nodes[::-1]
```

### 思路 1：复杂度分析

- **时间复杂度**：$O(n)$，其中 $n$ 为链表长度；遍历链表收集值，再与反转列表比较。
- **空间复杂度**：$O(n)$，`nodes` 列表保存全部节点值。
