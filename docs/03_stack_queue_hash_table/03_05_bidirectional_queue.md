普通队列只允许「队尾进、队头出」，栈只允许「同一端进、同一端出」。如果队头和队尾**都能进、都能出**，这个结构就是双向队列（Deque，Double-Ended Queue）。它把栈和队列都当成了特例：只在一端进出就是栈，队尾进、队头出就是队列。Python 标准库里的 `collections.deque` 就是它，滑动窗口最大值、单调队列、0-1 BFS 等算法都会直接用到。

## 1. 双向队列简介

> **双向队列（Deque，Double-Ended Queue）**：一种线性表数据结构，允许在队列的两端进行插入和删除操作，既可以从队头入队/出队，也可以从队尾入队/出队。

### 1.1 基本概念

双向队列可以看作是栈和队列的结合体，具有以下特点：

- **队头（front）**：队列的前端，可以进行插入和删除操作
- **队尾（rear）**：队列的后端，也可以进行插入和删除操作
- **空队列**：没有任何数据元素的双向队列

### 1.2 核心特性

双向队列的操作遵循 **双端操作** 的原则：

- 可以在队列的两端进行插入和删除操作
- 既具有栈的「后进先出」特性，又具有队列的「先进先出」特性
- 提供了比普通队列更灵活的操作方式

### 1.3 基本操作

双向队列支持以下基本操作（括号里是对应的 Python `deque` 方法）：

| 操作 | 说明 | `collections.deque` |
|------|------|---------------------|
| **队头入队（push_front）** | 在队头插入元素 | `appendleft(x)` |
| **队头出队（pop_front）** | 从队头删除并返回元素 | `popleft()` |
| **队尾入队（push_back）** | 在队尾插入元素 | `append(x)` |
| **队尾出队（pop_back）** | 从队尾删除并返回元素 | `pop()` |
| **查看队头元素（peek_front）** | 查看队头元素但不删除 | `dq[0]` |
| **查看队尾元素（peek_back）** | 查看队尾元素但不删除 | `dq[-1]` |

## 2. 双向队列的实现方式

双向队列可以通过 **顺序存储** 和 **链式存储** 两种方式实现。由于双向队列需要在两端以 $O(1)$ 时间插入、删除，两种实现都做了针对性设计：链式存储用双链表 + 首尾哨兵，顺序存储用循环数组。实际编程中直接用 `collections.deque` 即可，但理解这两种实现对做「设计双端队列」类题目（如 0641）很重要。

### 2.1 链式存储双向队列

链式存储是双向队列最常用的实现方式，使用双向链表结构，每个节点都有指向前后节点的指针。

#### 2.1.1 链式存储双向队列的基本描述

我们使用双向链表实现双向队列：

- **节点结构**：每个节点包含数据域和两个指针域（`prev` 和 `next`）
- **头尾指针**：维护指向队头节点和队尾节点的指针
- **哨兵节点**：在队头、队尾各放一个哨兵节点，并让它们互相连接。所有入队、出队操作都变成「在某个节点前/后插入或删除」，不用单独判断空队列、操作头节点等边界情况

初始时两个哨兵相连：`head <-> tail`，空队列的判断就是 `head.next is tail`（代码里用 `size == 0` 也可以）。

#### 2.1.2 链式存储双向队列的实现代码

