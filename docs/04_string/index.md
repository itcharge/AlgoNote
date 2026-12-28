![](https://qcdn.itcharge.cn/images/20250923140327.png)

::: tip 引  言

字符串如同夜色中流淌的音符。

如清风拂过琴弦，谱写数据的旋律与梦想。
:::

## 本章导读

- **这章解决什么**：字符串的存储与常用操作；单模式串匹配（Brute Force / Rabin-Karp / KMP / Boyer-Moore / Horspool / Sunday）；多模式串匹配与进阶结构（字典树、AC 自动机、后缀数组）。
- **前置知识**：[1.1 数组基础](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/01_01_array_basic.md)、[1.13 数组二分查找（一）](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/01_13_array_binary_search_01.md)（理解 KMP 的 next 数组需要一点「指针回退」的思维）、[3.6 哈希表](https://github.com/ITCharge/AlgoNote/tree/main/docs/03_stack_queue_hash_table/03_06_hash_table.md)（Rabin-Karp 用哈希加速）、[5.2 二叉树的遍历](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_02_binary_tree_traverse.md)（字典树就是一棵 26 叉树）。
- **先读哪几篇**：[4.1 字符串基础](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_01_string_basic.md) → [4.2 Brute Force 算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_02_string_brute_force.md) → [4.4 KMP 算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_04_string_kmp.md) → [4.8 字典树](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_08_trie.md)。
- **学习建议**：KMP 和字典树优先掌握；BM / Horspool / Sunday / AC 自动机 / 后缀数组属于进阶选读，第一轮可以先跳过。

## 本章内容

- [4.1 字符串基础](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_01_string_basic.md)（入门必读）
- [4.2 Brute Force 算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_02_string_brute_force.md)（核心掌握）
- [4.3 Rabin Karp 算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_03_string_rabin_karp.md)（进阶选读）
- [4.4 KMP 算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_04_string_kmp.md)（核心掌握）
- [4.5 Boyer Moore 算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_05_string_boyer_moore.md)（进阶选读）
- [4.6 Horspool 算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_06_string_horspool.md)（进阶选读）
- [4.7 Sunday 算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_07_string_sunday.md)（进阶选读）
- [4.8 字典树](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_08_trie.md)（核心掌握）
- [4.9 AC 自动机](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_09_ac_automaton.md)（进阶选读）
- [4.10 后缀数组](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_10_suffix_array.md)（进阶选读）
