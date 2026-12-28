前面学的计数排序、桶排序都受值域大小影响；基数排序则只看「位数」：把每个节点值看成一位位数字，从个位开始，每一趟按当前位上的数字把节点分到 $0 \sim 9$ 这 $10$ 个桶里，再按桶号 $0 \to 9$ 把链表串起来。每一趟都是稳定的，所以排完最高位后，低位已经排好的顺序会被保留下来。链表版基数排序有个天然优势：**分桶和收集只需要改 `next` 指针，不用新建节点，也不用搬移数据**。

## 1. 链表基数排序算法思想

> **基数排序算法思想**：
>
> 从最低位（个位）开始，按照每一位的数字将节点分配到对应的桶中，然后按顺序重新连接。

这里采用的是**最低位优先法（LSD）**：先排个位、再排十位、百位……直到最高位。每一位只有 $0 \sim 9$ 共 $10$ 种取值，所以每一趟只需要 $10$ 个桶，与数值范围大小无关。前提是每一趟分配和收集都必须保持**稳定**。

## 2. 链表基数排序算法步骤

1. **确定最大位数**：遍历链表找出节点值中的最大值 `max_val`，它的十进制位数 $d$ 就是需要处理的趟数。
2. **按位排序**：让 $i$ 从 $0$（个位）到 $d - 1$（最高位），依次处理每一位：
   1. 创建 $10$ 个桶，每个桶记录**头指针和尾指针**（初始都为 `None`）。
   2. 从头遍历当前链表：先把 `cur.next` 保存到 `nxt`，再把 `cur` 从原链表摘下来，根据 `(cur.val // (10 ** i)) % 10` 把它**尾插**到对应的桶中，最后 `cur = nxt`。
   3. 用一个哑节点把 $0 \sim 9$ 号桶按顺序串起来，得到这一趟排序后的新链表。
3. **返回结果**：处理完所有位后，`head` 就是排好序的链表。

以链表 $12 \to 5 \to 27 \to 3 \to \text{null}$ 为例：

```text
初始：12 → 5 → 27 → 3 → null

按个位（第 0 位）分桶：
  2 号桶：12
  5 号桶：5
  7 号桶：27
  3 号桶：3
按桶号收集：12 → 3 → 5 → 27 → null

按十位（第 1 位）分桶：
  0 号桶：3 → 5
  1 号桶：12
  2 号桶：27
按桶号收集：3 → 5 → 12 → 27 → null，排序完成
```

第二轮中 $3$ 和 $5$ 的十位都是 $0$，它们仍然保持上一轮「个位有序」的先后顺序（$3$ 在 $5$ 前），这就是每一趟必须稳定的原因。

## 3. 链表基数排序代码实现

```python
class Solution:
    def radixSort(self, head: ListNode):
        if not head or not head.next:
            return head

        # 1. 找出最大值，确定最大位数
        max_val = head.val
        cur = head
        while cur:
            max_val = max(max_val, cur.val)
            cur = cur.next
        digits = len(str(max_val))

        # 2. 从个位到最高位，逐位分配和收集
        for i in range(digits):
            # 每个桶记录头指针和尾指针，便于尾插
            bucket_heads = [None] * 10
            bucket_tails = [None] * 10

            # 3. 遍历链表，把每个节点摘下来放进对应桶的末尾
            cur = head
            while cur:
                nxt = cur.next  # 先保存下一个节点
                cur.next = None  # 把当前节点从原链表断开

                digit = (cur.val // (10 ** i)) % 10
                if bucket_heads[digit] is None:
                    bucket_heads[digit] = cur
                else:
                    bucket_tails[digit].next = cur
                bucket_tails[digit] = cur

                cur = nxt

            # 4. 按 0 ~ 9 号桶的顺序把节点重新串成一条链表
            dummy_head = ListNode(0)
            tail = dummy_head
            for digit in range(10):
                if bucket_heads[digit] is not None:
                    tail.next = bucket_heads[digit]
                    tail = bucket_tails[digit]
            head = dummy_head.next

        return head

    def sortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        return self.radixSort(head)
```

几个容易出错的地方：

- **必须先保存 `nxt = cur.next` 再断链**：`cur.next = None` 之后就找不到原来的下一个节点了；这和链表反转、删除节点时的注意点一样。
- **桶一定要用尾插**：如果每个桶用头插法，同一个桶内节点的顺序会被反转，稳定性就被破坏，下一趟高位排序时低位的顺序就丢了。
- **收集时用 `dummy_head` + `tail`**：可以把所有桶统一成「接到结果链表末尾」这一个动作，不用单独处理「第一个非空桶就是新链表头」的情况。
- **负数怎么办？** 上面的代码假设节点值是非负整数；如果存在负数，可以像 1.12 那样先给所有值加一个偏移量转成非负，排完再减回去，或者把负数和非负数分开处理。
- **最大值为 0 时**：`digits = len(str(0)) = 1`，仍会执行个位一趟，结果正确；单节点或空链表已在开头直接返回。