```python
class Node:
    """双向链表节点"""
    def __init__(self, value):
        self.value = value     # 节点值
        self.prev = None       # 指向前一个节点的指针
        self.next = None       # 指向后一个节点的指针


class Deque:
    """链式存储双向队列实现"""
    def __init__(self):
        # 头尾哨兵节点，初始互相连接
        self.head = Node(0)
        self.tail = Node(0)
        self.head.next = self.tail
        self.tail.prev = self.head
        self.size = 0

    def is_empty(self):
        return self.size == 0

    def get_size(self):
        return self.size

    def push_front(self, value):
        """队头入队：插在 head 哨兵之后"""
        new_node = Node(value)
        first = self.head.next
        new_node.next = first
        new_node.prev = self.head
        first.prev = new_node
        self.head.next = new_node
        self.size += 1

    def push_back(self, value):
        """队尾入队：插在 tail 哨兵之前"""
        new_node = Node(value)
        last = self.tail.prev
        new_node.prev = last
        new_node.next = self.tail
        last.next = new_node
        self.tail.prev = new_node
        self.size += 1

    def pop_front(self):
        """队头出队：删除 head 哨兵之后的节点"""
        if self.is_empty():
            raise Exception('Deque is empty')
        node = self.head.next
        self.head.next = node.next
        node.next.prev = self.head
        self.size -= 1
        return node.value

    def pop_back(self):
        """队尾出队：删除 tail 哨兵之前的节点"""
        if self.is_empty():
            raise Exception('Deque is empty')
        node = self.tail.prev
        self.tail.prev = node.prev
        node.prev.next = self.tail
        self.size -= 1
        return node.value

    def peek_front(self):
        if self.is_empty():
            raise Exception('Deque is empty')
        return self.head.next.value

    def peek_back(self):
        if self.is_empty():
            raise Exception('Deque is empty')
        return self.tail.prev.value
```

- **时间复杂度**：所有操作均为 $O(1)$
- **空间复杂度**：$O(n)$，每个元素占一个节点；两个哨兵是常数开销

> `collections.deque` 内部并不是一个纯粹的链表：它由多个固定大小的数组块串起来，既保留了链表「两端 $O(1)$ 增删、不需要连续大内存」的优点，又比每个元素单独一个节点有更好的缓存局部性。

### 2.2 顺序存储双向队列

顺序存储双向队列可以使用数组实现，但需要处理**循环**问题：如果每次从队头入队都把前面的空间空出来、只用后面的下标，数组很快就会「假溢出」。解决办法是首尾相接，用取模运算回绕。

#### 2.2.1 顺序存储双向队列的基本描述

使用循环数组实现双向队列：

- **数组结构**：使用固定大小的数组存储元素
- **指针约定**：`front` 指向队头元素的位置，`rear` 指向**下一个队尾元素将要写入的位置**
- **循环处理**：任何指针移动都通过 `% capacity` 取模回绕

这里用 `size` 单独记录元素个数，而不是用 `front == rear` 判断，是因为在循环数组里 `front == rear` 既可能是空队列，也可能是满队列，单看两个指针无法区分。

#### 2.2.2 顺序存储双向队列的实现代码

```python
class Deque:
    """顺序存储（循环数组）双向队列实现"""
    def __init__(self, capacity=100):
        self.capacity = capacity
        self.queue = [None] * capacity
        self.front = 0        # 队头元素所在下标
        self.rear = 0         # 下一个队尾元素写入的下标
        self.size = 0         # 队列大小

    def is_empty(self):
        return self.size == 0

    def is_full(self):
        return self.size == self.capacity

    def get_size(self):
        return self.size

    def push_front(self, value):
        """队头入队：front 向前回绕一格"""
        if self.is_full():
            raise Exception('Deque is full')
        self.front = (self.front - 1) % self.capacity
        self.queue[self.front] = value
        self.size += 1

    def push_back(self, value):
        """队尾入队：写入 rear，然后 rear 向后退一格"""
        if self.is_full():
            raise Exception('Deque is full')
        self.queue[self.rear] = value
        self.rear = (self.rear + 1) % self.capacity
        self.size += 1

    def pop_front(self):
        """队头出队：front 向后退一格"""
        if self.is_empty():
            raise Exception('Deque is empty')
        value = self.queue[self.front]
        self.front = (self.front + 1) % self.capacity
        self.size -= 1
        return value

    def pop_back(self):
        """队尾出队：rear 先向前回绕一格，再取元素"""
        if self.is_empty():
            raise Exception('Deque is empty')
        self.rear = (self.rear - 1) % self.capacity
        value = self.queue[self.rear]
        self.size -= 1
        return value

    def peek_front(self):
        if self.is_empty():
            raise Exception('Deque is empty')
        return self.queue[self.front]

    def peek_back(self):
        if self.is_empty():
            raise Exception('Deque is empty')
        return self.queue[(self.rear - 1) % self.capacity]
```

- **时间复杂度**：所有操作均为 $O(1)$

