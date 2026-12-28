字符串匹配要回答的问题是：模式串 $p$ 有没有出现在文本串 $T$ 里？出现在第几个位置？最直接的做法是「每个起点都对齐试一遍」，这就是 Brute Force（BF，朴素匹配）算法。它写起来只有几行，是所有字符串匹配算法的起点；但它每次失配都要把模式串从头再比一遍，最坏情况下慢到 $O(n \times m)$。这一节先把它写对、算清楚复杂度，再引出后面的改进算法（KMP、BM、Sunday、Rabin-Karp）。

## 1. Brute Force 算法介绍

> **Brute Force 算法**：简称为 BF 算法，也可以叫做「朴素匹配算法」。
> 
> - **Brute Force 算法核心思想**：将模式串 $p$ 依次与文本串 $T$ 的每个起点对齐，从左到右逐字符比对；相等则继续，不等则把对齐起点右移一位，直到匹配成功或遍历完文本。

![朴素匹配算法](https://qcdn.itcharge.cn/images/20240511154456.svg)

## 2. Brute Force 算法步骤

1. 设文本串 $T$ 长度为 $n$，模式串 $p$ 长度为 $m$。
2. 从 $T$ 的每个起点 $0..n - m$ 依次与 $p$ 对齐，逐字符比较：如果相等则继续，不相等则起点右移一位、$p$ 归零。
   - **为什么起点最多到 $n - m$**：起点再往后，文本剩下的字符已经不足 $m$ 个，不可能完整放下模式串，不必再比。
3. 如果某次对齐能把 $p$ 的全部字符匹配完，则返回该起点；否则无解。

## 3. Brute Force 算法代码实现

```python
def bruteForce(T: str, p: str) -> int:
    n, m = len(T), len(p)
    
    i, j = 0, 0                     # i 表示文本串 T 的当前位置，j 表示模式串 p 的当前位置
    while i < n and j < m:          # i 或 j 其中一个到达尾部时停止搜索
        if T[i] == p[j]:            # 如果相等，则继续进行下一个字符匹配
            i += 1
            j += 1
        else:
            i = i - (j - 1)         # 如果匹配失败则将 i 移动到上次匹配开始位置的下一个位置
            j = 0                   # 匹配失败 j 回退到模式串开始位置

    if j == m:
        return i - j                # 匹配成功，返回匹配的开始位置
    else:
        return -1                   # 匹配失败，返回 -1
```

## 4. Brute Force 算法分析

> **最坏情况长什么样**：取 $T = \text{"aaaaaab"}$、$p = \text{"aaab"}$。每一个起点都要先匹配上几个 `a`，直到最后一个字符 `b` 才对不上，于是每个起点比了 4 次才失败；起点有 $n - m + 1$ 个，总比较次数约为 $(n - m + 1) \times m$，量级 $O(n \times m)$。

BF 简单直观，但因不匹配时会完全回退、重新对齐，存在大量重复比较，效率较低。

| 指标         | 复杂度         | 说明                                 |
| ------------ | -------------- | ------------------------------------ |
| 最好时间复杂度   | $O(m)$         | 首个起点即匹配成功                   |
| 最坏时间复杂度   | $O(n \times m)$ | 每次都需回退，全部比较               |
| 平均时间复杂度   | $O(n \times m)$ | 一般情况下的复杂度；随机文本下通常接近 $O(n)$，因为很少需要比到 $p$ 末尾才失败 |
| 空间复杂度     | $O(1)$         | 原地匹配，无需额外空间               |

- 大量回溯导致重复比较，是 BF 变慢的根源；失败时其实已经比对出一部分相等的前缀，BF 却把它丢掉了，这正是 KMP 要利用的信息。
- 一个小优化：如果剩余的字符已经比 $p$ 短（或已知 $p$ 的前缀里没有可利用的信息），就可以提前返回 $-1$，不用对齐到最后。
- 当文本或模式较长时，更应考虑 KMP、BM、Sunday 等改进算法。

## 5. 总结

Brute Force（BF）算法通过将模式串与文本串每个可能的起点逐字符对齐比较，遇到不匹配时起点右移、模式串重头开始。该算法实现简单，空间复杂度为 $O(1)$，但时间复杂度较高：最好情况下为 $O(m)$（首位即匹配），平均和最坏情况下为 $O(n\times m)$，适合小规模或一次性匹配场景。

- **优点**：实现简单、无需预处理、适合小规模或一次性匹配。
- **缺点**：回溯多、效率低，不适合长文本/长模式或多次匹配场景。


## 练一练

### 0028. 找出字符串中第一个匹配项的下标

（简单）｜[力扣原题](https://leetcode.cn/problems/find-the-index-of-the-first-occurrence-in-a-string/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/find-the-index-of-the-first-occurrence-in-a-string.md)

- **题意**：给你两个字符串 `haystack` 和 `needle`，找出 `needle` 在 `haystack` 中第一次出现的下标，不存在返回 `-1`。
- **提示**：把本节代码套进去即可（时间 $O(n \times m)$，本题数据范围下能过）；也可以用库函数简化，但面试一般要求手写，学完 4.4 KMP 可做到 $O(n + m)$。

### 0459. 重复的子字符串

（简单）｜[力扣原题](https://leetcode.cn/problems/repeated-substring-pattern/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0400-0499/repeated-substring-pattern.md)

- **题意**：给定一个非空字符串 `s`，判断它是否可以由它的一个子串重复多次构成。
- **提示**：枚举子串长度 `L`（从 1 到 `n // 2`），只考虑能整除 `n` 的 `L`，再用 BF 逐位检查 `s[i] == s[i % L]`，时间 $O(n^2)$；更巧的写法是：若 `s` 是 `(s + s)[1:-1]` 的子串，就能由某个子串重复构成。

### 0686. 重复叠加字符串匹配

（中等）｜[力扣原题](https://leetcode.cn/problems/repeated-string-match/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0600-0699/repeated-string-match.md)

- **题意**：给定两个字符串 `a` 和 `b`，找到重复叠加 `a` 的最小次数，使得 `b` 成为叠加后字符串的子串；不存在则返回 `-1`。
- **提示**：设要匹配 `b`，最多叠加 $\lceil |b| / |a| ceil + 1$ 次就够（多出来的那一次用于让 `b` 能跨越起点对齐）。在这个长度内逐个位置用 BF 比较即可。

### 0796. 旋转字符串

（简单）｜[力扣原题](https://leetcode.cn/problems/rotate-string/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0700-0799/rotate-string.md)

- **题意**：给定字符串 `s` 和 `goal`，如果 `s` 经过若干次「把最左边的字符移到最右边」能得到 `goal`，返回 `true`。
- **提示**：旋转任意次得到的字符串，都是 `s + s` 中长度为 `len(s)` 的子串。所以长度相等且 `goal` 在 `s + s` 中出现即可，判断子串用 BF/KMP 或 `in`。

### 1408. 数组中的字符串匹配

（简单）｜[力扣原题](https://leetcode.cn/problems/string-matching-in-an-array/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1400-1499/string-matching-in-an-array.md)

- **题意**：给定字符串数组 `words`，返回其中所有「是其他某个单词子串」的单词（按任意顺序）。
- **提示**：对每个 `words[i]`，枚举 `j != i` 用 BF 判断它是否为 `words[j]` 的子串；数据范围很小，$O(n^2 m^2)$ 也能过。也可以把所有单词建成字典树后加速。

### 2156. 查找给定哈希值的子串

（困难）｜[力扣原题](https://leetcode.cn/problems/find-substring-with-given-hash-value/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/2100-2199/find-substring-with-given-hash-value.md)

- **题意**：给定字符串 `s` 与整数 `power`、`modulo`、`k`、`hashValue`，其中字符串哈希为 $hash(s,p,m) = (val(s[0]) \cdot p^0 + val(s[1]) \cdot p^1 + \dots + val(s[k-1]) \cdot p^{k-1}) \bmod m$，求 `s` 中起始下标最小的、长度为 `k` 且哈希值等于 `hashValue` 的子串。
- **提示**：按定义对每个窗口暴力计算哈希是 $O(nk)$，在 $|s| \le 2 \times 10^4$ 下会超时；用滚动哈希从右往左递推，每次 $O(1)$ 更新窗口哈希，总时间 $O(n)$。

- [单模式串匹配题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E5%8D%95%E6%A8%A1%E5%BC%8F%E4%B8%B2%E5%8C%B9%E9%85%8D%E9%A2%98%E7%9B%AE)

## 参考资料

- 【书籍】数据结构与算法 Python 语言描述 - 裘宗燕 著
- 【文章】[动画：什么是 BF 算法 ？- 吴师兄学编程](https://www.cxyxiaowu.com/560.html)
- 【文章】[BF 算法（普通模式匹配算法）及 C 语言实现 - 数据结构与算法教程](http://data.biancheng.net/view/12.html)
- 【文章】[字符串匹配基础（上）- 数据结构与算法之美 - 极客时间](https://time.geekbang.org/column/article/71187)
