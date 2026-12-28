链表做桶排序，和数组版的思路完全一样：先遍历找出值域，按桶宽把节点值分到若干桶里，每个桶内部排好序，再按桶的顺序拼起来。不同的是，链表上每个桶本身也是一条链表：分配时只需把新节点接到桶链表末尾，桶内排序直接复用链表归并排序即可，不用转成数组。它适合「节点值是整数、范围不算太大且分布较均匀」的场景；如果分布很不均匀，大部分元素挤进同一个桶，桶内排序就退化成对整条链表排序。

## 1. 链表桶排序算法思想

> **桶排序基本思想**：
>
> 将数据分散到若干个有序的桶中，每个桶内再单独排序，最后按顺序合并所有桶。

在链表上实现时，桶与桶之间仍然是「区间有序、互不重叠」的：第 $i$ 个桶覆盖 $[list\_min + i \times bucket\_size,\ list\_min + (i + 1) \times bucket\_size)$ 这一段数值。只要每个桶内部有序，按桶号从小到大拼接，整体就一定有序。

## 2. 链表桶排序算法步骤

1. **确定数据范围**：遍历链表找出最大值 `list_max` 和最小值 `list_min`。
2. **计算桶数量**：按桶宽 `bucket_size`（每个桶覆盖的数值区间长度，不是桶里元素的个数）计算桶的数量 `bucket_count = (list_max - list_min) // bucket_size + 1`。
3. **分配元素到桶**：再次遍历链表，对每个节点值 `val`，计算桶号 `index = (val - list_min) // bucket_size`，把节点接到对应桶链表的末尾（**尾插**，保持原顺序，后面才能保证稳定）。
4. **桶内排序**：对每个非空桶，用链表归并排序排好序。
5. **合并结果**：按桶号从小到大，把每个桶链表依次接到结果链表后面。

以链表 $24 \to 12 \to 5 \to 18 \to 31 \to 2 \to \text{null}$、桶宽 `bucket_size = 10` 为例：

- 最小值 $2$、最大值 $31$，桶数 `(31 - 2) // 10 + 1 = 3`；
- 三个桶的区间分别是 $[2, 11]$、$[12, 21]$、$[22, 31]$；
- 分配后：桶 $0$ 有 $2, 5$，桶 $1$ 有 $12, 18$，桶 $2$ 有 $24, 31$；
- 各桶内部排好序后按桶号拼接：$2 \to 5 \to 12 \to 18 \to 24 \to 31 \to \text{null}$。

## 3. 链表桶排序代码实现

```python
class Solution:
    def append_to_bucket(self, buckets, tails, index, val):
        """把值为 val 的新节点尾插到第 index 个桶的末尾"""
        node = ListNode(val)
        if not buckets[index]:
            buckets[index] = node
        else:
            tails[index].next = node
        tails[index] = node

    def merge(self, left, right):
        """归并两个有序链表"""
        dummy_head = ListNode(0)
        cur = dummy_head

        while left and right:
            # 用 <= 保证稳定性：相等时先取左链表节点
            if left.val <= right.val:
                cur.next = left
                left = left.next
            else:
                cur.next = right
                right = right.next
            cur = cur.next

        cur.next = left if left else right
        return dummy_head.next

    def mergeSort(self, head):
        """对链表进行归并排序（也可以换成 2.6 的自底向上迭代写法）"""
        if not head or not head.next:
            return head

        # 快慢指针找到中间位置，并在中间断开
        slow, fast = head, head.next
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
        mid = slow.next
        slow.next = None

        # 递归排序左右两半，再合并
        return self.merge(self.mergeSort(head), self.mergeSort(mid))

    def bucketSort(self, head, bucket_size=10):
        if not head:
            return head

        # 第一步：找出链表中的最大值和最小值
        list_min = list_max = head.val
        cur = head
        while cur:
            list_min = min(list_min, cur.val)
            list_max = max(list_max, cur.val)
            cur = cur.next

        # 第二步：计算桶的数量，初始化桶数组和桶尾指针数组
        bucket_count = (list_max - list_min) // bucket_size + 1
        buckets = [None] * bucket_count
        tails = [None] * bucket_count

        # 第三步：把每个节点值分配到对应的桶中
        cur = head
        while cur:
            index = (cur.val - list_min) // bucket_size
            self.append_to_bucket(buckets, tails, index, cur.val)
            cur = cur.next

        # 第四步：对每个桶内部排序，并按桶号顺序合并
        dummy_head = ListNode(0)
        cur = dummy_head

        for bucket_head in buckets:
            if not bucket_head:
                continue
            sorted_bucket = self.mergeSort(bucket_head)
            # 把排好序的桶整体接到结果链表末尾
            while sorted_bucket:
                cur.next = sorted_bucket
                cur = sorted_bucket
                sorted_bucket = sorted_bucket.next

        return dummy_head.next

    def sortList(self, head):
        return self.bucketSort(head)
```

几个关键点：

