# 518. 零钱兑换 II

> 难度：中等 ｜ 专题：动态规划 ｜ 套路：**完全背包（求组合数）**
> 链接：https://leetcode.cn/problems/coin-change-ii/

## 一句话题意
每种面额的硬币无限多，问凑出 `amount` 有多少种**组合**（`1+2` 和 `2+1` 算同一种）。

## 看到什么条件，想到这个套路
- **“每一种面额的硬币有无限个”** → 物品可以重复选 → 完全背包。
- **“硬币组合数”** + 示例里 `5=2+2+1` 只出现一次 → 不计顺序，是**组合数**。循环顺序：**外层物品、内层容量正序**（与 377 相反）。
- **“返回组合数”** → 计数 DP，转移用加法，`dp[0] = 1`。
- **amount ≤ 5000、coins ≤ 300** → O(n·amount) = 1.5×10^6，DP 完全够用；回溯列举会超时。
- **通用识别口诀**：完全背包计数，先分清组合还是排列——组合外物品内容量，排列外容量内物品。

## 为什么用这个套路
- 暴力：回溯枚举每种硬币用几枚，指数级；如果每一步任选硬币还会把 `1+2`、`2+1` 重复计数。
- 按“前 i 种硬币”划分，每种硬币只在固定的一层考虑，天然不会产生不同顺序；状态 `(i, rest)` 共 `n × (amount+1)` 个，总 O(n·amount)。
- 你的解法是记忆化 `f(i, rest)`（选：仍停在 i；不选：退到 i-1），下面的 dp 数组版是它的直接翻译，并给出一维写法。

## 套路原理
- 核心思想：对第 i 种硬币，**不选**→ 前 i-1 种凑 rest；**选一枚**→ 前 i 种（还能再选它）凑 `rest - coin`。两者相加。
- 状态定义：`dp[i][rest]` = 用前 i 种硬币凑出 rest 的组合数。
- 转移方程：`dp[i][rest] = dp[i-1][rest] + (dp[i][rest-coin] if rest >= coin else 0)`。
- 初始值：`dp[i][0] = 1`（凑 0 元只有“什么都不拿”一种）；`dp[0][rest>0] = 0`。
- 遍历顺序：i 从 1 到 n，rest 从小到大（要用本行左边的值）。
- 一维：`dp[rest] += dp[rest - coin]`，外层 coin、内层 rest **正序**。

**0-1 背包 vs 完全背包（一维写法只差内层方向）**

| | 二维“选”时看哪一行 | 一维内层容量方向 | 仓库例题 |
| --- | --- | --- | --- |
| 0-1 背包 | `dp[i-1][c-w]`（上一行） | 倒序：`range(cap, w-1, -1)` | 416、AcWing 2 |
| 完全背包 | `dp[i][c-w]`（本行） | 正序：`range(w, cap+1)` | 322、518、AcWing 3 |

**518 vs 377（计数时的内外层顺序）**：本题外物品内容量 → 组合数；377 外容量内物品 → 排列数。`[1,2]` 凑 3：本题 2 种，377 有 3 种。

手推 `amount = 5, coins = [1, 2, 5]`（一维 dp，每行是处理完该硬币后的数组）：

| 处理的硬币 | dp[0] | dp[1] | dp[2] | dp[3] | dp[4] | dp[5] |
| --- | --- | --- | --- | --- | --- | --- |
| 初始 | 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 2 | 1 | 1 | 2 | 2 | 3 | 3 |
| 5 | 1 | 1 | 2 | 2 | 3 | 4 |

例如处理硬币 2 时 `dp[4] = 1 + dp[2](新)=2 → 3`，即 {1111, 112, 22}。

## 代码模板

### 通用模板（Python）
```python
def count_combinations(items, cap):
    # dp[c]：恰好凑出 c 的组合数（不计顺序）
    dp = [0] * (cap + 1)
    dp[0] = 1
    for w in items:                  # 外层：物品
        for c in range(w, cap + 1):  # 内层：容量正序（完全背包）
            dp[c] += dp[c - w]
    return dp[cap]
    # 物品只能用一次时改成 range(cap, w - 1, -1)
    # 要排列数时交换内外层（见 377）
```

### 本题解法（Python）
```python
from typing import List


class Solution:
    def change(self, amount: int, coins: List[int]) -> int:
        # dp[rest]：用已处理的硬币凑出 rest 的组合数
        dp = [0] * (amount + 1)
        dp[0] = 1
        for coin in coins:                       # 外层物品 → 组合数
            for rest in range(coin, amount + 1):  # 内层容量正序 → 可重复选
                dp[rest] += dp[rest - coin]
        return dp[amount]
```

### 本题解法（Java）
```java
class Solution {
    public int change(int amount, int[] coins) {
        // dp[rest]：用已处理的硬币凑出 rest 的组合数
        int[] dp = new int[amount + 1];
        dp[0] = 1;
        for (int coin : coins) {                      // 外层物品 → 组合数
            for (int rest = coin; rest <= amount; rest++) { // 内层正序 → 可重复选
                dp[rest] += dp[rest - coin];
            }
        }
        return dp[amount];
    }
}
```

## 边界条件与易错点
- [ ] `amount = 0` 返回 1（空组合），靠 `dp[0] = 1`。
- [ ] 凑不出（示例 2：`[2]` 凑 3）返回 0，不是 -1，注意和 322 区分。
- [ ] 内外层顺序写反会变成排列数：示例 1 会得到 9 而不是 4。
- [ ] 内层从 `coin` 开始，避免 `rest - coin` 为负下标（Python 负下标不会报错，会悄悄取到末尾元素！）。
- [ ] 内层必须正序；倒序就成了每种硬币最多一枚。
- **Java 专属的坑**：方法签名是 `change(int amount, int[] coins)`，amount 在前，和 322 的 `coinChange(int[] coins, int amount)` 参数顺序相反，测试时别传反。
- **Java 专属的坑**：数组下标越界在 Java 里直接抛 `ArrayIndexOutOfBoundsException`，不会像 Python 负下标那样“悄悄成功”——这反而能帮你发现 bug。

## 复杂度
- 时间：O(n · amount)，每种硬币把容量扫一遍。
- 空间：O(amount)，一维 dp（二维/记忆化版本为 O(n · amount)）。

## 同类题
- 仓库里用同一套路的题：
  - [322. 零钱兑换](LC322_%E9%9B%B6%E9%92%B1%E5%85%91%E6%8D%A2.md)（同一模型，求最少枚数）
  - [377. 组合总和 Ⅳ](LC377_%E7%BB%84%E5%90%88%E6%80%BB%E5%92%8C_%E2%85%A3.md)（求排列数，循环顺序相反）
  - [AcWing 3. 完全背包问题](AcWing3_%E5%AE%8C%E5%85%A8%E8%83%8C%E5%8C%85%E9%97%AE%E9%A2%98.md)（完全背包模板）
  - [39. 组合总和](../%E5%9B%9E%E6%BA%AF%E7%AE%97%E6%B3%95/LC39_%E7%BB%84%E5%90%88%E6%80%BB%E5%92%8C.md)（同样“可重复选的组合”，但要列出方案，用回溯）
- 力扣经典同类题：279. 完全平方数、494. 目标和（0-1 背包计数）
