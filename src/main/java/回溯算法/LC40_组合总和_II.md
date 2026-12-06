# 40. 组合总和 II

> 难度：中等 ｜ 专题：回溯算法 ｜ 套路：**DFS（回溯）**
> 链接：https://leetcode.cn/problems/combination-sum-ii/

## 一句话题意
候选数里**可能有重复值**，每个位置的数最多用一次，列出所有和为 target 的组合，且结果里不能有重复的组合。

## 看到什么条件，想到这个套路
- **“找出所有组合”** → 列方案，用回溯。
- **“每个数字在每个组合中只能使用一次”** → 选了下标 i 后，下一层从 `i + 1` 开始（start = i + 1）。
- **“candidates 可能有重复值” + “解集不能包含重复的组合”** → 例如两个 1，选第一个 1 和选第二个 1 会得到同样的组合，需要**同层去重**：先排序，同一层里相同的值只试第一个。
- **`candidates[i] ≥ 1`** → 全正数，排序后 `cur_sum + candidates[i] > target` 就可以 `break`。
- **通用识别口诀**：有重复元素 + 结果不能重复 → “排序 + `i > start and nums[i] == nums[i-1]` 跳过”。

## 为什么用这个套路
- 暴力：先回溯出所有组合，再用 set 对排序后的组合去重。重复的子树会被整棵展开，比如 `[1,1,1,1,…]` 会产生大量完全一样的分支，浪费且容易超时。
- 同层去重在**生成时**就剪掉重复分支，每种组合只生成一次；排序后的 `break` 剪枝又避免了无效的大数尝试。

## 套路原理
- 核心思想（**选择 - 递归 - 撤销**）：`dfs(start, cur_sum)` 表示“从下标 start 往后，挑下一个要放进 path 的数”。for 循环枚举 i，`path.append` → `dfs(i + 1, …)` → `path.pop()`。
- **start 参数**：保证只往后选，既防止同一下标被用两次，也防止 `[1,2]`、`[2,1]` 这种顺序不同的重复。
- **去重条件 `i > start and candidates[i] == candidates[i-1]`**：
  - 同一层（同一个 for 循环里）作为“下一个数”，值相同的只需要试一次，后面的会得到完全相同的子树 → 跳过（**树层去重**）。
  - 为什么是 `i > start` 而不是 `i > 0`：`i == start` 时它是这一层的第一个候选，即使和 `i-1` 相等，那个 `i-1` 是**上一层（树枝上）**已经选进 path 的数，允许同时选两个 1，比如 `[1,1,6]`。
- **剪枝**：排序后 `cur_sum + candidates[i] > target` 直接 `break`（后面更大）。

手推 `candidates = [10,1,2,7,6,1,5]` → 排序 `[1,1,2,5,6,7,10]`，target = 8：

| 层（start） | 枚举 i / 值 | 动作 | path |
| --- | --- | --- | --- |
| start=0 | i=0 / 1 | 选 → dfs(1, 1) | [1] |
| start=1 | i=1 / 1 | i == start，不跳过，选 → dfs(2, 2) | [1,1] |
| start=2 | i=2..4 / 2,5,6 | 2+2+… 无解；6 → 和 8 记录；7 超了 break | [1,1,6] |
| start=1 | i=2 / 2 → 继续往后 | 找到 [1,2,5]；i=5 / 7 → [1,7] | [1,…] |
| start=0 | i=1 / 1 | i > start 且等于前一个 → **跳过** | [] |
| start=0 | i=2 / 2 | 选 2 → 找到 [2,6] | [2,6] |

结果 `[[1,1,6],[1,2,5],[1,7],[2,6]]`，没有重复。

## 代码模板

### 通用模板（Python）
```python
def combination_dedup(nums, target):
    nums.sort()                              # 去重和剪枝都依赖排序
    res, path = [], []

    def dfs(start, cur):
        if cur == target:
            res.append(path.copy())
            return
        for i in range(start, len(nums)):
            if cur + nums[i] > target:       # 剪枝：后面只会更大
                break
            if i > start and nums[i] == nums[i - 1]:   # 树层去重
                continue
            path.append(nums[i])             # 选择
            dfs(i + 1, cur + nums[i])        # 递归：每个只能用一次 → i + 1
            path.pop()                       # 撤销

    dfs(0, 0)
    return res
```

