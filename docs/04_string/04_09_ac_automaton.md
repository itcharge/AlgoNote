单模式串匹配一次只能找一个模式：如果手上有几千个敏感词、想在一篇文章里把它们全部找出来，把 KMP 或 Horspool 各跑一遍就意味着把文章扫几千遍。AC 自动机换了一个组织方式——把所有模式串塞进一棵字典树里共享前缀，再给每个节点配一条类似 KMP 的失配指针（fail），于是**整篇文章只需要从头到尾扫一遍**，就能同时报告所有模式串出现的位置。它本质上就是「4.8 字典树」和「4.4 KMP 的失配思想」的组合，也是多模式串匹配的标准答案。

## 1. AC 自动机简介

> **AC 自动机（Aho-Corasick Automaton）**：由 Alfred V. Aho 和 Margaret J. Corasick 于 1975 年在贝尔实验室提出，是最著名的多模式匹配算法之一。
>
> - **核心思想**：以 **字典树（Trie）** 为基础，结合 **KMP 算法的失配指针思想**，构建一个能够同时匹配多个模式串的有限状态自动机。当在文本串中匹配失败时，通过失配指针快速跳转到下一个可能匹配的状态，避免重复比较，实现高效的多模式匹配。

### 1.1 多模式匹配的难点

在实际应用中，常常需要在文本中一次性查找多个模式串（如敏感词过滤、病毒特征码检测、DNA 序列分析等）。

设文本串长度为 $n$，共有 $k$ 个模式串、总长度为 $m$（即各模式串长度之和），最长模式串长度为 $L$。几种朴素做法都慢在哪：

- **逐个模式串跑 KMP**：每个模式串都要把文本完整扫一遍，总时间 $O(kn + m)$。$k$ 上千、$n$ 上百万时就是十亿量级，不可接受。
- **逐个模式串跑暴力匹配（BF）**：最坏 $O(k \cdot n \cdot L)$，更慢。
- **只用字典树（Trie）**：把所有模式串插进 Trie 共享前缀，然后从文本串的**每个位置**出发沿树往下走，一旦失配就回到根重新开始。一次尝试最多走 $L$ 步，文本有 $n$ 个起点，最坏 $O(nL)$，而且相邻起点之间大量前缀被重复走了一遍。

这三种做法的共同浪费在于：明明上一段文本已经匹配出了很长的前缀，一失配却全部丢掉、从头再来。

### 1.2 AC 自动机高效匹配原理

AC 自动机能够高效解决多模式匹配问题，其核心思想是：将所有模式串构建为一棵字典树（Trie），并为每个节点设置失配指针（fail 指针），结合 KMP 算法的失配机制，实现对文本串的一次扫描即可同时匹配多个模式串。

AC 自动机的主要流程如下：

1. **构建字典树（Trie）**：将所有模式串插入字典树，充分利用公共前缀，节省空间和比较次数。
2. **构建失配指针（fail 指针）**：借鉴 KMP 算法思想，用 BFS 为字典树中每个节点计算 fail 指针，指向当前节点对应字符串的最长可用后缀节点，实现匹配失败时的快速跳转，避免重复比较。
3. **一次扫描文本串进行匹配**：只需从头到尾扫描一遍文本串，利用字典树和失配指针的协同作用，即可高效找到所有模式串的出现位置。

三步做完后，总时间为 $O(m + n + k)$（$k$ 为匹配到的模式串个数，使用「输出链接」优化后达到；见 2.4 节），空间为 $O(m)$，与文本长度 $n$ 无关。相比「对每个模式串逐一遍历文本」的 $O(kn)$，文本串只扫一遍是数量级的提升。

## 2. AC 自动机原理

下面用一个简单例子来直观理解 AC 自动机的原理。

> **例子**：给定 5 个模式串：`say`、`she`、`shr`、`he`、`her`，文本串为 `yasherhs`。
>
> **目标**：找出文本中所有出现的模式串及其起始位置。

### 2.1 构建字典树（Trie）

我们先把所有模式串插入到一棵字典树中。字典树就像一棵「分叉的路」：每条边上一个字符，从根到某节点的路径拼起来，就是一个字符串（或某个模式串的前缀）。共享前缀的模式串会共用同一段路径：

