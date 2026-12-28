有些问题只关心「谁和谁属于同一组」：社交网络里有哪些小圈子、电路上的两个节点是否导通、一堆等式和不等式能不能同时成立。这类问题不需要知道组内具体的连接方式，只需要支持两个动作——**把两组并起来**、**问两个元素是否同组**。并查集就是为这两个动作设计的数据结构，代码非常短，但想清楚「为什么两个小优化能让它就快得接近常数」，是这一篇的重点。

## 1. 并查集简介

### 1.1 并查集的定义

> **并查集（Union Find）**：一种高效的数据结构，常用于处理若干不相交集合（Disjoint Sets）的合并与查询操作。不相交集合指的是元素互不重叠的集合族。
>
> 并查集主要支持两类核心操作：
>
> - **合并（Union）**：将两个不同的集合合并为一个集合。
> - **查找（Find）**：确定某个元素属于哪个集合，通常返回该集合的「代表元素」。

简而言之，并查集用于高效地管理集合的合并与成员归属查询。

- 并查集中的「集」指的是不相交的集合，即元素互不重复、互不重叠的若干集合。
- 并查集中的「并」指的是集合的并集操作，即将两个不同的集合合并为一个更大的集合。合并操作如下：

```python
{1, 3, 5, 7} U {2, 4, 6, 8} = {1, 2, 3, 4, 5, 6, 7, 8}
```

- 并查集中的「查」操作，主要用于判断两个元素是否属于同一个集合。

如果只是判断某个元素是否在集合中，直接用 Python 的 `set` 类型即可。但如果要 **高效判断两个元素是否属于同一集合**，`set` 就不适合了，因为它只能判断单个元素是否存在，无法快速判断两个元素是否在同一个集合里，往往需要遍历所有集合，效率很低。此时，就需要用专门的并查集结构，才能高效地支持集合的合并和连通性查询。

基于上述需求，并查集通常支持以下核心操作接口：

- **合并 `union(x, y)`**：将包含元素 $x$ 和 $y$ 的两个集合合并为一个集合。
- **查找 `find(x)`**：查找元素 $x$ 所在集合的代表元素（根节点）。
- **连通性判断 `is_connected(x, y)`**：判断元素 $x$ 和 $y$ 是否属于同一个集合。

### 1.2 并查集的两种实现思路

并查集常见的两种实现方式分别侧重于不同操作的效率：一种是「快速查询」——基于数组结构，另一种是「快速合并」——基于森林结构。

#### 1.2.1 快速查询：基于数组实现

当我们更关注查询操作的效率时，可以采用基于数组的实现方式。

在这种实现中，使用一个数组来表示每个元素所属的集合。数组的下标代表元素本身，数组的值（$id$）表示该元素所在集合的编号。具体操作如下：

- **初始化**：将每个元素的集合编号设为其自身的下标，即每个元素自成一个集合。
- **合并操作**：将一个集合中的所有元素的 $id$ 修改为另一个集合的 $id$，从而实现集合的合并。这样，合并后同一集合内所有元素的 $id$ 都相同。
- **查找操作**：直接比较两个元素的 $id$ 是否相同，如果相同则属于同一集合，否则属于不同集合。

举例说明，假设有集合 $\left\{ 0 \right\}, \left\{ 1 \right\}, \left\{ 2 \right\}, \left\{ 3 \right\}, \left\{ 4 \right\}, \left\{ 5 \right\}, \left\{ 6 \right\}, \left\{ 7 \right\}$，初始化如下：