- **`tail` 数组的作用**：如果像原来那样用头插法把节点塞进桶里，同一个桶内元素的顺序会被反过来，稳定性就丢了；维护每条桶链表的尾指针、改为尾插，才能保留原链表中相等元素的先后顺序。
- **为什么不直接在桶里继续分桶，而是用归并排序？** 链表归并排序就是 2.6 的内容，$O(m \log m)$ 且稳定、不需要额外数组，直接复用即可，代码也最短。
- **桶宽不是桶里元素个数**：`bucket_size = 10` 表示每个桶覆盖 $10$ 个整数值；如果链表值域是 $2 \sim 31$，3 个桶就够了。桶宽越小，桶越多，空桶也越多；桶宽越大，桶内元素越多，桶内排序越慢。
- **负数也能处理**：`cur.val - list_min` 把最小值映射到下标 $0$，其余值都非负。

## 4. 链表桶排序算法复杂度分析

设 $n$ 为链表长度，$k$ 为桶的数量，$m_i$ 为第 $i$ 个桶中的元素个数。

| 指标 | 复杂度 | 说明 |
|------|--------|------|
| **最佳时间复杂度** | $O(n + k)$ | 数据均匀分布、每个桶至多 $1$ 个元素，桶内不需要排序 |
| **最坏时间复杂度** | $O(n \log n + k)$ | 所有元素落进同一个桶，桶内归并排序为 $O(n \log n)$ |
| **平均时间复杂度** | $O(n + k)$ | 数据均匀分布且桶数与 $n$ 同量级时，每个桶元素为常数个 |
| **空间复杂度** | $O(n + k)$ | 桶数组与尾指针数组共 $O(k)$，新建了 $n$ 个节点；另有归并递归栈 $O(\log n)$ |
| **稳定性** | 稳定 | 分配时尾插保持原顺序，桶内归并排序稳定，按桶号顺序合并 |

**补充说明：**

- 平时说的「桶排序平均 $O(n)$」有一个隐含前提：**数据均匀分布，且桶数选得合适**。如果桶数很少、数据又都挤在一个桶里，桶内还需要 $O(n \log n)$ 的排序，整体并不会比直接归并排序快。
- 如果桶内改用插入排序（前面 2.5 学的链表插入排序），最坏会退化到 $O(n^2)$；这里直接用归并排序，最坏也只需 $O(n \log n)$，更稳妥。
- **工程上不会优先用链表桶排序排普通链表**：先归并排序一次就能解决，桶排序还要额外遍历两遍、维护桶数组、新建节点；只有当数据范围合适、数据量很大且要求线性近似时间时，桶排序才有优势。

**适用场景**：

- 节点值是整数，值域已知且有限
- 数据分布比较均匀
- 需要稳定排序，且可以接受 $O(n)$ 量级的额外节点空间

## 5. 总结

链表桶排序将元素按值域分配到多个桶中，分别排序后再合并。适合值域已知且分布较均匀的场景。

- **优点**：分布均匀时接近 $O(n)$；桶内复用链表归并排序，最坏 $O(n \log n)$；尾插 + 稳定归并可保持稳定性
- **缺点**：需要额外空间 $O(n + k)$，对数据分布和桶宽敏感；对普通链表排序而言，不如直接用归并排序省事

## 练一练

### 0148. 排序链表

（中等）｜[力扣原题](https://leetcode.cn/problems/sort-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/sort-list.md)

- **题意**：给你链表的头节点 `head`，请按升序排列并返回排序后的链表头节点。
- **提示**：直接套用 2.6 的链表归并排序即可，时间 $O(n \log n)$、递归栈 $O(\log n)$；本题值域较大，用桶排序反而多此一举且浪费空间。

### 0021. 合并两个有序链表

（简单）｜[力扣原题](https://leetcode.cn/problems/merge-two-sorted-lists/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/merge-two-sorted-lists.md)

- **题意**：将两个升序链表合并为一个升序链表，并返回合并后的链表。
- **提示**：就是本篇 `merge` 函数的直接调用；建哑节点，双指针比较，剩余部分整体接上。

### 0023. 合并 K 个升序链表

（困难）｜[力扣原题](https://leetcode.cn/problems/merge-k-sorted-lists/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/merge-k-sorted-lists.md)

- **题意**：给定一个链表数组，每个链表都已经按升序排列，请把所有链表合并成一个升序链表并返回。
- **提示**：用优先队列维护每条链表的当前头节点，每次取最小值接到结果末尾；也可以分治两两合并，时间复杂度 $O(N \log k)$。

### 0083. 删除排序链表中的重复元素

（简单）｜[力扣原题](https://leetcode.cn/problems/remove-duplicates-from-sorted-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/remove-duplicates-from-sorted-list.md)

- **题意**：给定一个已排序链表的头节点 `head`，删除所有重复的元素，使每个元素只出现一次，返回已排序的链表。
- **提示**：一次遍历，`cur.val == cur.next.val` 时让 `cur.next = cur.next.next` 跳过下一个节点；否则 `cur` 后移。

### 0082. 删除排序链表中的重复元素 II

（中等）｜[力扣原题](https://leetcode.cn/problems/remove-duplicates-from-sorted-list-ii/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/remove-duplicates-from-sorted-list-ii.md)

- **题意**：给定一个已排序链表的头节点 `head`，删除链表中所有存在重复数字的节点，只保留原始链表中没有重复出现的数字。
- **提示**：头节点也可能被删，用哑节点 `dummy`；`prev` 指向当前确定不重复的节点，发现后面有重复值时用内层循环跳过整段重复节点。

- [链表排序题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E9%93%BE%E8%A1%A8%E6%8E%92%E5%BA%8F%E9%A2%98%E7%9B%AE)