为了看清 `front`、`rear` 的移动，以 `capacity = 3` 为例：

```text
初始：queue = [-, -, -]，front = 0，rear = 0，size = 0

push_back(1)  → queue = [1, -, -]，front = 0，rear = 1，size = 1
push_front(2) → front = (0 - 1) % 3 = 2，queue = [1, -, 2]，rear = 1，size = 2
                此时队列从队头到队尾是 2 → 1
push_back(3)  → queue = [1, 3, 2]，rear = (1 + 1) % 3 = 2，size = 3（满）
peek_front()  → queue[front] = queue[2] = 2
peek_back()   → queue[(rear - 1) % 3] = queue[1] = 3
pop_front()   → 返回 2，front = (2 + 1) % 3 = 0，size = 2
此时从队头到队尾是 1 → 3
```

注意 Python 中负数取模会自动得到非负结果，例如 `(0 - 1) % 3` 等于 `2`，不用额外加 `capacity` 修正。

### 2.3 两种实现方式对比

| 特性 | 链式存储（双链表） | 顺序存储（循环数组） |
|------|-------------------|---------------------|
| 两端操作时间复杂度 | $O(1)$ | $O(1)$ |
| 空间利用率 | 按需分配，每个节点多两个指针开销 | 固定大小，可能预留空闲槽位 |
| 扩容操作 | 无需扩容，但每个节点都要单独分配 | 满时需要重新分配并搬移全部元素 $O(n)$ |
| 内存碎片 | 可能产生碎片 | 较少 |
| 实现复杂度 | 指针较多，需处理哨兵和断链顺序 | 下标取模，逻辑更集中 |
| 缓存性能 | 较差（节点分散在内存中） | 较好（连续数组） |

### 2.4 Python 标准库中的 `deque`

实际写题和工程中不需要手写上面两种结构，直接用 `collections.deque` 即可：

```python
from collections import deque

dq = deque([1, 2, 3])

dq.append(4)        # 队尾入队：1, 2, 3, 4
dq.appendleft(0)    # 队头入队：0, 1, 2, 3, 4
dq.pop()            # 队尾出队，返回 4
dq.popleft()        # 队头出队，返回 0

dq[0]               # 查看队头，O(1)
dq[-1]              # 查看队尾，O(1)

# 限制长度：超过长度时自动从队头丢弃最旧的元素
window = deque(maxlen=3)
for x in range(1, 6):
    window.append(x)
print(list(window))  # [3, 4, 5]
```

使用要点：

- `append` / `pop` / `appendleft` / `popleft` 都是 $O(1)$；`dq[0]`、`dq[-1]` 也是 $O(1)$。
- **不要频繁用 `dq[i]` 访问中间元素**：`deque` 按下标访问需要从头或尾走过去，最坏 $O(n)$；需要随机访问时应该用 `list`。
- `deque(maxlen=k)` 在滑动窗口类题目里很好用，但「求窗口最大值」仍需要自己维护单调性，不能只靠 `maxlen`。

## 3. 经典例题：设计循环双端队列

### 3.1 题目链接

