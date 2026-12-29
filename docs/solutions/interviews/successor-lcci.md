# [面试题 04.06. 后继者](https://leetcode.cn/problems/successor-lcci/)

- 标签：树、深度优先搜索、二叉搜索树、二叉树
- 难度：中等

## 题目链接

- [面试题 04.06. 后继者 - 力扣](https://leetcode.cn/problems/successor-lcci/)

## 题目大意

**描述**：给定一棵二叉搜索树的根节点 `root` 和其中一个节点 `p`。

**要求**：找出该节点在树中的中序后继，即按照中序遍历的顺序节点 `p` 的下一个节点。如果节点 `p` 没有对应的下一个节点，则返回 `None`。

## 解题思路

### 思路 1：递归

递归遍历，具体步骤如下：

- 如果 `root.val` 小于等于 `p.val`，则直接从 `root` 的右子树递归查找比 `p.val` 大的节点，从而找到中序后继。
- 如果 `root.val` 大于 `p.val`，则 `root` 有可能是中序后继，也有可能是 `root` 的左子树。则从 `root` 的左子树递归查找更接近（更小的）。如果查找的值为 `None`，则当前 `root` 就是中序后继，否则继续递归查找，从而找到中序后继。

### 思路 1：代码

```python
class Solution:
    def inorderSuccessor(self, root: TreeNode, p: TreeNode) -> TreeNode:
        if not p or not root:
            return None

        if root.val <= p.val:
            node = self.inorderSuccessor(root.right, p)
        else:
            node = self.inorderSuccessor(root.left, p)
            if not node:
                node = root
        return node
```

### 思路 1：复杂度分析

- **时间复杂度**：$O(h)$，其中 $h$ 为二叉搜索树的高度；沿着一条从根到叶的路径递归查找。
- **空间复杂度**：$O(h)$，递归栈深度为树的高度 $h$。
