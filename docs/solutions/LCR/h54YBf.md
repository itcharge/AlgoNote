# [LCR 048. 二叉树的序列化与反序列化](https://leetcode.cn/problems/h54YBf/)

- 标签：树、深度优先搜索、广度优先搜索、设计、字符串、二叉树
- 难度：困难

## 题目链接

- [LCR 048. 二叉树的序列化与反序列化 - 力扣](https://leetcode.cn/problems/h54YBf/)

## 题目大意

**要求**：设计一个算法，来实现二叉树的序列化与反序列化。

## 解题思路

### 思路 1：前序遍历

**序列化**：按照前序递归遍历二叉树，并将根节点跟左右子树的值链接起来（中间用 `,` 隔开）。

注意：如果遇到空节点，则标记为 'None'，这样在反序列化时才能唯一确定一棵二叉树。

**反序列化**：先将字符串按 `,` 分割成数组。然后递归处理每一个元素。

- 从数组左侧取出一个元素。
    - 如果当前元素为 'None'，则返回 None。
    - 如果当前元素不为空，则新建一个二叉树节点作为根节点，保存值为当前元素值。并递归遍历左右子树，不断重复从数组中取出元素，进行判断。
    - 最后返回当前根节点。

### 思路 1：代码

```python
class Codec:

    def serialize(self, root):
        """Encodes a tree to a single string.
        
        :type root: TreeNode
        :rtype: str
        """
        if not root:
            return 'None'
        return str(root.val) + ',' + str(self.serialize(root.left)) + ',' + str(self.serialize(root.right))

        

    def deserialize(self, data):
        """Decodes your encoded data to tree.
        
        :type data: str
        :rtype: TreeNode
        """

        def dfs(datalist):
            val = datalist.pop(0)
            if val == 'None':
                return None
            root = TreeNode(int(val))
            root.left = dfs(datalist)
            root.right = dfs(datalist)
            return root

        datalist = data.split(',')
        return dfs(datalist)
```

### 思路 1：复杂度分析

- **时间复杂度**：`serialize` 为 $O(n)$；`deserialize` 为 $O(n^2)$，其中 $n$ 为节点数，因 `list.pop(0)` 每次需要移动元素（改用下标指针可降为 $O(n)$）。
- **空间复杂度**：$O(n)$，序列化字符串、切分后的记号列表与递归栈均为 $O(n)$。
