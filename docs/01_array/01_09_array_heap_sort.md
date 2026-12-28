堆排序是本章最后、也是最特别的一个 $O(n \log n)$ 排序：它不靠「切分」，而是靠一种新的数据结构——**堆**。堆既能像队列一样不断取出最值，又只要一个数组就能存下来。这一篇篇幅较长，分成两大块：第 1 节讲堆本身（定义、数组存储、插入与删除两个核心操作），第 2 节用堆完成排序。堆本身也是后面「优先队列」和「Top K 问题」的基础，建议耐心把 $O(\log n)$ 的上移 / 下移两个操作看明白。

## 1. 堆结构

「堆排序（Heap sort）」是一种基于「堆结构」实现的高效排序算法。在介绍堆排序之前，我们先来了解什么是堆结构。

### 1.1 堆的定义

> **堆（Heap）**：一种特殊的完全二叉树，具有以下性质之一：
>
> - **大顶堆（Max Heap）**：任意节点值 ≥ 其子节点值
> - **小顶堆（Min Heap）**：任意节点值 ≤ 其子节点值

![堆结构](https://qcdn.itcharge.cn/images/20230823133321.svg)

### 1.2 堆的存储结构

堆的逻辑结构是一棵完全二叉树，如下图所示：

![堆的逻辑结构](https://qcdn.itcharge.cn/images/202405092006120.svg)

在实际编程中，堆通常采用数组进行存储。使用数组表示堆时，节点与数组索引之间的对应关系如下：

- 如果某节点的下标为 $i$，则其左孩子的下标为 $2 \times i + 1$，右孩子的下标为 $2 \times i + 2$；
- 如果某节点的下标为 $i$，则其父节点的下标为 $\lfloor \frac{i - 1}{2} \rfloor$。

> **为什么数组就能表示完全二叉树**：完全二叉树的节点是按「一层一层、从左到右」填满的，没有任何空缺，所以只要按层序把它们依次放进数组，父子之间的位置关系就完全由下标决定，不需要额外的指针。反过来，这种「下标算父子」的紧凑存储也决定了堆必须是**完全二叉树**。

如下图所示，顺序存储结构（数组）可以高效地表示堆：

![使用顺序存储结构（数组）表示堆](https://qcdn.itcharge.cn/images/202405092007823.svg)


### 1.3 堆的基本操作

#### 1.3.1 创建空堆

> **创建空堆**：初始化一个空的堆结构，为后续的堆操作做准备。

创建空堆是堆操作的基础，只需要初始化一个空数组即可。在实际应用中，我们通常创建一个类来封装堆的各种操作。

```python
class MaxHeap:
    def __init__(self):
        # 创建空的大顶堆
        self.max_heap = []
```

**时间复杂度**：$O(1)$。空堆创建只需要初始化一个空数组，操作非常简单高效。

#### 1.3.2 访问堆顶元素

> **访问堆顶元素**：获取堆中最大（或最小）的元素，即根节点的值。

在大顶堆中，堆顶元素就是整个堆中的最大值；在小顶堆中，堆顶元素就是整个堆中的最小值。由于堆顶元素总是存储在数组的第一个位置，因此访问操作非常高效。

```python
def peek(self) -> int:
    # 检查堆是否为空
    if not self.max_heap:
        return None
    # 返回堆顶元素（数组第一个元素）
    return self.max_heap[0]
```

**时间复杂度**：$O(1)$。由于堆顶元素始终位于数组索引 0 的位置，访问操作只需要一次数组索引操作，不依赖于堆的大小。

#### 1.3.3 向堆中插入元素

> **向堆中插入元素**：将新元素添加到堆中，并通过调整保持堆的性质。

向堆中插入元素需要两个步骤：

1. **添加元素**：将新元素添加到堆的末尾，保持完全二叉树的结构
2. **上移调整**：从新元素开始向上调整，直到满足堆的性质

**上移调整（Shift Up）过程**：

- 将新插入的节点与其父节点比较
- 如果新节点值大于父节点值，则交换它们
- 重复此过程，直到新节点不再大于其父节点或到达根节点

下面我们通过图示步骤来演示一下向堆中插入元素的过程。

::: tabs#heapPush

@tab <1>

![向堆中插入元素1](https://qcdn.itcharge.cn/images/20230831111022.svg)

@tab <2>

![向堆中插入元素2](https://qcdn.itcharge.cn/images/20230831111036.svg)

@tab <3>

![向堆中插入元素3](https://qcdn.itcharge.cn/images/20230831111052.svg)

@tab <4>

![向堆中插入元素4](https://qcdn.itcharge.cn/images/20230831111103.svg)

@tab <5>

![向堆中插入元素5](https://qcdn.itcharge.cn/images/20230831112321.svg)

@tab <6>

![向堆中插入元素6](https://qcdn.itcharge.cn/images/20230831112328.svg)

@tab <7>

![向堆中插入元素7](https://qcdn.itcharge.cn/images/20230831134124.svg)

:::

```python
def push(self, val: int):
    # 将新元素添加到堆的末尾
    self.max_heap.append(val)
    # 从新元素开始进行上移调整
    self.__shift_up(len(self.max_heap) - 1)
    
def __shift_up(self, i: int):
    # 上移调整：将节点与其父节点比较并交换
    while (i - 1) // 2 >= 0 and self.max_heap[i] > self.max_heap[(i - 1) // 2]:
        # 交换当前节点与父节点
        self.max_heap[i], self.max_heap[(i - 1) // 2] = self.max_heap[(i - 1) // 2], self.max_heap[i]
        # 继续向上调整
        i = (i - 1) // 2
```

**时间复杂度**：$O(\log n)$。在最坏情况下，新插入的元素需要从堆的底部移动到顶部，移动的距离等于堆的高度 $\log n$。

> **为什么只要沿一条路向上比较**：插入前整棵堆已经满足堆的性质，新元素只可能在「自己到根」这条路径上破坏性质，其他子树不受影响，所以每次只需要和父节点比一次。

#### 1.3.4 删除堆顶元素

> **删除堆顶元素**：移除堆中的最大（或最小）元素，并重新调整堆结构。

删除堆顶元素需要三个步骤（**注意**：不是直接删掉下标 0 的元素——那样数组后面所有元素都要前移，既慢又会破坏完全二叉树的结构）：

1. **交换元素**：将堆顶元素与末尾元素交换
2. **删除元素**：移除末尾元素（原堆顶元素）
3. **下移调整**：从新的堆顶开始向下调整，直到满足堆的性质

**下移调整（Shift Down）过程**：

- 将新的堆顶元素与其较大的子节点比较
- 如果堆顶元素小于较大子节点，则交换它们
- 重复此过程，直到堆顶元素不再小于其子节点或到达叶子节点

这个过程称为「下移调整」，因为新的堆顶元素会逐步向堆的下方移动，直到找到合适的位置。

下面我们通过图示步骤来演示一下删除堆顶元素的过程。

::: tabs#heapPop

@tab <1>

![删除堆顶元素 1](https://qcdn.itcharge.cn/images/20230831134148.svg)

@tab <2>

![删除堆顶元素 2](https://qcdn.itcharge.cn/images/20230831134156.svg)

@tab <3>

![删除堆顶元素 3](https://qcdn.itcharge.cn/images/20230831134205.svg)

@tab <4>

![删除堆顶元素 4](https://qcdn.itcharge.cn/images/20230831134214.svg)

@tab <5>

![删除堆顶元素 5](https://qcdn.itcharge.cn/images/20230831134221.svg)

@tab <6>

![删除堆顶元素 6](https://qcdn.itcharge.cn/images/20230831134229.svg)

@tab <7>

![删除堆顶元素 7](https://qcdn.itcharge.cn/images/20230831134237.svg)

:::

```python
def pop(self) -> int:
    # 检查堆是否为空
    if not self.max_heap:
        raise IndexError("堆为空")
    
    # 交换堆顶元素与末尾元素
    size = len(self.max_heap)
    self.max_heap[0], self.max_heap[size - 1] = self.max_heap[size - 1], self.max_heap[0]
    
    # 删除末尾元素（原堆顶元素）
    val = self.max_heap.pop()
    
    # 如果堆不为空，进行下移调整
    if self.max_heap:
        self.__shift_down(0, len(self.max_heap))
    
    # 返回被删除的堆顶元素
    return val

def __shift_down(self, i: int, n: int):
    # 下移调整：将节点与其较大的子节点比较并交换
    while 2 * i + 1 < n:
        # 计算左右子节点索引
        left, right = 2 * i + 1, 2 * i + 2
        
        # 找出较大的子节点
        larger = left
        if right < n and self.max_heap[right] > self.max_heap[left]:
            larger = right
        
        # 如果当前节点小于较大子节点，则交换
        if self.max_heap[i] < self.max_heap[larger]:
            self.max_heap[i], self.max_heap[larger] = self.max_heap[larger], self.max_heap[i]
            i = larger
        else:
            break
```

**时间复杂度**：$O(\log n)$。在最坏情况下，新的堆顶元素需要从堆的顶部移动到底部，移动的距离等于堆的高度 $\log n$。

> **为什么每次和「较大的子节点」比**：若堆顶比某个子节点小，就应该和**更大**的那个交换——换上去的元素才能同时压住另一个孩子，交换后整棵子树才继续满足堆的性质。

## 2. 堆排序

### 2.1 堆排序算法思想

> **堆排序（Heap sort）基本思想**：
> 
> 利用堆的特性，将数组构建成大顶堆，然后重复取出堆顶元素（最大值）并调整堆结构，最终得到有序数组。

### 2.2 堆排序算法步骤

堆排序分为两个主要阶段：

**第一阶段：构建初始大顶堆**

1. 将原始数组视为完全二叉树
2. 从最后一个非叶子节点开始，自底向上进行下移调整（按「下标从大到小」的顺序，对每个节点做一次下移；最后一个非叶子节点的下标是 $\lfloor (n - 2) / 2 \rfloor$，对应代码里的 `(size - 2) // 2`）
3. 将数组转换为大顶堆

::: tabs#heapSortBuildMaxHeap

@tab <1>

![构建初始大顶堆 1](https://qcdn.itcharge.cn/images/20230831151620.svg)

@tab <2>

![构建初始大顶堆 2](https://qcdn.itcharge.cn/images/20230831151641.svg)

@tab <3>

![构建初始大顶堆 3](https://qcdn.itcharge.cn/images/20230831151703.svg)

@tab <4>

![构建初始大顶堆 4](https://qcdn.itcharge.cn/images/20230831151715.svg)

@tab <5>

![构建初始大顶堆 5](https://qcdn.itcharge.cn/images/20230831151725.svg)

@tab <6>

![构建初始大顶堆 6](https://qcdn.itcharge.cn/images/20230831151735.svg)

@tab <7>

![构建初始大顶堆 7](https://qcdn.itcharge.cn/images/20230831151749.svg)

:::

**第二阶段：重复提取最大值**

1. 交换堆顶元素与当前末尾元素
2. 堆长度减 $1$，末尾元素已排好序
3. 对新的堆顶元素进行下移调整，恢复堆的性质
4. 重复步骤 $1 \sim 3$，直到堆的大小为 $1$

> **为什么这么做能得到升序**：每次把堆顶（当前最大值）换到未排序区间的末尾，这个位置之后就不再参与调整。经过 $n - 1$ 次以后，数组从后往前依次是最大值、次大值……升序就自然形成了。整个过程只在原数组里交换，所以堆排序是**原地排序**，额外空间是 $O(1)$。

::: tabs#heapSortExchangeVal

@tab <1>

![交换元素，调整堆 1](https://qcdn.itcharge.cn/images/20230831162335.svg)

@tab <2>

![交换元素，调整堆 2](https://qcdn.itcharge.cn/images/20230831162346.svg)

@tab <3>

![交换元素，调整堆 3](https://qcdn.itcharge.cn/images/20230831162359.svg)

@tab <4>

![交换元素，调整堆 4](https://qcdn.itcharge.cn/images/20230831162408.svg)

@tab <5>

![交换元素，调整堆 5](https://qcdn.itcharge.cn/images/20230831162416.svg)

@tab <6>

![交换元素，调整堆 6](https://qcdn.itcharge.cn/images/20230831162424.svg)

@tab <7>

![交换元素，调整堆 7](https://qcdn.itcharge.cn/images/20230831162431.svg)

@tab <8>

![交换元素，调整堆 8](https://qcdn.itcharge.cn/images/20230831162440.svg)

@tab <9>

![交换元素，调整堆 9](https://qcdn.itcharge.cn/images/20230831162449.svg)

@tab <10>

![交换元素，调整堆 10](https://qcdn.itcharge.cn/images/20230831162457.svg)

@tab <11>

![交换元素，调整堆 11](https://qcdn.itcharge.cn/images/20230831162505.svg)

@tab <12>

![交换元素，调整堆 12](https://qcdn.itcharge.cn/images/20230831162512.svg)

:::

### 2.3 堆排序代码实现

```python
class MaxHeap:
    def __init__(self):
        self.max_heap = []
    
    def __buildMaxHeap(self, nums: [int]):
        # 将数组元素复制到堆中
        self.max_heap = nums.copy()
        size = len(nums)
        
        # 从最后一个非叶子节点开始，自底向上构建堆
        for i in range((size - 2) // 2, -1, -1):
            self.__shift_down(i, size)

    def maxHeapSort(self, nums: [int]) -> [int]:
        # 第一阶段：构建初始大顶堆
        self.__buildMaxHeap(nums)
        
        size = len(self.max_heap)
        # 第二阶段：重复提取最大值
        for i in range(size - 1, -1, -1):
            # 交换堆顶元素与当前末尾元素
            self.max_heap[0], self.max_heap[i] = self.max_heap[i], self.max_heap[0]
            # 对新的堆顶元素进行下移调整，堆的大小为 i
            self.__shift_down(0, i)
        
        # 返回排序后的数组
        return self.max_heap
    
    def __shift_down(self, i: int, n: int):
        # 下移调整：将节点与其较大的子节点比较并交换
        while 2 * i + 1 < n:
            left, right = 2 * i + 1, 2 * i + 2
            
            # 找出较大的子节点
            larger = left
            if right < n and self.max_heap[right] > self.max_heap[left]:
                larger = right
            
            # 如果当前节点小于较大子节点，则交换
            if self.max_heap[i] < self.max_heap[larger]:
                self.max_heap[i], self.max_heap[larger] = self.max_heap[larger], self.max_heap[i]
                i = larger
            else:
                break

class Solution:
    def sortArray(self, nums: [int]) -> [int]:
        return MaxHeap().maxHeapSort(nums)
```

### 2.4 堆排序算法分析

**时间复杂度分析**：

堆排序的时间复杂度由两个主要步骤组成：

1. **构建初始堆**：$O(n)$
   - 从最后一个非叶子节点开始，自底向上进行下移调整
   - 对于第 $i$ 层的节点，最多需要下移 $(\log n - i)$ 层
   - 第 $i$ 层有 $2^i$ 个节点
   - 总调整次数：$\sum_{i=0}^{\log n - 1} 2^i \cdot (\log n - i) = O(n)$

2. **重复提取最大值**：$O(n \log n)$
   - 需要进行 $n$ 次提取操作
   - 每次提取后需要下移调整，最坏情况下需要 $O(\log n)$ 时间
   - 总时间复杂度：$n \times O(\log n) = O(n \log n)$

**总时间复杂度**：$O(n) + O(n \log n) = O(n \log n)$

| 指标 | 复杂度 | 说明 |
|------|--------|------|
| **最佳时间复杂度** | $O(n \log n)$ | 无论数组状态如何，都需要构建堆和提取元素 |
| **最坏时间复杂度** | $O(n \log n)$ | 无论数组状态如何，都需要构建堆和提取元素 |
| **平均时间复杂度** | $O(n \log n)$ | 堆排序的时间复杂度与数据状态无关 |
| **空间复杂度** | $O(1)$ | 原地排序，只使用常数空间 |
| **稳定性** | 不稳定 | 调整堆、以及堆顶与末尾元素的长距离交换，都可能改变相等元素的相对顺序 |

**适用场景**：

- 大规模数据排序
- 内存受限的环境
- 需要稳定时间复杂度的场景
- 需要保证最坏情况下性能的场景

## 3. 总结

堆排序是一种基于堆数据结构的排序算法，利用堆的特性实现高效排序。

**核心思想**：

- 将数组构建成大顶堆，堆顶元素始终是最大值
- 重复取出堆顶元素并调整堆结构，最终得到有序数组

**算法步骤**：

1. **构建初始堆**：将数组转换为大顶堆
2. **重复提取**：交换堆顶与末尾元素，调整堆结构，逐步得到有序数组

- **优点**：
   - 时间复杂度稳定，始终为 $O(n \log n)$
   - 空间复杂度低，为 $O(1)$
   - 适合处理大规模数据
   - 原地排序，不需要额外空间
- **缺点**：
   - 不稳定排序
   - 常数因子较大，实际应用中可能比快速排序稍慢
   - 对缓存不友好，访问模式不够局部化

堆排序是一种同时具备 $O(n \log n)$ 时间复杂度和 $O(1)$ 空间复杂度的比较排序算法，在内存受限或需要稳定时间复杂度的场景下具有重要价值。

> **堆还有哪些用处**：除了排序，堆最常见的用途是**优先队列**（3.4 节）——不断插入元素、随时取出当前最值；以及「Top K」类问题：维护一个大小为 $k$ 的堆，求第 $k$ 大用小顶堆、求第 $k$ 小用大顶堆，时间 $O(n \log k)$，空间 $O(k)$。

## 练一练

### 0912. 排序数组

（中等）｜[力扣原题](https://leetcode.cn/problems/sort-an-array/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0900-0999/sort-an-array.md)

- **题意**：给你一个整数数组 `nums`，请将它按升序排列并返回。
- **提示**：直接套用本节的 `MaxHeap.maxHeapSort`，时间 $O(n \log n)$、空间 $O(1)$；注意 Python 里手写堆排序的常数较大，Python 可以用内置的 `heapq` 模块（小顶堆，存负数即可当大顶堆用）。

### 0215. 数组中的第K个最大元素

（中等）｜[力扣原题](https://leetcode.cn/problems/kth-largest-element-in-an-array/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0200-0299/kth-largest-element-in-an-array.md)

- **题意**：给定整数数组 `nums` 和整数 `k`，返回数组中第 `k` 个最大的元素（按排序后的顺序，不是第 `k` 个不同元素）。
- **提示**：维护一个大小为 `k` 的**小顶堆**：元素不足 `k` 个直接入堆；满了以后，若新元素比堆顶大，就弹出堆顶再入堆。遍历结束堆顶就是第 `k` 大，时间 $O(n \log k)$。也可以用快排的划分在平均 $O(n)$ 内解决。

### LCR 159. 库存管理 III

（简单）｜[力扣原题](https://leetcode.cn/problems/zui-xiao-de-kge-shu-lcof/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/LCR/zui-xiao-de-kge-shu-lcof.md)

- **题意**：给定数组 `stock` 和整数 `cnt`，返回库存中最小的 `cnt` 件商品，结果按升序排列。
- **提示**：求最小的 `cnt` 个，用大小为 `cnt` 的**大顶堆**：堆满后若新元素比堆顶小，就替换堆顶；最后把堆中元素取出排序即可。时间 $O(n \log cnt)$；也可以直接排序后取前 `cnt` 个。

- [排序算法题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E6%8E%92%E5%BA%8F%E7%AE%97%E6%B3%95%E9%A2%98%E7%9B%AE)