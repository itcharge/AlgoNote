数组的插入排序需要把元素一个个往后挪来腾位置；链表不需要挪，只要改几个 `next` 指针，就能把节点「摘下来」再「插进去」。这正是链表插入排序最舒服的地方：**元素不搬家，只改指针**。不过单链表不能从后往前找位置，所以每来一个待插入节点，都得从链表头开始往后找它的插入位置。和数组插入排序一样，它在「基本有序」的链表上很快，最坏则是 $O(n^2)$。

## 1. 链表插入排序算法思想

> **链表插入排序基本思想**：
>
> 将链表分为已排序部分和未排序部分，逐个将未排序部分的节点插入到已排序部分的正确位置。

和数组版本一样，链表插入排序始终保持一个**有序的已排序区间**，每次从未排序部分取第一个节点 `cur`，在已排序部分找到第一个比它大的节点，把 `cur` 插到那个节点前面。

### 1.1 关键指针

- **`dummy_head`（哑节点）**：虚拟头节点，指向真正的头节点。它的作用是让「插入到链表最前面」和「插入到中间」用同一套代码，不用单独处理头节点变化。
- **`sorted_tail`**：已排序部分的最后一个节点。它既是已排序部分和未排序部分的分界线，也是下一轮 `cur` 的来源。
- **`cur`**：当前待插入的节点，初始为 `head.next`（因为第一个节点 `head` 天然是一个长度为 $1$ 的有序区间）。
- **`prev`**：插入时用来在已排序部分中寻找位置，最终停在「第一个值大于 `cur.val` 的节点」的前一个节点。

## 2. 链表插入排序算法步骤

1. **初始化**：创建 `dummy_head` 指向 `head`，令 `sorted_tail = head`、`cur = head.next`。
2. **逐个处理未排序节点**，直到 `cur` 为空：
   - **情况一：`cur.val >= sorted_tail.val`**。说明 `cur` 比已排序部分所有节点都大，它就在正确的位置上，直接令 `sorted_tail = cur`，把已排序部分向后扩展一位。
   - **情况二：`cur.val < sorted_tail.val`**。说明 `cur` 应该插入到已排序部分的中间：
     1. 令 `prev = dummy_head`，从已排序部分的头部开始找；
     2. 当 `prev.next.val <= cur.val` 时，`prev` 继续向后移动（注意是 `<=`，相等时也继续走，这样 `cur` 会插在相等节点的后面，保证稳定）；
     3. 循环结束时 `prev.next` 是第一个大于 `cur` 的节点，把 `cur` 插到 `prev` 后面。
3. **移动到下一个待插入节点**：`cur = sorted_tail.next`，重复步骤 2。
4. **结束**：返回 `dummy_head.next`。

以链表 $4 \to 2 \to 1 \to 3 \to \text{null}$ 为例：

```text
初始：已排序 [4]，cur = 2

处理 2：2 < 4，从 dummy 往后找，4 > 2，插到 4 前面
        → 2 → 4 → 1 → 3 → null，已排序 [2, 4]，cur = 1

处理 1：1 < 4，从 dummy 往后找，2 > 1，插到 2 前面
        → 1 → 2 → 4 → 3 → null，已排序 [1, 2, 4]，cur = 3

处理 3：3 < 4，从 dummy 往后找，1 ≤ 3、2 ≤ 3，4 > 3，插到 4 前面
        → 1 → 2 → 3 → 4 → null，cur 为空，排序完成
```

## 3. 链表插入排序实现代码

```python
class Solution:
    def insertionSort(self, head: ListNode):
        if not head or not head.next:
            return head

        # 创建哑节点，简化「插入到最前面」的边界处理
        dummy_head = ListNode(-1)
        dummy_head.next = head

        # sorted_tail: 已排序部分的尾节点
        # cur: 当前待插入的节点
        sorted_tail = head
        cur = head.next

        while cur:
            if sorted_tail.val <= cur.val:
                # cur 已经在正确位置，把已排序部分扩展一位
                sorted_tail = sorted_tail.next
            else:
                # 在已排序部分中寻找 cur 的插入位置
                prev = dummy_head
                while prev.next.val <= cur.val:
                    prev = prev.next

                # 把 cur 从原位置摘下来，插到 prev 后面
                sorted_tail.next = cur.next  # 原位置跳过 cur
                cur.next = prev.next         # cur 指向插入位置的后一个节点
                prev.next = cur              # prev 指向 cur

            # 无论哪种情况，下一个待处理节点都是 sorted_tail.next
            cur = sorted_tail.next

        return dummy_head.next

    def sortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        return self.insertionSort(head)
```

几个最容易看晕的地方：

- **为什么 `cur = sorted_tail.next` 两种情况都对？**
  - 情况一（直接扩展）：`sorted_tail` 已经前移到原来的 `cur`，所以 `sorted_tail.next` 正好是下一个未处理节点；
  - 情况二（插到中间）：`sorted_tail` 没动，但它的 `next` 已经被改成原 `cur` 的 `next`，所以 `sorted_tail.next` 也是下一个未处理节点。
