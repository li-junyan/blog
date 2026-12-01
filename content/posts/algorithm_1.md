---
title: "算法【1】——五大经典算法"
date: 2018-01-17
tags: ["算法"]
---

# 动态规划法（Dynamic Programming，DP）
**动态规划（Dynamic Programming，DP）：** 是一种解决优化问题的算法设计方法。它通过将一个复杂的问题分解为较小的子问题来解决，并保存这些子问题的解以避免重复计算。动态规划特别适用于具有重叠子问题和最优子结构性质的问题。

**个人理解：** 特点是保存中间变量减少重复计算

**适用场景：** 斐波那契数列、公共最长子序列 

**举例：** 斐波那契数列非递归实现

```python
def fib(n):
    dp = [0] * (n + 1)
    dp[0], dp[1] = 0, 1
    for i in range(2, n + 1):
        dp[i] = dp[i-1] + dp[i-2]
    return dp[n]
```

# 贪心算法（Greedy Algorithm）

**贪心算法（Greedy Algorithm）：** 是一种逐步构建解决方案的算法设计策略。在每一步，贪心算法总是选择当前看起来最优的解（局部最优解），希望通过这些局部最优的选择能够最终得到全局最优解。贪心算法的效率通常很高，但它并不总能保证找到最优解，除非问题具有“贪心选择性质”。

**个人理解：** 特点是通过局部最优的选择能够达到全局最优解，每一步只注重当下最优解

**适用场景：** 找零问题、活动选择问题

**举例：** 假设你有不同面额的硬币（如 1 元、2 元、5 元），希望用最少数量的硬币来凑成指定的金额。

```python
def coin_change(coins, amount):
    coins.sort(reverse=True)
    count = 0
    for coin in coins:
        count += amount // coin  # 选择当前面额的硬币数
        amount %= coin           # 更新剩余金额
        if amount == 0:
            break
    return count if amount == 0 else -1  # 若无法找零返回 -1

# 硬币面额和目标金额
coins = [1, 2, 5]
amount = 11
result = coin_change(coins, amount)
print(result)  # 输出: 3 （5 + 5 + 1）
```

# 分治法（Divide and Conquer）

**分治法（Divide and Conquer）：**是一种将一个复杂问题分解为若干个更小的相同或类似子问题的算法设计方法，递归地解决这些子问题，然后将它们的解合并，最终得到原问题的解。分治法的核心思想是“分而治之”，即将问题拆解为独立的子问题分别求解，最后再将子问题的解整合起来。该方法特别适用于可以通过分割减少规模、子问题独立的情形。

**个人理解：** 就是问题先分解、再解决、最后合并

**适用场景：** 快排、归并排序

**举例：** 对无序数组排序

```python
def quick_sort(arr):
    if len(arr) <= 1:
        return arr
    
    pivot = arr[len(arr) // 2]  # 选择中间元素作为基准
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]
    
    return quick_sort(left) + middle + quick_sort(right)

arr = [3, 6, 8, 10, 1, 2, 1]
sorted_arr = quick_sort(arr)
print(sorted_arr)  # 输出: [1, 1, 2, 3, 6, 8, 10]
```

# 回溯法（Backtracking）

**回溯法（Backtracking）：** 是一种通过构建解的所有可能路径，逐步尝试找到目标解的算法。它通过递归的方式，逐步扩展解的候选方案，当发现某个候选方案不符合条件时，会“回溯”到上一步，尝试其他方案。回溯法通常用于解决组合问题、排列问题、棋盘问题等，需要构建所有可能解的场景。

**个人理解：** 先按某条路走，不行再回来走。回溯法是一种基于递归的暴力搜索算法，适用于需要搜索所有解的场景。

**适用场景：** 排列、组合、数独

**举例：** 给定一个部分填充的数独网格，找到一个合法的填充方案，使得每一行、每一列和每一个小 3x3 方格都包含数字 1 到 9 且不重复。

```python
def is_valid(board, row, col, num):
    for i in range(9):
        if board[row][i] == num or board[i][col] == num:
            return False
        if board[row//3*3 + i//3][col//3*3 + i%3] == num:
            return False
    return True

def solve_sudoku(board):
    def backtrack():
        for row in range(9):
            for col in range(9):
                if board[row][col] == '.':
                    for num in '123456789':
                        if is_valid(board, row, col, num):
                            board[row][col] = num
                            if backtrack():
                                return True
                            board[row][col] = '.'  # 撤销选择，回溯
                    return False
        return True
    
    backtrack()

# 数独的初始状态（'.' 表示空格）
board = [
    ["5","3",".",".","7",".",".",".","."],
    ["6",".",".","1","9","5",".",".","."],
    [".","9","8",".",".",".",".","6","."],
    ["8",".",".",".","6",".",".",".","3"],
    ["4",".",".","8",".","3",".",".","1"],
    ["7",".",".",".","2",".",".",".","6"],
    [".","6",".",".",".",".","2","8","."],
    [".",".",".","4","1","9",".",".","5"],
    [".",".",".",".","8",".",".","7","9"]
]

solve_sudoku(board)
for row in board:
    print(row)
```

# 分支限界法（Branch and Bound）

**分支限界法（Branch and Bound）：** 是一种求解组合优化问题的算法设计方法，适用于寻找最优解或最优解的近似解。它通过构建解空间树，将问题的所有可能解表示为一棵树，然后逐步探索这棵树的各个分支。与回溯法不同的是，分支限界法通过限界函数排除不可能包含最优解的分支，从而减少搜索范围。

**个人理解：** 特点在于分支、限界来排出非最优解，减少搜索范围

**适用场景：** 0-1背包问题、整数规划问题、旅行商问题

**举例：** 给定n个物品，每个物品有一个重量𝑤𝑖和一个价值𝑣𝑖，背包的总承重量为𝑊。求如何选择物品装入背包，使得在不超过背包容量的情况下，背包内物品的总价值最大。

```python
class Item:
    def __init__(self, weight, value):
        self.weight = weight
        self.value = value

def knapsack_branch_and_bound(items, capacity):
    n = len(items)
    items = sorted(items, key=lambda item: item.value / item.weight, reverse=True)  # 按性价比排序
    
    def bound(level, total_weight, total_value):
        if total_weight >= capacity:
            return 0
        bound_value = total_value
        j = level
        total_weight_bound = total_weight
        while j < n and total_weight_bound + items[j].weight <= capacity:
            total_weight_bound += items[j].weight
            bound_value += items[j].value
            j += 1
        if j < n:
            bound_value += (capacity - total_weight_bound) * items[j].value / items[j].weight
        return bound_value

    def branch_and_bound(level, total_weight, total_value, best_value):
        if total_weight <= capacity and total_value > best_value[0]:
            best_value[0] = total_value
        
        if level == n or total_weight >= capacity:
            return
        
        # 不选择当前物品
        branch_and_bound(level + 1, total_weight, total_value, best_value)
        
        # 选择当前物品
        if total_weight + items[level].weight <= capacity:
            branch_and_bound(level + 1, total_weight + items[level].weight, total_value + items[level].value, best_value)

    best_value = [0]
    branch_and_bound(0, 0, 0, best_value)
    return best_value[0]

items = [Item(2, 40), Item(3.14, 50), Item(1.98, 100), Item(5, 95), Item(3, 30)]
capacity = 10
max_value = knapsack_branch_and_bound(items, capacity)
print("最大价值:", max_value)
```
