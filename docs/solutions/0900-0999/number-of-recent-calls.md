# [0933. 最近的请求次数](https://leetcode.cn/problems/number-of-recent-calls/)

- 标签：设计、队列、数据流
- 难度：简单

## 题目链接

- [0933. 最近的请求次数 - 力扣](https://leetcode.cn/problems/number-of-recent-calls/)

## 题目大意

**要求**：实现一个用来计算特定时间范围内的最近请求的 `RecentCounter` 类：

- `RecentCounter()` 初始化计数器，请求数为 0 。
- `int ping(int t)` 在时间 `t` 时添加一个新请求，其中 `t` 表示以毫秒为单位的某个时间，并返回在 `[t-3000, t]` 内发生的请求数。

## 解题思路

### 思路 1：队列

使用一个队列，用于存储 `[t - 3000, t]` 范围内的请求。

获取请求数时，将队首所有小于 `t - 3000` 时间的请求将其从队列中移除，然后返回队列的长度即可。

### 思路 1：代码

```python
class RecentCounter:

    def __init__(self):
        self.queue = []


    def ping(self, t: int) -> int:
        self.queue.append(t)
        while self.queue[0] < t - 3000:
            self.queue.pop(0)
        return len(self.queue)
```

### 思路 1：复杂度分析

- **时间复杂度**：单次 `ping` 最坏 $O(n)$（`list.pop(0)` 需要移动元素；改用双端队列后均摊 $O(1)$），其中 $n$ 为队列中请求的数量。
- **空间复杂度**：$O(n)$，队列最多保存最近 3000 时间单位内的全部请求。
