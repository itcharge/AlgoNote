普通二叉树只能逐个节点遍历，查找一个值要 $O(n)$。如果给二叉树加一条规矩——「左子树都小、右子树都大」——查找时每比较一次就能丢掉一半，平均降到 $O(\log n)$。这就是**二叉搜索树（BST）**，也是 `std::map`、`TreeMap` 等有序容器和数据库索引的雏形。这一篇讲清 BST 的三条性质，以及查找、插入、删除三个基本操作——其中「删除有两个孩子的节点」是面试最爱考、也最容易写错的细节。

## 1. 二叉搜索树简介

> **二叉搜索树（Binary Search Tree, BST）**，又称二叉查找树、有序二叉树或排序二叉树，是一种特殊的二叉树结构，满足以下性质：
>
> - 对于任意节点，如果其左子树非空，则左子树所有节点的值均 **小于** 该节点的值；
> - 对于任意节点，如果其右子树非空，则右子树所有节点的值均 **大于** 该节点的值；
> - 任意节点的左右子树也都分别是二叉搜索树（递归定义）。

下图展示了三棵典型的二叉搜索树：

![二叉搜索树](https://qcdn.itcharge.cn/images/20240511171406.svg)

二叉搜索树的核心特性是：**左子树所有节点值 < 根节点值 < 右子树所有节点值**。

基于这一特性，如果对二叉搜索树进行中序遍历，得到的节点值序列一定是递增的。原因是中序的顺序正好是「左子树 → 根 → 右子树」，而左子树的值都小于根、右子树的值都大于根，递归下去就得到升序。

![二叉搜索树的中序遍历：左子树全部更小、右子树全部更大，中序读出即为递增序列](https://qcdn.itcharge.cn/images/fig-5-03.svg)

> **注意容易写错的地方**：BST 的定义是「**左子树的所有节点**都小于根」，而不是「左孩子小于根」。所以只检查每个节点和它左右孩子的大小关系是不够的，正确做法是检查中序遍历是否严格递增，或者递归时给每个节点带上「允许取值的上下界」。

## 2. 二叉搜索树的查找

> **二叉搜索树查找**：即在二叉搜索树中定位值为 $val$ 的节点。

### 2.1 查找算法思路

基于二叉搜索树的性质，查找过程可以高效地缩小范围。每次比较后，只需决定向左子树还是右子树继续查找，从而大大提升查找效率。具体步骤如下：

1. 如果当前二叉搜索树为空，查找失败，返回空指针 $None$。
2. 如果当前节点不为空，将待查找值 $val$ 与当前节点值 $root.val$ 比较：
   - 如果 $val == root.val$，查找成功，返回该节点。
   - 如果 $val < root.val$，递归查找左子树。
   - 如果 $val > root.val$，递归查找右子树。

### 2.2 查找算法代码实现

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val      # 节点值
        self.left = left    # 左子节点
        self.right = right  # 右子节点

class Solution:
    def searchBST(self, root: TreeNode, val: int) -> TreeNode:
        """
        在二叉搜索树中查找值为 val 的节点

        参数:
            root: TreeNode，二叉搜索树的根节点
            val: int，待查找的目标值
        返回:
            TreeNode，值为 val 的节点，如果未找到则返回 None
        """
        if not root:
            return None  # 空树或查找失败，返回 None

        if val == root.val:
            return root  # 找到目标节点，返回
        elif val < root.val:
            # 目标值小于当前节点值，递归查找左子树
            return self.searchBST(root.left, val)
        else:
            # 目标值大于当前节点值，递归查找右子树
            return self.searchBST(root.right, val)
```

### 2.3 二叉搜索树的查找算法分析

| 指标         | 复杂度           | 说明                                                         |
|--------------|------------------|--------------------------------------------------------------|
| 最优时间     | $O(\log_2 n)$    | 树接近完全平衡，高度 $h \approx \log_2 n$，每次比较都能排除一半节点 |
| 最坏时间     | $O(n)$           | 树退化为单链表（如按有序序列依次插入），需遍历所有节点 |
| 平均时间     | $O(\log_2 n)$    | 以随机顺序插入时，期望树高约为 $1.39 \log_2 n$，仍属 $O(\log n)$ |
| 空间复杂度   | $O(h)$           | 递归调用栈的深度等于树高 $h$：最好 $O(\log n)$、最坏 $O(n)$；改写为迭代则为 $O(1)$ |

## 3. 二叉搜索树的插入

> **二叉搜索树的插入**：在二叉搜索树中插入一个值为 $val$ 的节点（假设当前树中不存在 $val$）。

### 3.1 插入算法步骤

二叉搜索树的插入过程与查找类似，具体如下：

1. 如果当前树为空，直接创建值为 $val$ 的节点，作为根节点返回。
2. 如果当前树非空，将 $val$ 与当前节点 $root.val$ 比较：
   - 如果 $val < root.val$，递归插入到左子树。
   - 如果 $val > root.val$，递归插入到右子树。

> **注意**：二叉搜索树不允许重复节点。如果 $val$ 已存在于树中，则不插入，直接返回原树。

### 3.2 插入算法代码实现

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val          # 节点值
        self.left = left        # 左子节点
        self.right = right      # 右子节点

class Solution:
    def insertIntoBST(self, root: TreeNode, val: int) -> TreeNode:
        """
        在二叉搜索树中插入一个值为 val 的节点

        参数:
            root: TreeNode，二叉搜索树的根节点
            val: int，待插入的节点值
        返回:
            TreeNode，插入后的二叉搜索树根节点
        """
        if root is None:
            # 当前子树为空，直接创建新节点并返回
            return TreeNode(val)

        if val < root.val:
            # 待插入值小于当前节点值，递归插入到左子树
            root.left = self.insertIntoBST(root.left, val)
        elif val > root.val:
            # 待插入值大于当前节点值，递归插入到右子树
            root.right = self.insertIntoBST(root.right, val)
        # 如果 val == root.val，不插入（不允许重复），直接返回原树
        return root
```

## 4. 二叉搜索树的创建

> **二叉搜索树的创建**：根据给定数组中的元素，依次插入，构建出一棵二叉搜索树。

### 4.1 创建算法步骤

二叉搜索树的创建通常从一棵空树开始，依次将数组中的每个元素插入到树中，最终形成完整的二叉搜索树。具体步骤如下：

1. 初始化根节点为空。
2. 遍历数组，将每个元素 $nums[i]$ 依次插入到当前的二叉搜索树中。
3. 所有元素插入完成后，返回二叉搜索树的根节点。

### 4.2 创建代码实现

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val          # 节点值
        self.left = left        # 左子节点
        self.right = right      # 右子节点

class Solution:
    def insertIntoBST(self, root: TreeNode, val: int) -> TreeNode:
        """
        在二叉搜索树中插入一个值为 val 的节点

        参数:
            root: TreeNode，二叉搜索树的根节点
            val: int，待插入的节点值
        返回:
            TreeNode，插入后的二叉搜索树根节点
        """
        if root is None:
            # 当前子树为空，直接创建新节点并返回
            return TreeNode(val)
        if val < root.val:
            # 待插入值小于当前节点值，递归插入到左子树
            root.left = self.insertIntoBST(root.left, val)
        elif val > root.val:
            # 待插入值大于当前节点值，递归插入到右子树
            root.right = self.insertIntoBST(root.right, val)
        # 如果 val == root.val，不插入（不允许重复），直接返回原树
        return root

    def buildBST(self, nums) -> TreeNode:
        """
        根据给定数组 nums 创建一棵二叉搜索树

        参数:
            nums: List[int]，待插入的节点值数组
        返回:
            TreeNode，构建好的二叉搜索树根节点
        """
        root = None  # 初始化根节点为空
        for num in nums:
            root = self.insertIntoBST(root, num)  # 依次插入每个元素
        return root
```

## 5. 二叉搜索树的删除

> **二叉搜索树的删除**：即在二叉搜索树中删除值为 $val$ 的节点。

### 5.1 删除操作算法步骤

在二叉搜索树中删除节点时，首先需要定位到目标节点，然后根据其子树情况分为三种情形：

1. **左子树为空**：用其右子树替代被删除节点的位置。
2. **右子树为空**：用其左子树替代被删除节点的位置。
3. **左右子树均不为空**：利用二叉搜索树的有序性，可用「直接前驱」或「直接后继」节点的值替换当前节点，然后递归删除前驱或后继节点。

- **直接前驱**：即左子树中值最大的节点（左子树最右侧节点）。
- **直接后继**：即右子树中值最小的节点（右子树最左侧节点）。

具体删除步骤如下：

1. 如果当前节点为空，直接返回。
2. 如果当前节点值大于 $val$，递归在左子树中查找并删除，更新 $root.left$。
3. 如果当前节点值小于 $val$，递归在右子树中查找并删除，更新 $root.right$。
4. 如果当前节点值等于 $val$，即找到目标节点，分三种情况处理：
   1. 如果左子树为空，返回右子树（右子树顶替当前节点）。
   2. 如果右子树为空，返回左子树（左子树顶替当前节点）。
   3. 如果左右子树均不为空：找到右子树中最左侧的节点（**直接后继**，右子树中最小的值），把它的值赋给当前节点，再递归地删除那个后继节点（它最多只有一个右孩子，所以回到前两种情况）。

> **为什么用后继（或前驱）替换**：当前节点删掉后，需要找一个「比左子树都大、比右子树都小」的值来顶替它的位置，右子树最小值（后继）或左子树最大值（前驱）正好满足；而且后继节点没有左孩子，删除它只用处理一种情况，最简单。下面 5.2 的代码用的是**后继替换**。

### 5.2 二叉搜索树的删除代码实现

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

class Solution:
    def deleteNode(self, root: TreeNode, val: int) -> TreeNode:
        """
        在二叉搜索树中删除值为 val 的节点，并返回新的根节点

        参数:
            root: TreeNode，当前子树的根节点
            val: int，待删除的节点值
        返回:
            TreeNode，删除节点后的新根节点
        """
        if not root:
            # 递归终止条件：未找到目标节点，直接返回
            return None

        if val < root.val:
            # 待删除值小于当前节点，递归去左子树删除
            root.left = self.deleteNode(root.left, val)
            return root
        elif val > root.val:
            # 待删除值大于当前节点，递归去右子树删除
            root.right = self.deleteNode(root.right, val)
            return root
        else:
            # 找到目标节点，分三种情况处理
            if not root.left:
                # 情况 1：左子树为空，直接返回右子树
                return root.right
            elif not root.right:
                # 情况 2：右子树为空，直接返回左子树
                return root.left
            else:
                # 情况 3：左右子树均不为空
                # 找到右子树的最左节点（即后继节点）
                successor = root.right
                while successor.left:
                    successor = successor.left
                # 用后继节点的值替换当前节点
                root.val = successor.val
                # 在右子树中递归删除后继节点
                root.right = self.deleteNode(root.right, successor.val)
                return root
```

## 6. 总结

### 6.1 核心特性

二叉搜索树（BST）是一种 **有序的二叉树结构**，其核心特性是：
- **左子树所有节点值 < 根节点值 < 右子树所有节点值**
- **中序遍历结果是有序的**（递增序列）
- **每个节点的左右子树也都是二叉搜索树**

### 6.2 基本操作算法分析

| 操作 | 最优时间 | 最坏时间 | 平均时间 | 空间复杂度 |
|------|----------|----------|----------|------------|
| 查找 | $O(\log n)$ | $O(n)$ | $O(\log n)$ | $O(h)$（递归栈；迭代 $O(1)$） |
| 插入 | $O(\log n)$ | $O(n)$ | $O(\log n)$ | $O(h)$（递归栈；迭代 $O(1)$） |
| 删除 | $O(\log n)$ | $O(n)$ | $O(\log n)$ | $O(h)$（递归栈；迭代 $O(1)$） |

**说明**：最优情况是树接近完全平衡，最坏情况是树退化为单链表。

### 6.3 算法特点

- **优点**：
   - 查找、插入、删除效率高（平均 O(log n)）
   - 支持范围查询和有序遍历
   - 实现相对简单，易于理解
- **缺点**：
   - 插入顺序影响树的高度和性能
   - 不平衡时可能退化为链表（$O(n)$ 复杂度）
   - 需要额外的平衡机制（如 AVL 树、红黑树）

## 练一练

### 0700. 二叉搜索树中的搜索

（简单）｜[力扣原题](https://leetcode.cn/problems/search-in-a-binary-search-tree/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0700-0799/search-in-a-binary-search-tree.md)

- **题意**：给定二叉搜索树的根节点和值 `val`，在 BST 中找到值为 `val` 的节点并返回以它为根的子树；不存在返回 `null`。
- **提示**：直接套用 2.2 的代码：`val < root.val` 往左走，`val > root.val` 往右走，相等就返回。可以顺手改成 `while` 循环，省掉递归栈。

### 0701. 二叉搜索树中的插入操作

（中等）｜[力扣原题](https://leetcode.cn/problems/insert-into-a-binary-search-tree/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0700-0799/insert-into-a-binary-search-tree.md)

- **题意**：给定 BST 的根节点和值 `val`，把 `val` 插入树中并返回新的根节点（保证输入中不存在 `val`，答案可能有多种）。
- **提示**：套用 3.2 的代码：一路按大小关系向下找，找到空位置就 `return TreeNode(val)`，再由上一层把返回值接到 `left` 或 `right` 上。

### 0450. 删除二叉搜索树中的节点

（中等）｜[力扣原题](https://leetcode.cn/problems/delete-node-in-a-bst/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0400-0499/delete-node-in-a-bst.md)

- **题意**：给定 BST 的根节点和值 `key`，删除值为 `key` 的节点并返回新的根节点。
- **提示**：套用 5.2 的代码，重点记住「有两个孩子」的处理：找右子树最左节点（后继），把值拷到当前节点，再去右子树删掉后继。按前驱（左子树最右节点）做也可以。

### 0098. 验证二叉搜索树

（中等）｜[力扣原题](https://leetcode.cn/problems/validate-binary-search-tree/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/validate-binary-search-tree.md)

- **题意**：判断给定的二叉树是否是有效的二叉搜索树。
- **提示**：两种常用写法：① 中序遍历时检查序列是否严格递增（用一个 `pre` 记录上一个访问的值）；② 递归时给每个子树传「值的合法区间」`(low, high)`，根的值必须落在区间内，向左递归把上界收紧为 `root.val`，向右递归把下界收紧为 `root.val`。

### 0108. 将有序数组转换为二叉搜索树

（简单）｜[力扣原题](https://leetcode.cn/problems/convert-sorted-array-to-binary-search-tree/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0100-0199/convert-sorted-array-to-binary-search-tree.md)

- **题意**：给定升序排列的整数数组 `nums`，将其转换为一棵平衡二叉搜索树。
- **提示**：有序数组就是 BST 的中序遍历结果——取中点 `mid` 作为根，左半段递归建左子树，右半段递归建右子树。每次都对半分，树自然平衡，时间 $O(n)$。

### 0235. 二叉搜索树的最近公共祖先

（简单）｜[力扣原题](https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-search-tree/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0200-0299/lowest-common-ancestor-of-a-binary-search-tree.md)

- **题意**：给定二叉搜索树，找到该树中两个指定节点 `p`、`q` 的最近公共祖先。
- **提示**：利用 BST 的大小关系：如果 `p`、`q` 的值都比当前节点小，二者都在左子树；都比当前节点大，都在右子树；否则（一个在小、一个在大，或其中一个就是当前节点）当前节点就是最近公共祖先。

- [二叉搜索树题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E4%BA%8C%E5%8F%89%E6%90%9C%E7%B4%A2%E6%A0%91%E9%A2%98%E7%9B%AE)

## 参考资料

- 【书籍】算法训练营 陈小玉 著
- 【书籍】算法竞赛入门经典：训练指南 - 刘汝佳，陈锋 著
- 【书籍】算法竞赛进阶指南 - 李煜东 著
- 【博文】[7.4  二叉搜索树 - Hello 算法](https://www.hello-algo.com/chapter_tree/binary_search_tree/)
