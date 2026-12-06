# AcWing 2. 01背包问题

> 难度：简单 ｜ 专题：动态规划 ｜ 套路：**0-1 背包**
> 链接：https://www.acwing.com/problem/content/2/

## 一句话题意
N 件物品各有体积和价值，每件**最多拿一次**，在总体积不超过 V 的前提下让总价值最大。

## 看到什么条件，想到这个套路
- **“每件物品只能使用一次”** → 每个物品只有“选 / 不选”两种决策，是 **0-1 背包**的原型。
- **“总体积不超过背包容量”** → 容量是一个有上限的整数资源，可以当数组下标（V ≤ 1000）。
- **“总价值最大”** → 求最值，转移用 `max`；容量“不超过”而非“恰好”，所以初始全 0 即可。
- **N, V ≤ 1000** → O(N·V) = 10^6，DP 稳过；2^N 枚举不可能。
- **通用识别口诀**：一堆东西、每个只能用一次、有一个容量上限、求最优 → 0-1 背包。

## 为什么用这个套路
- 暴力：每件物品选或不选，2^N 种方案，N = 1000 时完全不可行。
- 两条不同的选择路径只要“考虑到第 i 件、剩余容量相同”，后面的最优解就完全一样——这是重复计算。把它作为状态 `(i, rest)`，共 N×(V+1) 个，每个 O(1)，总 O(N·V)。
- 你的第一版是记忆化递归 `f(i, rest_V)`（AcWing 上递归深度大，还要调 `setrecursionlimit`），最终版是二维 dp 数组，没有栈溢出风险。

## 套路原理
- 核心思想：对第 i 件物品，**不选** → `dp[i-1][c]`；**选** → 价值 `w_i` 加上“前 i-1 件、容量 `c - v_i`”的最优值。选完退到 **i-1**，所以每件只能用一次。
- 状态定义：`dp[i][c]` = 前 i 件物品、容量不超过 c 时的最大价值。
- 转移方程：
  - `c < v_i`：`dp[i][c] = dp[i-1][c]`
  - 否则：`dp[i][c] = max(dp[i-1][c], dp[i-1][c - v_i] + w_i)`
- 初始值：`dp[0][c] = 0`（没物品价值为 0）；`dp[i][0] = 0`。
- 遍历顺序：i 从 1 到 N，c 任意方向（只依赖上一行）。
- **二维 → 一维**：只保留一行 `dp[c]`，**c 从 V 倒序到 v_i**：`dp[c] = max(dp[c], dp[c - v] + w)`。倒序保证读到的 `dp[c - v]` 还是“上一行”的旧值；若正序，`dp[c - v]` 可能已经包含了物品 i，就变成能重复拿的完全背包（见 AcWing 3）。

手推样例：V = 5，物品 (v, w) = (1,2), (2,4), (3,4), (4,5)：

| i（物品） | c=0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 (1,2) | 0 | 2 | 2 | 2 | 2 | 2 |
| 2 (2,4) | 0 | 2 | 4 | 6 | 6 | 6 |
| 3 (3,4) | 0 | 2 | 4 | 6 | 6 | 8 |
| 4 (4,5) | 0 | 2 | 4 | 6 | 6 | 8 |

答案 `dp[4][5] = 8`（物品 2 + 物品 3：体积 5，价值 8）。如 `dp[3][5] = max(dp[2][5]=6, dp[2][2]+4=8) = 8`。

## 代码模板

### 通用模板（Python）
```python
def zero_one_knapsack(vs, ws, V):
    # 一维滚动：dp[c] = 容量不超过 c 的最大价值
    dp = [0] * (V + 1)
    for v, w in zip(vs, ws):           # 外层：物品
        for c in range(V, v - 1, -1):  # 内层：容量倒序 —— 每件只用一次
            dp[c] = max(dp[c], dp[c - v] + w)
    return dp[V]
```

### 本题解法（Python）
```python
# AcWing 需要自己读输入、print 输出
n, V = map(int, input().split())
volume = []
worth = []
for _ in range(n):
    v, w = map(int, input().split())
    volume.append(v)
    worth.append(w)

# dp[i][c]：前 i 件物品、容量 c 时的最大价值
dp = [[0] * (V + 1) for _ in range(n + 1)]
for i in range(1, n + 1):
    v, w = volume[i - 1], worth[i - 1]
    for c in range(1, V + 1):
        if c - v >= 0:
            # 选（看上一行，保证只用一次） vs 不选
            dp[i][c] = max(dp[i - 1][c - v] + w, dp[i - 1][c])
        else:
            dp[i][c] = dp[i - 1][c]

print(dp[n][V])
```

### 本题解法（Java）
```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt(), V = sc.nextInt();
        int[] volume = new int[n + 1], worth = new int[n + 1];   // 下标从 1 开始
        for (int i = 1; i <= n; i++) {
            volume[i] = sc.nextInt();
            worth[i] = sc.nextInt();
        }

        // dp[i][c]：前 i 件物品、容量 c 时的最大价值
        int[][] dp = new int[n + 1][V + 1];
        for (int i = 1; i <= n; i++) {
            for (int c = 0; c <= V; c++) {
                dp[i][c] = dp[i - 1][c];                       // 不选
                if (c >= volume[i]) {                          // 选：看上一行
                    dp[i][c] = Math.max(dp[i][c], dp[i - 1][c - volume[i]] + worth[i]);
                }
            }
        }
        System.out.println(dp[n][V]);
    }
}
```

## 边界条件与易错点
- [ ] 选的时候用 `dp[i-1][c - v]`，写成 `dp[i][c - v]` 就是完全背包，样例会输出 10 而不是 8。
- [ ] 一维写法内层必须**倒序**；正序同样会变成完全背包。
- [ ] Python 版物品下标从 0 存，`volume[i-1]` 对应第 i 件；Java 版从 1 存，注意别混。
- [ ] “不超过 V”和“恰好装满 V”初始化不同：恰好装满时 `dp[0][c>0]` 应为 `-inf`。本题是“不超过”，全 0 即可。
- [ ] 输入行末可能有多余空格：Python 用 `split()`（不带参数）自动处理，Java 的 `Scanner.nextInt()` 也会跳过空白。
- **Java 专属的坑**：AcWing 要求类名必须是 `public class Main`，且不能带 `package` 声明，否则编译失败。
- **Java 专属的坑**：输入量大时 `Scanner` 较慢，可换成 `BufferedReader` + `StringTokenizer`；本题 N ≤ 1000，Scanner 足够。

## 复杂度
- 时间：O(N · V)，二维表每格计算一次。
- 空间：O(N · V)；一维倒序滚动后为 O(V)。

## 同类题
- 仓库里用同一套路的题：
  - [416. 分割等和子集](LC416_%E5%88%86%E5%89%B2%E7%AD%89%E5%92%8C%E5%AD%90%E9%9B%86.md)（0-1 背包可行性版）
  - [AcWing 3. 完全背包问题](AcWing3_%E5%AE%8C%E5%85%A8%E8%83%8C%E5%8C%85%E9%97%AE%E9%A2%98.md)（对照：物品可无限用）
  - [322. 零钱兑换](LC322_%E9%9B%B6%E9%92%B1%E5%85%91%E6%8D%A2.md)、[518. 零钱兑换 II](LC518_%E9%9B%B6%E9%92%B1%E5%85%91%E6%8D%A2_II.md)（完全背包的最值与计数）
- 力扣经典同类题：494. 目标和、1049. 最后一块石头的重量 II、474. 一和零
