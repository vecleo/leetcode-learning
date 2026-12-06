# 337. 打家劫舍 III

> 难度：中等 ｜ 专题：动态规划 ｜ 套路：**树形 DP**
> 链接：https://leetcode.cn/problems/house-robber-iii/

## 一句话题意
房子排成一棵二叉树，父子两间不能同时偷，求最多能偷多少钱。

## 看到什么条件，想到这个套路
- **“房屋排列类似于一棵二叉树” + “直接相连的房子不能同时被偷”** → 198 打家劫舍搬到了树上：每个节点“偷 / 不偷”，选了会限制相邻（父子）节点。
- **一个节点能不能偷，只取决于它的孩子偷没偷** → 子树的最优解可以由左右子树的最优解拼出来，适合**后序遍历**（先算孩子，再算自己）。
- **一个数不够描述子树** → 父节点需要知道“孩子被偷时的最大值”和“孩子没被偷时的最大值”，所以每个节点返回一对值 `(skip, steal)`。这是树形 DP 的典型写法。
- **节点数 ≤ 10^4** → 指数级枚举不行，每个节点 O(1) 处理，总 O(n)。
- 通用识别口诀：**“在树上做选择，选择受父子关系约束，求最值” → 树形 DP：后序 DFS，每个节点返回若干个状态值。**

## 为什么用这个套路
- 暴力：每个节点偷或不偷，O(2^n)。
- 你的第一版：`f(node)` 返回子树最大值，偷 node 时要去算孙子 `f(node.left.left)` 等。加 `@cache`（按节点对象缓存）后每个节点算一次，复杂度 O(n)，但要多访问孙子节点、依赖哈希缓存，写起来也啰嗦。
- 最终版（树形 DP）：让每个节点直接返回“偷自己 / 不偷自己”两个值，父节点只需要看孩子，不用看孙子，也不需要缓存。一次后序遍历 **O(n)**。

## 套路原理
- 核心思想：把 198 的“偷 / 不偷”两个状态挂在每个树节点上，信息从叶子往根汇总。
- **状态定义**：`dfs(node)` 返回 `(skip, steal)`：
  - `skip` = 以 node 为根的子树，**不偷 node** 时的最大金额
  - `steal` = 以 node 为根的子树，**偷 node** 时的最大金额
- **转移方程**：
  - `skip = max(left_skip, left_steal) + max(right_skip, right_steal)`：不偷 node，孩子偷不偷都可以，各取较大
  - `steal = node.val + left_skip + right_skip`：偷 node，两个孩子都不能偷
- **初始值**：空节点返回 `(0, 0)`。
- **遍历顺序**：后序遍历（左 → 右 → 根），保证处理 node 时孩子的结果已经算好。
- **返回值**：`max(dfs(root))`，即根偷或不偷取较大。

手推示例 1 `root = [3,2,3,null,3,null,1]`：

```
        3
       / \
      2   3
       \    \
        3    1
```

| 节点（后序处理顺序） | 左孩子 (skip, steal) | 右孩子 (skip, steal) | skip | steal |
|---|---|---|---|---|
| 叶子 3（2 的右孩子） | (0, 0) | (0, 0) | 0 | 3 |
| 节点 2 | (0, 0) | (0, 3) | 0 + 3 = 3 | 2 + 0 + 0 = 2 |
| 叶子 1 | (0, 0) | (0, 0) | 0 | 1 |
| 节点 3（根的右孩子） | (0, 0) | (0, 1) | 0 + 1 = 1 | 3 + 0 + 0 = 3 |
| 根 3 | (3, 2) | (1, 3) | 3 + 3 = 6 | 3 + 3 + 1 = **7** |

`max(6, 7) = 7`，偷根 3 和两个孙子 3、1。

## 代码模板

### 通用模板（Python）
```python
def tree_dp(root):
    def dfs(node):
        if node is None:
            return base_states()               # 空树的各状态值，如 (0, 0)
        left = dfs(node.left)                  # 后序：先拿孩子的结果
        right = dfs(node.right)
        # 用孩子的各个状态，组合出当前节点的各个状态
        state_a = combine_a(node.val, left, right)
        state_b = combine_b(node.val, left, right)
        return (state_a, state_b)
    return pick_answer(dfs(root))
```

