Boyer Moore 的「好后缀表」推导复杂、代码长；Horspool 算法把它砍掉，只保留坏字符规则，而且做了一个很聪明的简化：**不看具体是哪个位置失配，只看当前窗口最右边的字符 $T[i + m - 1]$**，再查一张预处理表决定右移多少位。这样预处理只有一张表、代码十几行，平均性能却很好，非常适合作为从 BM 过渡到工程实现的入门版本。

## 1. Horspool 算法介绍

> **Horspool 算法**：由 Nigel Horspool 教授于 1980 年提出，是对 Boyer Moore 算法的简化版，用于在字符串中查找子串。
>
> - **Horspool 算法核心思想**：先对模式串 $p$ 预处理，生成移动表。匹配时，从模式串末尾开始比较，遇到不匹配时，根据移动表跳过尽可能多的位置，加快查找速度。

Horspool 算法本质上继承了 Boyer-Moore 的思想，但只保留了「坏字符规则」并加以简化：它不关心失配发生在模式串的哪一位，**统一用文本串当前窗口的最后一个字符 $T[i + m - 1]$** 来查表。这样只需要维护「字符 → 右移距离」的映射。右移时根据以下两种情况处理：

- **情况 1：$T[i + m - 1]$ 在模式串 $p[0..m-2]$ 中出现过**
   - 在模式串中从右往左找该字符最近的一次出现，把它与文本串当前窗口的最后一个字符对齐。
   - **右移位数 = 模式串长度 - 1 - 该字符在模式串中最后一次出现的位置**
- **情况 2：$T[i + m - 1]$ 没有在模式串 $p[0..m-2]$ 中出现**
   - 模式串中没有任何字符能和这个位置对齐，直接把模式串整体移动到该字符之后。
   - **右移位数 = 模式串长度 $m$**