### 本题解法（Python）
```python
from typing import List


class Solution:
    def combinationSum2(self, candidates: List[int], target: int) -> List[List[int]]:
        res = []
        path = []
        candidates.sort()

        def dfs(start_index, cur_sum):
            if cur_sum == target:
                res.append(path.copy())
                return
            for i in range(start_index, len(candidates)):
                if cur_sum + candidates[i] > target:      # 剪枝
                    break
                if i > start_index and candidates[i] == candidates[i - 1]:  # 同层去重
                    continue
                path.append(candidates[i])                # 选择
                dfs(i + 1, cur_sum + candidates[i])       # 递归：下标 +1，不能重复用
                path.pop()                                # 撤销

        dfs(0, 0)
        return res
```

### 本题解法（Java）
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

class Solution {
    private List<List<Integer>> res;
    private List<Integer> path;
    private int[] candidates;
    private int target;

    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        Arrays.sort(candidates);
        this.candidates = candidates;
        this.target = target;
        res = new ArrayList<>();
        path = new ArrayList<>();
        dfs(0, 0);
        return res;
    }

    private void dfs(int start, int curSum) {
        if (curSum == target) {
            res.add(new ArrayList<>(path));
            return;
        }
        for (int i = start; i < candidates.length; i++) {
            if (curSum + candidates[i] > target) break;                    // 剪枝
            if (i > start && candidates[i] == candidates[i - 1]) continue;  // 同层去重
            path.add(candidates[i]);              // 选择
            dfs(i + 1, curSum + candidates[i]);   // 递归
            path.remove(path.size() - 1);         // 撤销
        }
    }
}
```

## 边界条件与易错点
- [ ] 去重前必须**排序**，否则相同的值不相邻，`candidates[i] == candidates[i-1]` 判断失效。
- [ ] 去重条件写 `i > start`，写成 `i > 0` 会把 `[1,1,6]`、`[1,2,2]`（示例 2）这类含重复值的合法组合也剪掉。
- [ ] 剪枝用 `break` 而不是 `continue`：排序后后面的数更大，一定都超。
- [ ] 去重的 `continue` 要放在 `path.append` 之前，否则 append 了却没 pop。
- [ ] 递归传 `i + 1`（不是 `start + 1`）。
- **Java 专属的坑**：`candidates[i] == candidates[i - 1]` 在 `int[]` 上比较没问题；但如果改用 `List<Integer>` 存，`list.get(i) == list.get(i-1)` 对超过 127 的值会比较引用而出错，要用 `equals`。
- **Java 专属的坑**：`Arrays.sort` 会原地修改传入的数组，和 Python 的 `list.sort()` 一样；需要保留原数组时先 `clone()`。

## 复杂度
- 时间：O(n · 2^n)，最坏每个数选或不选，每个解拷贝 O(n)；排序 O(n log n) 可忽略。
- 空间：O(n)，递归深度和 path 长度（不计结果）。

## 同类题
- 仓库里用同一套路的题：
  - [39. 组合总和](LC39_%E7%BB%84%E5%90%88%E6%80%BB%E5%92%8C.md)（可重复选、无重复元素）
  - [77. 组合](LC77_%E7%BB%84%E5%90%88.md)、[78. 子集](LC78_%E5%AD%90%E9%9B%86.md)、[46. 全排列](LC46_%E5%85%A8%E6%8E%92%E5%88%97.md)
  - [416. 分割等和子集](../%E5%8A%A8%E6%80%81%E8%A7%84%E5%88%92/LC416_%E5%88%86%E5%89%B2%E7%AD%89%E5%92%8C%E5%AD%90%E9%9B%86.md)（每个数用一次凑目标和，只问可行性时用 0-1 背包）
- 力扣经典同类题：90. 子集 II、47. 全排列 II、216. 组合总和 III
