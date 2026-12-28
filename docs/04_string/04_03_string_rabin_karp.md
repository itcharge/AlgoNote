Brute Force 每次失配都要把模式串从头再比一遍，很多位置其实一眼就能排除。Rabin Karp（RK）算法换了一个角度：把模式串和文本子串都看成一个「多项式」并算出哈希值——**哈希不同，两个字符串一定不同，可以直接跳过；哈希相同，再逐字符确认**。借助「滚动哈希」，窗口每右移一位只需要 $O(1)$ 就能算出新子串的哈希，因此平均时间可以做到 $O(n + m)$。它也是学习字符串哈希、子串判重的入口。

## 1. Rabin Karp 算法介绍

> **Rabin Karp（RK）算法**：由 Michael Oser Rabin 与 Richard Manning Karp 于 1987 年提出，是一种利用哈希快速筛查匹配起点的单模式串匹配算法。
>
> - **Rabin Karp 算法核心思想**：给定文本串 $T$ 与模式串 $p$，先计算 $p$ 的哈希值，再对 $T$ 的所有长度为 $m=|p|$ 的子串高效计算哈希。借助「滚动哈希」在 $O(1)$ 时间更新相邻子串的哈希，用哈希相等作为快速筛选，仅在相等时再逐字符比对以排除哈希冲突。

## 2. Rabin Karp 算法步骤

### 2.1 Rabin Karp 算法整体流程

1. 设 $n=|T|$、$m=|p|$。
2. 计算模式串哈希 $H(p)$。
3. 计算文本首个长度为 $m$ 的子串 $T_{[0,m-1]}$ 的哈希 $H(T_{[0,m-1]})$，并用滚动哈希依次得到其余 $n - m$ 个相邻子串的哈希。
4. 逐一比较 $H(T_{[i,i+m-1]})$ 与 $H(p)$：
   - 如果**不相等**，说明这两个字符串一定不同，直接跳过；
   - 如果**相等**，不能直接下结论，要逐字符核验：完全相同则返回起点 $i$，否则说明发生了哈希冲突，继续检查下一个位置。
5. 全部位置检查后仍未匹配，返回 $-1$。

> **为什么哈希相等还要逐字符比对？** 哈希是把任意长的字符串映射到一个有限范围内的整数，不同的字符串可能算出相同的哈希值（哈希冲突）。所以「哈希不等」可以断定不匹配，「哈希相等」只是「可能匹配」，必须再确认一次——这一步是保证算法正确性的关键。

### 2.2 滚动哈希算法

实现 RK 的关键是 **滚动哈希**：使相邻子串哈希的更新从 $O(m)$ 降为 $O(1)$，显著提升效率。

滚动哈希采用 **Rabin fingerprint** 思想：把子串视作 $d$ 进制多项式，基于上一个子串的哈希在 $O(1)$ 时间得到下一个子串的哈希。

下面我们用一个例子来解释一下这种算法思想。

设字符集大小为 $d$，用 $d$ 进制多项式哈希表示子串。

举个例子，假如字符串只包含 $a \sim z$ 这 $26$ 个小写字母，那么我们就可以用 $26$ 进制数来表示一个字符串，$a$ 表示为 $0$，$b$ 表示为 $1$，以此类推，$z$ 就用 $25$ 表示。

例如 `"cat"` 的哈希可表示为：

$$\begin{aligned} Hash(cat) &= c \times 26^2 + a \times 26^1 + t \times 26^0 \cr &= 2 \times 26^2 + 0 \times 26^1 + 19 \times 26^0 \cr &= 1371 \end{aligned}$$

这种多项式哈希的特点是：相邻子串的哈希可由上一个快速推得。

如果 $cat$ 的相邻子串为 `"ate"`，直接计算其哈希：

$$\begin{aligned} Hash(ate) &= a \times 26^2 + t \times 26^1 + e \times 26^0 \cr &= 0 \times 26^2 + 19 \times 26^1 + 4 \times 26^0 \cr &= 498 \end{aligned}$$

如果利用上一个子串 `"cat"` 的哈希滚动更新：

$$\begin{aligned} Hash(ate) &= (Hash(cat) - c \times 26^2) \times 26 + e \times 26^0 \cr &= (1371 - 2 \times 26^2) \times 26 + 4 \times 26^0 \cr &= 498 \end{aligned}$$

可以看出，这两种方式计算出的哈希值是相同的。但是第二种计算方式不需要再遍历子串，只需要进行一位字符的计算即可得出整个子串的哈希值。这样每次计算子串哈希值的时间复杂度就降到了 $O(1)$。

