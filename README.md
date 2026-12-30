<div align='center'>
    <img src="https://qcdn.itcharge.cn/images/20250925092713.png" alt="算法通关手册：从零开始的算法与数据结构学习教程" width="100%"/>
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

如果觉得本项目对你有帮助，欢迎点个 🌟 Star 支持一下！

## 1. 本书简介

本书不只是 LeetCode 题解合集，更想先把算法与数据结构的基础讲清楚。

- **89 篇知识点讲解**： 覆盖数组、链表、栈 / 队列 / 哈希表、字符串、树、图论、基础算法、动态规划，按 **入门必读（21 篇）→ 核心掌握（33 篇）→ 进阶选读（35 篇）** 三级梯度标注，零基础也能知道先看什么。
- **1600+ 篇 LeetCode 题解**： 按题号、专题、面试频率三种方式整理，正文每篇末尾的「练一练」都直接链到对应题解。
- **200 道高频面试题**： 根据 CodeTop 企业题库按出现频率筛选、去重后得到（另附 100 题精简版），适合时间紧的面试党。
- **图解友好**： 280+ 幅手绘 SVG 矢量示意图，放大也不糊；代码示例统一用 **Python 3.9+**（`list[int]` 这样的类型标注需要 3.9 及以上）。
- 编排上尽量避免大跨度的思维跳跃：每篇先把概念和过程讲清楚，再落到代码和例题，把「学知识」和「刷题」放在同一条线上。

> 本书对读者的唯一前提：会一门编程语言的基本语法（变量、判断、循环、函数、数组）。

### 1.1 目标读者

- 有一点编程基础（会 Python 或其他语言的基本语法）的初学者
- 准备算法面试、想系统刷一遍 LeetCode 的求职者
- 对算法感兴趣的计算机专业学生或程序员
- 想提升编程思维和问题解决能力的开发者

### 1.2 内容结构

