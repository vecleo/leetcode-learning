# 142. 环形链表 II

> 难度：中等 ｜ 专题：链表 ｜ 套路：**快慢指针**
> 链接：https://leetcode.cn/problems/linked-list-cycle-ii/

## 一句话题意
判断单链表有没有环，有的话返回环的入口节点（尾巴连回去的那个节点），没有返回 null，且不能修改链表。

## 看到什么条件，想到这个套路
- **“链表开始入环的第一个节点”** → 先要判环（快慢指针），再要定位入口，这是 Floyd 判圈算法的第二阶段。
- **“不允许修改链表”** → 不能用“把访问过的节点打标记/改 next”的技巧。
- **进阶：“O(1) 空间”** → 不能用哈希集合记录访问过的节点，只能靠指针之间的数学关系。
- **通用识别口诀**：链表找环入口 = 快慢指针相遇后，一个指针回到头，两个指针同速前进，再次相遇处就是入口。

## 为什么用这个套路
- **暴力做法**：哈希集合，从头遍历，第一个“已经在集合里”的节点就是入口，时间 O(n)，空间 O(n)。不允许额外空间时，只能对每个节点检查它后面是否会绕回自己，O(n²)。
- **快慢指针**：第一阶段相遇证明有环；第二阶段利用“头到入口的距离 = 相遇点到入口的距离 + 若干整圈”，让两个同速指针在入口会合。时间 O(n)，空间 O(1)。

## 套路原理
- **核心思想**：设头到入口距离为 a，入口到相遇点为 b，相遇点再走到入口为 c，环长 L = b + c。
  - 相遇时慢指针走了 `a + b`，快指针走了 `a + b + k·L`（多绕了 k 圈）。
  - 快指针走的路程是慢指针的 2 倍：`2(a + b) = a + b + k·L`，化简得 `a = k·L - b = (k - 1)·L + c`。
  - 含义：从**头**走 a 步到达入口；从**相遇点**走 a 步 = 先走 c 步到入口，再绕 (k-1) 整圈，仍在入口。所以两个指针同速走，必在入口相遇。
- **关键定义**：
  - 第一阶段：`slow` 走 1 步、`fast` 走 2 步，直到 `slow is fast` 或 `fast` 到尾。
  - 第二阶段：`p1 = head`，`p2 = 相遇点`，每次各走 1 步，`p1 is p2` 时即入口。

手推示例：`head = [3,2,0,-4], pos = 1`，节点 A(3)→B(2)→C(0)→D(-4)→B，这里 a=1，L=3

| 阶段 | 轮次 | 指针 1 | 指针 2 | 说明 |
| --- | --- | --- | --- | --- |
| 一 | 初始 | slow=A | fast=A | |
| 一 | 1 | slow=B | fast=C | |
| 一 | 2 | slow=C | fast=B | |
| 一 | 3 | slow=D | fast=D | 相遇于 D（b=2，c=1） |
| 二 | 初始 | p1=A | p2=D | p1 回到头 |
| 二 | 1 | p1=B | p2=B | 相遇于 B → 入口，下标 1 |

验证公式：a = 1，c = 1，k = 1，`a = (k-1)·L + c = 1` 成立。

## 代码模板

### 通用模板（Python）
```python
def find_cycle_entry(head):
    """Floyd 判圈：第一阶段判环，第二阶段找入口"""
    slow = fast = head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
        if slow is fast:                 # 第一阶段：相遇，说明有环
            p1, p2 = head, slow
            while p1 is not p2:          # 第二阶段：同速前进
                p1, p2 = p1.next, p2.next
            return p1                    # 再次相遇处即为入口
    return None                          # 无环
```

### 本题解法（Python）
```python
from typing import Optional

# LeetCode 已提供 ListNode 定义：
# class ListNode:
#     def __init__(self, x):
#         self.val = x
#         self.next = None

class Solution:
    def detectCycle(self, head: Optional[ListNode]) -> Optional[ListNode]:
        slow = head
        fast = head
        while fast is not None and fast.next is not None:
            slow = slow.next
            fast = fast.next.next
            if slow is fast:              # 第一阶段：相遇
                point1 = head             # 一个从头出发
                point2 = slow             # 一个从相遇点出发
                while point1 is not point2:
                    point1 = point1.next  # 都是每次 1 步
                    point2 = point2.next
                return point1             # 相遇处即入环点
        return None                       # 快指针走到尾：无环
```

### 本题解法（Java）
```java
/**
 * LeetCode 已提供 ListNode 定义：
 * class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode(int x) {
 *         val = x;
 *         next = null;
 *     }
 * }
 */
public class Solution {
    public ListNode detectCycle(ListNode head) {
        ListNode slow = head;
        ListNode fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) {               // 第一阶段：相遇
                ListNode p1 = head;
                ListNode p2 = slow;
                while (p1 != p2) {            // 第二阶段：同速前进
                    p1 = p1.next;
                    p2 = p2.next;
                }
                return p1;                    // 入环点
            }
        }
        return null;                          // 无环
    }
}
```

## 边界条件与易错点
- [ ] 空链表、单节点无环：第一阶段循环不执行，返回 None。
- [ ] 单节点自环 `[1], pos = 0`：第 1 轮 slow、fast 都回到该节点相遇；第二阶段 p1 = head = 相遇点，直接返回 head。
- [ ] 入口就是头节点（示例 2 `[1,2], pos = 0`）：相遇点在 head，第二阶段不用走就相遇，返回 head。
- [ ] 第二阶段两个指针都是**每次 1 步**，不要让 fast 继续走 2 步。
- [ ] 两个阶段的快慢指针必须从**同一个起点 head** 出发；如果写成 `fast = head.next`，`2(a+b)` 的等式就不成立，第二阶段找到的不是入口。
- [ ] 返回的是节点本身，不是下标或值。
- **Java 专属的坑**：方法返回类型是 `ListNode`，无环时返回 `null`；不能像 Python 一样返回 `None`，也不能返回 `-1`。
- **Java 专属的坑**：`while (p1 != p2)` 比较引用正是需要的语义，不要改成比较 `p1.val != p2.val`，值相同的不同节点会让循环提前结束。

## 复杂度
- 时间：O(n)，第一阶段同 141 为 O(n)；第二阶段 p1 走 a 步，a ≤ n。
- 空间：O(1)，只用了常数个指针。

## 同类题
- 仓库里用同一套路的题：
  - [141. 环形链表](LC141_%E7%8E%AF%E5%BD%A2%E9%93%BE%E8%A1%A8.md)（只判环，是本题第一阶段）
- 力扣经典同类题：
  - 287. 寻找重复数（数组映射成链表后找入环点，就是本题）
  - 160. 相交链表（同样利用“两指针走过的总路程相等”的技巧）
  - 876. 链表的中间结点
