链表不能像数组那样用下标随机访问，也没法从后往前遍历，所以想在链表上做「仔细挑选一个最小元素放到前面」之类的操作会比较别扭。前面在数组上学过的冒泡排序，在链表上反而很容易照搬：只要顺着 `next` 指针依次比较相邻两个节点的值，把较大的值往后「冒泡」就行了。这一篇讲的链表冒泡排序，也是后面链表归并排序、快速排序的铺垫，不过要提前说明：它时间复杂度是 $O(n^2)$，只适合教学和小数据量，做 0148 这类题会超时。

## 1. 链表冒泡排序算法思想

> **链表冒泡排序基本思想**：
>
> 通过相邻节点比较和交换，将最大值逐步「冒泡」到链表末尾。

与数组冒泡排序类似，但需要处理链表的指针操作。数组冒泡是按下标 `nums[j]`、`nums[j + 1]` 比较，链表冒泡则是用指针 `node_j` 和 `node_j.next` 比较——因为链表只能顺着 `next` 走，每一轮都必须重新从 `head` 出发。

## 2. 链表冒泡排序算法步骤

链表冒泡排序的算法步骤如下：

1. **外层循环**：控制排序轮数，每轮把当前未排序部分的最大值「冒泡」到末尾。
2. **内层循环**：从 `head` 出发，依次比较相邻的两个节点，前一个值更大就交换它们的值。
3. **尾指针收缩**：每轮结束后，最后一个节点已经是未排序部分的最大值，用 `tail` 记录它，下一轮只需比较到 `tail` 前一个节点为止。
4. **提前终止（可选优化）**：如果某一轮没有发生任何交换，说明链表已经有序，可以直接结束。

先看一个长度为 $4$ 的链表的排序过程：

```text
初始：  4 → 2 → 1 → 3 → null

第 1 轮：
  比较 4 和 2，交换：  2 → 4 → 1 → 3 → null
  比较 4 和 1，交换：  2 → 1 → 4 → 3 → null
  比较 4 和 3，交换：  2 → 1 → 3 → 4 → null
  本轮结束，最大值 4 已经固定在末尾，tail 指向 4

第 2 轮（只比较 4 之前的节点）：
  比较 2 和 1，交换：  1 → 2 → 3 → 4 → null
  比较 2 和 3，不交换
  本轮结束，tail 指向 3

第 3 轮（只比较前两个节点）：
  比较 1 和 2，不交换，本轮没有发生交换 → 提前结束
```

## 3. 链表冒泡排序实现代码

```python
class Solution:
    def bubbleSort(self, head: ListNode):
        if not head or not head.next:
            return head

        tail = None  # 尾指针，tail 及其右侧为已排序部分

        while True:
            node_j = head  # 每轮都从链表头开始比较
            swapped = False  # 本轮是否发生过交换

            # 内层循环：比较相邻节点，直到已排序部分的前一个节点
            while node_j and node_j.next != tail:
                if node_j.val > node_j.next.val:
                    # 交换相邻节点的值
                    node_j.val, node_j.next.val = node_j.next.val, node_j.val
                    swapped = True
                node_j = node_j.next

            # 本轮结束时，node_j 是未排序部分的最后一个节点
            tail = node_j

            # 一整轮都没有交换，说明已经有序，提前结束
            if not swapped:
                break

        return head

    def sortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        return self.bubbleSort(head)
```

几个容易出错的地方：

- **为什么每轮都从 `head` 重新开始？** 单链表不能往回走；而且最小值经过前面的交换后可能已经被带到链表开头，需要重新扫描才能把它继续往后「冒泡」。
- **`node_j.next != tail` 而不是 `node_j.next is not None`**：`tail` 右侧的元素已经排好序并固定在最终位置，再比较它们只会浪费时间；第一轮 `tail = None`，条件退化为 `node_j.next != None`，正好遍历到最后一个节点。
- **提前终止必须用 `swapped` 标记**：不能只靠外层 `for` 循环跑固定 $n$ 轮，否则即使链表一开始就有序，仍然要做约 $n^2 / 2$ 次比较，最佳复杂度就不是 $O(n)$ 了。
- **这里交换的是节点的 `val`，而不是节点本身**。好处是代码简单；缺点是会改动节点内部的数据，如果题目要求不能修改节点值，就要改为交换节点指针，代码会复杂不少。

## 4. 链表冒泡排序算法分析