| 章节 | 内容 | 篇数 |
| --- | --- | ---: |
| [0. 序言](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/index.md) | 前言、数据结构与算法、算法复杂度、LeetCode 入门与攻略；另有 4 份题单（按题号 / 按分类 / 100 题 / 200 题） | 4 |
| [1. 数组](https://github.com/ITCharge/AlgoNote/tree/main/docs/01_array/index.md) | 数组基础、9 种排序算法、二分查找、双指针、滑动窗口 | 16 |
| [2. 链表](https://github.com/ITCharge/AlgoNote/tree/main/docs/02_linked_list/index.md) | 链表基础、8 种链表排序与双指针 | 11 |
| [3. 栈、队列、哈希表](https://github.com/ITCharge/AlgoNote/tree/main/docs/03_stack_queue_hash_table/index.md) | 栈、单调栈、队列、优先队列、双端队列、哈希表 | 6 |
| [4. 字符串](https://github.com/ITCharge/AlgoNote/tree/main/docs/04_string/index.md) | 字符串基础、6 种单模式串匹配算法、字典树、AC 自动机、后缀数组 | 10 |
| [5. 树结构](https://github.com/ITCharge/AlgoNote/tree/main/docs/05_tree/index.md) | 树与二叉树基础、遍历、还原、二叉搜索树、线段树、树状数组、并查集 | 8 |
| [6. 图论](https://github.com/ITCharge/AlgoNote/tree/main/docs/06_graph/index.md) | 图的定义与存储、DFS / BFS、拓扑排序、最小生成树、最短路、二分图 | 12 |
| [7. 基础算法](https://github.com/ITCharge/AlgoNote/tree/main/docs/07_algorithm/index.md) | 枚举、递归、分治、回溯、贪心、位运算 | 6 |
| [8. 动态规划](https://github.com/ITCharge/AlgoNote/tree/main/docs/08_dynamic_programming/index.md) | DP 基础、记忆化搜索、线性 DP、背包问题、区间 / 树形 / 状压 / 计数 / 数位 / 概率 DP | 16 |
| [9. 附加内容](https://github.com/ITCharge/AlgoNote/tree/main/docs/others/index.md) | 阅读顺序附录、待办清单、网站时间线 | 3 |
| [10. 题目解析](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/index.md) | LeetCode 题解，按题号区间分目录存放，可对照题号检索 | 1600+ |

表里的章节名都能点进对应的目录页；知识点章节的每篇后面都标了三级梯度与阅读顺序，选好路线后从这里进就行。

### 1.3 怎么读：三级梯度 · 四条路线

![学习路线图：三级梯度，四条路线](https://qcdn.itcharge.cn/images/fig-0-01.svg)

**三级梯度**（标在每章目录页的篇目后）：

- **入门必读（21 篇）**： 第一次学就按顺序读，读完能上手简单题；
- **核心掌握（33 篇）**： 面试和刷题的高频主线，第二轮拿下；
- **进阶选读（35 篇）**： 竞赛与长尾专题，按需查阅，不影响主线。

**四条路线**，按当前目标挑一条走：

| 路线 | 适合谁 | 怎么读 |
| --- | --- | --- |
| **路线一** · 零基础入门线 | 第一次系统学 | 读 21 篇「入门必读」，按章依次推进 |
| **路线二** · 系统通读线 | 想系统打牢基础 | 按篇号顺序读 54 篇（入门必读 + 核心掌握） |
| **路线三** · 面试冲刺线 | 时间紧、马上要面 | 先刷 200 题题单，再按薄弱项回路线二补 |
| **路线四** · 题解检索线 | 做题、按专题练 | 按题号、专题、频率、区间四个入口找题 |

> 路线一、二具体读哪 54 篇、按什么顺序读，列在 [附录：阅读顺序](https://github.com/ITCharge/AlgoNote/tree/main/docs/others/reading_order.md) 里，路线三、四要用的题单入口也在那一页；也可以直接点开任意章节的目录页，篇目已经按三级梯度排好。

### 1.4 使用说明

- 在线版左侧有完整的章节目录，右上角可以搜索章节和题解。
- 每篇末尾都有「练一练」，读完就动手做，做完再对照题解。
- 卡住时按「五分钟思考法」：5 分钟内能想出思路就自己写；想不出就看题解，看完合上题解独立写一遍。
- 页面底部接了 giscus 评论区（需 GitHub 账号登录），欢迎留言。
- 阅读顺序：第一次学走路线一，想系统打牢走路线二，时间紧走路线三，做题查题走路线四；「进阶选读」按需查阅。

## 2. 相关说明

### 2.1 关于作者

我是一名 Agent 开发工程师，研究生毕业于北航软件学院。大学时学过算法，也打过 3 年 ACM 比赛，成绩不算理想，但那段经历锻炼了逻辑思维和解决实际问题的能力，至今受益匪浅。

从 2021 年 3 月 30 日起，我每天在 LeetCode 刷题，目前累计刷了 1800+ 道，写下 1600+ 篇题解。

### 2.2 互助与勘误

限于水平和经验，书中难免有纰漏和错误，欢迎读者批评指正。有建议、疑问或发现问题，可以在每页底部评论区留言，或发邮件到 [i@itcharge.cn](mailto:i@itcharge.cn)，我会认真处理。

### 2.3 版权说明

- 本书采用 [署名—非商业性使用—禁止演绎 4.0 国际许可协议（CC BY-NC-ND 4.0）](https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode.zh-Hans) 进行许可。
- 本书题解中的所有题目，版权均归 [LeetCode](https://leetcode.com/) 和 [力扣中国](https://leetcode.cn/) 所有。
- 本书题解中的题面配图（示例图、示意图）均来自 LeetCode / 力扣中国官方题面，仅以原始外链引用，版权归其所有。

### 2.4 致谢

在本书构思和写作阶段，很多朋友提出了宝贵的意见和建议；一起刷题打卡的伙伴、留下反馈的读者也给了我很多帮助，在此一并致谢。
