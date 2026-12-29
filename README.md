<div align='center'>
    <img src="https://qcdn.itcharge.cn/images/20250925092713.png" alt="alt text" width="100%"/>
    <h1>算法通关手册</h1>
</div>

<div align="center">
  <img src="https://img.shields.io/github/stars/ITCharge/AlgoNote?style=flat&logo=github" alt="GitHub stars"/>
  <img src="https://img.shields.io/github/forks/ITCharge/AlgoNote?style=flat&logo=github" alt="GitHub forks"/>
  <img src="https://img.shields.io/badge/language-Chinese%20%7C%20Python-brightgreen?style=flat" alt="Language"/>
  <a href="https://github.com/ITCharge/AlgoNote"><img src="https://img.shields.io/badge/GitHub-Project-blue?style=flat&logo=github" alt="GitHub Project"/></a>
  <p></p>
  <h3>📚 从零开始的「算法与数据结构」学习教程</h3>
  <p><em>一本系统讲解算法与数据结构、涵盖 LeetCode 题解的中文学习手册</em></p>
</div>

<div align="center">
  <a href="https://algo.itcharge.cn/">
    <img src="https://qcdn.itcharge.cn/images/btn_read_online.svg" width="145" alt="在线阅读"></a>
  <a href="https://github.com/itcharge/AlgoNote/releases">
    <img src="https://qcdn.itcharge.cn/images/btn_download_pdf.svg" width="145" alt="PDF 下载"></a>
</div>

如果觉得本项目对你有帮助，欢迎点亮 🌟 Star，支持一下!

## 1. 本书简介

本书不仅仅只是一本算法题解书，更是一本算法与数据结构基础知识的讲解书。

- **89 篇知识点讲解**：覆盖数组、链表、栈 / 队列 / 哈希表、字符串、树、图论、基础算法、动态规划，按 **入门必读（21 篇）→ 核心掌握（33 篇）→ 进阶选读（35 篇）** 三级梯度标注，零基础也能知道先看什么。
- **1600+ 篇 LeetCode 题解**：按题号、专题、面试频率三种方式整理，正文每篇末尾的「练一练」都直接链到对应题解。
- **200 道高频面试题**：根据 CodeTop 企业题库按出现频率筛选、去重后得到（另附 100 题精简版），适合时间紧的面试党。
- **图解友好**：280+ 幅自绘示意图全部为 980px 宽 SVG 矢量图，放大不糊；代码示例统一使用 **Python 3.9+**（类型标注如 `list[int]` 需要 3.9 及以上）。
- 本项目易于理解，没有大跨度的思维跳跃；先从基础的数据结构和算法讲起，再针对不同分类进行具体题目的讲解分析，把「算法基础理论学习」和「编程实战学习」结合起来。

> 本书对读者的唯一前提：会一门编程语言的基本语法（变量、判断、循环、函数、数组）。

### 1.1 目标读者

- 拥有 Python 编程基础或其他编程语言基础的编程爱好者
- 对 LeetCode 刷题感兴趣或准备算法面试的面试人员
- 对算法感兴趣的计算机专业学生或程序员
- 想要提升编程思维和问题解决能力的开发者

### 1.2 内容结构

| 章节 | 内容 | 篇数 |
| --- | --- | ---: |
| 0. 序言 | 前言、数据结构与算法、算法复杂度、LeetCode 入门与攻略；另有 4 份题单（按题号 / 按分类 / 100 题 / 200 题） | 4 |
| 1. 数组 | 数组基础、9 种排序算法、二分查找、双指针、滑动窗口 | 16 |
| 2. 链表 | 链表基础、8 种链表排序、链表双指针 | 11 |
| 3. 栈、队列、哈希表 | 栈、单调栈、队列、优先队列、双端队列、哈希表 | 6 |
| 4. 字符串 | 字符串基础、6 种单模式串匹配算法、字典树、AC 自动机、后缀数组 | 10 |
| 5. 树结构 | 树与二叉树基础、遍历、还原、二叉搜索树、线段树、树状数组、并查集 | 8 |
| 6. 图论 | 图的定义与存储、DFS / BFS、拓扑排序、最小生成树、最短路、二分图 | 12 |
| 7. 基础算法 | 枚举、递归、分治、回溯、贪心、位运算 | 6 |
| 8. 动态规划 | DP 基础、记忆化搜索、线性 DP、背包问题、区间 / 树形 / 状压 / 计数 / 数位 / 概率 DP | 16 |
| 9. 附加内容 | 待办清单、网站时间线 | 2 |
| 10. 题目解析 | LeetCode 题解，按题号区间分目录存放，可对照题号检索 | 1600+ |

每章目录页（如 [1. 数组](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/index.md)）都标了本篇的三级梯度与阅读顺序，点进章节即可看到。

### 1.3 怎么读：三级梯度 · 四条路线

