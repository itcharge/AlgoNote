# [0938. 二叉搜索树的范围和](https://leetcode.cn/problems/range-sum-of-bst/)

- 标签：树、深度优先搜索、二叉搜索树、二叉树
- 难度：简单

## 题目链接

- [0938. 二叉搜索树的范围和 - 力扣](https://leetcode.cn/problems/range-sum-of-bst/)

## 题目大意

**描述**：给定一个二叉搜索树，和一个范围 [low, high]。求范围 [low, high] 之间所有节点的值的和。

## 解题思路

### 思路 1：深度优先搜索

二叉搜索树的定义：

- 如果左子树不为空，则左子树上所有节点值均小于它的根节点值；
- 如果右子树不为空，则右子树上所有节点值均大于它的根节点值；
- 任意节点的左、右子树也分别为二叉搜索树。

这道题求解 [low, high] 之间所有节点的值的和，需要递归求解。

- 当前节点为 None 时返回 0；
- 当前节点值 val > high 时，则返回左子树之和；
- 当前节点值 val < low 时，则返回右子树之和；
- 当前节点 val <= high，且 val >= low 时，则返回当前节点值 + 左子树之和 + 右子树之和。

### 思路 1：代码

```python
class Solution:
    def rangeSumBST(self, root: TreeNode, low: int, high: int) -> int:
        if not root:
            return 0
        if root.val > high:
            return self.rangeSumBST(root.left, low, high)
        if root.val < low:
            return self.rangeSumBST(root.right, low, high)
        return root.val + self.rangeSumBST(root.left, low, high) + self.rangeSumBST(root.right, low, high)
```

### 思路 1：复杂度分析

- **时间复杂度**：$O(n)$ 最坏，其中 $n$ 为二叉搜索树的节点数，每个节点最多访问一次（利用 BST 性质剪枝）。
- **空间复杂度**：$O(h)$，递归栈深度为树的高度 $h$（最坏为 $n$）。
