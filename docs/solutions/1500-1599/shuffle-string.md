# [1528. 重新排列字符串](https://leetcode.cn/problems/shuffle-string/)

- 标签：数组、字符串
- 难度：简单

## 题目链接

- [1528. 重新排列字符串 - 力扣](https://leetcode.cn/problems/shuffle-string/)

## 题目大意

**描述**：给定一个字符串 $s$ 和一个整数数组 $indices$，长度相同。$indices[i]$ 表示 $s[i]$ 在结果中的位置。

**要求**：返回重新排列后的字符串。

**说明**：
- $1 \le s.length \le 100$。
- $indices$ 是 $0 \sim n-1$ 的排列。

**示例**：

- 示例 1：

![示例 1 图示：s = "codeleet", indices = [4,5,6,7,0,2,1,3]](https://assets.leetcode.cn/aliyun-lc-upload/uploads/2020/07/26/q1.jpg)

```python
输入：s = "codeleet", indices = [4,5,6,7,0,2,1,3]
输出："leetcode"
解释：如图所示，"codeleet" 重新排列后变为 "leetcode" 。
```

- 示例 2：

```python
输入：s = "abc", indices = [0,1,2]
输出："abc"
解释：重新排列后，每个字符都还留在原来的位置上。
```

## 解题思路

### 思路 1：直接构造

#### 1. 核心思想

创建一个长度为 $n$ 的字符数组 $res$。遍历 $i$，将 $s[i]$ 放到 $res[indices[i]]$。

#### 2. 具体步骤

**第 1 步**：$res = [''] \times n$。

**第 2 步**：遍历 $i$：$res[indices[i]] = s[i]$。

**第 3 步**：返回 `''.join(res)`。

#### 3. 举例说明

以 $s = "codeleet", indices = [4,5,6,7,0,2,1,3]$ 为例：

- $s[0]='c' \to res[4]='c'$
- $s[1]='o' \to res[5]='o'$
- $s[2]='d' \to res[6]='d'$
- $s[3]='e' \to res[7]='e'$
- $s[4]='l' \to res[0]='l'$
- $s[5]='e' \to res[2]='e'$
- $s[6]='e' \to res[1]='e'$
- $s[7]='t' \to res[3]='t'$

结果：`"leetcode"`。

### 思路 1：代码

```python
class Solution:
    def restoreString(self, s: str, indices: List[int]) -> str:
        n = len(s)
        res = [''] * n
        for i, idx in enumerate(indices):
            res[idx] = s[i]
        return ''.join(res)
```

### 思路 1：复杂度分析

- **时间复杂度**：$O(n)$。
- **空间复杂度**：$O(n)$。