## 4. 链表基数排序算法分析

设链表长度为 $n$，最大值的位数为 $d$，基数为 $10$。

| 指标 | 复杂度 | 说明 |
|------|--------|------|
| **最佳时间复杂度** | $O(d \times (n + 10))$ | 每一趟遍历 $n$ 个节点，再扫描 $10$ 个桶收集，共 $d$ 趟 |
| **最坏时间复杂度** | $O(d \times (n + 10))$ | 与初始顺序无关，每一趟都要处理全部节点 |
| **平均时间复杂度** | $O(d \times (n + 10))$ | 十进制下约为 $O(dn)$ |
| **空间复杂度** | $O(1)$ 额外空间 | 只用了 $10$ 个桶的头尾指针和几个临时指针，节点原地复用；不计原链表自身 |
| **稳定性** | 稳定 | 同一桶内尾插保持原顺序，按桶号顺序收集后相等节点相对次序不变 |

**补充说明：**

- **比数组版省了什么？** 数组的基数排序需要把元素复制到桶数组、再写回原数组；链表版只是把节点「摘下来、串到桶尾、再串回去」，不搬移节点值，也不需要为桶里的元素额外开数组。
- **代价是什么？** 每一趟仍然要遍历全部 $n$ 个节点；如果最大值的位数 $d$ 很大，整体时间会线性增长。不过 $d$ 通常很小（$10^9$ 以内的非负整数 $d \le 10$）。
- **和链表归并排序怎么选？** 归并排序是通用解法，最坏稳定 $O(n \log n)$；基数排序在「非负整数、位数少」时更快，但只适用于整数且有负数要额外处理。刷题最常考的还是归并排序。

**适用场景**：

- 节点值是非负整数，位数不多
- 数据量大、值域大但位数固定（如电话号码、编号）
- 要求线性时间且需要稳定排序的场景

## 5. 总结

链表基数排序按位进行「分桶 + 收集」，在位数较小、整数键的场景下效率稳定。

- **优点**：时间复杂度只与位数有关、与数值范围无关；稳定排序；节点原地复用，额外空间 $O(1)$
- **缺点**：只能处理整数（或可拆分成位的键），负数需要额外处理；每趟都要完整遍历链表
- **记忆要点**：从低位到高位、每趟尾插、按 $0 \to 9$ 收集，三步都为了「稳定」

## 练一练

### 0148. 排序链表

（中等）｜[力扣原题](https://leetcode.cn/problems/sort-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/sort-list.md)

- **题意**：给你链表的头节点 `head`，请按升序排列并返回排序后的链表头节点。
- **提示**：本题节点值含负数且范围达 $[-10^5, 10^5]$，基数排序要先处理负号，代码更繁琐；标准做法是 2.6 的链表归并排序。

### 0147. 对链表进行插入排序

（中等）｜[力扣原题](https://leetcode.cn/problems/insertion-sort-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/insertion-sort-list.md)

- **题意**：对链表进行插入排序，返回排序后的链表头节点。
- **提示**：参考 2.5：哑节点 `dummy` 维护已排序部分，每个节点从 `dummy` 往后找到第一个更大的节点，插到它前面，时间 $O(n^2)$。

### 0021. 合并两个有序链表

（简单）｜[力扣原题](https://leetcode.cn/problems/merge-two-sorted-lists/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/merge-two-sorted-lists.md)

- **题意**：将两个升序链表合并为一个升序链表，并返回合并后的链表。
- **提示**：哑节点 + 双指针，把较小的节点接到结果后面；一条链表走完后把另一条整体接上。

### 0023. 合并 K 个升序链表

（困难）｜[力扣原题](https://leetcode.cn/problems/merge-k-sorted-lists/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/merge-k-sorted-lists.md)

- **题意**：给定一个链表数组，每个链表都已经按升序排列，请把所有链表合并成一个升序链表并返回。
- **提示**：用优先队列维护每条链表的当前头节点，每次取最小节点接到结果后面；或分治两两合并，时间 $O(N \log k)$。

### 0082. 删除排序链表中的重复元素 II

（中等）｜[力扣原题](https://leetcode.cn/problems/remove-duplicates-from-sorted-list-ii/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/remove-duplicates-from-sorted-list-ii.md)

- **题意**：给定一个已排序链表的头节点 `head`，删除链表中所有存在重复数字的节点，只保留原始链表中没有重复出现的数字。
- **提示**：头节点也可能被删，需要哑节点；`prev` 指向当前确定不重复的节点，发现后面有重复值时用内层循环把整段相同值跳过。

- [链表排序题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E9%93%BE%E8%A1%A8%E6%8E%92%E5%BA%8F%E9%A2%98%E7%9B%AE)
