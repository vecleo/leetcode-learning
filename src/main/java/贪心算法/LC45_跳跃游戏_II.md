# 45. 跳跃游戏 II

> 难度：中等 ｜ 专题：贪心算法 ｜ 套路：**贪心（按层扩展可达区间）**
> 链接：https://leetcode.cn/problems/jump-game-ii/

## 一句话题意
从下标 0 出发，每个位置写着最多能往后跳几格，求跳到最后一个下标的最少次数（保证一定能到）。

## 看到什么条件，想到这个套路
- **“最少跳跃次数”** → 求最少步数，第一反应是 BFS：跳 0 次能到的位置是第 0 层，跳 1 次能到的是第 1 层……第一次到达终点的层数就是答案。
- **从 i 能跳到的是一段连续区间 `[i+1, i+nums[i]]`** → 每一层能到达的位置也一定是一段连续区间，所以 BFS 不必用队列存每个点，只要记住这一层的 `[start, end]` 即可。
- **只往右跳，且 nums[i] ≥ 0** → 下一层的右边界 = 本层所有位置能跳到的最远处，贪心地取最大值。
- **通用识别口诀**：“最少步数 + 每步覆盖一段连续区间” → BFS 分层，再把队列压缩成区间边界。

## 为什么用这个套路
- **暴力做法 1（DP）**：`dp[i]` = 到达 i 的最少步数，对每个 i 枚举所有能跳到它的 k，O(n²)。
- **暴力做法 2（你的第一版 BFS）**：队列 + visited 数组，从每个位置把它能到的位置逐个入队，最坏 O(n × max(nums[i]))，nums[i] 可达 1000 时有大量重复检查（很多位置被前面多个点反复“看到”）。
- **区间贪心**：每一层只是一段区间，扫描这段区间求出下一层的最远边界，每个下标只被扫描一次，O(n)，空间 O(1)。

## 套路原理
- **核心思想**：把 BFS 的每一层看成一个下标区间 `[start, end]`。第 `count` 层 = 恰好需要 `count` 次跳跃才能到达的位置集合。扫描本层每个位置 i，取 `max(i + nums[i])` 作为下一层的右端，下一层就是 `[end + 1, max_reach]`。
- **关键定义**：
  - `[start, end]`：当前层（跳了 `count` 次后新到达的位置）。
  - `max_reach`：从当前层任意位置出发，再跳一次能到的最远下标。
  - **循环条件**：`end < n - 1`，即终点还不在已覆盖范围内就继续跳。
  - **不变量**：`[0, end]` 内所有位置都能在 `count` 次以内到达。
- 为什么是最少：BFS 按层推进，第一次覆盖到终点的层数就是最小步数；贪心取最远只是把“这一层所有点能到的并集”算出来，并集本身是连续区间。

手推示例：`nums = [2,3,1,1,4]`，n = 5

| 轮次 | 本层 [start, end] | 扫描计算 max_reach | 下一层 [start, end] | count |
| --- | --- | --- | --- | --- |
| 初始 | [0, 0] | - | - | 0 |
| 1 | [0, 0] | 0+2=2 | [1, 2] | 1 |
| 2 | [1, 2] | max(1+3, 2+1)=4 | [3, 4] | 2 |
| 结束 | end=4 ≥ n-1 | - | - | 答案 2 |

## 代码模板

### 通用模板（Python）
```python
def min_steps_interval_bfs(n, reach):
    """
    BFS 分层的区间版：每层是一段连续下标 [start, end]
    reach(i) 返回从 i 一步能到的最远下标
    """
    start, end, steps = 0, 0, 0
    while end < n - 1:                 # 终点还没被覆盖
        farthest = end
        for i in range(start, end + 1):
            farthest = max(farthest, reach(i))
        if farthest == end:            # 无法再扩展：终点不可达
            return -1
        start, end = end + 1, farthest # 进入下一层
        steps += 1
    return steps
```