- **`while prev.next.val <= cur.val` 里用 `<=` 而不是 `<`**：用 `<=` 会让 `prev` 越过所有等于 `cur` 的节点，把 `cur` 插在它们后面。这样相等节点的前后顺序不会改变，排序才是**稳定**的；如果写成 `<`，相等节点会被插到前面，稳定性就被破坏了。
- **三行插入的顺序不能乱**：必须先 `sorted_tail.next = cur.next` 把 `cur` 摘出来，再改 `cur.next` 和 `prev.next`。不过因为 `prev` 一定在 `sorted_tail` 之前（`cur` 比 `sorted_tail` 小，`cur` 不可能插在 `sorted_tail` 后面），所以 `sorted_tail.next` 被改写时不会影响前面已经找好的 `prev.next`。
- **哑节点的值取 `-1` 有风险吗？** 这里的 `dummy_head` 从不参与比较（循环从 `prev.next` 开始），取什么值都可以；但为了可读性，通常取 `-1` 或 `0`，并注释它是哑节点。

## 4. 链表插入排序算法复杂度分析

| 指标 | 复杂度 | 说明 |
|------|--------|------|
| **最佳时间复杂度** | $O(n)$ | 链表已经有序，每个节点只和 `sorted_tail` 比较一次 |
| **最坏时间复杂度** | $O(n^2)$ | 链表逆序，每个节点都要从 `dummy_head` 开始扫描整个已排序部分 |
| **平均时间复杂度** | $O(n^2)$ | 平均需要扫描已排序部分的一半 |
| **空间复杂度** | $O(1)$ | 原地改指针，只使用 `dummy_head`、`sorted_tail`、`cur`、`prev` 几个指针 |
| **稳定性** | 稳定 | 查找插入位置时使用 `<=`，相等节点排在已有节点之后，相对顺序不变 |

**和数组插入排序的对比：**

| 对比项 | 数组插入排序 | 链表插入排序 |
|--------|--------------|--------------|
| 查找插入位置 | 从有序区间末尾往前找 | 只能从链表头往后找 |
| 移动/插入元素 | 需要把元素逐个后移 | 只改几个 `next` 指针 |
| 空间复杂度 | $O(1)$ | $O(1)$（不分配新节点） |
| 最佳 / 最坏时间 | $O(n)$ / $O(n^2)$ | $O(n)$ / $O(n^2)$ |
| 稳定性 | 稳定 | 稳定 |

**适用场景**：

- 链表长度较小（通常 $< 1000$）
- 链表基本有序的情况
- 需要稳定排序的场景
- 作为教学或理解插入排序、指针操作的练习（0147 题）

## 5. 总结

链表插入排序通过将未排序节点插入到已排序部分的正确位置完成排序。对近乎有序的链表表现较好，但总体效率不高。

- **优点**：实现简单，稳定排序，空间复杂度 $O(1)$，插入时不用搬移元素，只改指针
- **缺点**：平均/最坏时间复杂度为 $O(n^2)$，单链表只能从头查找插入位置，不适合大规模数据
- **面试提示**：0147 是链表插入排序的直接应用；0148 排序链表会用插入排序超时，标准答案是 2.6 的链表归并排序

## 练一练

### 0148. 排序链表

（中等）｜[力扣原题](https://leetcode.cn/problems/sort-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/sort-list.md)

- **题意**：给你链表的头节点 `head`，请按升序排列并返回排序后的链表头节点。
- **提示**：链表插入排序会超时，只适合练习指针操作；标准做法是 2.6 的链表归并排序，时间 $O(n \log n)$。

### 0147. 对链表进行插入排序

（中等）｜[力扣原题](https://leetcode.cn/problems/insertion-sort-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/insertion-sort-list.md)

- **题意**：对链表进行插入排序，返回排序后的链表头节点。
- **提示**：就是本篇的代码模板：哑节点 + `sorted_tail` + 从 `dummy` 向后找第一个值更大的节点；注意先保存/摘下 `cur` 再修改指针。

### 0021. 合并两个有序链表

（简单）｜[力扣原题](https://leetcode.cn/problems/merge-two-sorted-lists/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/merge-two-sorted-lists.md)

- **题意**：将两个升序链表合并为一个升序链表，并返回合并后的链表。
- **提示**：建一个哑节点，用 `cur` 反复把两条链表中较小的当前节点接到结果尾部；一条走完后把另一条剩下的一整段接上。

### 0023. 合并 K 个升序链表

（困难）｜[力扣原题](https://leetcode.cn/problems/merge-k-sorted-lists/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/merge-k-sorted-lists.md)

- **题意**：给定一个链表数组，每个链表都已经按升序排列，请把所有链表合并成一个升序链表并返回。
- **提示**：用优先队列维护每条链表当前的头节点，每次取最小值接到结果后面；也可以分治两两合并，把问题化成多次「合并两个有序链表」。

### 0083. 删除排序链表中的重复元素

（简单）｜[力扣原题](https://leetcode.cn/problems/remove-duplicates-from-sorted-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/remove-duplicates-from-sorted-list.md)

- **题意**：给定一个已排序链表的头节点 `head`，删除所有重复的元素，使每个元素只出现一次，返回已排序的链表。
- **提示**：一次遍历，当前节点 `cur` 与 `cur.next` 值相同时令 `cur.next = cur.next.next` 跳过；否则 `cur = cur.next`。

- [链表排序题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E9%93%BE%E8%A1%A8%E6%8E%92%E5%BA%8F%E9%A2%98%E7%9B%AE)
