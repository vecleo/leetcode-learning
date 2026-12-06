# 3. 无重复字符的最长子串

> 难度：中等 ｜ 专题：数组 ｜ 套路：**滑动窗口**
> 链接：https://leetcode.cn/problems/longest-substring-without-repeating-characters/

## 一句话题意
给一个字符串，找出其中“没有任何字符重复”的最长**连续**子串，返回它的长度。

## 看到什么条件，想到这个套路
- **“子串”（连续）** → 研究对象是一段连续区间 `s[left..right]`，用左右两个指针框住。注意题目特别强调 “pwke” 是子序列不是子串。
- **“不含有重复字符”** → 窗口需要一个“合法性”条件，且具有单调性：一个窗口合法，那么它的任何子窗口也合法；一个窗口不合法，再往右扩也不会变合法。这正是滑动窗口能用的前提。
- **“最长”** → 典型的“窗口合法时尽量右扩、不合法时收缩左边”，在合法时更新最大值。
- **需要快速判断“某字符是否已在窗口里”** → 用一个 set（或数组/哈希表）维护窗口内的字符。
- **通用识别口诀**：“最长/最短 + 连续子串/子数组 + 窗口内满足某种约束（无重复、和不超过、最多 k 个不同……）” → 滑动窗口 + 哈希集合/计数。

## 为什么用这个套路
- 暴力做法：枚举所有起点 i 和终点 j，检查 `s[i..j]` 是否无重复，O(n²) 个子串 × O(n) 检查 = O(n³)；即便边扩边用 set 检查，也是 O(n²)。慢在：起点从 i 换到 i+1 时，又从头重新构建窗口，之前已经知道“`s[i+1..j]` 无重复”这个信息被丢掉了。
- 滑动窗口：left、right 都只往右走，窗口内字符用 set 维护，每个字符最多进一次、出一次，O(n)。

## 套路原理
- 核心思想：窗口 `s[left..right-1]` 始终是“无重复”的。尝试把 `s[right]` 放进来：如果它不在窗口里，就放进来并更新答案；如果已经在窗口里，就把左端字符一个个移出去，直到重复的那个字符被移走。
- 关键定义（按你的写法）：
  - 窗口：左闭右开 `[left, right)`，`my_set` 恰好是窗口里的字符集合。
  - 不变量：`my_set` 中没有重复字符，且 `len(my_set) == right - left`。
  - 答案：每次成功加入一个字符后，用 `len(my_set)` 更新 `max_len`。
- 手推示例 `s = "pwwkew"`：

| 步骤 | left | right | s[right] | 在 set 中? | 动作 | set（操作后） | max_len |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | p | 否 | 加入，right++ | {p} | 1 |
| 2 | 0 | 1 | w | 否 | 加入，right++ | {p,w} | 2 |
| 3 | 0 | 2 | w | 是 | 移出 s[0]=p，left++ | {w} | 2 |
| 4 | 1 | 2 | w | 是 | 移出 s[1]=w，left++ | {} | 2 |
| 5 | 2 | 2 | w | 否 | 加入，right++ | {w} | 2 |
| 6 | 2 | 3 | k | 否 | 加入，right++ | {w,k} | 2 |
| 7 | 2 | 4 | e | 否 | 加入，right++ | {w,k,e} | 3 |
| 8 | 2 | 5 | w | 是 | 移出 s[2]=w，left++；之后再加入 w | {k,e,w} | 3 |

返回 3。

## 代码模板

### 通用模板（Python）
```python
def sliding_window_max(s):
    window = set()                 # 窗口内的状态（这里是字符集合）
    left = 0
    best = 0
    for right in range(len(s)):
        # 1. 新元素进来之前，若会破坏约束，就不断收缩左端
        while s[right] in window:
            window.remove(s[left])
            left += 1
        # 2. 新元素进窗口
        window.add(s[right])
        # 3. 此时窗口一定合法，更新答案
        best = max(best, right - left + 1)
    return best
```

### 本题解法（Python）
```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        left = 0
        right = 0
        my_set = set()   # 窗口 [left, right) 里的字符
        max_len = 0
        while right < len(s):
            if s[right] in my_set:
                # 有重复：左端字符出窗口，right 不动，下一轮再试
                my_set.remove(s[left])
                left += 1
            else:
                # 无重复：右端字符进窗口，更新答案
                my_set.add(s[right])
                max_len = max(max_len, len(my_set))
                right += 1
        return max_len
```

### 本题解法（Java）
```java
import java.util.HashSet;
import java.util.Set;

class Solution {
    public int lengthOfLongestSubstring(String s) {
        // 窗口 [left, right) 里的字符
        Set<Character> window = new HashSet<>();
        int left = 0, right = 0, maxLen = 0;
        while (right < s.length()) {
            char c = s.charAt(right);   // Java 字符串不能用 s[right]
            if (window.contains(c)) {
                // 有重复：左端字符出窗口
                window.remove(s.charAt(left));
                left++;
            } else {
                // 无重复：右端字符进窗口
                window.add(c);
                maxLen = Math.max(maxLen, window.size());
                right++;
            }
        }
        return maxLen;
    }
}
```

## 边界条件与易错点
- [ ] **空字符串**：题目允许 `s.length == 0`，循环一次都不执行，返回 0。
- [ ] 全相同 `"bbbbb"`：窗口最多只有 1 个字符，答案 1。
- [ ] 有重复时 **right 不能前进**：要先把左边的字符移走，直到重复字符被移出，再在下一轮把 `s[right]` 加进来。如果 right 也前进了，会漏掉这个字符。
- [ ] 字符集不只是小写字母（题目说有字母、数字、符号和空格），所以用 set / 哈希表；若想用数组计数，要开 128 大小（ASCII），而不是 26。
- [ ] 进阶优化：用哈希表记录“每个字符最后出现的下标”，遇到重复时 left 直接跳到 `max(left, last[c] + 1)`，不用一个个移；注意要取 max，防止 left 往回跳。
- **Java 专属的坑**：Java 的 String 不能用下标 `s[i]`，要用 `s.charAt(i)`；集合里只能放包装类型，所以是 `Set<Character>` 而不是 `Set<char>`（自动装箱帮你转换）。
- **Java 专属的坑**：`s.length()` 是方法要带括号，数组的 `arr.length` 是属性不带括号，这两个很容易混。

## 复杂度
- 时间：O(n)，每个字符最多被加入 set 一次、移出一次，循环总次数不超过 2n。
- 空间：O(Σ)，Σ 是字符集大小（最多 128 个 ASCII 字符），set 里最多放这么多字符。

## 同类题
- 仓库里用同一套路的题：[209. 长度最小的子数组](LC209_%E9%95%BF%E5%BA%A6%E6%9C%80%E5%B0%8F%E7%9A%84%E5%AD%90%E6%95%B0%E7%BB%84.md)（滑动窗口求最短）。
- 相关：[49. 字母异位词分组](../%E5%93%88%E5%B8%8C%E8%A1%A8/LC49_%E5%AD%97%E6%AF%8D%E5%BC%82%E4%BD%8D%E8%AF%8D%E5%88%86%E7%BB%84.md)（哈希表的基本用法）。
- 力扣经典同类题：438. 找到字符串中所有字母异位词、76. 最小覆盖子串、904. 水果成篮。
