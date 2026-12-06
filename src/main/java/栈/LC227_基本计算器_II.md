# 227. 基本计算器 II

> 难度：中等 ｜ 专题：栈 ｜ 套路：**栈（表达式求值）**
> 链接：https://leetcode.cn/problems/basic-calculator-ii/

## 一句话题意
给一个只含非负整数、`+ - * /` 和空格的表达式（没有括号），按先乘除后加减的规则算出结果，除法向 0 取整。

## 看到什么条件，想到这个套路
- **“先乘除、后加减”的优先级** → 遇到 `+ -` 时还不能马上算（后面可能跟着 `*`），需要先把数“存起来”，这就是栈的用武之地。
- **没有括号，只有两级优先级** → 不必上完整的双栈（数字栈 + 运算符栈）算法，只需一个数字栈：加减把带符号的数压栈，乘除立刻和栈顶结合。
- **多位数字、中间有空格** → 需要边扫边拼数字 `num = num * 10 + d`，并在“遇到下一个运算符或到达末尾”时结算上一个数。
- **通用识别口诀**：表达式求值、计算器类题目，先想“栈 + 记住上一个运算符”。

## 为什么用这个套路
- **暴力做法**：先扫一遍把所有 `*`、`/` 算掉生成新表达式，再扫一遍算加减；或者每次找到优先级最高的运算符算完再拼回字符串，字符串反复拼接可到 O(n²)。慢在：反复重建字符串、重复扫描。
- **栈**：一次扫描，把“加减”延迟到最后统一求和，“乘除”在遇到时立即和栈顶合并，O(n) 完成。
- 你的 `Solution1` 用 `total_sum + prev_num` 两个变量代替了栈，空间 O(1)，本质是“只保留栈顶”的优化版；最终版用栈，思路更直观，本文以栈为主。

## 套路原理
- **核心思想**：把表达式看成 `±a ±b*c ±d/e ...` 一串“带符号的项”相加。栈里存的是**每一项的值**：遇到 `+` 压 `num`，遇到 `-` 压 `-num`，遇到 `*`/`/` 就弹出栈顶和 `num` 算完再压回去。最后栈里所有数相加就是答案。
- **关键定义**：
  - `num`：正在拼的当前数字。
  - `pre_sign`：**当前数字前面**的那个运算符（初始为 `+`，相当于在表达式前补了个 `+`）。
  - **结算时机**：遇到运算符，或者走到最后一个字符时，用 `pre_sign` 处理 `num`，然后 `pre_sign = 当前字符`，`num = 0`。
- 为什么乘除能立即算：乘除优先级最高且左结合，栈顶正好是它左边那一项，直接合并不会影响正确性。

手推示例：`s = "3+5/2"`

| i | 字符 | num | pre_sign（结算用） | 动作 | 栈 |
| --- | --- | --- | --- | --- | --- |
| 0 | `3` | 3 | `+` | 拼数字 | [] |
| 1 | `+` | 3 → 0 | `+` | 压入 3，pre_sign 改为 `+` | [3] |
| 2 | `5` | 5 | `+` | 拼数字 | [3] |
| 3 | `/` | 5 → 0 | `+` | 压入 5，pre_sign 改为 `/` | [3, 5] |
| 4 | `2` | 2 | `/` | 末尾，弹出 5，5/2=2 压回 | [3, 2] |
| 结束 | | | | 求和 3+2 | 答案 5 |

## 代码模板

### 通用模板（Python）
```python
def evaluate(s):
    """无括号、只有 + - * / 的表达式求值"""
    s = s.replace(" ", "")
    stack, num, pre_sign = [], 0, "+"
    for i, ch in enumerate(s):
        if ch.isdigit():
            num = num * 10 + int(ch)              # 拼多位数
        if not ch.isdigit() or i == len(s) - 1:  # 遇到运算符或到末尾：结算上一个数
            if pre_sign == "+":
                stack.append(num)
            elif pre_sign == "-":
                stack.append(-num)
            elif pre_sign == "*":
                stack.append(stack.pop() * num)
            else:  # "/"
                stack.append(int(stack.pop() / num))  # 向 0 取整
            pre_sign, num = ch, 0
    return sum(stack)
```

