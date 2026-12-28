数组的计数排序可以按下标把元素直接写回结果数组；链表没有下标，不能随机访问，所以链表上的计数排序要分三步走：**先遍历一遍找出值域，再遍历一遍统计频次，最后按频次从小到大重建出一条新链表**。它同样是不需要比较的排序，当链表节点值是整数且数值范围不大时，时间可以做到 $O(n + k)$；但如果值域很大，或者节点还带有其他附属数据，就不太合适了。

## 1. 链表计数排序基本思想

> **计数排序（Counting Sort）基本思想**：
>
> 统计每个元素在序列中出现的次数，然后根据统计结果将元素放回正确的位置。

对于链表结构，计数排序的基本思想是：

1. **统计阶段**：遍历链表，统计每个数值出现的次数。
2. **重构阶段**：根据统计结果，按数值从小到大的顺序，重新构建一条有序链表。

和数组版一样，它用「计数数组」这个额外空间换掉了所有元素比较；和数组版不同的是，数组可以原地把元素填到结果数组里，而链表不能按下标填，只能顺着计数数组**新建节点**或者**把原节点重新串起来**。

## 2. 链表计数排序算法步骤

1. **初始化阶段**：使用 `cur` 指针遍历一遍链表，找出最大值 `list_max` 和最小值 `list_min`，计算数值范围 `size = list_max - list_min + 1`。
2. **计数统计阶段**：
   - 创建大小为 `size` 的计数数组 `counts`，初始全为 $0$；
   - 再次从头遍历链表，把每个节点值减去 `list_min` 作为下标，执行 `counts[cur.val - list_min] += 1`。
3. **重构链表阶段**：
   - 建立哑节点 `dummy_head` 作为新链表的头，使用 `cur` 指向它；
   - 从小到大遍历计数数组 `counts`；
   - 对于下标 $i$，如果 `counts[i]` 为 $c$，就连续创建 $c$ 个值为 `i + list_min` 的节点，依次接在 `cur` 后面；
   - 遍历完整个计数数组后，`dummy_head.next` 就是排序后的新链表。

以链表 $4 \to 2 \to 2 \to 1 \to \text{null}$ 为例：

- 最小值 `list_min = 1`，最大值 `list_max = 4`，值域大小 `size = 4`；
- 统计得到 `counts = [1, 2, 0, 1]`，依次表示值 $1$ 出现 $1$ 次、$2$ 出现 $2$ 次、$3$ 出现 $0$ 次、$4$ 出现 $1$ 次；
- 按计数数组重建：先接 $1$ 个值为 $1$ 的节点，再接 $2$ 个值为 $2$ 的节点，值 $3$ 跳过，最后接 $1$ 个值为 $4$ 的节点，得到 $1 \to 2 \to 2 \to 4 \to \text{null}$。

## 3. 链表计数排序代码实现

```python
class Solution:
    def countingSort(self, head: ListNode) -> ListNode:
        # 边界条件：空链表或只有一个节点，天然有序
        if not head or not head.next:
            return head

        # 步骤 1：找出链表中的最大值和最小值
        list_min = list_max = head.val
        cur = head
        while cur:
            list_min = min(list_min, cur.val)
            list_max = max(list_max, cur.val)
            cur = cur.next

        # 计算数值范围
        size = list_max - list_min + 1

        # 步骤 2：统计每个数值出现的次数
        counts = [0] * size
        cur = head
        while cur:
            counts[cur.val - list_min] += 1
            cur = cur.next

        # 步骤 3：按数值从小到大的顺序重建链表
        dummy_head = ListNode(0)
        cur = dummy_head
        for i in range(size):
            for _ in range(counts[i]):
                cur.next = ListNode(i + list_min)
                cur = cur.next

        return dummy_head.next

    def sortList(self, head: ListNode) -> ListNode:
        return self.countingSort(head)
```

几个细节：

- **为什么不用 `float('inf')` 初始化 `list_min`、`list_max`？** 直接用 `head.val` 初始化更自然，也避免了 `list_max - list_min` 一开始是浮点数的问题。
- **减去 `list_min` 是为了处理负数**：例如链表值是 $-3, -1, 2$，`list_min = -3`，映射后的下标是 $0, 2, 5$，全部落在合法范围内。
- **重建时新建了节点**：原链表从头到尾不再使用，原节点可以交给垃圾回收；如果希望复用原节点，需要先把节点按值收集起来再重连，代码会复杂一些，而且同样需要额外空间存放节点引用。
- **关于稳定性**：重建时按值分组写回，相等的值当然会连续排在一起；但节点是新建的，如果节点还带其他附属数据，这些数据会丢失，原相同值节点的相对顺序也无法保留。所以按严格定义，这种重建写法**不算稳定排序**。

## 4. 链表计数排序算法分析

