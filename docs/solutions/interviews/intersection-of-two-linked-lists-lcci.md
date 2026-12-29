# [面试题 02.07. 链表相交](https://leetcode.cn/problems/intersection-of-two-linked-lists-lcci/)

- 标签：哈希表、链表、双指针
- 难度：简单

## 题目链接

- [面试题 02.07. 链表相交 - 力扣](https://leetcode.cn/problems/intersection-of-two-linked-lists-lcci/)

## 题目大意

**描述**：给定两个链表的头节点 `headA`、`headB`。

**要求**：找出并返回两个单链表相交的起始节点。如果两个链表没有交点，返回 `None` 。

比如：链表 A 为 `[4, 1, 8, 4, 5]`，链表 B 为 `[5, 0, 1, 8, 4, 5]`。则如下图所示，两个链表相交的起始节点为 `8`，则输出结果为 `8`。

![题面图示](https://assets.leetcode.com/uploads/2018/12/13/160_example_1.png)

## 解题思路

### 思路 1：双指针

如果两个链表相交，那么从相交位置开始，到结束，必有一段等长且相同的节点。假设链表 `A` 的长度为 `m`、链表 `B` 的长度为 `n`，他们的相交序列有 `k` 个，则相交情况可以如下图所示：

![相交链表结构](https://qcdn.itcharge.cn/images/20210401113538.svg)

现在问题是如何找到 `m - k` 或者 `n - k` 的位置。

考虑将链表 `A` 的末尾拼接上链表 `B`，链表 `B` 的末尾拼接上链表 `A`。

然后使用两个指针 `pA` 、`pB`，分别从链表 `A`、链表 `B` 的头节点开始遍历，如果走到共同的节点，则返回该节点。

否则走到两个链表末尾，返回 `None`。

拼接后两条等长路线如下图所示：

![拼接后的等长路线](https://qcdn.itcharge.cn/images/20210401114100.svg)

### 思路 1：代码

```python
class Solution:
    def getIntersectionNode(self, headA: ListNode, headB: ListNode) -> ListNode:
        if headA == None or headB == None:
            return None
        pA = headA
        pB = headB
        while pA != pB :
            pA = pA.next if pA != None else headB
            pB = pB.next if pB != None else headA
        return pA
```

### 思路 1：复杂度分析

- **时间复杂度**：$O(m + n)$，其中 $m、n$ 为两个链表的长度；两个指针各遍历两条链表一次。
- **空间复杂度**：$O(1)$，只使用常数个指针变量。
