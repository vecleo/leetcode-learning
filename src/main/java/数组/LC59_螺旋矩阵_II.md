# 59. 螺旋矩阵 II

> 难度：中等 ｜ 专题：数组 ｜ 套路：**模拟（边界收缩）**
> 链接：https://leetcode.cn/problems/spiral-matrix-ii/

## 一句话题意
给一个正整数 n，造一个 n×n 的矩阵，从左上角开始按顺时针一圈一圈往里填 1 到 n²。

## 看到什么条件，想到这个套路
- **“按顺时针顺序螺旋排列”** → 填数的路线是固定的（右 → 下 → 左 → 上，循环），没有需要“优化”的计算，核心是把路线**模拟**对。
- **“一圈一圈往里”** → 每走完一条边，这条边就“用完了”，对应的边界向内收缩一格：上边走完 top+1，右边走完 right-1，下边走完 bottom-1，左边走完 left-1。
- **“包含 1 到 n² 所有元素”** → 循环结束条件就是“填满 n² 个数”，用计数器 `count <= n*n` 控制最直观。
- **n 最大 20** → 规模很小，O(n²) 填满矩阵即可，重点是正确性。
- **通用识别口诀**：“矩阵按螺旋/蛇形/对角线顺序遍历或填充” → 模拟，用四个边界 top/bottom/left/right，走完一条边就收缩一条边。

## 为什么用这个套路
- 本题必须把 n² 个格子都填上，O(n²) 已经是下限，没有“暴力 vs 优化”之分，难点在于**写对**。
- 你的 `Solution1`（按圈数 `start_index` 循环、每条边左闭右开、奇数 n 单独补中心）也能做，但要自己算每条边的起止下标，还要特判 n 为奇数的中心格，容易出错。
- 你的最终 `Solution`（边界收缩，“撞南墙法”）：每条边都走完整的闭区间 `[left, right]` 或 `[top, bottom]`，走完立刻收缩，四个边界自动告诉你下一条边从哪开始，不需要特判中心点。

## 套路原理
- 核心思想：维护当前还没填的“外圈”的四条边界。每一轮依次：
  1. 从左到右填上边 `top` 行的 `[left, right]`，然后 `top += 1`；
  2. 从上到下填右边 `right` 列的 `[top, bottom]`，然后 `right -= 1`；
  3. 从右到左填下边 `bottom` 行的 `[right, left]`，然后 `bottom -= 1`；
  4. 从下到上填左边 `left` 列的 `[bottom, top]`，然后 `left += 1`。
- 关键定义：
  - 未填区域：行 `[top, bottom]`、列 `[left, right]`，都是闭区间。
  - `count`：下一个要填的数，从 1 开始。
  - 循环条件：`count <= n * n`。
  - 不变量：每次收缩后，矩形 `[top..bottom] × [left..right]` 之外的格子都已经填好。
- 对于正方形，当区域收缩成空时，`range` 会自然变成空区间，多余的边不会乱填（见下表 n=3 的第二轮）。
- 手推示例 `n = 3`：

| 轮次 | 方向 | 填的格子 | 填入的数 | 填完后边界变化 |
| --- | --- | --- | --- | --- |
| 1 | 向右 | (0,0)(0,1)(0,2) | 1,2,3 | top: 0→1 |
| 1 | 向下 | (1,2)(2,2) | 4,5 | right: 2→1 |
| 1 | 向左 | (2,1)(2,0) | 6,7 | bottom: 2→1 |
| 1 | 向上 | (1,0) | 8 | left: 0→1 |
| 2 | 向右 | (1,1) | 9 | top: 1→2 |
| 2 | 下/左/上 | 区间为空，不填 | - | count=10 > 9，结束 |

结果 `[[1,2,3],[8,9,4],[7,6,5]]`。

## 代码模板

### 通用模板（Python）
```python
def spiral_fill(n):
    mat = [[0] * n for _ in range(n)]       # 注意不能写 [[0]*n]*n
    top, bottom, left, right = 0, n - 1, 0, n - 1
    count = 1
    while count <= n * n:
        for j in range(left, right + 1):        # 上边：左 -> 右
            mat[top][j] = count; count += 1
        top += 1
        for i in range(top, bottom + 1):        # 右边：上 -> 下
            mat[i][right] = count; count += 1
        right -= 1
        for j in range(right, left - 1, -1):    # 下边：右 -> 左
            mat[bottom][j] = count; count += 1
        bottom -= 1
        for i in range(bottom, top - 1, -1):    # 左边：下 -> 上
            mat[i][left] = count; count += 1
        left += 1
    return mat
```

