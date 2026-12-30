这一篇是 LeetCode 的使用说明：从注册账号、看懂题库页面，到跑通第一道题，再把刷题流程和技巧讲清楚。已经用过 LeetCode 的话，可以重点看「2.4 刷题流程」和「3.3 刷题技巧」。

## 1. LeetCode 是什么

**LeetCode** 是一个在线编程评测平台，国内站点叫「力扣」（leetcode.cn）。题目以算法为主，也有数据库、Shell、多线程等方向，支持 Python、C++、Java、Go 等主流语言，社区里可以交流思路。很多互联网公司面试会直接考上面的题，用 LeetCode 刷题是准备算法面试最直接的方式之一。

## 2. LeetCode 新手入门

### 2.1 LeetCode 注册

1. 打开 [力扣（LeetCode）](https://leetcode.cn/)。
2. 输入手机号，获取验证码。
3. 填好验证码，点「登录 / 注册」。

### 2.2 LeetCode 题库

「[题库](https://leetcode.cn/problemset/algorithms/)」是刷题的主入口：能按标签、难度、完成状态筛题，也能点「随机一题」。

#### 2.2.1 题目标签

题目涉及的数据结构和算法很多：贪心、搜索、动态规划、链表、二叉树、哈希表等。点开一个标签，就能集中刷这个专题的题，还能看到自己的完成度。

#### 2.2.2 题目列表

支持按题单、难度、完成状态、标签筛选；排序可以选题号、题解数、通过率、难度、出现频率。

![LeetCode 题库筛选：按题单、难度、状态、标签筛选题目](https://qcdn.itcharge.cn/images/fig-0-05.svg)

#### 2.2.3 当前进度

「当前进度」会统计做了多少、通过多少；点「[进度设置](https://leetcode.cn/session/)」可以新建、修改或删除进度。

#### 2.2.4 题目详情

点进题目就是详情页：左边是题目描述，右边是代码编辑器，页面上还能看题解和提交记录。

![LeetCode 题目页面布局：左侧题目描述，右侧代码编辑区，下方为执行与提交结果](https://qcdn.itcharge.cn/images/fig-0-04.svg)

> **说明**： 上图是页面布局示意，按钮位置和样式以 LeetCode 当前版本为准。

### 2.3 LeetCode 刷题语言

面试考的是算法基本功，用哪种语言都行，挑自己熟悉的就好。

和 Python 相比，C、C++ 语法更繁琐，做题时还得惦记语法细节；Python 写起来短，能把心思放在算法上。当然，打算法竞赛的同学用 C++ 也完全没问题。

> 人生苦短，我用 Python。

本书代码统一用 **Python**，环境是 **Python 3.9 及以上**。习惯 C++ 或 Java 的话，思路和复杂度分析是通用的，改成自己顺手的语言练就行。

### 2.4 LeetCode 刷题流程

刷一道题大致走这么一圈：

![刷一道题的完整流程：选题、读题、写代码、执行、提交、通过](https://qcdn.itcharge.cn/images/fig-0-06.svg)

「2.2.4 题目详情」里的页面，左边是题目描述和示例，右边是代码编辑区，默认给出了要实现的函数。读懂题意后，在右侧写出实现、返回要求的结果；点「执行代码」用示例测一测，点「提交」显示「**通过**」，这道题才算做完。写成步骤就是：

1. 在题库里挑一道想做的题。
2. 看左边的题目描述，弄明白要做什么。
3. 想好思路，在右侧代码区写出实现，返回题目要求的结果。
4. 实在没思路，就去看题解，把别人的思路和代码读懂。
5. 点「执行代码」测一测；输出不对就回第 3 步改代码。
6. 输出和预期一致就点「提交」；没显示「通过」就回第 3 步改思路，或者检查漏了哪种特殊情况。
7. 显示「通过」，这道题就过了。

提交后最常见的结果有 5 种。刚开始遇到报错很正常，对着原因改就行：

![提交后的 5 种常见结果：通过、解答错误、编译错误、超出时间、超出内存](https://qcdn.itcharge.cn/images/fig-0-07.svg)

下面拿「[2235. 两整数相加](https://leetcode.cn/problems/add-two-integers/)」这道题走一遍完整流程。

### 2.5 LeetCode 第一题

#### 2.5.1 题目链接

- [2235. 两整数相加 - 力扣（LeetCode）](https://leetcode.cn/problems/add-two-integers/)

#### 2.5.2 题目大意

**描述**： 给定两个整数 $num1$ 和 $num2$。

**要求**： 返回这两个整数的和。

**说明**：

- $-100 \le num1, num2 \le 100$。

**示例**：

- 示例 1：

```python
输入：num1 = 12, num2 = 5
输出：17
解释：num1 是 12，num2 是 5，它们的和是 12 + 5 = 17，因此返回 17。
```


- 示例 2：

```python
输入：num1 = -10, num2 = 4
输出：-6
解释：num1 + num2 = -6，因此返回 -6。
```


拿到一道题别急着写代码，先按下面三个问题把题目读明白：

![读题三问：输入是什么、要输出什么、示例是怎么算的](https://qcdn.itcharge.cn/images/fig-0-08.svg)

#### 2.5.3 解题思路

##### 思路 1：直接计算

1. 直接算 $num1$ 与 $num2$ 的和，返回 $num1 + num2$ 即可。

##### 思路 1：代码

```python
class Solution:
    def sum(self, num1: int, num2: int) -> int:
        return num1 + num2
```


##### 思路 1：复杂度分析

- **时间复杂度**： $O(1)$。
- **空间复杂度**： $O(1)$。

看懂这道题，就自己动手写一遍、试着提交。看到「通过」的那一刻，刷题之路就正式开始了——题很简单，坚持下去，收获会慢慢积累。

## 3. LeetCode 刷题攻略

### 3.1 LeetCode 前期准备

如果刚接触算法和数据结构，先补一点基础知识再刷题会顺利很多。主要是两块：

- **数据结构**： 数组、字符串、链表、树（比如二叉树）等，对应本书第 1～6 章：数组、链表、栈与队列 / 哈希表、字符串、树、图。
- **算法**： 分治、贪心、回溯、动态规划等，对应第 7 章「基础算法」和第 8 章「动态规划」。

动手刷题前，也可以先读 [0.2 算法与数据结构](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_02_data_structures_algorithms.md) 和 [0.3 算法复杂度](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_03_algorithm_complexity.md)，把基本概念和复杂度分析补上。

这个阶段还可以找几本经典入门书看看，下面几本是我读过、觉得不错的：

- 【书籍】[算法（第 4 版）- 谢路云 译](https://book.douban.com/subject/19952400/)
- 【书籍】[大话数据结构 - 程杰 著](https://book.douban.com/subject/6424904/)
- 【书籍】[趣学算法 - 陈小玉 著](https://book.douban.com/subject/27109832/)
- 【书籍】[算法图解 - 袁国忠 译](https://book.douban.com/subject/26979890/)
- 【书籍】[算法竞赛入门经典（第 2 版） - 刘汝佳 著](https://book.douban.com/subject/25902102/)
- 【书籍】[数据结构与算法分析 - 冯舜玺 译](https://book.douban.com/subject/1139426/)
- 【书籍】[算法导论（原书第 3 版） - 殷建平 / 徐云 / 王刚 / 刘晓光 / 苏明 / 邹恒明 / 王宏志 译](https://book.douban.com/subject/20432061/)

当然，也可以直接看这本「算法通关手册」，欢迎指正：

- 「算法通关手册」GitHub 地址：[https://github.com/ITCharge/AlgoNote](https://github.com/ITCharge/AlgoNote)
- 「算法通关手册」电子书网站地址：[https://algo.itcharge.cn](https://algo.itcharge.cn)

### 3.2 LeetCode 刷题顺序

LeetCode 的题号不按难度排——[1. 两数之和](https://leetcode.cn/problems/two-sum) 很简单，[4. 寻找两个正序数组的中位数](https://leetcode.cn/problems/median-of-two-sorted-arrays) 却是困难题，所以别按编号硬刷。新手先从「简单」开始，熟了再上中等，之后再去碰高频题和难题。

力扣官网就有整理好的题单，可以先按上面的刷：[https://leetcode.cn/leetbook/](https://leetcode.cn/leetbook/)。我也整理了一份刷题顺序：

[1. 初级算法](https://leetcode.cn/leetbook/detail/top-interview-questions-easy/)、[2. 数组类算法](https://leetcode.cn/leetbook/detail/all-about-array/)、[3. 数组和字符串](https://leetcode.cn/leetbook/detail/array-and-string/)、[4. 链表类算法](https://leetcode.cn/leetbook/detail/linked-list/)、[5. 哈希表](https://leetcode.cn/leetbook/detail/hash-table/)、[6. 队列 & 栈](https://leetcode.cn/leetbook/detail/queue-stack/)、[7. 递归](https://leetcode.cn/leetbook/detail/recursion/)、[8. 二分查找](https://leetcode.cn/leetbook/detail/binary-search/)、[9. 二叉树](https://leetcode.cn/leetbook/detail/data-structure-binary-tree/)、[10. 中级算法](https://leetcode.cn/leetbook/detail/top-interview-questions-medium/)、[11. 高级算法](https://leetcode.cn/leetbook/detail/top-interview-questions-hard/)、[12. 算法面试题汇总](https://leetcode.cn/leetbook/detail/top-interview-questions/)。

也可以在官方「[学习计划 - 力扣](https://leetcode.cn/study-plan/)」里按天打卡，或者直接按我整理的分类刷题列表刷：

- [LeetCode 分类刷题列表](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_06_categories_list.md)

准备面试、时间紧的话，可以直接刷「面试最常考 100 题」和「200 题」：

> **说明**： 这两份清单是我根据「[CodeTop 企业题库](https://codetop.cc/home)」按出现频率从高到低筛选，去掉 LeetCode 上没有的题和重复题之后得到的：100 题清单收 100 道，200 题清单收 200 道。

- [LeetCode 面试最常考 100 题](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_07_interview_100_list.md)
- [LeetCode 面试最常考 200 题](https://github.com/ITCharge/AlgoNote/tree/main/docs/00_preface/00_08_interview_200_list.md)

### 3.3 LeetCode 刷题技巧

下面 5 个技巧是我刷题时一直用的。

#### 3.3.1 五分钟思考法

> **五分钟思考法**： 拿到一道题，5 分钟内能想出思路就马上动手写；还没头绪就去看题解，看完按它的思路自己写一遍；还是写不出来，就把题解代码认真读一遍，弄懂它的逻辑。

刷算法题有点像背单词：刚开始学英语，先记字母和单词的意思，不用每个词都刨根问底；词汇量够了，再学词组、短句、长句，慢慢就能读整篇文章。背单词看几遍才记得住，刷题也一样——零基础时想不出解法很正常，别跟它较劲，先看高赞题解攒经验。

#### 3.3.2 重复刷题

> **重复刷题**： 不会的题多刷几遍，一遍比一遍理解得深。

做完一遍，过阵子可能就忘了，再看到还是想不起当时的思路，所以要定期回头复习。一道题还常有多种解法：第一遍只想出一种，第二、第三遍可能发现新做法或更优的写法。

#### 3.3.3 按专题分类刷题

> **按专题分类刷题**： 按专题一块一块地刷，既能巩固刚学的知识，效率也更高。

好处有两个：一是 **巩固知识**，刚学完一个算法可能理解不透、漏了关键点，刷对应的题正好把洞补上；二是 **提高效率**，同一类题用到的知识和方法很像，一个思路能套到好多道题上，刷多了速度自然就上来了。

#### 3.3.4 写解题报告

> **写解题报告**： 能用简洁清楚的话把思路讲给别人听，才说明你真的懂了。

能用大白话写出解题思路，说明吃透了这道题；这也是「费曼学习法」，还能省下以后重复刷题的时间。

#### 3.3.5 坚持刷题

> **坚持刷题**： 刷题没有捷径，只有刷、总结、再刷、再总结。

别信「3 天精通数据结构」这类速成宣传，学算法靠慢慢积累：反复琢磨算法思想，再用题目去练。能坚持每天刷题、把基础算法吃透的人永远是少数，既然选了这条路，就尽量坚持到目标实现。

## 4. 总结

LeetCode 是练算法和编程能力的在线平台。新手从简单题开始，边学数据结构与算法边刷。

刷题流程记成一条线：选题 → 读题 → 写代码 → 执行 → 提交 → 通过；没通过就回到写代码接着改。

刷题技巧就五条：不会的先用五分钟思考法入门，再靠重复刷题和按专题刷把套路练熟，用写解题报告检验自己是不是真懂，剩下的全靠坚持。一次次练习和总结，算法才会真正变成自己的东西。

## 练一练

读完这一篇，用两道「简单」题把上面的流程亲自走一遍，比再看十页介绍都管用。

### 2235. 两整数相加

（简单）｜[力扣原题](https://leetcode.cn/problems/add-two-integers/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/2200-2299/add-two-integers.md)

- **题意**： 给定两个整数 $num1$ 和 $num2$，返回这两个整数的和。
- **示例**： 输入 `num1 = 12, num2 = 5`，输出 `17`；输入 `num1 = -10, num2 = 4`，输出 `-6`。
- **提示**： $-100 \le num1, num2 \le 100$。

### 1929. 数组串联

（简单）｜[力扣原题](https://leetcode.cn/problems/concatenation-of-array/)｜[本站题解](https://github.com/ITCharge/AlgoNote/tree/main/docs/solutions/1900-1999/concatenation-of-array.md)

- **题意**： 给定长度为 $n$ 的整数数组 $nums$，返回长度为 $2n$ 的数组 $ans$，要求 $ans[i] = ans[i + n] = nums[i]$，也就是把 $nums$ 和它自己首尾接起来。
- **示例**： 输入 `nums = [1,2,1]`，输出 `[1,2,1,1,2,1]`；输入 `nums = [1,3,2,1]`，输出 `[1,3,2,1,1,3,2,1]`。
- **提示**： $n = nums.length$，$1 \le n \le 1000$，$1 \le nums[i] \le 1000$。

## 参考资料

- 【文章】[What is LeetCode? - Quora](https://www.quora.com/What-is-Leetcode)
- 【文章】[LeetCode 帮助中心 - 力扣（LeetCode）](https://support.leetcode-cn.com/hc/)
- 【回答】[刷 leetcode 使用 python 还是 c++？ - 知乎](https://www.zhihu.com/question/319448129)
- 【回答】[刷完 LeetCode 是什么水平？能拿到什么水平的 offer？ - 知乎](https://www.zhihu.com/question/32019460)
