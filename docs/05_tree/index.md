![](https://qcdn.itcharge.cn/images/20250923140359.png)

::: tip 引  言

树如同大地上拔节生长的脉络。

枝叶纵横，层层递进，信息在脉络间流转，万物由此相连。
:::

## 本章导读

- **这章解决什么**：树与二叉树的基础概念、四种遍历、由遍历序列还原二叉树、二叉搜索树，以及线段树、树状数组、并查集三种进阶结构。
- **前置知识**：[7.2 递归算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/07_algorithm/07_02_recursive_algorithm.md)（遍历和大部分树形操作都靠递归）、[1.13 数组二分查找（一）](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/01_13_array_binary_search_01.md)（二叉搜索树的查找思路）。
- **先读哪几篇**：[5.1 树与二叉树基础](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_01_tree_basic.md) → [5.2 二叉树的遍历](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_02_binary_tree_traverse.md) → [5.3 二叉树的还原](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_03_binary_tree_reduction.md) → [5.4 二叉搜索树](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_04_binary_search_tree.md)；并查集 [5.8](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_08_union_find.md) 可以放到学图论之前读。
- **学习建议**：前 4 篇和并查集是核心；线段树、树状数组属于进阶结构，刷到区间查询、动态连通性问题时再回来看。

## 本章内容

- [5.1 树与二叉树基础](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_01_tree_basic.md)（入门必读）
- [5.2 二叉树的遍历](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_02_binary_tree_traverse.md)（入门必读）
- [5.3 二叉树的还原](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_03_binary_tree_reduction.md)（核心掌握）
- [5.4 二叉搜索树](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_04_binary_search_tree.md)（核心掌握）
- [5.5 线段树（一）](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_05_segment_tree_01.md)（进阶选读）
- [5.6 线段树（二）](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_06_segment_tree_02.md)（进阶选读）
- [5.7 树状数组](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_07_binary_indexed_tree.md)（进阶选读）
- [5.8 并查集](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_08_union_find.md)（核心掌握）