### 本题解法（Python）
```python
class Solution:
    def calculate(self, s: str) -> int:
        s = s.replace(" ", "")      # 先去掉所有空格，后面只需处理数字和运算符
        stack = []
        num = 0
        pre_sign = "+"              # 相当于在表达式最前面补一个 '+'
        n = len(s)
        for i in range(n):
            char = s[i]
            if char.isdigit():
                num = num * 10 + int(char)
            # 当前是运算符，或已到最后一个字符：结算 num
            if not char.isdigit() or i == n - 1:
                if pre_sign == "+":
                    stack.append(num)
                elif pre_sign == "-":
                    stack.append(-num)
                elif pre_sign == "*":
                    stack.append(stack.pop() * num)
                elif pre_sign == "/":
                    # 题目要求向 0 取整；Python 的 // 是向下取整，-3 // 2 == -2，不能用
                    stack.append(int(stack.pop() / num))
                pre_sign = char
                num = 0
        return sum(stack)
```

### 本题解法（Java）
```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public int calculate(String s) {
        s = s.replace(" ", "");          // String 不可变，必须重新赋值
        Deque<Integer> stack = new ArrayDeque<>();
        int num = 0;
        char preSign = '+';
        int n = s.length();
        for (int i = 0; i < n; i++) {
            char c = s.charAt(i);
            if (Character.isDigit(c)) {
                num = num * 10 + (c - '0');  // char 减 '0' 得到数字
            }
            if (!Character.isDigit(c) || i == n - 1) {
                switch (preSign) {
                    case '+': stack.push(num); break;
                    case '-': stack.push(-num); break;
                    case '*': stack.push(stack.pop() * num); break;
                    case '/': stack.push(stack.pop() / num); break; // Java 整数除法本身就向 0 取整
                }
                preSign = c;
                num = 0;
            }
        }
        int res = 0;
        while (!stack.isEmpty()) {
            res += stack.pop();
        }
        return res;
    }
}
```

## 边界条件与易错点
- [ ] 最后一个数字：循环里只有“遇到运算符”才结算，最后一个数后面没有运算符，所以必须加 `i == n - 1` 的条件，否则会漏算。
- [ ] 两个 `if` 不能写成 `if / elif`：最后一个字符是数字时，既要拼进 `num`，又要立刻结算。
- [ ] 空格：`" 3/2 "` 前后都有空格。先 `replace` 掉最省心；如果不删空格，结算条件要写成“不是数字且不是空格，或到末尾”，否则空格会被当成运算符。
- [ ] 除法取整方向：虽然输入都是非负整数，但减号会把负数压栈，如 `"1-7/2"` 结算除法时栈顶是 -7，`-7/2` 应为 -3（整体答案 -2）。Python 的 `//` 是向下取整（得 -4），要用 `int(a / b)`；本题数值都在 32 位内，浮点除法再截断不会有精度问题。
- [ ] `pre_sign` 初始值是 `'+'`，不是第一个字符；`num` 每次结算后要清零。
- **Java 专属的坑**：`s.replace(" ", "")` 返回新字符串，写成 `s.replace(" ", "");` 不赋值等于没删。
- **Java 专属的坑**：`c - '0'` 才是数字值，直接写 `num * 10 + c` 会把字符 `'3'` 当成 51 加进去；`switch` 的每个 `case` 别忘了 `break`。

## 复杂度
- 时间：O(n)，每个字符处理一次，每个数最多入栈出栈一次。
- 空间：O(n)，栈里最多存约 n/2 个数（全是加减时）。

## 同类题
- 仓库里用同一套路（栈处理表达式/嵌套结构）的题：
  - [394. 字符串解码](LC394_%E5%AD%97%E7%AC%A6%E4%B8%B2%E8%A7%A3%E7%A0%81.md)
  - [20. 有效的括号](LC20_%E6%9C%89%E6%95%88%E7%9A%84%E6%8B%AC%E5%8F%B7.md)
- 力扣经典同类题：
  - 224. 基本计算器（带括号和一元负号）
  - 150. 逆波兰表达式求值
  - 772. 基本计算器 III