![Horspool 算法情况 1](https://qcdn.itcharge.cn/images/20240511165106.svg)

![Horspool 算法情况 2](https://qcdn.itcharge.cn/images/20240511165122.svg)

> **为什么只统计 $p[0..m-2]$，不统计最后一个字符 $p[m-1]$？** 如果窗口最右字符恰好等于 $p[m-1]$，而表中又记录了 $p[m-1]$ 的位置 $m-1$，算出来的位移就是 $(m - 1) - (m - 1) = 0$，模式串会原地不动、陷入死循环。跳过最后一个字符后，表里记录的是「$p[m-1]$ 在更靠左位置是否还出现过」：如果出现过就对齐过去，没出现过就直接跳 $m$ 位。

## 2. Horspool 算法步骤

Horspool 算法流程如下：

1. 设文本串 $T$ 长度为 $n$，模式串 $p$ 长度为 $m$。若 $m = 0$ 约定返回 $0$，若 $n < m$ 返回 $-1$。
2. 预处理模式串 $p$：对 $p$ 的前 $m - 1$ 个字符 $p[0..m-2]$，记录每个字符到「右移距离」的映射 `bc_table`，规则是 `bc_table[p[i]] = m - 1 - i`（后面的下标覆盖前面的，最终保留最靠右出现的距离）。
3. 从文本串起始位置 $i = 0$ 开始，让模式串与文本窗口 $T[i..i+m-1]$ 对齐，从末尾 $j = m - 1$ 向前比较 $T[i + j]$ 与 $p[j]$：
   - 如果所有字符都匹配（$j < 0$），返回当前起点 $i$；
   - 如果遇到不匹配，取窗口最右字符 `T[i + m - 1]` 查 `bc_table`：查到就右移表中距离，查不到就右移 $m$。
4. 当 $i > n - m$ 时说明所有可能位置都检查完了，返回 $-1$。

以文本串 `"abdabc"`、模式串 `"abc"` 为例：

- 预处理：`p[0] = 'a'` 记录右移 `2`，`p[1] = 'b'` 记录右移 `1`，`'c'` 不写入表中；
- $i = 0$：窗口 `"abd"`，从右往左比较，`'d' != 'c'` 失配。窗口最右字符是 `'d'`，不在表中，右移 $m = 3$ 位，$i = 3$；
- $i = 3$：窗口 `"abc"`，三个字符全部匹配，返回 $3$。

## 3. Horspool 算法代码实现

### 3.1 后移位数表代码实现

后移位数表的生成非常简单，类似于 Boyer-Moore 算法的坏字符表：

- 用一个哈希表 `bc_table`，记录每个字符可向右移动的距离。
- 遍历模式串前 $m - 1$ 个字符，对每个字符 `p[i]`，把 `m - 1 - i` 存入表中。如果字符重复出现，后遍历到的（更靠右的）下标会覆盖前面的值，最终保留最靠右的距离。

匹配时，如果 `T[i + m - 1]` 不在表中，说明它不属于模式串 $p[0..m-2]$，右移 $m$；如果在表中，则右移 `bc_table[T[i + m - 1]]`。

后移位数表代码如下：

```python
# 生成后移位数表
# bc_table[ch] 表示窗口最右字符为 ch 时，可以向右移动的距离
def generateBadCharTable(p: str):
    m = len(p)
    bc_table = dict()
    # 只处理模式串的前 m - 1 个字符（下标 0 ~ m - 2）
    for i in range(m - 1):
        # 移动距离 = 模式串长度 - 1 - 当前字符下标
        # 如果字符重复出现，后面的下标更大 -> 距离更小，正好保留最靠右的那次出现
        bc_table[p[i]] = m - 1 - i
    return bc_table
```

### 3.2 Horspool 算法整体代码实现

把 3.1 的 `generateBadCharTable` 和下面的 `horspool` 放在一起即可运行：

```python
# Horspool 算法实现，T 为文本串，p 为模式串
def horspool(T: str, p: str) -> int:
    """返回模式串 p 在文本串 T 中首次出现的位置，不存在返回 -1。"""
    n, m = len(T), len(p)
    if m == 0:
        return 0          # 空模式串约定在位置 0 匹配（与 Python 的 str.find 一致）
    if n < m:
        return -1         # 模式串比文本串还长，不可能匹配

    bc_table = generateBadCharTable(p)  # 生成后移位数表

    i = 0
    while i <= n - m:
        j = m - 1
        # 从模式串末尾向前逐位比较
        while j >= 0 and T[i + j] == p[j]:
            j -= 1
        if j < 0:
            return i      # 匹配成功，返回起始下标

        # 取文本窗口最右字符，查表决定右移距离
        shift_char = T[i + m - 1]
        shift = bc_table.get(shift_char, m)  # 表中没有该字符则右移整个模式串
        i += shift

    return -1
```

测试：

```python
print(horspool("abbcfdddbddcaddebc", "aaaaa"))  # -1，未匹配
print(horspool("abbcfdddbddcaddebc", "bcf"))    # 2，匹配成功
print(horspool("abdabc", "abc"))                # 3
```

几个容易出错的地方：

- **比较和移动都用 $T[i + m - 1]$，但含义不同**：比较时它和 $p[m-1]$ 比；移动时它是「窗口最右字符」，用于查表决定位移。即使失配发生在靠左的位置，移动量仍只看这个最右字符。
- **`bc_table.get(shift_char, m)` 的默认值是 $m$**：不是 `1`。字符没在 `p[0..m-2]` 出现时，直接跳过整个窗口长度是安全的（这个字符不可能和模式串任何位置对齐）。
- **空模式串返回 `0`**：和 Python 的 `str.find` 一致；有些教材约定返回 `-1`，写题时按题目约定。
- **循环条件 `i <= n - m`**：当窗口右端刚好落在最后一个字符时仍然要继续比较，所以是 `<=` 而不是 `<`。

## 4. Horspool 算法分析

设 $n$ 为文本串长度，$m$ 为模式串长度，$\sigma$ 为字符集大小。

| 指标 | 复杂度 | 说明 |
| --- | --- | --- |
| **最好时间复杂度** | $O(n / m)$（字符比较次数） | 每次失配都能跳 $m$ 位，只需比较很少的字符 |
| **最坏时间复杂度** | $O(n \times m)$ | 模式串高度重复且每次都只能移动 $1$ 位，每轮比较 $O(m)$ |
| **平均时间复杂度** | $O(n)$ | 一般文本上跳转距离较大，平均每轮比较次数接近常数 |
| **预处理时间复杂度** | $O(m)$（字典实现）/ $O(m + \sigma)$（数组实现） | 只遍历模式串前 $m-1$ 个字符一次 |
| **空间复杂度** | $O(m)$（字典实现）/ $O(m + \sigma)$（数组实现） | 存储后移位数表 |

- Horspool 的最坏情况与 BM 类似，但实际性能通常好得多；它比 BM 少了「好后缀表」的构建和查表开销，代码短、常数小。
- 最坏情况的典型构造是模式串大量重复字符（如 `"aaaa...ab"`）+ 文本也大量重复，使得每次只能移动一位。
- 空间只与模式串长度 $m$ 和字符集 $\sigma$ 有关，与文本长度 $n$ 无关。

## 5. 总结

Horspool 算法是一种基于坏字符规则的高效字符串匹配算法，通过预处理模式串构建坏字符表，实现快速跳跃以提升匹配效率，适用于大多数实际场景。

- **优点**：
   - 实现简单，代码量少，比 BM 少了复杂的后缀表，易于理解和手写
   - 平均性能优良，适合大多数实际应用场景
   - 预处理只需一张表，开销小
- **缺点**：
   - 最坏情况下时间复杂度较高，可能退化为 $O(n \times m)$
   - 只利用了窗口最右字符的信息，跳跃能力不如完整的 BM（坏字符 + 好后缀）
   - 不适合极端重复或特殊构造的模式串

## 练一练

### 0028. 找出字符串中第一个匹配项的下标

（简单）｜[力扣原题](https://leetcode.cn/problems/find-the-index-of-the-first-occurrence-in-a-string/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/find-the-index-of-the-first-occurrence-in-a-string.md)

- **题意**：给你两个字符串 `haystack` 和 `needle`，找出 `needle` 在 `haystack` 中第一次出现的下标（从 `0` 开始）；不存在返回 `-1`。
- **提示**：把 `T` 换成 `haystack`、`p` 换成 `needle`，直接套本篇 Horspool 模板即可；对比 4.4 KMP，Horspool 代码更短但最坏复杂度不如 KMP。

### 0459. 重复的子字符串

（简单）｜[力扣原题](https://leetcode.cn/problems/repeated-substring-pattern/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0400-0499/repeated-substring-pattern.md)

- **题意**：给定一个非空字符串 `s`，判断它是否可以由它的一个子串重复多次构成。
- **提示**：枚举能整除 $n$ 的子串长度 $L$，检查 `s[i] == s[i % L]`；或者利用结论：`s` 是 `(s + s)[1:-1]` 的子串时，它可以由某个子串重复构成，再用 Horspool/KMP 查找。

### 0686. 重复叠加字符串匹配

（中等）｜[力扣原题](https://leetcode.cn/problems/repeated-string-match/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0600-0699/repeated-string-match.md)

- **题意**：给定两个字符串 `a` 和 `b`，返回重复叠加 `a` 的最小次数，使 `b` 成为叠加后字符串的子串；不存在返回 `-1`。
- **提示**：若存在答案，最多叠加 $\lceil |b| / |a| \rceil + 1$ 次即可；把 `a` 叠加到足够长（最多 $2|a| + |b|$ 左右），再用 Horspool/KMP 在其中查找 `b`。

### 0796. 旋转字符串

（简单）｜[力扣原题](https://leetcode.cn/problems/rotate-string/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0700-0799/rotate-string.md)

- **题意**：给定字符串 `s` 和 `goal`，如果 `s` 经过若干次「把最左边的字符移到最右边」能得到 `goal`，返回 `true`。
- **提示**：所有旋转结果都是 `s + s` 中长度为 `len(s)` 的子串；长度相等时，判断 `goal` 是否在 `s + s` 中出现即可，可用 Horspool/KMP 或 Python 的 `in`。

### 1408. 数组中的字符串匹配

（简单）｜[力扣原题](https://leetcode.cn/problems/string-matching-in-an-array/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1400-1499/string-matching-in-an-array.md)

- **题意**：给定字符串数组 `words`，返回其中所有「是其他某个单词子串」的单词，顺序任意。
- **提示**：枚举 $i \ne j$，用 Horspool/BF 判断 `words[i]` 是否为 `words[j]` 的子串；本题数据范围很小，直接用 `in` 也能通过。

### 2156. 查找给定哈希值的子串

（困难）｜[力扣原题](https://leetcode.cn/problems/find-substring-with-given-hash-value/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/2100-2199/find-substring-with-given-hash-value.md)

- **题意**：给定字符串 `s` 与整数 `power`、`modulo`、`k`、`hashValue`，其中子串哈希定义为 $(val(s[0])\cdot p^0 + \dots + val(s[k-1])\cdot p^{k-1}) \bmod m$，求起始下标最小、长度为 $k$ 且哈希值等于 `hashValue` 的子串。
- **提示**：这题需要 4.3 的滚动哈希从右往左滑动；可以对比 Horspool「只预处理模式串，查表跳」与 RK「预处理幂次，滚动算哈希」两种不同加速思路。

- [单模式串匹配题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E5%8D%95%E6%A8%A1%E5%BC%8F%E4%B8%B2%E5%8C%B9%E9%85%8D%E9%A2%98%E7%9B%AE)

## 参考资料

- 【书籍】柔性字符串匹配 - 中科院计算所网络信息安全研究组 译
- 【博文】[字符串模式匹配算法：BM、Horspool、Sunday、KMP、KR、AC算法 - schips - 博客园](https://www.cnblogs.com/schips/p/11098041.html)
