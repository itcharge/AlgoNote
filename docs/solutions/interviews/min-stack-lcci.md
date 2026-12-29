# [面试题 03.02. 栈的最小值](https://leetcode.cn/problems/min-stack-lcci/)

- 标签：栈、设计
- 难度：简单

## 题目链接

- [面试题 03.02. 栈的最小值 - 力扣](https://leetcode.cn/problems/min-stack-lcci/)

## 题目大意

**描述**：设计一个「栈」，要求实现  `push` ，`pop` ，`top` ，`getMin` 操作，其中 `getMin` 要求能在常数时间内实现。

## 解题思路

### 思路 1：辅助栈

使用一个栈，栈元素中除了保存当前值之外，再保存一个当前最小值。

-  `push` 操作：如果栈不为空，则判断当前值与栈顶元素所保存的最小值，并更新当前最小值，将新元素保存到栈中。
-  `pop`操作：正常出栈
-  `top` 操作：返回栈顶元素保存的值。
-  `getMin` 操作：返回栈顶元素保存的最小值。

### 思路 1：代码

```python
class MinStack:

    def __init__(self):
        """
        initialize your data structure here.
        """
        self.stack = []

    class Node:
        def __init__(self, x):
            self.val = x
            self.min = x

    def push(self, x: int) -> None:
        node = self.Node(x)
        if len(self.stack) == 0:
            self.stack.append(node)
        else:
            topNode = self.stack[-1]
            if node.min > topNode.min:
                node.min = topNode.min

            self.stack.append(node)

    def pop(self) -> None:
        self.stack.pop()

    def top(self) -> int:
        return self.stack[-1].val

    def getMin(self) -> int:
        return self.stack[-1].min
```

### 思路 1：复杂度分析

- **时间复杂度**：`push`、`pop`、`top`、`getMin` 均为 $O(1)$。
- **空间复杂度**：$O(n)$，栈中保存 $n$ 个节点，每个节点额外记录当前最小值。