设链表长度为 $n$，数值范围大小为 $k = \text{list\_max} - \text{list\_min} + 1$。

| 指标 | 复杂度 | 说明 |
|------|--------|------|
| **最佳时间复杂度** | $O(n + k)$ | 两趟遍历链表 + 遍历计数数组重建链表 |
| **最坏时间复杂度** | $O(n + k)$ | 与初始顺序无关，始终需要统计和重建 |
| **平均时间复杂度** | $O(n + k)$ | $n$ 为链表长度，$k$ 为值域大小 |
| **空间复杂度** | $O(n + k)$ | 计数数组 $O(k)$ + 新建的 $n$ 个链表节点；若复用原节点则额外空间为 $O(k)$ |
| **稳定性** | 不保留原节点顺序 | 重建时新建节点，相等值的原节点及其附属数据不会保留 |

**补充说明：**

- **$k$ 很大时不可用**：例如链表里只有 $1$ 和 $10^9$，计数数组要开 $10^9$ 个格子，内存直接爆掉。计数排序只适合值域比较小的情况。
- **链表上通常不首选计数排序**：链表不能随机访问，计数排序需要多次遍历链表，还要新建节点；如果只是要排序，链表归并排序更通用。计数排序更适合在「值是小范围整数」且对线性时间有要求的场景使用。
- **如果只对值排序并允许修改原链表节点**：可以先把每个值的节点用计数数组统计，再按值从小到大把原节点重新串起来，这样不用新建节点；但因为每个节点要按值找位置，仍然需要遍历链表，时间不变。

**适用场景**：

- 链表节点是整数，且数值范围 $k$ 与 $n$ 同量级或更小
- 需要线性时间排序，且不关心原节点及其附属数据
- 作为理解计数排序「统计 + 写回」思想的链表版本

## 5. 总结

链表计数排序通过「统计次数 + 重构链表」完成排序，在值域小且为整数的场景下接近线性时间。

- **优点**：时间复杂度 $O(n + k)$，与初始顺序无关；代码直白，不需要元素比较
- **缺点**：额外空间 $O(n + k)$，对值域敏感，不适合大值域或稀疏分布；重建节点不保留原节点数据
- **和数组版对比**：数组版能原地填回结果数组并保持稳定，链表版需要新建节点、无法保留原节点相对顺序

## 练一练

### 0148. 排序链表

（中等）｜[力扣原题](https://leetcode.cn/problems/sort-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/sort-list.md)

- **题意**：给你链表的头节点 `head`，请按升序排列并返回排序后的链表头节点。
- **提示**：本题节点值范围是 $[-10^5, 10^5]$，直接开计数数组会比较大，且题目通常要求 $O(n \log n)$、$O(1)$ 额外空间；标准做法是 2.6 的链表归并排序。

### 0021. 合并两个有序链表

（简单）｜[力扣原题](https://leetcode.cn/problems/merge-two-sorted-lists/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/merge-two-sorted-lists.md)

- **题意**：将两个升序链表合并为一个升序链表，并返回合并后的链表。
- **提示**：建哑节点，用指针反复比较两条链表的当前节点，把较小者接到结果尾部；一条走完后把另一条剩余部分整体接上。

### 0023. 合并 K 个升序链表

（困难）｜[力扣原题](https://leetcode.cn/problems/merge-k-sorted-lists/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/merge-k-sorted-lists.md)

- **题意**：给定一个链表数组，每个链表都已经按升序排列，请把所有链表合并成一个升序链表并返回。
- **提示**：用优先队列维护每条链表的当前头节点，每次弹出最小的节点接到结果后面，时间 $O(N \log k)$；也可以分治两两合并。

### 0083. 删除排序链表中的重复元素

（简单）｜[力扣原题](https://leetcode.cn/problems/remove-duplicates-from-sorted-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/remove-duplicates-from-sorted-list.md)

- **题意**：给定一个已排序链表的头节点 `head`，删除所有重复的元素，使每个元素只出现一次，返回已排序的链表。
- **提示**：因为链表已经有序，相同元素一定相邻；一次遍历，遇到 `cur.val == cur.next.val` 就删除 `cur.next`，否则 `cur` 后移。

### 0082. 删除排序链表中的重复元素 II

（中等）｜[力扣原题](https://leetcode.cn/problems/remove-duplicates-from-sorted-list-ii/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/remove-duplicates-from-sorted-list-ii.md)

- **题意**：给定一个已排序链表的头节点 `head`，删除链表中所有存在重复数字的节点，只保留原始链表中没有重复出现的数字。
- **提示**：头节点也可能被删，需要哑节点；`prev` 指向当前确定不重复的节点，发现后面有重复值时，用内层循环把这一整段相同值的节点都跳过。

- [链表排序题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E9%93%BE%E8%A1%A8%E6%8E%92%E5%BA%8F%E9%A2%98%E7%9B%AE)