### 本题解法（Python）
```python
# LeetCode 已提供 TreeNode 定义：
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def rob(self, root: Optional[TreeNode]) -> int:
        # dfs(node) 返回二元组 (skip, steal)：
        #   skip  = 以 node 为根的子树，不偷 node 时的最大金额
        #   steal = 以 node 为根的子树，  偷 node 时的最大金额
        def dfs(node):
            if node is None:
                return (0, 0)
            left_skip, left_steal = dfs(node.left)    # 后序：先算左右孩子
            right_skip, right_steal = dfs(node.right)
            # 不偷 node：每个孩子偷不偷都行，各取较大
            skip = max(left_skip, left_steal) + max(right_skip, right_steal)
            # 偷 node：两个孩子都不能偷
            steal = node.val + left_skip + right_skip
            return (skip, steal)

        return max(dfs(root))
```

### 本题解法（Java）
```java
/**
 * LeetCode 已提供 TreeNode 定义：
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) { ... }
 * }
 */
class Solution {
    public int rob(TreeNode root) {
        int[] res = dfs(root);
        return Math.max(res[0], res[1]);
    }

    // 返回长度为 2 的数组：[0] = 不偷 node 的最大值，[1] = 偷 node 的最大值
    private int[] dfs(TreeNode node) {
        if (node == null) {
            return new int[]{0, 0};
        }
        int[] left = dfs(node.left);   // 后序遍历：先拿到左右孩子的结果
        int[] right = dfs(node.right);
        int skip = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);
        int steal = node.val + left[0] + right[0];
        return new int[]{skip, steal};
    }
}
```

## 边界条件与易错点
- [ ] 只有一个节点：两个孩子都返回 (0, 0)，结果 `max(0, val) = val`。
- [ ] “不偷 node”时孩子**不是必须偷**：要写 `max(left_skip, left_steal)`，写成 `left_steal` 会错过“隔两层再偷”的情况（示例 2 `[3,4,5,1,3,null,1]` 答案 9 就是只偷第二层 4 + 5）。
- [ ] “偷 node”时只能加孩子的 `skip`，不能加孩子的 `max`。
- [ ] 空节点返回 `(0, 0)`，不要返回单个 0，否则解包 `left_skip, left_steal = ...` 会报错。
- [ ] 不要按层（BFS）隔层求和：相邻层不能同时偷，但同一层左右子树可以各自做不同选择，按层算会漏解。
- **Java 坑**：Java 方法不能直接返回元组，用 `int[]{skip, steal}` 返回两个值；记清楚下标含义（这里 `[0]` 是不偷、`[1]` 是偷）。
- **Java 坑**：判断空节点用 `node == null`；`TreeNode` 是 LeetCode 提供的类，提交时不要再定义一遍（本地测试时才需要自己写）。

## 复杂度
- 时间：O(n)，每个节点访问一次，O(1) 合并。
- 空间：O(h)，递归栈深度等于树高，最坏（链状树）O(n)。

## 同类题
- 仓库里同一套路 / 相关：
  - [198. 打家劫舍](LC198_%E6%89%93%E5%AE%B6%E5%8A%AB%E8%88%8D.md)（同一个“偷 / 不偷”转移，在数组上）
  - [122. 买卖股票的最佳时机 II](LC122_%E4%B9%B0%E5%8D%96%E8%82%A1%E7%A5%A8%E7%9A%84%E6%9C%80%E4%BD%B3%E6%97%B6%E6%9C%BA_II.md)（每一步维护两个状态，思路相通）
  - [104. 二叉树的最大深度](../%E4%BA%8C%E5%8F%89%E6%A0%91/LC104_%E4%BA%8C%E5%8F%89%E6%A0%91%E7%9A%84%E6%9C%80%E5%A4%A7%E6%B7%B1%E5%BA%A6.md)、[236. 二叉树的最近公共祖先](../%E4%BA%8C%E5%8F%89%E6%A0%91/LC236_%E4%BA%8C%E5%8F%89%E6%A0%91%E7%9A%84%E6%9C%80%E8%BF%91%E5%85%AC%E5%85%B1%E7%A5%96%E5%85%88.md)（同样是“后序遍历、子树向上返回信息”）
- 力扣经典：968. 监控二叉树、124. 二叉树中的最大路径和、543. 二叉树的直径
