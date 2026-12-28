# [1550. 存在连续三个奇数的数组](https://leetcode.cn/problems/three-consecutive-odds/)

- 标签：数组
- 难度：简单

## 题目链接

- [1550. 存在连续三个奇数的数组 - 力扣](https://leetcode.cn/problems/three-consecutive-odds/)

## 题目大意

**描述**：给定一个整数数组 $arr$。

**要求**：判断数组中是否存在连续三个元素都是奇数。

**说明**：
- $1 \le arr.length \le 1000$。

**示例**：

- 示例 1：

```python
输入：arr = [2,6,4,1]
输出：false
解释：不存在连续三个元素都是奇数的情况。
```

- 示例 2：

```python
输入：arr = [1,2,34,3,4,5,7,23,12]
输出：true
解释：存在连续三个元素都是奇数的情况，即 [5,7,23] 。
```

## 解题思路

### 思路 1：一次遍历

#### 1. 核心思想

维护一个连续奇数计数器 $cnt$。遍历数组，如果是奇数则 $cnt++$，否则重置为 $0$。如果 $cnt == 3$，返回 `True`。

#### 2. 具体步骤

**第 1 步**：$cnt = 0$。

**第 2 步**：遍历每个 $x$：
- 如果 $x \% 2 == 1$：$cnt += 1$，如果 $cnt == 3$，返回 `True`。
- 否则 $cnt = 0$。

**第 3 步**：返回 `False`。

#### 3. 举例说明

以 $arr = [2,6,4,1]$ 为例：

- $2$：偶数，$cnt=0$。
- $6$：偶数，$cnt=0$。
- $4$：偶数，$cnt=0$。
- $1$：奇数，$cnt=1$。

返回 `False`。

以 $arr = [1,2,34,3,4,5,7,23,12]$ 为例：

- $1$：奇数，$cnt=1$。
- $2$：偶数，$cnt=0$。
- $34$：偶数，$cnt=0$。
- $3$：奇数，$cnt=1$。
- $4$：偶数，$cnt=0$。
- $5$：奇数，$cnt=1$。
- $7$：奇数，$cnt=2$。
- $23$：奇数，$cnt=3$。返回 `True`。

### 思路 1：代码

```python
class Solution:
    def threeConsecutiveOdds(self, arr: List[int]) -> bool:
        cnt = 0
        for x in arr:
            if x & 1:
                cnt += 1
                if cnt == 3:
                    return True
            else:
                cnt = 0
        return False
```

### 思路 1：复杂度分析

- **时间复杂度**：$O(n)$。
- **空间复杂度**：$O(1)$。