### 本题解法（Python）
```python
from typing import List


class Solution:
    def jump(self, nums: List[int]) -> int:
        n = len(nums)
        start, end = 0, 0      # 当前层的下标区间
        count = 0              # 已经跳的次数
        while end < n - 1:     # 终点还不在当前覆盖范围内
            max_reach = 0
            for i in range(start, end + 1):          # 扫描本层每个位置
                max_reach = max(max_reach, i + nums[i])
            start = end + 1    # 下一层从本层右边界的下一个位置开始
            end = max_reach    # 到本层能跳到的最远位置
            count += 1
        return count
```

### 本题解法（Java）
```java
class Solution {
    public int jump(int[] nums) {
        int n = nums.length;
        int start = 0, end = 0;   // 当前层的下标区间
        int count = 0;
        while (end < n - 1) {
            int maxReach = 0;
            for (int i = start; i <= end; i++) {
                maxReach = Math.max(maxReach, i + nums[i]);
            }
            start = end + 1;
            end = maxReach;
            count++;
        }
        return count;
    }
}
```

## 边界条件与易错点
- [ ] `n == 1`：起点就是终点，`end = 0 = n - 1`，不进循环，返回 0。
- [ ] 循环条件是 `end < n - 1` 而不是 `end < n`：覆盖到 `n - 1` 就够了，多跳一次会多算 1。
- [ ] 内层循环是 `range(start, end + 1)`，右端点要包含 `end`；Java 对应 `i <= end`。
- [ ] 本题保证能到达终点。如果不保证（如 `[3,2,1,0,4]`），会出现 `max_reach <= end`，区间不再扩展，`while` 死循环；通用写法要加“无法扩展就返回 -1”的判断（见通用模板）。
- [ ] `max_reach` 可能超过 `n - 1`（如示例里 1+3=4 恰好等于，`[5,1,1]` 时会到 5），这没关系，只用于判断是否覆盖终点，不会去访问越界下标，因为下一轮循环已经结束。
- [ ] 另一种常见写法是“单循环 + 在 i == end 时 count += 1”，两者等价；注意那种写法循环要到 `n - 2` 为止，否则在终点处会多跳一次。
- **Java 专属的坑**：`int start = 0, end = 0;` 可以一行声明多个同类型变量，但不能像 Python 那样 `start, end = end + 1, max_reach` 同时赋值，分两行写时要注意顺序：先用旧的 `end` 算 `start`，再更新 `end`。
- **Java 专属的坑**：`i + nums[i]` 最大约 10^4 + 1000，不会溢出；但类似题里如果跳跃长度能到 int 上限，要用 `long` 或先比较再相加。

## 复杂度
- 时间：O(n)，每一层扫描的区间互不重叠，所有下标总共只被扫描一次。
- 空间：O(1)，只用了几个整型变量（你的 BFS 版本需要 O(n) 的队列和 visited）。

## 同类题
- 仓库里用同一套路的题：
  - [55. 跳跃游戏](LC55_%E8%B7%B3%E8%B7%83%E6%B8%B8%E6%88%8F.md)（同样维护“最远可达”，只判断能否到达）
  - [1091. 二进制矩阵中的最短路径](../%E5%9B%BE%E8%AE%BA%E6%90%9C%E7%B4%A2/LC1091_%E4%BA%8C%E8%BF%9B%E5%88%B6%E7%9F%A9%E9%98%B5%E4%B8%AD%E7%9A%84%E6%9C%80%E7%9F%AD%E8%B7%AF%E5%BE%84.md)（BFS 分层求最少步数的原型）
  - [994. 腐烂的橘子](../%E5%9B%BE%E8%AE%BA%E6%90%9C%E7%B4%A2/LC994_%E8%85%90%E7%83%82%E7%9A%84%E6%A9%98%E5%AD%90.md)（同样按层计数）
- 力扣经典同类题：
  - 1306. 跳跃游戏 III
  - 1024. 视频拼接
  - 1326. 灌溉花园的最少水龙头数目
