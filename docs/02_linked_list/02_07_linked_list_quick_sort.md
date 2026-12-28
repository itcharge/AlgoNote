数组快速排序靠左右两个指针从两端往中间夹，但链表不能随机访问、也不能从后往前走，所以链表上的快速排序换成了「**单向前进的双指针分区**」：选一个基准值 `pivot`，用一次遍历把所有小于 `pivot` 的节点换到前面去，大于等于基准值的节点留在后面，再递归排序左右两段。思路和数组快排完全一样，只是分区的实现方式不同；平均时间 $O(n \log n)$，但最坏会退化成 $O(n^2)$，并且不稳定。

## 1. 链表快速排序基本思想

> **链表快速排序基本思想**：
>
> 通过选择基准值（pivot）将链表分割为两部分，使得左部分所有节点的值都小于基准值，右部分所有节点的值都大于等于基准值，然后递归地对左右两部分进行排序，最终实现整个链表的有序排列。

和数组快排一样，链表快排也是**分治**：

1. **选基准**：在待排序区间 $[left, right)$ 中选一个基准值 `pivot`（下面的代码固定选区间第一个节点的值）。
2. **分区**：遍历区间，把**小于** `pivot` 的节点都换到区间前部，把**大于等于** `pivot` 的节点留在后部；最后把 `pivot` 换到分界点上。这一步结束后，`pivot` 就在它最终应该在的位置上。
3. **递归**：对 `pivot` 左边的区间和右边的区间分别重复上述过程。
4. **终止**：区间长度为 $0$ 或 $1$ 时，不需要排序，直接返回。

注意这里说的是「换到前面/留在后面」，而不是真的把链表拆成两条新链表：下面的代码是**在原链表上交换节点值**完成分区的。如果题目禁止修改节点值，才需要改成拆链再拼接的写法。

## 2. 链表快速排序算法步骤

假设当前要排序的区间是 $[left, right)$，其中 `right` 是右边界节点（不包含在区间内，递归最外层时 `right = None`）。

1. **边界判断**：如果 `left == right`（空区间）或 `left.next == right`（只有一个节点），直接返回。
2. **初始化**：令 `pivot = left.val`；`node_i = left` 用来标记「小于 pivot 的区间的最后一个节点」；`node_j = left.next` 用来从头扫描整个区间。
3. **扫描分区**：`node_j` 一路走到 `right`，对每个节点：
   - 若 `node_j.val < pivot`：先把 `node_i` 向后移一位，然后交换 `node_i.val` 和 `node_j.val`；
   - 否则不动，`node_j` 继续往后。
4. **放回基准**：扫描结束后，交换 `left.val` 和 `node_i.val`。此时 `left` 到 `node_i` 之前的节点都小于 `pivot`，`node_i` 就是基准节点的最终位置。
5. **递归**：令 `pi = node_i`，递归排序左区间 `[left, pi)` 和右区间 `[pi.next, right)`。

**分区过程的不变量**（理解代码的关键）：扫描过程中始终满足——

- `(left, node_i]` 里的节点值都**小于** `pivot`；
- `(node_i, node_j)` 里的节点值都**大于等于** `pivot`；
- `node_j` 及其后面是还没看过的节点。

每次遇到一个小于 `pivot` 的节点，就让 `node_i` 前进一格（指向第一个不小于 `pivot` 的位置），把它和 `node_j` 交换，于是「小于区」扩大一格，「大于等于区」保持不变。

以链表 $4 \to 2 \to 1 \to 3 \to \text{null}$、`right = None` 为例：

```text
pivot = 4，node_i 指向 4，node_j 指向 2

node_j = 2 < 4：node_i 移到 2，交换 2 和 2 → 4 → 2 → 1 → 3
node_j = 1 < 4：node_i 移到 1，交换 1 和 1 → 4 → 2 → 1 → 3
node_j = 3 < 4：node_i 移到 3，交换 3 和 3 → 4 → 2 → 1 → 3

扫描结束，node_i 指向末尾的 3；交换 left(4) 和 node_i(3)
→ 3 → 2 → 1 → 4，pivot = 4 落到最终位置

再递归排序左边的 [3, 2, 1]，最终得到 1 → 2 → 3 → 4
```

## 3. 链表快速排序实现代码

```python
class Solution:
    def partition(self, left: ListNode, right: ListNode):
        """
        在区间 [left, right) 内原地分区，返回基准节点的最终位置
        left: 左边界节点（包含）
        right: 右边界节点（不包含）
        """
        # 选择区间第一个节点的值作为基准
        pivot = left.val

        # node_i: 小于基准值的最后一个节点
        # node_j: 扫描指针
        node_i, node_j = left, left.next

        while node_j != right:
            if node_j.val < pivot:
                # 小于区扩大一位，把当前节点换到小于区末尾
                node_i = node_i.next
                node_i.val, node_j.val = node_j.val, node_i.val
            node_j = node_j.next

        # 把基准值换到分界点上：node_i 处即为基准的最终位置
        node_i.val, left.val = left.val, node_i.val
        return node_i

    def quickSort(self, left: ListNode, right: ListNode):
        """
        对区间 [left, right) 进行快速排序
        """
        # 区间为空或只有一个节点，不需要排序
        if left == right or left.next == right:
            return

        # 分区，得到基准节点的最终位置
        pi = self.partition(left, right)

        # 递归排序左半部分 [left, pi) 和右半部分 [pi.next, right)
        self.quickSort(left, pi)
        self.quickSort(pi.next, right)

    def sortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if not head or not head.next:
            return head

        self.quickSort(head, None)
        return head
```

几个容易困惑的点：

