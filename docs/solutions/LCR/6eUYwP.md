# [LCR 050. 路径总和 III](https://leetcode.cn/problems/6eUYwP/)

- 标签：树、深度优先搜索、二叉树
- 难度：中等

## 题目链接

- [LCR 050. 路径总和 III - 力扣](https://leetcode.cn/problems/6eUYwP/)

## 题目大意

**描述**：给定一棵二叉树的根节点 `root`，和一个整数 `targetSum`。

**要求**：求出该二叉树里节点值之和等于 `targetSum` 的路径的数目。

- 路径：不需要从根节点开始，也不需要在叶子节点结束，但是路径方向必须是向下的（只能从父节点到子节点）。

## 解题思路

### 思路 1：前缀和

### 思路 1：代码

```python
class Solution:
    prefixsum_count = dict()
    def dfs(self, root, prefixsum_count, target_sum, cur_sum):
        if not root:
            return 0
        res = 0
        cur_sum += root.val
        res += prefixsum_count.get(cur_sum - target_sum, 0)
        prefixsum_count[cur_sum] = prefixsum_count.get(cur_sum, 0) + 1

        res += self.dfs(root.left, prefixsum_count, target_sum, cur_sum)
        res += self.dfs(root.right, prefixsum_count, target_sum, cur_sum)

        prefixsum_count[cur_sum] -= 1
        return res

    def pathSum(self, root: TreeNode, targetSum: int) -> int:
        if not root:
            return 0
        prefixsum_count = dict()
        prefixsum_count[0] = 1
        return self.dfs(root, prefixsum_count, targetSum, 0)
```

### 思路 1：复杂度分析

- **时间复杂度**：$O(n)$，其中 $n$ 为二叉树的节点数；先序遍历每个节点一次，哈希表查询与更新均为 $O(1)$ 均摊。
- **空间复杂度**：$O(n)$，哈希表最多保存 $n$ 个前缀和，递归栈最坏为 $n$。
