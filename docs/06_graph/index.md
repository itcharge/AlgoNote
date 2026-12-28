![](https://qcdn.itcharge.cn/images/20250923140508.png)

::: tip 引  言

图如同无垠夜空中繁星交织成的瑰丽星网。

点点星光闪烁，彼此相连，交织成一张神秘而浪漫的梦幻之网，铺展出无尽的路径与无限的可能。
:::

## 本章导读

- **这章解决什么**：图的定义与存储（邻接矩阵 / 邻接表）、DFS 与 BFS、拓扑排序、最小生成树、最短路（Dijkstra / Bellman-Ford / SPFA / Floyd）、二分图。
- **前置知识**：[3.1 栈基础](https://github.com/ITCharge/AlgoNote/tree/main/docs/03_stack_queue_hash_table/03_01_stack_basic.md)（DFS 用栈）、[3.3 队列基础](https://github.com/ITCharge/AlgoNote/tree/main/docs/03_stack_queue_hash_table/03_03_queue_basic.md)（BFS 用队列）、[3.4 优先队列](https://github.com/ITCharge/AlgoNote/tree/main/docs/03_stack_queue_hash_table/03_04_priority_queue.md)（Dijkstra 用优先队列）、[5.8 并查集](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_08_union_find.md)（Kruskal 用并查集）、[7.2 递归算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/07_algorithm/07_02_recursive_algorithm.md)。
- **先读哪几篇**：[6.1 图的定义和分类](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_01_graph_basic.md) → [6.2 图的存储结构和问题应用](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_02_graph_structure.md) → [6.3 深度优先搜索](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_03_graph_dfs.md) → [6.4 广度优先搜索](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_04_graph_bfs.md) → [6.5 图的拓扑排序](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_05_graph_topological_sorting.md) → [6.7 单源最短路径（一）](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_07_graph_shortest_path_01.md)。
- **学习建议**：DFS、BFS、拓扑排序、Dijkstra 是核心；最小生成树、最短路（二）、多源最短路、次短路径、二分图属于进阶选读，按刷题需要再学。

## 本章内容

- [6.1 图的定义和分类](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_01_graph_basic.md)（核心掌握）
- [6.2 图的存储结构和问题应用](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_02_graph_structure.md)（核心掌握）
- [6.3 深度优先搜索](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_03_graph_dfs.md)（核心掌握）
- [6.4 广度优先搜索](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_04_graph_bfs.md)（核心掌握）
- [6.5 图的拓扑排序](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_05_graph_topological_sorting.md)（核心掌握）
- [6.6 图的最小生成树](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_06_graph_minimum_spanning_tree.md)（进阶选读）
- [6.7 单源最短路径（一）](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_07_graph_shortest_path_01.md)（核心掌握）
- [6.8 单源最短路径（二）](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_08_graph_shortest_path_02.md)（进阶选读）
- [6.9 多源最短路径](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_09_graph_multi_source_shortest_path.md)（进阶选读）
- [6.10 次短路径](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_10_graph_the_second_shortest_path.md)（进阶选读）
- [6.11 二分图基础](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_11_graph_bipartite_basic.md)（进阶选读）
- [6.12 二分图最大匹配](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_12_graph_bipartite_matching.md)（进阶选读）