```
root
├── s
│   ├── a
│   │   └── y   （say 结束）
│   └── h
│       ├── e   （she 结束）
│       └── r   （shr 结束）
└── h
    └── e       （he 结束）
        └── r   （her 结束）
```

这棵树一共有 10 个节点（含根）。注意 `she` 和 `he` 分别挂在两棵不同的子树下，但 `he` 恰好是 `she` 的后缀——这个巧合正是失配指针要利用的东西。

### 2.2 构造失配指针

失配指针（fail 指针）是 AC 自动机的关键。它借鉴 KMP 算法的思想，为每个节点指向其「最长可用后缀」在字典树中的节点，实现失配时的快速跳转。

#### 2.2.1 失配指针的定义

节点 $v$ 代表从根走到 $v$ 的路径拼成的字符串，记作 $str(v)$。$fail(v)$ 指向满足下面三个条件的节点 $u$：

1. $str(u)$ 是 $str(v)$ 的**真后缀**（后缀但不等于自身）；
2. $str(u)$ 同时是「某个模式串的前缀」，也就是 $u$ 确实在字典树中；
3. 在所有满足 1、2 的节点里，$u$ 的深度最大（即 $str(u)$ 最长）。

如果不存在这样的非空后缀，就让 $fail(v)$ 指向根节点（根代表空串，空串是任意字符串的后缀）。

> **为什么要加第 2 条限制？** 因为失配跳过去之后，要能从这个前缀继续往下匹配模式串。如果跳到一个「在文本里出现过、但根本不在字典树里」的后缀，等于站在了一个不存在的节点上，没法继续。所以只认「字典树里存在的后缀」。

#### 2.2.2 构造规则（BFS 逐层计算）

1. **根节点**：$fail(root)$ 设为空指针 `None`（只是个终止标记，指向它本身会死循环）。
2. **根的直接子节点**：$fail$ 都指向根节点。单个字符没有非空真后缀。
3. **其余节点**：设节点 $v$ 是节点 $u$ 通过字符 $c$ 的子节点。从 $f = fail(u)$ 出发：
   - 若 $f$ 有字符 $c$ 的子节点，则 $fail(v)$ = 那个子节点；
   - 否则令 $f = fail(f)$ 继续往上跳，直到某层找到 $c$ 子节点，或一直退到根仍没有，此时 $fail(v) = root$。

**为什么这样算出来的是最长真后缀？** $str(v) = str(u) + c$，它去掉最后一个 $c$ 后剩下的部分就是 $str(u)$ 的某个后缀。而 $str(u)$ 的所有「在树中存在」的后缀，从长到短恰好就是 $fail(u), fail(fail(u)), \dots, root$ 这条链。所以从 $fail(u)$ 起沿 fail 链往上走，就是在**从长到短**枚举候选；第一个带有 $c$ 子节点的候选，配上 $c$ 必然是最长的可用后缀。

**为什么要用 BFS（队列）而不是随便顺序？** 因为计算 $fail(v)$ 要用到 $fail(父节点)$，而 fail 指针永远指向深度严格更小的节点。按层（广度优先）遍历，保证父节点的 fail 一定已经算好。

#### 2.2.3 构造示例

沿用 `["say", "she", "shr", "he", "her"]` 这 5 个模式串，逐个看 fail 指针：

- `s`、`h`：根的直接子节点 → `fail` 都指向 `root`。
- `sa`：父节点 `s` 的 fail 是 `root`，`root` 没有 `a` 子节点 → `fail(sa) = root`。
- `sh`：父节点 `s` 的 fail 是 `root`，`root` 有 `h` 子节点 → `fail(sh) = h`。
- `say`：父节点 `sa` 的 fail 是 `root`，`root` 没有 `y` 子节点 → `fail(say) = root`。
- `she`：父节点 `sh` 的 fail 是 `h`，`h` 有 `e` 子节点 → `fail(she) = he`。
- `shr`：父节点 `sh` 的 fail 是 `h`，`h` 没有 `r` 子节点；再跳到 `fail(h) = root`，`root` 也没有 `r` 子节点 → `fail(shr) = root`。
- `he`：父节点 `h` 的 fail 是 `root`，`root` 没有 `e` 子节点 → `fail(he) = root`。
- `her`：父节点 `he` 的 fail 是 `root`，`root` 没有 `r` 子节点 → `fail(her) = root`。