![滚动哈希：窗口从 cat 右移到 ate 时，减去最高位、整体乘 d、再加上新字符](https://qcdn.itcharge.cn/images/fig-4-02.svg)

将上述规律形式化如下。

给定文本串 $T$ 与模式串 $p$，设 $n=|T|$、$m=|p|$、字符集大小为 $d$，则：

- 模式串：$H(p)=\sum\limits_{k=0}^{m-1} p_k\, d^{m-1-k}$；
- 文本首子串：$H(T_{[0,m-1]})=\sum\limits_{k=0}^{m-1} T_k\, d^{m-1-k}$；
- 滚动关系：$H(T_{[i+1,i+m]})=\big(H(T_{[i,i+m-1]})-T_i\, d^{m-1}\big)\, d+T_{i+m}$。

为避免溢出并降低冲突，计算时通常对大质数 $q$ 取模（模数宜大且为质数）。滚动关系取模后仍然成立：

$$
H(T_{[i+1,i+m]}) = \big((H(T_{[i,i+m-1]}) - T_i \cdot d^{m-1}) \bmod q \big) \cdot d + T_{i+m} \bmod q
$$

## 3. Rabin–Karp 代码实现

```python
# T: 文本串，p: 模式串
# d: 基数（应大于字符编码的最大值，ASCII 文本取 256）
# q: 模数（取一个较大的质数，如 10**9 + 7）
def rabinKarp(T: str, p: str, d: int = 256, q: int = 10**9 + 7) -> int:
    n, m = len(T), len(p)
    if m == 0:
        return 0
    if n < m:
        return -1

    hash_p, hash_t = 0, 0

    # 计算 H(p) 与文本首个子串的哈希
    for i in range(m):
        hash_p = (hash_p * d + ord(p[i])) % q
        hash_t = (hash_t * d + ord(T[i])) % q

    # 使用 pow 的三参形式避免中间结果过大：d^(m-1) % q
    power = pow(d, m - 1, q)

    for i in range(n - m + 1):
        if hash_p == hash_t:
            # 哈希相等不一定是真匹配，逐字符核验排除哈希冲突
            match = True
            for j in range(m):
                if T[i + j] != p[j]:
                    match = False
                    break
            if match:
                return i

        # 还没到最后一个窗口时，滚动更新到下一个子串
        if i < n - m:
            # 去掉最高位字符，整体乘以 d，再加上新进入窗口的字符
            hash_t = (hash_t - power * ord(T[i])) % q
            hash_t = (hash_t * d + ord(T[i + m])) % q

    return -1
```

几个实现细节：

- **代码里直接用 `ord(ch)` 作为字符值**：`ord('a') = 97`，所以基数 `d` 要取大于最大字符编码的值（ASCII 文本取 `256`），否则不同的字符可能被编码成相同的「位」。小节 2.2 的例子为了手算方便，把 `a ~ z` 映射成 `0 ~ 25` 并取 `d = 26`；如果想完全复现那个例子，把 `ord(p[i])` 换成 `ord(p[i]) - ord('a')` 并取 `d = 26` 即可（但这样只能处理小写字母）。
- **`pow(d, m - 1, q)`**：Python 的三参数 `pow` 会在计算过程中取模，避免 $d^{m-1}$ 变成巨大的整数。
- **Python 的 `%` 对负数会得到非负结果**：`(hash_t - power * ord(T[i])) % q` 不用手动加 $q$ 修正。
- **哈希冲突概率**：模数 $q$ 越大，随机情况下两个不同字符串哈希相同的概率约为 $1/q$；如果题目刻意构造冲突数据，可以用双哈希（两组不同的 $(d, q)$）或随机基数来降低风险。不过无论冲突概率多低，代码中「哈希相等时逐字符核验」都不能省，否则可能输出错误答案。

## 4. 复杂度与性质

设 $n = |T|$、$m = |p|$。

| 指标 | 复杂度 | 说明 |
| --- | --- | --- |
| **最好时间复杂度** | $O(n + m)$ | 计算模式串和首个窗口哈希 $O(m)$，之后每个窗口哈希对比 $O(1)$，无冲突时无需逐字符核验 |
| **最坏时间复杂度** | $O(m(n - m + 1)) \approx O(nm)$ | 每次哈希都相等且都发生冲突，每个窗口都要逐字符比对 $O(m)$ |
| **平均时间复杂度** | $O(n + m)$ | 期望哈希冲突极少，绝大多数位置只做 $O(1)$ 的哈希比较 |
| **空间复杂度** | $O(1)$ | 只使用了常数个变量存储哈希值、幂和指针，不需要额外数组 |

说明：与 BF 相比，RK 通过哈希筛选把大多数不匹配位置在 $O(1)$ 内排除；但哈希冲突会触发逐字符校验，致使最坏复杂度退化。实际使用时取大质数模 $q$（如 $10^9 + 7$）后，冲突概率极低，平均表现接近线性。

## 5. 总结

Rabin-Karp（RK）算法通过将模式串和文本子串转化为哈希值，利用「滚动哈希」快速筛查匹配位置，大幅减少无效字符比较。其平均时间复杂度优于朴素算法，适合大文本和同长度多模式串场景，但哈希冲突时需回退逐字符比对，最坏情况下复杂度与朴素法相同。合理选择哈希参数可有效降低冲突概率，是一种高效且易于扩展的字符串匹配算法。

- **优点**：
  - 滚动哈希使子串哈希更新为 $O(1)$，平均性能优于 BF；
  - 易于扩展：同长度多模式串可以把各模式串哈希放进集合，一次扫描比对；也可推广到二维字符串匹配；
  - 代码比 KMP 直观，容易想到、容易手写。
- **缺点**：
  - 存在哈希冲突，最坏复杂度可退化至 $O(nm)$，必须保留逐字符核验；
  - 需要合理选择基数 $d$ 与大质数模 $q$，以降低冲突概率。

## 练一练

### 0028. 找出字符串中第一个匹配项的下标

（简单）｜[力扣原题](https://leetcode.cn/problems/find-the-index-of-the-first-occurrence-in-a-string/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0001-0099/find-the-index-of-the-first-occurrence-in-a-string.md)

- **题意**：给你两个字符串 `haystack` 和 `needle`，请找出 `needle` 在 `haystack` 中第一次出现的下标（下标从 `0` 开始）；如果不存在，返回 `-1`。
- **提示**：可以直接套本篇的 RK 模板（注意按题目要求决定返回起点还是 `-1`）；也可以对比 4.4 的 KMP，两者期望/最坏时间不同。

### 0459. 重复的子字符串

（简单）｜[力扣原题](https://leetcode.cn/problems/repeated-substring-pattern/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0400-0499/repeated-substring-pattern.md)

- **题意**：给定一个非空字符串 `s`，判断它是否可以由它的一个子串重复多次构成。
- **提示**：枚举子串长度 $L$（只考虑能整除 $n$ 的 $L$），用 BF 或 RK 检查 `s[i] == s[i % L]`；更巧的结论是：`s` 是 `(s + s)` 去掉首尾字符后的子串，就能由某个子串重复构成。

### 0686. 重复叠加字符串匹配

（中等）｜[力扣原题](https://leetcode.cn/problems/repeated-string-match/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0600-0699/repeated-string-match.md)

- **题意**：给定两个字符串 `a` 和 `b`，返回重复叠加 `a` 的最小次数，使得 `b` 成为叠加后字符串的子串；如果不存在，返回 `-1`。
- **提示**：若存在答案，最多叠加 $\lceil |b| / |a| \rceil + 1$ 次就够（多出的一次用于让 `b` 的起点落在某次重复的末尾）；构造出足够长的字符串后用 RK/KMP 查找 `b`。

### 0796. 旋转字符串

（简单）｜[力扣原题](https://leetcode.cn/problems/rotate-string/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/0700-0799/rotate-string.md)

- **题意**：给定字符串 `s` 和 `goal`，如果 `s` 经过若干次「把最左边的字符移到最右边」能得到 `goal`，返回 `true`。
- **提示**：旋转任意次得到的字符串，都是 `s + s` 中长度为 `len(s)` 的子串。因此长度相等且 `goal` 是 `s + s` 的子串即可，判断子串可用 RK/KMP 或 Python 的 `in`。

### 1408. 数组中的字符串匹配

（简单）｜[力扣原题](https://leetcode.cn/problems/string-matching-in-an-array/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1400-1499/string-matching-in-an-array.md)

- **题意**：给定字符串数组 `words`，返回其中所有「是其他某个单词子串」的单词，顺序任意。
- **提示**：枚举 $i \ne j$，用 RK/BF 判断 `words[i]` 是否为 `words[j]` 的子串；本题数据范围很小，直接调用 `in` 或 BF 也能通过。

### 2156. 查找给定哈希值的子串

（困难）｜[力扣原题](https://leetcode.cn/problems/find-substring-with-given-hash-value/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/2100-2199/find-substring-with-given-hash-value.md)

- **题意**：给定字符串 `s` 与整数 `power`、`modulo`、`k`、`hashValue`，其中子串哈希定义为 $hash(s,p,m) = (val(s[0])\cdot p^0 + val(s[1])\cdot p^1 + \dots + val(s[k-1])\cdot p^{k-1}) \bmod m$，`val` 为字符的 ASCII 码。求 `s` 中起始下标最小、长度为 `k` 且哈希值等于 `hashValue` 的子串。
- **提示**：注意本题是「低位在左、高位在右」，和本篇公式方向相反。设当前窗口为 $[i+1, i+k]$，**从右往左**滑动时 $H_{new} = (H_{old} \cdot p + val(s[i]) - val(s[i+k]) \cdot p^k) \bmod m$，其中 $p^k$ 可以预先算出或每步维护，每次更新 $O(1)$，总时间 $O(n)$。本题要求起始下标最小，可以从最右端向左滑动并不断覆盖答案，最后得到的就是最靠左的匹配。

- [单模式串匹配题目列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md#%E5%8D%95%E6%A8%A1%E5%BC%8F%E4%B8%B2%E5%8C%B9%E9%85%8D%E9%A2%98%E7%9B%AE)

## 参考资料

- 【书籍】数据结构与算法 Python 语言描述 - 裘宗燕 著
- 【文章】[字符串匹配基础（上）- 数据结构与算法之美 - 极客时间](https://time.geekbang.org/column/article/71187)
- 【文章】[字符串匹配算法 - Rabin Karp 算法 - coolcao 的小站](https://coolcao.com/2020/08/20/rabin-karp/)
- 【问答】[string - Python: Rabin-Karp algorithm hashing - Stack Overflow](https://stackoverflow.com/questions/22216948/python-rabin-karp-algorithm-hashing)