### 本题解法（Python）
```python
from typing import List


class Solution:
    def generateMatrix(self, n: int) -> List[List[int]]:
        mat = [[0] * n for _ in range(n)]
        top, bottom = 0, n - 1
        left, right = 0, n - 1
        count = 1
        while count <= n * n:
            # 上边：从左到右，走完上边界下移
            for j in range(left, right + 1):
                mat[top][j] = count
                count += 1
            top += 1
            # 右边：从上到下，走完右边界左移
            for i in range(top, bottom + 1):
                mat[i][right] = count
                count += 1
            right -= 1
            # 下边：从右到左，走完下边界上移
            for j in range(right, left - 1, -1):
                mat[bottom][j] = count
                count += 1
            bottom -= 1
            # 左边：从下到上，走完左边界右移
            for i in range(bottom, top - 1, -1):
                mat[i][left] = count
                count += 1
            left += 1
        return mat
```

### 本题解法（Java）
```java
class Solution {
    public int[][] generateMatrix(int n) {
        int[][] mat = new int[n][n];  // 默认全是 0
        int top = 0, bottom = n - 1, left = 0, right = n - 1;
        int count = 1;
        while (count <= n * n) {
            // 上边：左 -> 右
            for (int j = left; j <= right; j++) mat[top][j] = count++;
            top++;
            // 右边：上 -> 下
            for (int i = top; i <= bottom; i++) mat[i][right] = count++;
            right--;
            // 下边：右 -> 左
            for (int j = right; j >= left; j--) mat[bottom][j] = count++;
            bottom--;
            // 左边：下 -> 上
            for (int i = bottom; i >= top; i--) mat[i][left] = count++;
            left++;
        }
        return mat;
    }
}
```

## 边界条件与易错点
- [ ] **n = 1**：第一条边填 1 后 count=2 > 1，其余三条边区间为空，返回 `[[1]]`。
- [ ] **奇数 n 的中心格**：边界收缩法会在最后一轮“向右”时自然填上中心，不需要像 `Solution1` 那样特判 `n % 2 == 1`。
- [ ] **收缩时机**：每条边填完**立刻**收缩对应边界，下一条边的起点才正确（例如向下那条边从新的 `top` 开始，避免重复填角上的格子）。
- [ ] **反向 range 的终点**：Python `range(right, left - 1, -1)` 的终点是 `left - 1`（不含），才能填到 `left`；写成 `range(right, left, -1)` 会漏一格。
- [ ] Python 建二维数组不能用 `[[0] * n] * n`，那样 n 行是同一个列表的引用，改一行等于改所有行。
- [ ] 本写法依赖“正方形 + 用 count 控制结束”；若改成 54 题的 m×n 长方形，需要在每条边之后检查 `top <= bottom`、`left <= right`，否则会重复遍历。
- **Java 专属的坑**：`new int[n][n]` 每一行都是独立数组且默认值为 0，不存在 Python 的“共享引用”问题；但反向循环要写成 `j >= left`（带等号），和 Python 的 `left - 1` 终点对应。
- **Java 专属的坑**：`mat[top][j] = count++` 是“先用后加”（后置自增），等价于 Python 的两行 `mat[top][j] = count; count += 1`；若写成 `++count` 会从 2 开始填。

## 复杂度
- 时间：O(n²)，每个格子恰好填一次。
- 空间：O(1)，除返回的矩阵外只用了几个边界变量（算上结果为 O(n²)）。

## 同类题
- 仓库里同属“直接模拟”类的题：[2235. 两整数相加](../%E5%85%B6%E4%BB%96/LC2235_%E4%B8%A4%E6%95%B4%E6%95%B0%E7%9B%B8%E5%8A%A0.md)（最简单的模拟）。
- 力扣经典同类题：54. 螺旋矩阵、885. 螺旋矩阵 III、48. 旋转图像。
