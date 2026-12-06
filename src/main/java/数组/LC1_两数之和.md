# 1. 两数之和

> 难度：简单 ｜ 专题：数组 ｜ 套路：**哈希表（边查边存）**
> 链接：https://leetcode.cn/problems/two-sum/

## 一句话题意
在一个整数数组里找两个不同位置的数，使它们的和等于 target，返回这两个下标（保证恰好有一组答案）。

## 看到什么条件，想到这个套路
- **“两个数的和等于 target”** → 固定一个数 x 后，另一个数就确定了：`target - x`。问题变成“某个值之前有没有出现过、在哪个下标”，这正是哈希表 `值 -> 下标` 擅长的 O(1) 查询。
- **“返回下标”且数组无序** → 不能先排序再用双指针（排序会打乱下标），所以用哈希表记住“值在原数组的哪个位置”。
- **“不能使用两次相同的元素”** → 先查后存：查的时候哈希表里只有当前元素**之前**的数，自然不会和自己配对。
- **进阶要求“小于 O(n²)”** → 暗示要用空间换时间，一次遍历 O(n)。
- **通用识别口诀**：“找一对满足 a + b = target（或 a - b = k）的元素” → 遍历 b，查哈希表里有没有 `target - b`，没有就把 b 存进去。

## 为什么用这个套路
- 暴力做法（你的 `Solution1`）：双重循环枚举所有 (i, j)，O(n²)。慢在：对每个 i，都要从头扫一遍后面的元素去找 `target - nums[i]`，这次“查找”是线性的，而且每轮都重复扫描。
- 两遍哈希（你的 `Solution2`）：先把所有数存进哈希表，再遍历查补数，O(n)，但要额外判断 `cache[other] != i` 防止自己和自己配对，且有重复值时后面的下标会覆盖前面的。
- 边查边存（你的最终 `Solution`）：一遍遍历，先查补数是否在“之前见过的数”里，再把当前数存进去。查找降到 O(1)，总复杂度 O(n)，而且天然避免了用同一个元素两次。

## 套路原理
- 核心思想：遍历到 `nums[i]` 时，它的“搭档”只可能在它前面（如果搭档在后面，等遍历到搭档时会反过来找到它）。所以只需要在“前面出现过的数”里查找。
- 关键定义：
  - `cache`：哈希表，`值 -> 该值的下标`，只包含 `nums[0..i-1]`。
  - `other = target - nums[i]`：当前数需要的搭档。
  - 不变量：每一轮开始时，`cache` 恰好装着当前下标之前的所有元素。
- 手推示例 `nums = [3,2,4], target = 6`：

| i | nums[i] | other = 6 - nums[i] | other 在 cache 中? | 操作后 cache |
| --- | --- | --- | --- | --- |
| 0 | 3 | 3 | 否（cache 为空，自己不会配自己） | {3: 0} |
| 1 | 2 | 4 | 否 | {3: 0, 2: 1} |
| 2 | 4 | 2 | 是，下标 1 | 返回 [2, 1] |

题目允许任意顺序返回，`[2,1]` 与 `[1,2]` 等价。

## 代码模板

### 通用模板（Python）
```python
def find_pair(nums, target):
    seen = {}                      # 值 -> 下标，只记录已经遍历过的元素
    for i, x in enumerate(nums):
        need = target - x          # 当前元素需要的搭档
        if need in seen:           # 先查：搭档之前出现过就找到了
            return [seen[need], i]
        seen[x] = i                # 后存：把自己留给后面的元素查
    return []                      # 没找到
```

### 本题解法（Python）
```python
from typing import List


class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        cache = {}  # 值 -> 下标
        for i, item in enumerate(nums):
            other = target - item
            # 先查：搭档是否在前面出现过
            if other in cache:
                return [i, cache[other]]
            # 后存：保证不会和自己配对
            cache[item] = i
        return []
```

### 本题解法（Java）
```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int[] twoSum(int[] nums, int target) {
        // 值 -> 下标
        Map<Integer, Integer> cache = new HashMap<>();
        for (int i = 0; i < nums.length; i++) {
            int other = target - nums[i];
            // 先查
            if (cache.containsKey(other)) {
                return new int[]{i, cache.get(other)};
            }
            // 后存
            cache.put(nums[i], i);
        }
        // 题目保证有解，这里只是为了让编译通过
        return new int[0];
    }
}
```

## 边界条件与易错点
- [ ] **先查后存的顺序不能反**：如果先存再查，`nums = [3,2,4], target = 6` 时 3 会和自己配对，返回 `[0,0]`。
- [ ] 重复值 `nums = [3,3], target = 6`：遍历到第二个 3 时，第一个 3 已经在 cache 里，返回 `[1,0]`，正确。边查边存天然处理了重复值。
- [ ] 负数和 0：`target - x` 对负数同样成立，不需要特判。
- [ ] 返回的是**下标**，不是值；Python 的 `enumerate` 返回 `(下标, 值)`，别写反。
- **Java 专属的坑**：Java 方法必须保证所有路径都有返回值，循环后面要补一个 `return new int[0];`（或抛异常），否则编译报错 “missing return statement”。
- **Java 专属的坑**：`Map<Integer, Integer>` 里存的是包装类型，`cache.get(other)` 返回 `Integer`；若 key 不存在会返回 `null`，自动拆箱成 `int` 时会抛 `NullPointerException`。所以要先 `containsKey` 再 `get`。另外 `target - nums[i]` 最大约 2×10^9，仍在 int 范围内（±2.147×10^9）。

## 复杂度
- 时间：O(n)，每个元素只遍历一次，哈希表查和存都是均摊 O(1)。
- 空间：O(n)，最坏情况下所有元素都存进哈希表。

## 同类题
- 仓库里用同一套路的题：[560. 和为 K 的子数组](LC560_%E5%92%8C%E4%B8%BA_K_%E7%9A%84%E5%AD%90%E6%95%B0%E7%BB%84.md)（前缀和 + 哈希表，也是“先查 pre - k，再存 pre”）、[49. 字母异位词分组](../%E5%93%88%E5%B8%8C%E8%A1%A8/LC49_%E5%AD%97%E6%AF%8D%E5%BC%82%E4%BD%8D%E8%AF%8D%E5%88%86%E7%BB%84.md)（哈希表分组）。
- 对比：[167. 两数之和 II - 输入有序数组](LC167_%E4%B8%A4%E6%95%B0%E4%B9%8B%E5%92%8C_II_%E8%BE%93%E5%85%A5%E6%9C%89%E5%BA%8F%E6%95%B0%E7%BB%84.md)：数组有序时可以改用相向双指针做到 O(1) 空间。
- 力扣经典同类题：454. 四数相加 II、219. 存在重复元素 II、1512. 好数对的数目。