![学习路线图：三级梯度，四条路线](https://qcdn.itcharge.cn/images/fig-0-01.svg)

**三级梯度**（标注在每章目录页的篇目后，用于安排阅读先后）：

- **入门必读（21 篇）**：第一次学就按顺序读，读完能上手简单题；
- **核心掌握（33 篇）**：面试与刷题的高频主线，第二轮必须拿下；
- **进阶选读（35 篇）**：竞赛与长尾专题，按需查阅，不影响主线。

**路线一：零基础入门线（21 篇必读，按顺序）**

1. 序言：[0.1 前言](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_01_preface.md) → [0.2 算法与数据结构](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_02_data_structures_algorithms.md) → [0.3 算法复杂度](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_03_algorithm_complexity.md) → [0.4 LeetCode 入门与攻略](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_04_leetcode_guide.md)
2. 数组：[1.1 数组基础](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/01_01_array_basic.md) → [1.13 数组二分查找（一）](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/01_13_array_binary_search_01.md) → [1.14 数组二分查找（二）](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/01_14_array_binary_search_02.md) → [1.15 数组双指针](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/01_15_array_two_pointers.md) → [1.16 数组滑动窗口](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/01_16_array_sliding_window.md)
3. 链表：[2.1 链表基础](https://github.com/ITCharge/AlgoNote/tree/main/docs/02_linked_list/02_01_linked_list_basic.md) → [2.11 链表双指针](https://github.com/ITCharge/AlgoNote/tree/main/docs/02_linked_list/02_11_linked_list_two_pointers.md)
4. 栈 / 队列 / 哈希表：[3.1 栈基础](https://github.com/ITCharge/AlgoNote/tree/main/docs/03_stack_queue_hash_table/03_01_stack_basic.md) → [3.3 队列基础](https://github.com/ITCharge/AlgoNote/tree/main/docs/03_stack_queue_hash_table/03_03_queue_basic.md) → [3.6 哈希表](https://github.com/ITCharge/AlgoNote/tree/main/docs/03_stack_queue_hash_table/03_06_hash_table.md)
5. 字符串：[4.1 字符串基础](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_01_string_basic.md)
6. 树：[5.1 树与二叉树基础](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_01_tree_basic.md) → [5.2 二叉树的遍历](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_02_binary_tree_traverse.md)
7. 基础算法：[7.1 枚举算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/07_algorithm/07_01_enumeration_algorithm.md) → [7.2 递归算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/07_algorithm/07_02_recursive_algorithm.md)
8. 动态规划：[8.1 动态规划基础](https://github.com/ITCharge/AlgoNote/tree/main/docs/08_dynamic_programming/08_01_dynamic_programming_basic.md) → [8.2 记忆化搜索](https://github.com/ITCharge/AlgoNote/tree/main/docs/08_dynamic_programming/08_02_memoization_search.md)

**路线二：系统通读线（入门必读 + 核心掌握，共 54 篇）**

在路线一的基础上，补齐 33 篇「核心掌握」：

- 数组：[1.2 数组排序](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/01_02_array_sort.md)（含 [1.3 冒泡](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/01_03_array_bubble_sort.md)、[1.4 选择](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/01_04_array_selection_sort.md)、[1.5 插入](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/01_05_array_insertion_sort.md)、[1.7 归并](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/01_07_array_merge_sort.md)、[1.8 快速](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/01_08_array_quick_sort.md)、[1.9 堆排序](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/01_09_array_heap_sort.md)）
- 链表：[2.2 链表排序](https://github.com/ITCharge/AlgoNote/tree/main/docs/02_linked_list/02_02_linked_list_sort.md)、[2.6 链表归并排序](https://github.com/ITCharge/AlgoNote/tree/main/docs/02_linked_list/02_06_linked_list_merge_sort.md)
- 栈 / 队列：[3.2 单调栈](https://github.com/ITCharge/AlgoNote/tree/main/docs/03_stack_queue_hash_table/03_02_monotone_stack.md)、[3.4 优先队列](https://github.com/ITCharge/AlgoNote/tree/main/docs/03_stack_queue_hash_table/03_04_priority_queue.md)
- 字符串：[4.2 Brute Force 算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_02_string_brute_force.md)、[4.4 KMP 算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_04_string_kmp.md)、[4.8 字典树](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/04_08_trie.md)
- 树：[5.3 二叉树的还原](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_03_binary_tree_reduction.md)、[5.4 二叉搜索树](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_04_binary_search_tree.md)、[5.8 并查集](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/05_08_union_find.md)
- 图论：[6.1 图的定义和分类](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_01_graph_basic.md)、[6.2 图的存储结构和问题应用](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_02_graph_structure.md)、[6.3 深度优先搜索](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_03_graph_dfs.md)、[6.4 广度优先搜索](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_04_graph_bfs.md)、[6.5 图的拓扑排序](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_05_graph_topological_sorting.md)、[6.7 单源最短路径（一）](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/06_07_graph_shortest_path_01.md)
- 基础算法：[7.3 分治算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/07_algorithm/07_03_divide_and_conquer_algorithm.md)、[7.4 回溯算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/07_algorithm/07_04_backtracking_algorithm.md)、[7.5 贪心算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/07_algorithm/07_05_greedy_algorithm.md)、[7.6 位运算](https://github.com/ITCharge/AlgoNote/tree/main/docs/07_algorithm/07_06_bit_operation.md)
- 动态规划：[8.3 线性 DP（一）](https://github.com/ITCharge/AlgoNote/tree/main/docs/08_dynamic_programming/08_03_linear_dp_01.md)、[8.4 线性 DP（二）](https://github.com/ITCharge/AlgoNote/tree/main/docs/08_dynamic_programming/08_04_linear_dp_02.md)、[8.5 线性 DP（三）](https://github.com/ITCharge/AlgoNote/tree/main/docs/08_dynamic_programming/08_05_linear_dp_03.md)、[8.6 0-1 背包](https://github.com/ITCharge/AlgoNote/tree/main/docs/08_dynamic_programming/08_06_knapsack_problem_01.md)、[8.7 完全背包](https://github.com/ITCharge/AlgoNote/tree/main/docs/08_dynamic_programming/08_07_knapsack_problem_02.md)、[8.11 区间 DP](https://github.com/ITCharge/AlgoNote/tree/main/docs/08_dynamic_programming/08_11_interval_dp.md)

**路线三：面试冲刺线**

- 先过一遍 [0.8 面试最常考 200 题](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_08_interview_200_list.md)（时间更紧就看 [0.7 100 题](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_07_interview_100_list.md)）；
- 通过每篇末尾的「练一练」跳到题解，优先刷数组 / 链表 / 哈希 / 树 / 二分 / 双指针 / 滑动窗口 / 动态规划的高频题；
- 遇到成体系的薄弱点，回到路线二的对应章节补课。

**路线四：题解检索线**

- 按题号：[0.5 题解列表（按题号排序）](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_05_solutions_list.md)
- 按专题：[0.6 分类刷题列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md)
- 按频率：[0.7 100 题](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_07_interview_100_list.md)、[0.8 200 题](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_08_interview_200_list.md)
- 按区间：[题解库目录](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/index.md)

### 1.4 使用说明

- 在线版左侧提供完整的章节目录导航，右上角配有搜索栏，可快速查找章节和题解文章。
- 每篇内容末尾设有「练一练」或「练习题目」，建议及时动手完成，再对照题解。
- 遇到卡住的题，按「五分钟思考法」处理：5 分钟内有思路就自己写；没有思路就看题解，再合上题解独立实现一遍。
- 本电子书集成了 giscus 评论系统，欢迎在页面底部留言（需 GitHub 账号登录）。
- 建议按「路线一 → 路线二」的顺序系统学习；时间紧时走「路线三」；「进阶选读」的篇目按需查阅。

## 2. 相关说明

### 2.1 关于作者

我是一名 iOS / macOS 的开发程序员，研究生毕业于北航软件学院。曾在大学期间学习过算法知识，并参加过 3 年的 ACM 比赛， 但水平有限，未能取得理想成绩。但是这 3 年的 ACM 经历，给我最大的收获是锻炼了自己的逻辑思维和解决实际问题的能力，这种能力为我今后的工作、学习打下了坚实的基础。

我从 2021 年 03 月 30 日开始每日在 LeetCode 刷题，到目前为止已经刷了 1800+ 道题目，并且完成了 1600+ 道题解。

### 2.2 互助与勘误

限于本人的水平和经验，书中一定不乏纰漏和谬误之处。恳切希望读者给予批评指正。这将有利于我改进和提高，以帮助更多的读者。如果您对本书有任何评论和建议，或者遇到问题需要帮助，可在每页评论区留言，或者致信作者邮箱 [i@itcharge.cn](mailto:i@itcharge.cn)，我将不胜感激。

### 2.3 版权说明

- 本书采用 [知识署名—非商业性使用—禁止演绎（BY-NC-ND）4.0 协议国际许可协议](https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode.zh-Hans) 进行许可。
- 本书题解中的所有题目版权均归  [LeetCode](https://leetcode.com/) 和 [力扣中国](https://leetcode.cn/) 所有。
- 本书题解中的题面配图（示例图、示意图）均来自 LeetCode / 力扣中国官方题面，仅以原始外链引用，版权归其所有。

### 2.4 致谢

在本书构思与写作阶段，很多朋友给我提出了有益的意见和建议。这些意见和建议令我受益匪浅。感谢在本书著作准备过程中，帮助过我的朋友，以及一起陪我刷题打卡的朋友，还有提供宝贵意见的读者。谢谢诸位。
