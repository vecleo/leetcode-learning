# 167. 两数之和 II - 输入有序数组

> 难度：中等 ｜ 专题：数组 ｜ 套路：**相向双指针**
> 链接：https://leetcode.cn/problems/two-sum-ii-input-array-is-sorted/

## 一句话题意
在一个已经从小到大排好序的数组里找两个不同位置的数，使和等于 target，返回它们的下标（下标从 1 开始），要求只用常数额外空间。

## 看到什么条件，想到这个套路
- **“已按非递减顺序排列”** → 有序是双指针的前提：左边最小、右边最大，可以根据“和偏大还是偏小”决定移动哪一端。
- **“两个数之和等于 target”** → 两个数从两端向中间夹：和大了就让右边变小，和小了就让左边变大。
- **“必须只使用常数级的额外空间”** → 排除了第 1 题的哈希表做法（O(n) 空间），提示用双指针。
- **“下标从 1 开始”** → 返回时要 `+1`，这是本题专属的小坑。
- **通用识别口诀**：“有序数组 + 找一对满足和/差条件的元素” → 相向双指针，一头一尾往中间收。

## 为什么用这个套路
- 暴力做法：双重循环枚举所有 (i, j)，O(n²)。慢在：没有利用“有序”这个信息，很多明显不可能的组合也被检查了。
- 哈希表做法（你的 `Solution1`）：O(n) 时间，但 O(n) 空间，不满足题目“常数空间”的要求。
- 相向双指针（你的最终 `Solution`）：每次比较都能**排除一整行或一整列**的候选对：
  - 若 `numbers[left] + numbers[right] > target`，那么 right 和任何 ≥ left 的元素相加都会更大，right 可以直接丢掉。
  - 若和 < target，那么 left 和任何 ≤ right 的元素相加都会更小，left 可以直接丢掉。
  每一步至少排除一个元素，最多走 n 步，时间 O(n)，空间 O(1)。

## 套路原理
- 核心思想：用 left、right 两个指针分别指向“当前候选区间”的最小和最大元素，根据和与 target 的大小关系，每次把其中一个指针向中间移动一格，从而缩小搜索区间。
- 关键定义：
  - 候选区间 `[left, right]`（闭区间）：答案只可能在这里面。
  - 不变量：如果答案是 `(i, j)`，那么始终有 `left <= i` 且 `j <= right`，也就是答案永远不会被移出区间。
  - 循环条件：`left < right`（两个指针重合就只剩一个元素，不能用两次）。
- 手推示例 `numbers = [2,7,11,15], target = 18`（换一个需要多走几步的例子）：

| 步骤 | left | right | numbers[left] + numbers[right] | 比较 | 动作 |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 3 | 2 + 15 = 17 | < 18 | left += 1 |
| 2 | 1 | 3 | 7 + 15 = 22 | > 18 | right -= 1 |
| 3 | 1 | 2 | 7 + 11 = 18 | = 18 | 返回 [2, 3] |

## 代码模板

### 通用模板（Python）
```python
def two_pointers(nums, target):
    # 前提：nums 有序（升序）
    left, right = 0, len(nums) - 1
    while left < right:               # 两指针重合就停（不能用同一个元素两次）
        s = nums[left] + nums[right]
        if s == target:
            return [left, right]
        elif s < target:              # 和太小 -> 只能让小的那端变大
            left += 1
        else:                         # 和太大 -> 只能让大的那端变小
            right -= 1
    return []
```

### 本题解法（Python）
```python
from typing import List


class Solution:
    def twoSum(self, numbers: List[int], target: int) -> List[int]:
        left = 0
        right = len(numbers) - 1
        while left < right:
            my_sum = numbers[left] + numbers[right]
            if my_sum == target:
                # 题目下标从 1 开始
                return [left + 1, right + 1]
            elif my_sum > target:
                right -= 1   # 和偏大，右端往左收
            else:
                left += 1    # 和偏小，左端往右收
        return []
```

### 本题解法（Java）
```java
class Solution {
    public int[] twoSum(int[] numbers, int target) {
        int left = 0;
        int right = numbers.length - 1;
        while (left < right) {
            int sum = numbers[left] + numbers[right];
            if (sum == target) {
                // 下标从 1 开始
                return new int[]{left + 1, right + 1};
            } else if (sum > target) {
                right--;   // 和偏大
            } else {
                left++;    // 和偏小
            }
        }
        return new int[]{-1, -1};
    }
}
```

## 边界条件与易错点
- [ ] **返回下标要 +1**：题目是 1-indexed，忘了 +1 会全错。
- [ ] 循环条件用 `left < right`，不要用 `left <= right`（会让同一个元素用两次）。你的原写法 `while not left == right` 在本题等价，但 `left < right` 更不容易写出死循环。
- [ ] 负数：示例 3 `[-1,0], target=-1`，双指针只依赖“有序”，不依赖正负，第一步就命中。
- [ ] 有重复值（如 `[1,2,2,4], target=4`）：双指针会在 `left=1, right=2` 时命中，两个 2 是不同位置，合法。
- [ ] 题目保证有解，但循环后仍要写一个 return，避免函数隐式返回 None / Java 编译报错。
- **Java 专属的坑**：数组字面量返回要写 `new int[]{a, b}`，不能像 Python 一样直接写 `[a, b]` 或 `{a, b}`。
- **Java 专属的坑**：本题 `numbers[i]` 在 ±1000，和不会溢出；但如果遇到 `nums[i]` 接近 2^31 的题，`numbers[left] + numbers[right]` 可能溢出，要先转 `long` 再加。

## 复杂度
- 时间：O(n)，每一步 left 右移或 right 左移，两者合计最多移动 n 次。
- 空间：O(1)，只用了两个指针变量。

## 同类题
- 仓库里同属“双指针”的题：[26. 删除有序数组中的重复项](LC26_%E5%88%A0%E9%99%A4%E6%9C%89%E5%BA%8F%E6%95%B0%E7%BB%84%E4%B8%AD%E7%9A%84%E9%87%8D%E5%A4%8D%E9%A1%B9.md)（快慢指针）、[209. 长度最小的子数组](LC209_%E9%95%BF%E5%BA%A6%E6%9C%80%E5%B0%8F%E7%9A%84%E5%AD%90%E6%95%B0%E7%BB%84.md)（滑动窗口，同向双指针）。
- 对比：[1. 两数之和](LC1_%E4%B8%A4%E6%95%B0%E4%B9%8B%E5%92%8C.md)：数组无序时用哈希表（边查边存）。
- 力扣经典同类题：15. 三数之和、11. 盛最多水的容器、977. 有序数组的平方。