- **`node_i` 不是「慢指针」**：它和 `node_j` 不是快慢指针关系，而是「已确认小于区的末尾」和「当前扫描位置」的关系。两个指针都只向前走，符合单链表只能单向遍历的特点。
- **为什么最后要交换 `left` 和 `node_i`？** 扫描开始时 `left` 存放的是基准值，它被当作「小于区」的第一个位置参与了扫描；扫描结束时 `node_i` 指向的是最后一个小于基准的节点。交换后基准值到了 `node_i`，`left` 位置就变成了一个小于基准的值，整个区间恰好被分成「小于 | 基准 | 大于等于」三段。
- **`partition` 里的 `left.next == right` 判断**：当区间只有一个节点时，`node_j = left.next == right`，循环不会执行，交换 `left` 和自身也没有问题，但直接在 `quickSort` 里返回更清晰。
- **如果链表里有很多重复值？** 上面的分区把所有等于 `pivot` 的节点都划到右边，当数组全相等时会退化成每次只减少一个节点，时间 $O(n^2)$；这是「两路分区」的固有缺点，三路分区（小于 / 等于 / 大于）或改用归并排序可以避免。

## 4. 链表快速排序算法复杂度分析

| 指标 | 复杂度 | 说明 |
|------|--------|------|
| **最佳时间复杂度** | $O(n \log n)$ | 每次基准都把区间大致平分，递归约 $\log n$ 层，每层共扫描 $O(n)$ |
| **最坏时间复杂度** | $O(n^2)$ | 基准总是最小或最大值（如链表已经有序、全是重复值），每次只确定一个节点 |
| **平均时间复杂度** | $O(n \log n)$ | 期望情况下分区较均匀 |
| **空间复杂度** | 平均 $O(\log n)$，最坏 $O(n)$ | 递归调用栈深度；分区本身是原地交换，只用了常数个指针 |
| **稳定性** | 不稳定 | 分区时远距离交换节点值，可能跨过相等节点，改变它们的相对顺序 |

**补充说明：**

- **最坏情况怎么来的？** 代码固定选区间第一个节点作为 `pivot`。如果链表是 $1 \to 2 \to 3 \to 4$，第一轮 `pivot = 1`，没有节点比它小，`node_i` 停在 `left`，基准落到最左端，右区间长度为 $n - 1$；第二轮再取 $2$……一共递归 $n$ 层，每层扫描剩余所有节点，总时间为 $O(n^2)$。
- **怎么优化？** 一是随机选 `pivot`（例如随机选区间中的一个节点和 `left` 交换值），让最坏情况的发生概率极低；二是改用归并排序，链表归并排序有稳定的 $O(n \log n)$ 最坏时间和 $O(\log n)$ 栈空间，是 0148 的标准做法。

## 5. 总结

链表快速排序通过分治与就地分区实现排序，平均效率高，但极端情况下退化明显，且不稳定。

- **优点**：平均时间复杂度 $O(n \log n)$，原地交换、不需要额外数组，代码复用快排的分治框架
- **缺点**：最坏时间复杂度 $O(n^2)$，不稳定，对基准选择敏感，重复值多时也会退化
- **面试提示**：0148 排序链表的首选是**归并排序**；链表快排更多用于理解「链表上的分区」，如果面试官要求快排，记得主动说出最坏情况和随机基准的优化

## 练一练

### 0148. 排序链表

（中等）｜[力扣原题](https://leetcode.cn/problems/sort-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/sort-list.md)

- **题意**：给你链表的头节点 `head`，请按升序排列并返回排序后的链表头节点。
- **提示**：固定取头节点为 `pivot` 的链表快排在有序数据上会退化成 $O(n^2)$ 而超时；标准做法是 2.6 的链表归并排序，时间稳定 $O(n \log n)$。

### 0147. 对链表进行插入排序

（中等）｜[力扣原题](https://leetcode.cn/problems/insertion-sort-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/insertion-sort-list.md)

- **题意**：对链表进行插入排序，返回排序后的链表头节点。
- **提示**：参考 2.5：哑节点 `dummy` 维护已排序部分，遍历节点 `cur` 时找到第一个值大于 `cur` 的前驱，把 `cur` 插到它后面，时间 $O(n^2)$。

### 0021. 合并两个有序链表

（简单）｜[力扣原题](https://leetcode.cn/problems/merge-two-sorted-lists/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/merge-two-sorted-lists.md)

- **题意**：将两个升序链表合并为一个升序链表，并返回合并后的链表。
- **提示**：哑节点 + 双指针，每次把较小的节点接到结果尾部；这也是链表归并排序的合并步骤。

### 0023. 合并 K 个升序链表

（困难）｜[力扣原题](https://leetcode.cn/problems/merge-k-sorted-lists/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/merge-k-sorted-lists.md)

- **题意**：给定一个链表数组，每个链表都已经按升序排列，请把所有链表合并成一个升序链表并返回。
- **提示**：用优先队列维护每条链表的当前头节点，每次取最小的接到结果后面；或者用分治两两合并，复杂度 $O(N \log k)$。

### 0083. 删除排序链表中的重复元素

（简单）｜[力扣原题](https://leetcode.cn/problems/remove-duplicates-from-sorted-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/remove-duplicates-from-sorted-list.md)

- **题意**：给定一个已排序链表的头节点 `head`，删除所有重复的元素，使每个元素只出现一次，返回已排序的链表。
- **提示**：一次遍历，若 `cur.val == cur.next.val` 就令 `cur.next = cur.next.next` 跳过重复节点，否则 `cur = cur.next`。

- [链表排序题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E9%93%BE%E8%A1%A8%E6%8E%92%E5%BA%8F%E9%A2%98%E7%9B%AE)