- [641. 设计循环双端队列 - 力扣（LeetCode）](https://leetcode.cn/problems/design-circular-deque/)

### 3.2 题目大意

**描述**：设计实现双端队列。

**要求**：实现 `MyCircularDeque` 类：

- `MyCircularDeque(int k)`：构造函数，双端队列最大为 $k$（$k \ge 1$）。
- `boolean insertFront(int value)`：将一个元素添加到双端队列头部。如果操作成功返回 `true`，否则返回 `false`。
- `boolean insertLast(int value)`：将一个元素添加到双端队列尾部。如果操作成功返回 `true`，否则返回 `false`。
- `boolean deleteFront()`：从双端队列头部删除一个元素。如果操作成功返回 `true`，否则返回 `false`。
- `boolean deleteLast()`：从双端队列尾部删除一个元素。如果操作成功返回 `true`，否则返回 `false`。
- `int getFront()`：从双端队列头部获得一个元素。如果双端队列为空，返回 `-1`。
- `int getRear()`：获得双端队列的最后一个元素。如果双端队列为空，返回 `-1`。
- `boolean isEmpty()`：如果双端队列为空，则返回 `true`，否则返回 `false`。
- `boolean isFull()`：如果双端队列满了，则返回 `true`，否则返回 `false`。

### 3.3 解题思路

#### 思路 1：循环数组

使用数组实现循环双端队列，通过头尾指针和取模运算实现循环操作。和 2.2 的顺序存储实现完全一致，只需要按题目接口返回布尔值：

- 插入前先判断 `isFull()`，满了返回 `false`；
- 删除前先判断 `isEmpty()`，空了返回 `false`；
- `getFront` / `getRear` 在空时返回 `-1`，否则返回 `queue[front]` / `queue[(rear - 1) % k]`。

#### 思路 1：代码

```python
class MyCircularDeque:
    def __init__(self, k: int):
        self.capacity = k
        self.queue = [0] * k
        self.front = 0        # 队头元素所在下标
        self.rear = 0         # 下一个队尾元素写入的下标
        self.size = 0         # 队列大小

    def insertFront(self, value: int) -> bool:
        """在队头插入元素"""
        if self.isFull():
            return False
        self.front = (self.front - 1) % self.capacity
        self.queue[self.front] = value
        self.size += 1
        return True

    def insertLast(self, value: int) -> bool:
        """在队尾插入元素"""
        if self.isFull():
            return False
        self.queue[self.rear] = value
        self.rear = (self.rear + 1) % self.capacity
        self.size += 1
        return True

    def deleteFront(self) -> bool:
        """删除队头元素"""
        if self.isEmpty():
            return False
        self.front = (self.front + 1) % self.capacity
        self.size -= 1
        return True

    def deleteLast(self) -> bool:
        """删除队尾元素"""
        if self.isEmpty():
            return False
        self.rear = (self.rear - 1) % self.capacity
        self.size -= 1
        return True

    def getFront(self) -> int:
        """获取队头元素"""
        if self.isEmpty():
            return -1
        return self.queue[self.front]

    def getRear(self) -> int:
        """获取队尾元素（rear 是下一个写入位置，所以队尾在 rear - 1）"""
        if self.isEmpty():
            return -1
        return self.queue[(self.rear - 1) % self.capacity]

    def isEmpty(self) -> bool:
        return self.size == 0

    def isFull(self) -> bool:
        return self.size == self.capacity
```

#### 思路 1：复杂度分析

- **时间复杂度**：所有操作均为 $O(1)$
- **空间复杂度**：$O(k)$，其中 $k$ 为队列的容量，因为底层用定长数组实现

## 4. 总结

### 4.1 优点

- **操作灵活**：支持在队列两端进行插入和删除操作
- **效率高**：所有基本操作的时间复杂度均为 $O(1)$
- **功能强大**：可以模拟栈和队列的行为
- **应用广泛**：在滑动窗口、单调队列、0-1 BFS 等算法中发挥重要作用

### 4.2 缺点

- **实现复杂**：相比普通队列，手写时需要处理两端指针和循环回绕
- **内存开销**：链式实现每个节点都要额外的 `prev`、`next` 指针
- **缓存性能**：链式实现在缓存性能上不如数组实现

### 4.3 适用场景

- **滑动窗口问题**：如滑动窗口最大值（0239）、和至少为 K 的最短子数组（0862）
- **单调队列**：维护单调递增或递减序列，队头取最值、队尾淘汰元素
- **双端操作**：需要在序列两端频繁插入、删除的场景
- **算法优化**：0-1 BFS 中，边权为 0 的节点入队头、边权为 1 的节点入队尾

### 4.4 常见易错点

- **`front == rear` 不能同时用来判空和判满**：循环数组中这两种状态都可能出现，加一个 `size` 最省心。
- **`rear` 指向的是下一个写入位置**：所以队尾元素是 `(rear - 1) % capacity`，不是 `queue[rear]`；`deleteLast` 也要先把 `rear` 往前退一格再删除。
- **取模的时机**：插入 `front` 先减再写，插入 `rear` 先写再加；删除 `front` 先读再前移，删除 `rear` 先退再读。
- **链式实现注意断链顺序**：删除节点时先改前驱的 `next` 和后继的 `prev`，不要先改自己；哨兵节点的存在可以让这些操作不用特判空表。

## 练一练

### 0239. 滑动窗口最大值

（困难）｜[力扣原题](https://leetcode.cn/problems/sliding-window-maximum/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0200-0299/sliding-window-maximum.md)

- **题意**：给你一个整数数组 `nums` 和一个大小为 $k$ 的滑动窗口，窗口从数组最左侧移动到最右侧，每次向右移动一位。返回每个窗口中的最大值。
- **提示**：用双端队列维护「下标单调递减」的候选最大值：队头是当前窗口最大值；每步先弹出已经滑出窗口的队头下标，再从队尾弹出所有值小于当前元素的下标，最后把当前下标放入队尾。时间是 $O(n)$。

### 0641. 设计循环双端队列

（中等）｜[力扣原题](https://leetcode.cn/problems/design-circular-deque/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0600-0699/design-circular-deque.md)

- **题意**：设计实现 `MyCircularDeque`，支持构造函数 `MyCircularDeque(k)`、`insertFront`、`insertLast`、`deleteFront`、`deleteLast`、`getFront`、`getRear`、`isEmpty`、`isFull`，插入/删除成功返回 `true`，空队列取元素返回 `-1`。
- **提示**：就是本篇第 3 节的代码；重点写对 `front`、`rear` 的取模移动顺序和「队尾是 `(rear - 1) % k`」。

### 0862. 和至少为 K 的最短子数组

（困难）｜[力扣原题](https://leetcode.cn/problems/shortest-subarray-with-sum-at-least-k/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0800-0899/shortest-subarray-with-sum-at-least-k.md)

- **题意**：给你一个整数数组 `nums` 和一个整数 $k$，找出 `nums` 中和至少为 $k$ 的最短非空子数组，返回其长度；如果不存在，返回 `-1`。
- **提示**：先求前缀和 `pre`，问题变成找 $i < j$ 使 `pre[j] - pre[i] >= k` 且 $j - i$ 最小。用双端队列维护下标递增、前缀和也递增的候选集合：先看队头是否满足条件并更新答案，再把尾部前缀和更大的下标弹出（它们更晚且更大，不会更好）。

### 0901. 股票价格跨度

（中等）｜[力扣原题](https://leetcode.cn/problems/online-stock-span/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0900-0999/online-stock-span.md)

- **题意**：设计 `StockSpanner` 类收集每日股票报价，`next(price)` 返回当日价格的跨度：从今天往回数、价格小于或等于今天价格的连续天数。
- **提示**：用栈或双端队列维护 `(价格, 跨度)` 对；处理今天价格时，把队尾价格小于或等于今天价格的条目依次弹出并累加它们的跨度，再加 1 即今天跨度，最后把新条目压回队尾。每个元素只进出一次，均摊 $O(1)$。

### 0232. 用栈实现队列

（简单）｜[力扣原题](https://leetcode.cn/problems/implement-queue-using-stacks/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0200-0299/implement-queue-using-stacks.md)

- **题意**：仅用两个栈实现先入先出的队列，支持 `push`、`pop`、`peek`、`empty`。
- **提示**：一个入队栈 `in`，一个出队栈 `out`；入队直接压入 `in`；出队或取队头时，如果 `out` 为空，就把 `in` 中的元素依次倒进 `out`，再对 `out` 操作。每个元素均摊只倒一次，均摊 $O(1)$。

### 0225. 用队列实现栈

（简单）｜[力扣原题](https://leetcode.cn/problems/implement-stack-using-queues/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0200-0299/implement-stack-using-queues.md)

- **题意**：仅用两个队列实现后入先出的栈，支持 `push`、`top`、`pop`、`empty`。
- **提示**：每次 `push` 时，先把新元素放进辅助队列，再把主队列中已有的元素全部依次移到辅助队列，最后交换两个队列的角色；这样主队列的队头永远是栈顶。`push` 是 $O(n)$，`pop`、`top`、`empty` 是 $O(1)$。

- [双向队列基础题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E5%8F%8C%E5%90%91%E9%98%9F%E5%88%97%E5%9F%BA%E7%A1%80%E9%A2%98%E7%9B%AE)