| 指标 | 复杂度 | 说明 |
|------|--------|------|
| **最佳时间复杂度** | $O(n)$ | 链表已经有序，配合 `swapped` 提前终止，只需一趟比较 |
| **最坏时间复杂度** | $O(n^2)$ | 链表逆序，需要约 $n$ 轮、每轮比较到 `tail` 前 |
| **平均时间复杂度** | $O(n^2)$ | 一般情况下需要二重循环比较与交换 |
| **空间复杂度** | $O(1)$ | 原地排序，只使用常数个指针变量 |
| **稳定性** | 稳定 | 只有 `node_j.val > node_j.next.val` 才交换，相等节点不交换，相对顺序不变 |

**为什么链表冒泡不占优势？** 数组冒泡可以按下标直接访问 `nums[j]`、`nums[j + 1]`，链表还得沿着 `next` 指针一步步走；两者比较次数相同，但链表每次访问都多了一次指针解引用。因此链表冒泡的时间复杂度和数组冒泡一样是 $O(n^2)$，代码却更绕，面试中更常考的是链表归并排序和插入排序。

**适用场景**：

- **小规模数据**：节点数量 $< 100$
- **教学演示**：理解链表上的相邻比较和指针移动
- **特殊要求**：需要稳定排序、空间受限，且不介意 $O(n^2)$ 的时间

## 5. 总结

链表中的冒泡排序是最简单的链表排序之一，通过相邻节点比较交换实现排序。虽然实现简单，但效率较低。

- **优点**：实现简单，稳定排序，空间复杂度 $O(1)$
- **缺点**：时间复杂度 $O(n^2)$，交换次数多，链表访问还要顺着指针走
- **面试提示**：链表排序的标准答案是归并排序（见 2.6 链表归并排序），冒泡排序主要用于理解过程和对比复杂度

## 练一练

### 0148. 排序链表

（中等）｜[力扣原题](https://leetcode.cn/problems/sort-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/sort-list.md)

- **题意**：给你链表的头节点 `head`，请按升序排列并返回排序后的链表头节点。
- **提示**：链表冒泡排序会超时，仅适合用来验证思路；标准做法是 2.6 的链表归并排序（快慢指针找中点 + 递归 + 合并），进阶可以写成自底向上的迭代版本，把空间降到 $O(1)$。

### 0147. 对链表进行插入排序

（中等）｜[力扣原题](https://leetcode.cn/problems/insertion-sort-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/insertion-sort-list.md)

- **题意**：对链表进行插入排序，返回排序后的链表头节点。
- **提示**：用哑节点 `dummy` 指向已排序部分的头；遍历到节点 `cur` 时，从 `dummy` 往后找第一个值大于 `cur` 的前驱节点，把 `cur` 摘下来插到它后面。注意先保存 `cur.next` 再断链，时间 $O(n^2)$。

### 0021. 合并两个有序链表

（简单）｜[力扣原题](https://leetcode.cn/problems/merge-two-sorted-lists/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/merge-two-sorted-lists.md)

- **题意**：将两个升序链表合并为一个升序链表，并返回合并后的链表。
- **提示**：建一个哑节点，用指针 `cur` 反复比较两条链表的当前节点，把值小的挂到 `cur` 后面；某条链表走完后，把另一条剩余部分整体接上。这个过程正是链表归并排序中的 `merge`。

### 0083. 删除排序链表中的重复元素

（简单）｜[力扣原题](https://leetcode.cn/problems/remove-duplicates-from-sorted-list/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/remove-duplicates-from-sorted-list.md)

- **题意**：给定一个已排序链表的头节点 `head`，删除所有重复的元素，使每个元素只出现一次，返回已排序的链表。
- **提示**：一次遍历，若当前节点与下一个节点值相同，就让 `cur.next = cur.next.next` 跳过下一个节点；否则 `cur = cur.next`。

### 0082. 删除排序链表中的重复元素 II

（中等）｜[力扣原题](https://leetcode.cn/problems/remove-duplicates-from-sorted-list-ii/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/remove-duplicates-from-sorted-list-ii.md)

- **题意**：给定一个已排序链表的头节点 `head`，删除链表中所有存在重复数字的节点，只保留原始链表中没有重复出现的数字。
- **提示**：因为头节点也可能被删，需要哑节点 `dummy`。用 `prev` 指向当前确定不重复的节点，发现 `prev.next` 后面有重复值时，用内层循环把这一整段相同值的节点都跳过。

- [链表排序题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E9%93%BE%E8%A1%A8%E6%8E%92%E5%BA%8F%E9%A2%98%E7%9B%AE)