![AC 自动机：字典树与失配指针（只有 sh→h 和 she→he 两个 fail 不指向 root）](https://qcdn.itcharge.cn/images/fig-4-03.svg)

从图中可以一眼看出 9 个节点的 fail 指向：只有 `sh → h` 和 `she → he` 两条指向了别的节点，其余全部回到 `root`。`she → he` 尤其重要：它说明 `he` 既是模式串、又是 `she` 的后缀，所以匹配到 `she` 的时候应当同时报告 `he`。

#### 2.2.4 失配指针的作用

失配指针的主要作用是：

1. **快速跳转**：匹配失败时，不需要回到根节点重新开始，而是直接跳到「已匹配部分的最长可用后缀」。
2. **避免重复比较**：已匹配的那段文本中，能当作新起点的最长部分被保留了下来，之前比较过的字符不必再比一遍。
3. **保证匹配连续性**：跳转后当前节点仍然代表某个模式串的前缀，可以接着往下走，不会漏掉任何潜在匹配。

### 2.3 文本串匹配过程

有了字典树和失配指针，我们就可以进行高效的文本串匹配了。匹配时用一个指针 `node` 表示「当前匹配到的最长前缀对应哪个节点」，初始为根节点。

#### 2.3.1 匹配算法流程

1. **初始化**：`node = root`。
2. **读入文本串的每个字符 $c$**：
   - 如果 `node` 是根节点，或者 `node` 有字符 $c$ 的子节点，跳到第 3 步；
   - 否则令 `node = fail(node)` 继续尝试，直到 `node` 是根节点或找到 $c$ 子节点为止。
3. **转移**：若 `node` 有 $c$ 子节点，则 `node` 移动到该子节点；否则（此时 `node` 已经是根且根也没有 $c$ 子节点）保持在根节点。
4. **检测输出**：从当前 `node` 出发，沿 fail 链逐级往上检查，凡是 `is_end` 为真的节点，都代表一个模式串刚好在当前位置结束，记录它的内容与起点。
5. **扫描完整个文本串后结束**，返回所有匹配结果。

为什么匹配主循环是 $O(n)$ 的？把「当前节点的深度」当作水位：每成功下移一次，深度 $+1$；while 里每沿 fail 跳一次，深度至少 $-1$（fail 指向严格更短的字符串）。扫描 $n$ 个字符，深度总共最多增加 $n$，所以整趟扫描中「沿 fail 跳」的总次数不会超过 $n$。这就是 AC 自动机不用回退文本指针的原因。

#### 2.3.2 匹配过程示例

以文本串 `yasherhs` 为例（下标从 0 开始），演示匹配过程：

| 字符（下标） | 跳转情况 | 到达节点 | 本轮输出 |
| --- | --- | --- | --- |
| `y`（0） | 根没有 `y` 子节点，停在根 | `root` | 无 |
| `a`（1） | 根没有 `a` 子节点，停在根 | `root` | 无 |
| `s`（2） | 根有 `s` 子节点，直接下移 | `s` | 无 |
| `h`（3） | `s` 有 `h` 子节点，直接下移 | `sh` | 无 |
| `e`（4） | `sh` 有 `e` 子节点，直接下移 | `she` | `she`（起点 2）、`he`（起点 3） |
| `r`（5） | `she` 没有 `r` 子节点 → fail 跳到 `he`，`he` 有 `r` 子节点 | `her` | `her`（起点 3） |
| `h`（6） | `her` 没有 `h` 子节点 → fail 跳到 `root`，根有 `h` 子节点 | `h` | 无 |
| `s`（7） | `h` 没有 `s` 子节点 → fail 跳到 `root`，根有 `s` 子节点 | `s` | 无 |

**最终结果**：在文本串 `yasherhs` 中找到模式串 `she`（第 3~5 个字符，0 起步下标 2）、`he`（第 4~5 个字符，下标 3）、`her`（第 4~6 个字符，下标 3）。注意第 5 步读入 `r` 时，`she` 失配后并没有回到根，而是跳到 `he` 再走一步到 `her`——这一跳同时省掉了重新比较 `h`、`e` 的工作，并把 `her` 找了出来。

### 2.4 用输出链接加速「找所有匹配」

2.3 节的第 4 步是「沿 fail 链逐级往上检查」。如果模式串之间后缀关系很深，例如模式串是 `a`、`aa`、`aaa`、…、`a^L`（共 $L$ 个，总长 $O(L^2)$），文本是 $a^n$，那么每读一个字符，沿 fail 链都要经过 $L$ 个节点才收集完输出，整趟扫描最坏 $O(nL)$。虽然答案本身就有个数限制，但中途经过的那些「不是单词结尾」的节点是白走的。

解决办法是再给每个节点算一个**输出链接** `out`，直接指向 fail 链上**最近的那个单词结尾节点**，跳过中间所有非结尾节点：

```python
# 前置：build_fail 已经算好每个节点的 fail；TrieNode 需要多一个 self.out = None 字段
def build_output_link(root):
    q = deque([root])
    while q:
        v = q.popleft()
        for child in v.children.values():
            f = child.fail
            # fail 指向的节点本身就是单词结尾，就直接连它；否则继承它的输出链接
            child.out = f if f.is_end else f.out
            q.append(child)
```

这样匹配时：

```python
# 沿着输出链接收集所有以当前位置结尾的模式串
t = node if node.is_end else node.out
while t is not None and t is not root:
    result.append((i - len(t.word) + 1, t.word))
    t = t.out
```

每跳一次都恰好报告一个匹配，收集输出的代价与输出个数 $k$ 成正比，总时间就变成 $O(n + m + k)$。下文第 3 节的主代码为了直观仍采用「沿 fail 链逐级检查」的写法，理解了这里的优化后，两者可以互相替换。

## 3. AC 自动机代码实现

下面用「函数 + 节点对象」的形式实现，拆成建树、建 fail、扫描三段，每段都可以单独测试。

### 3.1 节点定义与插入模式串

```python
from collections import deque


class TrieNode:
    def __init__(self):
        self.children = {}      # 子节点：字符 -> TrieNode
        self.fail = None        # 失配指针：指向最长可用后缀节点
        self.out = None         # 输出链接：指向 fail 链上最近的单词结尾节点（2.4 节优化用）
        self.is_end = False     # 是否为某个模式串的结尾
        self.word = ""          # 如果是结尾，存储对应的模式串


def add_word(root, word):
    """把一个模式串插入字典树"""
    node = root
    for ch in word:
        if ch not in node.children:
            node.children[ch] = TrieNode()
        node = node.children[ch]
    node.is_end = True      # 标记单词结尾
    node.word = word        # 记录完整模式串
```

插入阶段只是纯粹的字典树操作，和 4.8 节完全一样：顺着字符走，缺失就新建节点，最后在终点打上「单词结尾」标记。

### 3.2 构建失配指针（BFS）

```python
def build_fail(root):
    """按 BFS 层序为每个节点计算 fail 指针（根节点的 fail 保持 None）"""
    q = deque()
    # 1. 根的所有直接子节点，fail 都指向根
    for child in root.children.values():
        child.fail = root
        q.append(child)

    # 2. 层序遍历，利用「父节点的 fail 已经算好」来算子节点的 fail
    while q:
        node = q.popleft()
        for ch, child in node.children.items():
            # 从父节点的 fail 开始，沿 fail 链找第一个有 ch 子节点的节点
            f = node.fail
            while f is not root and ch not in f.children:
                f = f.fail
            # 找到了就指向那个子节点，退到根仍没有就指向根
            if ch in f.children:
                child.fail = f.children[ch]
            else:
                child.fail = root
            q.append(child)
```

几处细节：

- 第 2 步里 `f` 的初始值是 `node.fail`，而根的直接子节点在第一步入队时已经设好 `fail = root`，所以 `f` 永远不会是 `None`，不需要额外判空。
- 循环条件 `f is not root` 保证不会越过根继续访问 `root.fail`（它是 `None`）；退到根后退出循环，由后面的 `if` 决定是接根的子节点还是回到根。
- 每个节点只会入队、出队一次，所以这段代码的循环体执行次数是线性的。

### 3.3 扫描文本串

```python
def search(root, text):
    """在 text 中查找所有模式串，返回列表 [(起始下标, 模式串), ...]"""
    result = []
    node = root
    for i, ch in enumerate(text):
        # 失配：沿 fail 链回退，直到根或找到 ch 子节点
        while node is not root and ch not in node.children:
            node = node.fail
        # 转移：根或回退后的节点有 ch 子节点就走过去
        if ch in node.children:
            node = node.children[ch]
        # 否则留在根节点（node 此时仍是 root）

        # 输出：当前节点及沿 fail 链上的所有单词结尾都匹配成功
        t = node
        while t is not root:
            if t.is_end:
                # 当前位置 i 是结尾，起点 = i - 长度 + 1
                result.append((i - len(t.word) + 1, t.word))
            t = t.fail
    return result
```

- 返回值的第一个分量是**起始下标**（从 0 开始），这样调用方不用自己再减长度。
- 输出顺序是「按结束位置从前往后、同一位置上从长到短（沿 fail 链从当前节点往上）」，例如 `she` 先于 `he` 被报告。
- 如果只需要判断「有没有出现」，可以在第一次 `is_end` 时立刻返回。

### 3.4 完整示例与测试

把三段拼起来，跑一遍 2.3 节的例子：

```python
if __name__ == "__main__":
    root = TrieNode()
    for word in ["say", "she", "shr", "he", "her"]:
        add_word(root, word)
    build_fail(root)

    print(search(root, "yasherhs"))
    # 输出: [(2, 'she'), (3, 'he'), (3, 'her')]

    # 换一组模式串再测
    root2 = TrieNode()
    for word in ["he", "she", "his", "hers"]:
        add_word(root2, word)
    build_fail(root2)
    print(search(root2, "ushers"))
    # 输出: [(1, 'she'), (2, 'he'), (2, 'hers')]
```

两个例子中 `she`/`he`/`her`/`hers` 这些互相包含的匹配都被正确找出，和 2.3 节的手算结果一致。

## 4. AC 自动机算法分析

| 指标 | 复杂度 | 说明 |
| --- | --- | --- |
| 建字典树 | $O(m)$ | $m$ 为所有模式串的总长度，每个字符最多新建一个节点 |
| 构建失配指针 | 通常 $O(m)$（上界 $O(mL)$） | BFS 每个节点出队一次；单节点最多沿 fail 链跳 $L$ 步，实际输入上通常接近线性 |
| 扫描文本（主循环） | $O(n)$ | while 沿 fail 回退的总次数不超过成功下移次数，深度均摊 |
| 收集匹配结果 | 最坏 $O(nL)$；用输出链接后 $O(k)$ | $k$ 为匹配到的模式串总数；沿 fail 链逐级检查会白走非结尾节点 |
| **总体时间复杂度** | **$O(n + m + k)$**（输出链接版） | $n$ 为文本长度，$m$ 为模式串总长，$k$ 为匹配总数 |
| **空间复杂度** | $O(m)$ | $m$ 个节点，每个节点存一个字典；若用定长数组转移表则为 $O(m\sigma)$ |

- 如果只关心「是否出现」而不需要报告全部位置，$k$ 可以视为常数，匹配阶段就是严格的 $O(n)$。
- 输出个数 $k$ 本身可能很大（例如 2.4 节的模式串集合配上全 `a` 文本，答案就有 $\Theta(nL)$ 个），这时 $O(n + m + k)$ 已经是最优的，因为输出本身就要这么多时间。
- 空间与文本长度 $n$ 无关，只与模式串集合有关，因此 AC 自动机很适合「模式串固定、文本源源不断」的场景（比如在线敏感词过滤、字符流检测）。

## 5. 常见易错点与优化

1. **建 fail 必须按层序**：用 BFS，不要用 DFS 或随意顺序，否则算子节点时父节点的 fail 可能还没算好。
2. **while 条件别漏了 `node is not root`**：若写成 `while ch not in node.children`，在根节点且根没有该字符时，`node = node.fail` 会变成 `None` 或死循环。
3. **退出 while 后别忘了在根上再试一次**：先回退到根，再看根有没有 `ch` 子节点，有就要走过去（3.3 节 `if ch in node.children` 那一步）。漏掉这一步，以 `s`、`h` 等根的子节点开头的模式串永远匹配不到。
4. **根节点不要当成单词结尾**：不要把空串当作模式串插入，否则根 `is_end = True`，扫描时每一步都会报告一个空串。
5. **「当前节点是结尾」和「fail 链上有结尾」要都检查**：只检查当前节点会漏掉 `he`（匹配 `she` 时）、`hers` 这类后缀型模式串。
6. **一个节点对应多个模式串时**：重复插入同一模式串不会改变结构，只会重复写 `is_end`/`word`；如果需要统计每个模式串出现了几次，给节点加一个 `count` 字段，在输出时累加即可。
7. **字符集大小与转移实现**：字符种类少（小写字母、碱基 A/C/G/T）时可以用长度为 $\sigma$ 的定长数组存子节点，查询 $O(1)$、空间 $O(m\sigma)$；字符集大（任意 Unicode）时用本篇的字典更省空间。更极致的做法是在建 fail 时顺手把「沿 fail 跳」补全成 goto 转移表（字典图），查询时一步到位，代价是空间 $O(m\sigma)$。

## 6. 总结

AC 自动机是一种高效的多模式匹配算法，它巧妙地结合了字典树和 KMP 算法的思想，实现了在文本串中快速查找多个模式串的功能。

**核心思想**：

- 使用字典树组织所有模式串，共享公共前缀；
- 借鉴 KMP 算法的失配指针思想，用 BFS 为每个节点计算 fail 指针，实现失配时的快速状态跳转；
- 通过一次扫描文本串，找到所有匹配的模式串；配合输出链接，输出代价只与匹配个数有关。

和前面几种字符串算法放在一起对比：

| 算法 / 结构 | 解决什么问题 | 预处理 | 一次匹配/查询 |
| --- | --- | --- | --- |
| KMP（4.4） | 单个模式串在文本中匹配 | $O(m)$ | $O(n)$ |
| 字典树（4.8） | 多个模式串的前缀查询、插入 | $O(m)$ | $O(L)$ |
| AC 自动机（4.9） | 多个模式串同时在文本中匹配 | $O(m)$ | $O(n + k)$ |

- **优点**：
   - 文本串只扫一遍，多模式串场景下比逐个跑 KMP 快一个 $k$ 倍量级；
   - 时间复杂度与文本长度、模式串总长线性相关，与模式串个数基本无关；
   - 结构统一，便于扩展成「每个模式串计数」「找最左/最短匹配」等变体。
- **缺点**：
   - 实现比单模式串匹配复杂，建 fail 指针的 BFS 容易写错；
   - 空间开销随模式串总长度线性增长，模式串极多时要留意内存；
   - 匹配仍然依赖字符精确相等，不能直接处理模糊匹配。

## 练一练

### 0208. 实现 Trie (前缀树)

（中等）｜[力扣原题](https://leetcode.cn/problems/implement-trie-prefix-tree/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0200-0299/implement-trie-prefix-tree.md)

- **题意**：实现 `Trie` 类，支持 `insert(word)`、`search(word)`（单词必须完全匹配）、`startsWith(prefix)`（是否存在以 `prefix` 为前缀的单词）。
- **提示**：就是本篇 2.1 节的字典树：节点存 `children` 字典和 `is_end` 标记；`search` 与 `startsWith` 的唯一区别是走完后要不要检查 `is_end`。

### 0677. 键值映射

（中等）｜[力扣原题](https://leetcode.cn/problems/map-sum-pairs/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0600-0699/map-sum-pairs.md)

- **题意**：实现 `MapSum`，`insert(key, val)` 插入键值对（重复插入覆盖旧值），`sum(prefix)` 返回所有以 `prefix` 开头的键的值之和。
- **提示**：在字典树节点上存 `val`（该节点结尾的键的值）和 `sum`（子树内所有 `val` 之和）；插入或覆盖时，沿路径更新每个节点的 `sum`；`sum(prefix)` 走完前缀后直接返回该节点的 `sum`。

### 1023. 驼峰式匹配

（中等）｜[力扣原题](https://leetcode.cn/problems/camelcase-matching/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1000-1099/camelcase-matching.md)

- **题意**：给定待查询字符串 `queries` 和模式串 `pattern`，若 `pattern` 能通过在 `query` 中插入若干**小写字母**得到，则 `query` 匹配该模式，返回布尔数组。
- **提示**：双指针即可：`pattern` 中的大写字母必须在 `query` 中出现且顺序一致；`query` 中多出的大写字母无法被插入消除，直接判假；多余的小写字母可以视为插入的字符。

### 0211. 添加与搜索单词 - 数据结构设计

（中等）｜[力扣原题](https://leetcode.cn/problems/design-add-and-search-words-data-structure/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0200-0299/design-add-and-search-words-data-structure.md)

- **题意**：支持 `addWord(word)` 和 `search(word)`，其中 `search` 的 `word` 里的 `.` 可以匹配任意一个字母。
- **提示**：在字典树上做带通配符的匹配：遇到普通字符就沿对应子节点走；遇到 `.` 就枚举当前节点的所有子节点，只要有一个分支能走通就返回真（DFS + 回溯）。

### 0648. 单词替换

（中等）｜[力扣原题](https://leetcode.cn/problems/replace-words/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0600-0699/replace-words.md)

- **题意**：给定词典 `dictionary` 和句子 `sentence`，把句子中的每个单词替换成词典中能作为它前缀的最短单词；找不到则保留原样。
- **提示**：把词典建成字典树，对句子里的每个单词沿树走，**第一次**遇到 `is_end` 的节点就是最短的词根，立即停；走到无法继续也没遇到词根就保留原词。

### 0676. 实现一个魔法字典

（中等）｜[力扣原题](https://leetcode.cn/problems/implement-magic-dictionary/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0600-0699/implement-magic-dictionary.md)

- **题意**：实现 `MagicDictionary`，`buildDict` 建词典，`search(word)` 判断词典中是否存在**恰好一个字符不同**的单词。
- **提示**：两种做法：① 按单词长度分组，搜索时只枚举同长度的词逐字符比较；② 建字典树，DFS 时用一个变量记录「已经替换了几个字符」，走到结尾时恰好替换了 1 个即为真。

### 0212. 单词搜索 II

（困难）｜[力扣原题](https://leetcode.cn/problems/word-search-ii/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0200-0299/word-search-ii.md)

- **题意**：给定 `m × n` 字符网格和单词列表 `words`，找出所有能在网格中由相邻格子（上下左右，不重复使用单元格）拼出的单词。
- **提示**：把 `words` 建成本篇的字典树，再在网格上 DFS：每一步只需沿字典树当前节点的子节点走，一旦没有对应子节点立刻剪枝；走到 `is_end` 就记录答案，并顺手做「删除节点 / 清空 `word`」的去重优化。

### 1032. 字符流

（困难）｜[力扣原题](https://leetcode.cn/problems/stream-of-characters/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1000-1099/stream-of-characters.md)

- **题意**：设计数据结构，依次接收字符流中的字符，每次 `query(letter)` 判断**当前已接收的整个字符流**是否有某个后缀是给定的单词之一。
- **提示**：这正是 AC 自动机的「在线」形态：把所有单词建好字典树和 fail 指针，每来一个字符就按本篇 2.3 节的流程推进一次 `node`，然后检查 `node` 及其 fail 链上是否有 `is_end`（或改用输出链接，一步跳到最近的单词结尾）。

- [字典树题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E5%AD%97%E5%85%B8%E6%A0%91%E9%A2%98%E7%9B%AE)

## 参考资料

- 【书籍】算法训练营 陈小玉 著
- 【书籍】ACM-ICPC 程序设计系列 算法设计与实现 陈宇 吴昊 主编
- 【博文】[AC自动机 - OI Wiki](https://oi-wiki.org/string/ac-automaton/)
- 【博文】[AC自动机算法详解 - 数据结构与算法之美 - 极客时间](https://time.geekbang.org/column/article/72810)
- 【博文】[AC自动机算法详解 - 算法竞赛进阶指南](https://www.acwing.com/blog/content/405/)