![基于数组实现：初始化操作](https://qcdn.itcharge.cn/images/20240513150949.svg)

如上图所示，数组下标即为元素编号，初始时每个元素单独成集。

经过若干次合并操作后，例如合并成 $\left\{ 0 \right\}, \left\{ 1, 2, 3 \right\}, \left\{ 4 \right\}, \left\{5, 6\right\}, \left\{ 7 \right\}$，结果如下：

![基于数组实现：合并操作](https://qcdn.itcharge.cn/images/20240513151310.svg)

可以看到，$1$、$2$、$3$ 的 $id$ 相同，说明它们属于同一集合；$5$ 和 $6$ 也同理。

这种实现方式下，查询操作的时间复杂度为 $O(1)$，但合并操作的时间复杂度为 $O(n)$（每次合并都需遍历整个数组）。因此，虽然查询极快，但合并效率较低，实际应用中较少采用。

- 基于「快速查询」思路的并查集代码如下：

```python
class UnionFind:
    def __init__(self, n):
        """
        初始化并查集，将每个元素的集合编号初始化为其自身下标。
        :param n: 元素总数
        """
        self.ids = [i for i in range(n)]  # ids[i] 表示元素 i 所在集合的编号

    def find(self, x):
        """
        查找元素 x 所在集合的编号。
        :param x: 元素编号
        :return: x 所在集合的编号
        """
        return self.ids[x]

    def union(self, x, y):
        """
        合并包含元素 x 和 y 的两个集合。
        :param x: 元素 x
        :param y: 元素 y
        :return: 如果 x 和 y 原本就在同一集合，返回 False；否则合并并返回 True
        """
        x_id = self.find(x)
        y_id = self.find(y)

        if x_id == y_id:
            # x 和 y 已经在同一个集合，无需合并
            return False

        # 遍历所有元素，将属于 y_id 集合的元素编号改为 x_id，实现合并
        for i in range(len(self.ids)):
            if self.ids[i] == y_id:
                self.ids[i] = x_id
        return True

    def is_connected(self, x, y):
        """
        判断元素 x 和 y 是否属于同一个集合。
        :param x: 元素 x
        :param y: 元素 y
        :return: 如果属于同一集合返回 True，否则返回 False
        """
        return self.find(x) == self.find(y)
```

#### 1.2.2 快速合并：基于森林实现

在「快速查询」的实现方式中，合并操作效率较低，因此我们需要优化合并操作的性能。

为此，可以采用「森林结构」来实现并查集。具体做法是：用若干棵树（即森林）来表示所有集合，每棵树代表一个集合，树中的每个节点对应一个元素，树的根节点即为该集合的代表元素。

> **注意**：与常规树结构（父节点指向子节点）不同，基于森林的并查集中，每个节点都指向其父节点。

我们可以用一个数组 $fa$ 来维护森林结构，其中 $fa[x]$ 表示元素 $x$ 的父节点编号。也就是说，$x$ 通过 $fa[x]$ 指向其父节点。

- **初始化**：令 $fa[x] = x$，即每个元素自成一个集合，自己是自己的根节点。
- **合并操作**：将两个集合的根节点相连，例如令 $fa[root1] = root2$，即把 $root1$ 所在集合合并到 $root2$ 所在集合。
- **查找操作**：从某个元素出发，沿着 $fa$ 数组不断查找其父节点，直到找到根节点。如果两个元素的根节点相同，则它们属于同一集合，否则属于不同集合。

举例说明，假设有集合 $\left\{0\right\}, \left\{1\right\}, \left\{2\right\}, \left\{3\right\}, \left\{4\right\}, \left\{5\right\}, \left\{6\right\}, \left\{7\right\}$，初始化时如下图：

![基于森林实现：初始化操作](https://qcdn.itcharge.cn/images/20240513151548.svg)

从上图中可以看出：$fa$ 数组的每个下标对应一个元素，$fa[x]$ 存的是 $x$ 的父节点编号；初始化时每个元素都指向自己，所以每个元素各自成为一个集合的根。

接下来，依次执行 `union(4, 5)`、`union(6, 7)`、`union(4, 7)`，最终集合变为 $\left\{0\right\}, \left\{1\right\}, \left\{2\right\}, \left\{3\right\}, \left\{4, 5, 6, 7\right\}$，具体步骤如下：

::: tabs#union

@tab <1>

- 合并 $(4, 5)$：将 $4$ 的根节点指向 $5$，即 $fa[4] = 5$。

![基于森林实现：合并操作 1](https://qcdn.itcharge.cn/images/20240513154015.svg)

@tab <2>

- 合并 $(6, 7)$：将 $6$ 的根节点指向 $7$，即 $fa[6] = 7$。

![基于森林实现：合并操作 2](https://qcdn.itcharge.cn/images/20240513154022.svg)

@tab <3>

- 合并 $(4, 7)$：将 $4$ 的根节点（即 $fa[4] = 5$）指向 $7$，即 $fa[fa[4]] = fa[5] = 7$。

![基于森林实现：合并操作 3](https://qcdn.itcharge.cn/images/20240513154030.svg)

:::

可以看到，经过上述合并后，$4$、$5$、$6$、$7$ 的根节点编号都为 $7$，说明它们已经属于同一个集合。

- 基于「快速合并」思想的并查集代码如下：

```python
class UnionFind:
    def __init__(self, n):
        """
        初始化并查集，将每个元素的父节点初始化为自身
        :param n: 元素个数
        """
        self.fa = [i for i in range(n)]  # fa[x] 表示 x 的父节点，初始时每个节点自成一个集合

    def find(self, x):
        """
        查找元素 x 所在集合的根节点（代表元）
        :param x: 待查找的元素
        :return: x 所在集合的根节点编号
        """
        # 循环查找父节点，直到找到根节点（fa[x] == x）
        while self.fa[x] != x:
            x = self.fa[x]
        return x

    def union(self, x, y):
        """
        合并 x 和 y 所在的两个集合
        :param x: 元素 x
        :param y: 元素 y
        :return: 如果 x 和 y 原本属于同一集合，返回 False；否则合并并返回 True
        """
        root_x = self.find(x)
        root_y = self.find(y)
        if root_x == root_y:
            # x 和 y 已经在同一个集合中，无需合并
            return False
        self.fa[root_x] = root_y  # 将 x 的根节点连接到 y 的根节点
        return True

    def is_connected(self, x, y):
        """
        判断 x 和 y 是否属于同一个集合
        :param x: 元素 x
        :param y: 元素 y
        :return: 如果属于同一集合返回 True，否则返回 False
        """
        return self.find(x) == self.find(y)
```

## 2. 路径压缩

当集合规模较大或树结构极度不平衡时，单纯依赖「快速合并」的并查集实现效率较低。在最坏情况下，树会退化为一条链，此时单次查找操作的时间复杂度为 $O(n)$，如下图所示：

![并查集最坏情况](https://qcdn.itcharge.cn/images/20240513154732.svg)

为了提升效率、避免上述最坏情况，常用的优化手段是「路径压缩」。

> **路径压缩（Path Compression）**：在查找根节点的过程中，将路径上经过的所有节点尽量直接挂到根节点下，从而显著降低树的高度，提高后续操作的效率。

路径压缩主要有两种常见实现方式：一种是「隔代压缩」，另一种是「完全压缩」。

### 2.1 隔代压缩

> **隔代压缩**：在查找操作时，每次将当前节点直接连接到其父节点的父节点（即跳过一层），通过不断重复这一过程，有效降低树的高度，从而提升并查集的查找效率。

如下图所示，展示了隔代压缩的过程：

![路径压缩：隔代压缩](https://qcdn.itcharge.cn/images/20240513154745.svg)

隔代压缩的查找代码如下：

```python
def find(self, x):
    """
    查找元素 x 所在集合的根节点（带隔代路径压缩）
    :param x: 待查找的元素
    :return: x 所在集合的根节点编号
    """
    while self.fa[x] != x:
        # 将 x 的父节点直接指向其祖父节点，实现隔代压缩
        self.fa[x] = self.fa[self.fa[x]]
        x = self.fa[x]  # 继续向上查找
    return x  # 返回根节点编号
```

这段代码里最关键的是 `self.fa[x] = self.fa[self.fa[x]]` 这一行：它把 $x$ 的父节点直接改成原来的**祖父节点**，相当于在查找途中「跳过一层」。每循环一次就往上走两级，被路过的节点也就顺带矮了一层。用循环而不是递归，既省函数调用，也不会因为长链触发递归深度限制。

### 2.2 完全压缩

> **完全压缩**：在查找操作时，将从当前节点到根节点路径上的所有节点的父节点都直接指向根节点，从而极大地降低树的高度。这样，后续对这些节点的查找都能一步到达根节点，显著提升效率。

与「隔代压缩」相比，「完全压缩」能够更彻底地扁平化树结构。如下图所示：

![路径压缩：完全压缩](https://qcdn.itcharge.cn/images/20240513154759.svg)

完全压缩的查找代码如下：

```python
def find(self, x):
    """
    查找元素 x 所在集合的根节点（带完全路径压缩）
    :param x: 待查找的元素
    :return: x 所在集合的根节点编号
    """
    if self.fa[x] != x:                             # 如果 x 不是根节点，递归查找其父节点
        self.fa[x] = self.find(self.fa[x])          # 路径压缩：将 x 直接连接到根节点
    return self.fa[x]                               # 返回根节点编号
```

> **注意递归深度**：递归版代码很短，但如果合并时不做按秩合并、树退化成一条长链，第一次查找的递归深度可能达到 $O(n)$，在 Python 里会撞上递归深度限制。刷题更常用前面「隔代压缩」的 `while` 写法：同样不用递归，循环一遍就能把路径长度大致减半。

## 3. 按秩合并

虽然路径压缩能够有效降低树的高度，但它只在查找操作时生效，且仅影响当前查找路径上的节点。因此，如果仅依赖路径压缩，整个并查集的结构仍可能出现较高的树。为进一步优化并查集的结构，常用的另一种方法是「按秩合并」。

> **按秩合并（Union By Rank）**：在每次合并操作时，总是将「秩」较小的树的根节点连接到「秩」较大的树的根节点下。

这里的「秩」可以有两种常见定义：一种是树的深度，另一种是集合的大小（即节点个数）。无论采用哪种定义，秩的信息都只需记录在每棵树的根节点上。

按秩合并主要有两种实现方式：一种是「按深度合并」，另一种是「按大小合并」。

### 3.1 按深度合并

> **按深度合并（Union By Rank）**：每次合并时，将「深度」较小的树的根节点指向「深度」较大的树的根节点。

具体做法是，使用一个数组 $rank$ 记录每个根节点对应的树的深度（非根节点的 $rank$ 值无实际意义，仅根节点有效）。

初始化时，所有元素的 $rank$ 值设为 $1$。合并时，比较两个集合根节点的 $rank$，将 $rank$ 较小的根节点指向 $rank$ 较大的根节点。如果两棵树深度相同，任选一方作为新根，并将其 $rank$ 加 $1$。

如下图所示为「按深度合并」的示意：

![按秩合并：按深度合并](https://qcdn.itcharge.cn/images/20240513154814.svg)

按深度合并的实现代码如下：

```python
class UnionFind:
    def __init__(self, n):
        """
        初始化并查集
        :param n: 元素个数
        """
        self.fa = [i for i in range(n)]     # fa[i] 表示元素 i 的父节点，初始时每个元素自成一个集合
        self.rank = [1 for _ in range(n)]   # rank[i] 表示以 i 为根的树的深度，初始为 1

    def find(self, x):
        """
        查找元素 x 所在集合的根节点（带路径压缩，隔代压缩）
        :param x: 待查找的元素
        :return: x 所在集合的根节点编号
        """
        while self.fa[x] != x:              # 如果 x 不是根节点，继续查找其父节点
            self.fa[x] = self.fa[self.fa[x]]  # 路径压缩：将 x 直接连接到祖父节点，实现隔代压缩
            x = self.fa[x]
        return x                            # 返回根节点编号

    def union(self, x, y):
        """
        合并操作：将 x 和 y 所在的集合合并
        :param x: 元素 x
        :param y: 元素 y
        :return: 如果合并成功返回 True，如果已在同一集合返回 False
        """
        root_x = self.find(x)
        root_y = self.find(y)
        if root_x == root_y:                # x 和 y 已经在同一个集合
            return False

        # 按秩合并：将深度较小的树合并到深度较大的树下
        if self.rank[root_x] < self.rank[root_y]:
            self.fa[root_x] = root_y        # x 的根节点连接到 y 的根节点
        elif self.rank[root_x] > self.rank[root_y]:
            self.fa[root_y] = root_x        # y 的根节点连接到 x 的根节点
        else:
            self.fa[root_x] = root_y        # 深度相同，任选一方作为新根
            self.rank[root_y] += 1          # 新根的深度加 1
        return True

    def is_connected(self, x, y):
        """
        查询操作：判断 x 和 y 是否属于同一个集合
        :param x: 元素 x
        :param y: 元素 y
        :return: 如果属于同一集合返回 True，否则返回 False
        """
        return self.find(x) == self.find(y)
```

### 3.2 按大小合并

> **按大小合并（Union By Size）**：此处的「大小」指的是集合中节点的数量。每次合并时，总是将节点数较少的集合的根节点指向节点数较多的集合的根节点，从而有效控制树的高度。

具体做法是，使用一个数组 $size$ 记录每个根节点所代表集合的节点个数（对于非根节点，$size$ 的值无实际意义，仅根节点的 $size$ 有效）。

初始化时，所有元素各自为一个集合，因此 $size$ 均为 $1$。合并操作时，先分别找到两个元素的根节点，比较它们的 $size$，将较小集合的根节点连接到较大集合的根节点，并更新新根节点的 $size$。

如下图所示为按大小合并的示意：

![按秩合并：按大小合并](https://qcdn.itcharge.cn/images/20240513154835.svg)

按大小合并的实现代码如下：

```python
class UnionFind:
    def __init__(self, n):
        """
        初始化并查集
        :param n: 元素个数
        """
        self.fa = [i for i in range(n)]     # fa[i] 表示元素 i 的父节点，初始时每个元素自成一个集合
        self.size = [1 for _ in range(n)]   # size[i] 表示以 i 为根的集合的元素个数，初始为 1

    def find(self, x):
        """
        查找元素 x 所在集合的根节点（带隔代路径压缩）
        :param x: 待查找的元素
        :return: x 所在集合的根节点编号
        """
        while self.fa[x] != x:
            self.fa[x] = self.fa[self.fa[x]]  # 隔代路径压缩，将 x 直接连接到祖父节点
            x = self.fa[x]
        return x

    def union(self, x, y):
        """
        合并操作：将 x 和 y 所在的集合合并（按集合大小合并）
        :param x: 元素 x
        :param y: 元素 y
        :return: 如果合并成功返回 True，如果已在同一集合返回 False
        """
        root_x = self.find(x)
        root_y = self.find(y)
        if root_x == root_y:
            return False  # x 和 y 已经在同一个集合，无需合并

        # 按集合大小合并：小集合合并到大集合
        if self.size[root_x] < self.size[root_y]:
            self.fa[root_x] = root_y
            self.size[root_y] += self.size[root_x]
        elif self.size[root_x] > self.size[root_y]:
            self.fa[root_y] = root_x
            self.size[root_x] += self.size[root_y]
        else:
            # 集合大小相等，任选一方作为新根
            self.fa[root_x] = root_y
            self.size[root_y] += self.size[root_x]

        return True

    def is_connected(self, x, y):
        """
        查询操作：判断 x 和 y 是否属于同一个集合
        :param x: 元素 x
        :param y: 元素 y
        :return: 如果属于同一集合返回 True，否则返回 False
        """
        return self.find(x) == self.find(y)
```

### 3.3 按秩合并的注意点

很多同学会疑惑：做路径压缩时，为什么不用同步更新 $rank$ 或 $size$？这里要分开看：

- **$rank$（按深度合并）**：路径压缩会让树变矮，所以 $rank$ 记录的「深度」可能比真实树高偏大。但这不影响正确性——$rank$ 只在合并时用来比较两棵树的高矮，它只会增大、不会减小，依然能保证「矮树挂到高树上」的策略生效。既然只需要一个粗略的高矮量度，就不必在压缩时回头修正精确值。
- **$size$（按大小合并）**：路径压缩只改父子关系，既不改变集合的成员，也不改变根节点，所以 $size$ 记录的依然是准确的元素个数，本来就不需要更新。

一句话：$rank$ 是树高的上界而不是精确值，$size$ 一直准确——两者都不用在路径压缩时维护。

## 4. 并查集的算法分析

- **时间复杂度**：在同时使用「路径压缩」和「按秩合并」优化后，合并（union）和查找（find）操作的均摊时间复杂度非常接近 $O(1)$。更精确地说，$m$ 次操作的总时间复杂度为 $O(m \times \alpha(n))$，其中 $\alpha(n)$ 是阿克曼函数的反函数，增长极其缓慢，实际应用中可视为常数。
- **空间复杂度**：主要由数组 $fa$（父节点数组）构成，如果采用「按秩合并」优化，还需额外的 $rank$ 或 $size$ 数组。整体空间复杂度为 $O(n)$，其中 $n$ 为元素个数。

### 为什么两个优化叠加后接近 $O(1)$

把两种优化的效果分开看会更清楚：

| 优化组合 | 单次操作的均摊复杂度 | 说明 |
| --- | --- | --- |
| 都不做 | 最坏 $O(n)$ | 树可能退化成一条链 |
| 只做按秩合并 | $O(\log n)$ | 树高被限制在对数级别，但每次查找仍要走完整条路径 |
| 只做路径压缩 | 均摊 $O(\log n)$ | 连续查找会把路径越压越短 |
| 路径压缩 + 按秩合并 | 均摊 $O(\alpha(n))$ | 前者摊薄查找，后者控制合并后的树高 |

只做其中一项，已经能把 $O(n)$ 的最坏情况压到 $O(\log n)$；两项一起用，每次查找经过的节点都会顺手「抄近路」直接挂到根上，后续查找几乎一步到位，总代价被摊薄到几乎常数。理论上这个「几乎」由阿克曼函数的反函数 $\alpha(n)$ 刻画——它增长得极其缓慢，在 $n$ 达到 $2^{65536}$ 之前都不会超过 $5$，所以任何实际数据规模下都可以当成常数。

## 5. 并查集的推荐实现方式

结合实际刷题和主流经验，推荐并查集的实现策略如下：优先采用「隔代压缩」优化，一般情况下无需引入「按秩合并」。

这种做法的优势在于代码简洁、易于实现，同时性能表现也非常优秀。只有在遇到性能瓶颈时，再考虑引入「按秩合并」进一步优化。

此外，如果题目需要支持查询集合数量或集合内元素个数等功能，可根据具体需求对实现进行适当扩展。


::: tabs#bubble

@tab <1>

采用「隔代压缩」且不使用「按秩合并」的并查集实现代码：

```python
class UnionFind:
    def __init__(self, n):                          # 初始化
        self.fa = [i for i in range(n)]             # 每个元素的集合编号初始化为数组 fa 的下标索引
    
    def find(self, x):                              # 查找元素根节点的集合编号内部实现方法
        while self.fa[x] != x:                      # 向上查找父节点，直到根节点
            self.fa[x] = self.fa[self.fa[x]]        # 隔代压缩优化
            x = self.fa[x]
        return x                                    # 返回元素根节点的集合编号

    def union(self, x, y):                          # 合并操作：令其中一个集合的树根节点指向另一个集合的树根节点
        root_x = self.find(x)
        root_y = self.find(y)
        if root_x == root_y:                        # x 和 y 的根节点集合编号相同，说明 x 和 y 已经同属于一个集合
            return False
        
        self.fa[root_x] = root_y                    # x 的根节点连接到 y 的根节点上，成为 y 的根节点的子节点
        return True

    def is_connected(self, x, y):                   # 查询操作：判断 x 和 y 是否同属于一个集合
        return self.find(x) == self.find(y)
```

@tab <2>

使用「隔代压缩」，使用「按秩合并」的并查集最终实现代码：

```python
class UnionFind:
    def __init__(self, n):                          # 初始化
        self.fa = [i for i in range(n)]             # 每个元素的集合编号初始化为数组 fa 的下标索引
        self.rank = [1 for i in range(n)]           # 每个元素的深度初始化为 1
    
    def find(self, x):                              # 查找元素根节点的集合编号内部实现方法
        while self.fa[x] != x:                      # 向上查找父节点，直到根节点
            self.fa[x] = self.fa[self.fa[x]]        # 隔代压缩优化
            x = self.fa[x]
        return x                                    # 返回元素根节点的集合编号

    def union(self, x, y):                          # 合并操作：令其中一个集合的树根节点指向另一个集合的树根节点
        root_x = self.find(x)
        root_y = self.find(y)
        if root_x == root_y:                        # x 和 y 的根节点集合编号相同，说明 x 和 y 已经同属于一个集合
            return False
        
        if self.rank[root_x] < self.rank[root_y]:   # x 的根节点对应的树的深度 小于 y 的根节点对应的树的深度
            self.fa[root_x] = root_y                # x 的根节点连接到 y 的根节点上，成为 y 的根节点的子节点
        elif self.rank[root_x] > self.rank[root_y]: # x 的根节点对应的树的深度 大于 y 的根节点对应的树的深度
            self.fa[root_y] = root_x                # y 的根节点连接到 x 的根节点上，成为 x 的根节点的子节点
        else:                                       # x 的根节点对应的树的深度 等于 y 的根节点对应的树的深度
            self.fa[root_x] = root_y                # 向任意一方合并即可
            self.rank[root_y] += 1                  # 因为层数相同，被合并的树必然层数会 +1
        return True

    def is_connected(self, x, y):                   # 查询操作：判断 x 和 y 是否同属于一个集合
        return self.find(x) == self.find(y)
```

:::

## 6. 并查集的应用

并查集通常用来求解不同元素之间的关系问题，比如判断两个人是否是亲戚关系、两个点之间是否存在至少一条路径连接，或者用来求解集合的个数、集合中元素的个数等等。

和图的 DFS/BFS 求连通分量相比，并查集的长处是「边一条一条来」的场景：不必先把整张图存下来，来一条边合并一次，随时都能回答「现在这两个点通了吗」。如果图是静态的、只需要数一次连通块，DFS/BFS 也很好用；一旦需要动态加边或反复判断连通性，并查集就是首选。

### 6.1 等式方程的可满足性

#### 6.1.1 题目链接

- [990. 等式方程的可满足性 - 力扣（LeetCode）](https://leetcode.cn/problems/satisfiability-of-equality-equations/)

#### 6.1.2 题目大意

**描述**：给定一个由字符串方程组成的数组 $equations$，每个字符串方程 $equations[i]$ 的长度为 $4$，有以下两种形式组成：`a==b` 或 `a!=b`。$a$ 和 $b$ 是小写字母，表示单字母变量名。

**要求**：判断所有的字符串方程是否能同时满足，如果能同时满足，返回 $True$，否则返回 $False$。

**说明**：

- $1 \le equations.length \le 500$。
- $equations[i].length == 4$。
- $equations[i][0]$ 和 $equations[i][3]$ 是小写字母。
- $equations[i][1]$ 要么是 `'='`，要么是 `'!'`。
- $equations[i][2]$ 是 `'='`。

**示例**：

```python
输入：["a==b","b!=a"]
输出：False
解释：如果我们指定，a = 1 且 b = 1
     那么可以满足第一个方程，但无法满足第二个方程。
     没有办法分配变量同时满足这两个方程。
```

#### 6.1.3 解题思路

由于字符串方程仅包含 `==` 或 `!=` 两种形式，我们可以将所有等式（`==`）的变量归为同一个集合，然后再检查所有不等式（`!=`）的变量是否被错误地划分到了同一集合中。如果出现这种情况，则说明方程组无法同时满足。

具体步骤如下：

- 首先遍历所有等式方程，将等式两侧的变量通过并查集合并到同一个集合中。
- 然后遍历所有不等式方程，判断不等式两侧的变量是否已经在同一个集合中。如果在同一集合，则说明存在矛盾，返回 $False$；如果所有不等式都检查无冲突，则返回 $True$。

#### 6.1.4 代码

> 题目保证每个方程长度固定为 4，所以直接按下标取字符；`ord(ch) - 97` 把 `'a' ~ 'z'` 映射到 `0 ~ 25`，正好作为并查集的元素编号。（`List` 来自 `from typing import List`，力扣环境已默认导入。）

```python
class UnionFind:
    def __init__(self, n):                          # 初始化
        self.fa = [i for i in range(n)]             # 每个元素的集合编号初始化为数组 fa 的下标索引
    
    def find(self, x):                              # 查找元素根节点的集合编号内部实现方法
        while self.fa[x] != x:                      # 向上查找父节点，直到根节点
            self.fa[x] = self.fa[self.fa[x]]        # 隔代压缩优化
            x = self.fa[x]
        return x                                    # 返回元素根节点的集合编号

    def union(self, x, y):                          # 合并操作：令其中一个集合的树根节点指向另一个集合的树根节点
        root_x = self.find(x)
        root_y = self.find(y)
        if root_x == root_y:                        # x 和 y 的根节点集合编号相同，说明 x 和 y 已经同属于一个集合
            return False
        
        self.fa[root_x] = root_y                    # x 的根节点连接到 y 的根节点上，成为 y 的根节点的子节点
        return True

    def is_connected(self, x, y):                   # 查询操作：判断 x 和 y 是否同属于一个集合
        return self.find(x) == self.find(y)

class Solution:
    def equationsPossible(self, equations: List[str]) -> bool:
        union_find = UnionFind(26)
        for equation in equations:
            if equation[1] == "=":
                index1 = ord(equation[0]) - 97
                index2 = ord(equation[3]) - 97
                union_find.union(index1, index2)

        for equation in equations:
            if equation[1] == "!":
                index1 = ord(equation[0]) - 97
                index2 = ord(equation[3]) - 97
                if union_find.is_connected(index1, index2):
                    return False
        return True
```

## 练一练

### 0990. 等式方程的可满足性

（中等）｜[力扣原题](https://leetcode.cn/problems/satisfiability-of-equality-equations/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0900-0999/satisfiability-of-equality-equations.md)

- **题意**：给定若干形如 `a==b` 或 `a!=b` 的方程，判断能否给所有变量赋值，使它们同时成立。
- **提示**：就是本篇 6.1 的例题。扫描两遍：第一遍把所有 `==` 的两端合并；第二遍检查每条 `!=`，若两端已经在同一集合中则立刻返回 `False`。26 个小写字母直接映射到 `0 ~ 25` 当并查集下标。

### 1202. 交换字符串中的元素

（中等）｜[力扣原题](https://leetcode.cn/problems/smallest-string-with-swaps/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1200-1299/smallest-string-with-swaps.md)

- **题意**：给定字符串 `s` 和若干可以互相交换的下标对，可以任意多次交换，返回能得到的字典序最小的字符串。
- **提示**：能互相交换的下标属于同一个「块」，用并查集把所有下标对合并即可。同一块内的字符可以任意排列，于是把每块里的字符升序排好、按原下标从小到大填回去，就得到字典序最小的结果。

### 0947. 移除最多的同行或同列石头

（中等）｜[力扣原题](https://leetcode.cn/problems/most-stones-removed-with-same-row-or-column/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0900-0999/most-stones-removed-with-same-row-or-column.md)

- **题意**：石子在整数坐标点上，如果某颗石子所在的行或列上还有别的石子，就可以把它移除，问最多能移除多少颗。
- **提示**：把「行 $x$」和「列 $y$」都看成节点，位于 $(x, y)$ 的石子就是一条连接行 $x$ 与列 $y$ 的边。同一个连通分量里的石子最后能剩下恰好一颗，答案 = 石子总数 − 连通分量数。注意行和列编号要错开（例如行用 $x$，列用 $y + 10001$），否则行 $1$ 和列 $1$ 会被当成同一个节点。

### 0547. 省份数量

（中等）｜[力扣原题](https://leetcode.cn/problems/number-of-provinces/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0500-0599/number-of-provinces.md)

- **题意**：给定 $n \times n$ 的邻接矩阵，直接相连的城市属于同一个省份（具有传递性），求省份总数。
- **提示**：遍历矩阵，`isConnected[i][j] == 1` 就 `union(i, j)`。最后有两种数法：数一数有多少个 `find(i) == i` 的根，或者用 `n` 减去成功合并的次数。

### 0684. 冗余连接

（中等）｜[力扣原题](https://leetcode.cn/problems/redundant-connection/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0600-0699/redundant-connection.md)

- **题意**：一棵树再加上一条多余的边构成的无向图，找出那条可以删掉的边（有多个答案时返回输入中最后出现的那条）。
- **提示**：按输入顺序逐条处理边：如果一条边的两端已经连通，说明它让图出了环，它就是答案；否则合并两端继续。这就是并查集最典型的用法——逐步加边、判断是否成环。

### 0765. 情侣牵手

（困难）｜[力扣原题](https://leetcode.cn/problems/couples-holding-hands/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0700-0799/couples-holding-hands.md)

- **题意**：一排座位坐满成对的情侣，每次可以交换任意两个人的位置，问最少交换多少次能让每对情侣相邻。
- **提示**：把每对情侣看成一个节点，相邻两个座位上的情侣之间连一条边，用并查集合并。一个连通分量里若有 $k$ 对情侣互相错位，最少需要 $k-1$ 次交换；所以答案 = 情侣数 − 连通分量数，也就是「合并成功的次数」。

- [并查集题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E5%B9%B6%E6%9F%A5%E9%9B%86%E9%A2%98%E7%9B%AE)

## 参考资料

- 【博文】[并查集 - OI Wiki](https://oi-wiki.org/ds/dsu/)
- 【博文】[并查集 - LeetBook - 力扣](https://leetcode.cn/leetbook/detail/disjoint-set/)
- 【博文】[并查集概念及用法分析 - 掘金](https://juejin.cn/post/6844903954774491149)
- 【博文】[数据结构之并查集 - 端碗吹水的技术博客](https://blog.51cto.com/zero01/2609695)
- 【博文】[并查集复杂度 - OI Wiki](https://oi-wiki.org/ds/dsu-complexity/)
- 【题解】[使用并查集处理不相交集合问题（Java、Python） - 等式方程的可满足性 - 力扣](https://leetcode.cn/problems/satisfiability-of-equality-equations/solution/shi-yong-bing-cha-ji-chu-li-bu-xiang-jiao-ji-he-we/)
- 【书籍】算法训练营 - 陈小玉 著
- 【书籍】算法 第 4 版 - 谢路云 译
- 【书籍】算法竞赛进阶指南 - 李煜东 著
- 【书籍】算法竞赛入门经典：训练指南 - 刘汝佳，陈锋 著
