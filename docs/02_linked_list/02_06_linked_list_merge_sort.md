上一篇说过，链表排序的首选是归并排序。这一篇就把它落到代码上：链表归并同样分「分割」和「合并」两步，但每一步都用到了链表特有的技巧——用快慢指针找中点、用哑节点串起合并结果。如果只背模板不理解这两个技巧，很容易在「断开链表」和「合并收尾」上写错指针。

## 1. 链表归并算法基本思想

> **链表归并排序基本思想**：
> 
> **采用分治策略，将链表递归分割为更小的子链表，然后两两归并得到有序链表**。

链表归并排序的算法步骤如下：


1. **分割阶段**：找到链表的中间节点，将链表从中间断开，并递归进行分割。
    1. 使用快慢指针法，`fast = head.next`、`slow = head`，让 `fast` 每次移动 2 步，`slow` 移动 1 步，当 `fast` 到达链表末尾时，`slow` 即为链表的中间节点（左半部分的最后一个节点）。
       - **为什么 `fast` 从 `head.next` 出发**：这样切分出来的左半段总是「不少于右半段」，且两段都非空。以 2 个节点为例，`slow` 停在第一个节点、`fast` 在第二个节点，循环不进入，正好切成 `[节点1]` 和 `[节点2]`；如果让 `fast` 也从 `head` 出发，`slow` 会滑到第二个节点，`slow.next` 为空，切出来的右半段是空链表，递归就停不下来了。
    2. 从中间位置将链表分为左右两个子链表 `left_head` 和 `right_head`，并从中间位置断开，即 `slow.next = None`（**这一步不能漏**，否则左子链表会一直连到右子链表，递归永远到不了「只有一个节点」的终止条件）。
    3. 对左右两个子链表分别进行递归分割，直到每个子链表中只包含一个节点。
2. **归并阶段**：将递归分割后的子链表进行两两归并，完成一遍归并后每个子链表长度加倍。重复进行归并操作，直到得到完整的排序链表。
    1. 使用哑节点 `dummy_head` 构造一个头节点，并使用 `cur` 指向 `dummy_head` 用于遍历。
    2. 比较两个子链表头节点 `left` 和 `right` 的值大小。将较小的头节点加入到合并后的链表中，并向后移动该链表的头节点指针。
    3. 重复上一步操作，直到其中一个子链表为空。
    4. 将剩余非空的子链表直接连接到合并后的链表末尾。
    5. 返回哑节点的下一个节点 `dummy_head.next` 作为合并后的头节点。

> **为什么要用哑节点 `dummy_head`**：合并结果的头节点是 `left` 还是 `right`，要等第一次比较才知道。用一个占位的哑节点当「假头」，就可以统一地写 `cur.next = xxx`，不用为「结果链表为空」单独判断，代码更短也更容易写对。

## 2. 链表归并排序实现代码

```python
class Solution:
    def merge(self, left, right):
        # 归并阶段
        dummy_head = ListNode(-1)
        cur = dummy_head
        while left and right:
            if left.val <= right.val:
                cur.next = left
                left = left.next
            else:
                cur.next = right
                right = right.next
            cur = cur.next
        
        if left:
            cur.next = left
        elif right:
            cur.next = right
            
        return dummy_head.next
        
    def mergeSort(self, head: ListNode):
        # 分割阶段
        if not head or not head.next:
            return head
        
        # 快慢指针找到中间节点
        slow, fast = head, head.next
        while fast and fast.next:
            slow = slow.next 
            fast = fast.next.next 
        
        # 断开左右子链表
        left_head, right_head = head, slow.next 
        slow.next = None
        
        # 归并操作
        return self.merge(self.mergeSort(left_head), self.mergeSort(right_head))

    def sortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        return self.mergeSort(head)
```

## 3. 链表归并排序算法复杂度分析

| 指标 | 复杂度 | 说明 |
|------|--------|------|
| **最佳时间复杂度** | $O(n \log n)$ | 每次二分出约 $\log n$ 层；每层线性合并 $n$ 个节点 |
| **最坏时间复杂度** | $O(n \log n)$ | 任何输入都经历 $\log n$ 层 × 每层 $O(n)$ 合并 |
| **平均时间复杂度** | $O(n \log n)$ | 期望同上：$\log n$ 层 × 每层 $O(n)$ |
| **空间复杂度** | $O(\log n)$ | 只用了递归调用栈（约 $\log n$ 层）；合并时只改指针，**不需要**归并数组那种辅助数组；自底向上的迭代写法可降到 $O(1)$ |
| **稳定性** | 稳定 | 归并时相等元素优先取左侧，原相对顺序保留 |

## 4. 总结

链表归并排序采用分治策略，将链表递归拆分后再两两归并得到有序链表，整体效率高且稳定。

- **优点**：时间复杂度 $O(n\log n)$，稳定排序，适合大规模链表；无需随机访问，天然适配链表结构
- **缺点**：递归实现需要 $O(\log n)$ 栈空间，实现相对复杂，常数因子较高

> **进阶**：如果面试要求「空间 $O(1)$」，可以把递归换成自底向上的迭代归并：先两两合并长度为 1 的段，再合并长度为 2 的段、长度为 4 的段……每轮只用一个哑节点串起各段合并结果，不需要递归栈。
## 练一练

### 0148. 排序链表

（中等）｜[力扣原题](https://leetcode.cn/problems/sort-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/sort-list.md)

- **题意**：给你链表的头节点 `head`，请按升序排列并返回排序后的链表头节点。
- **提示**：直接套用本节模板：快慢指针找中点 → `slow.next = None` 断开 → 递归排序左右两半 → `merge` 合并。递归写法时间 $O(n \log n)$、空间 $O(\log n)$；若要求 $O(1)$ 空间，改写成自底向上的迭代版本。

### 0021. 合并两个有序链表

（简单）｜[力扣原题](https://leetcode.cn/problems/merge-two-sorted-lists/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/merge-two-sorted-lists.md)

- **题意**：将两个升序链表合并为一个升序链表，返回合并后的头节点。
- **提示**：就是本节 `merge()` 的单独考察：哑节点 + `cur` 指针，比较两链表头节点、接上较小者并后移；循环结束后把非空的那条整体接上。

### 0023. 合并 K 个升序链表

（困难）｜[力扣原题](https://leetcode.cn/problems/merge-k-sorted-lists/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/merge-k-sorted-lists.md)

- **题意**：给定一个链表数组，每个链表都已经按升序排列，将它们合并到一个升序链表中并返回。
- **提示**：两种思路：① 用优先队列（见 3.4 优先队列）存 $k$ 条链表当前的头节点，每次弹出最小值接到结果后面，时间 $O(N \log k)$；② 像归并排序一样两两合并（分治），第 1 轮合并成 $k/2$ 条、第 2 轮 $k/4$ 条……共 $\log k$ 轮，每轮遍历全部 $N$ 个节点，时间 $O(N \log k)$。

- [链表排序题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E9%93%BE%E8%A1%A8%E6%8E%92%E5%BA%8F%E9%A2%98%E7%9B%AE)