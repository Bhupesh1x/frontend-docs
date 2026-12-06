# Intersection of Two Linked Lists

## Problem

```
Given the heads of two singly linked-lists headA and headB, return the node 
at which the two lists intersect. If they don't intersect, return null.

Important: Intersection means the same node in memory, not just same value!
```

## Examples

**Example 1:**
```
List A:    4 → 1 ↘
                   8 → 4 → 5
List B: 5 → 6 → 1 ↗

Output: Node with value 8
Why? Both lists share the same nodes from 8 onwards (same memory reference)
```

**Example 2:**
```
List A: 1 → 9 → 1 ↘
                    2 → 4
List B:         3 ↗

Output: Node with value 2
```

**Example 3:**
```
List A: 2 → 6 → 4
List B:     1 → 5

Output: null (no intersection)
```

---

## How I Think About This Problem

The tricky part: **the two lists can have different lengths** before the intersection point.

If I just walk both pointers together, one will reach the end before the other. I need a way to "sync" them up.

### The Clever Trick

When pointer A reaches the end of list A, redirect it to the **head of list B**.
When pointer B reaches the end of list B, redirect it to the **head of list A**.

**Why does this work?**

Let's say:
- List A has `a` nodes before intersection + `c` common nodes
- List B has `b` nodes before intersection + `c` common nodes

After the swap:
- Pointer A travels: `a + c + b` nodes
- Pointer B travels: `b + c + a` nodes

Both travel the **same total distance**! So they'll meet at the intersection point.

If there's no intersection, both will reach `null` at the same time (after traveling `a + c + b + c` nodes... but c = 0, so they both hit null together).

---

## Visual Understanding

```
List A (length = a + c):   [A1] → [A2] → [C1] → [C2] → [C3]
                                          ↑
List B (length = b + c):        [B1] → [B2] ↗

Pointer A path: A1 → A2 → C1 → C2 → C3 → null → B1 → B2 → C1 (meet!)
Pointer B path: B1 → B2 → C1 → C2 → C3 → null → A1 → A2 → C1 (meet!)

Both travel: (a + c) + (b) = (b + c) + (a) = a + b + c steps
```

---

## Code

```js
/**
 * Definition for singly-linked list.
 * function ListNode(val) {
 *     this.val = val;
 *     this.next = null;
 * }
 */

/**
 * @param {ListNode} headA
 * @param {ListNode} headB
 * @return {ListNode}
 */
var getIntersectionNode = function (headA, headB) {
  let pA = headA;
  let pB = headB;

  // Keep moving until both pointers meet (either at intersection or both null)
  while (pA !== pB) {
    // When reaching end of one list, jump to head of other list
    pA = pA === null ? headB : pA.next;
    pB = pB === null ? headA : pB.next;
  }

  // Either intersection node or null (no intersection)
  return pA;
};
```

---

## Dry Run

**List A:** `4 → 1 → 8 → 4 → 5` (nodes before intersection: 2)
**List B:** `5 → 6 → 1 → 8 → 4 → 5` (nodes before intersection: 3)
**Intersection at node with value 8**

| Step | `pA` points to | `pB` points to | Same? | Action |
|------|----------------|----------------|-------|--------|
| Init | 4 | 5 | ❌ | start |
| 1 | 1 | 6 | ❌ | move both |
| 2 | 8 | 1 | ❌ | move both |
| 3 | 4 | 8 | ❌ | move both |
| 4 | 5 | 4 | ❌ | move both |
| 5 | null | 5 | ❌ | move both |
| 6 | **5** (headB) | null | ❌ | pA jumps to headB |
| 7 | 6 | **4** (headA) | ❌ | pB jumps to headA |
| 8 | 1 | 1 | ❌ | move both (different nodes!) |
| 9 | **8** | **8** | ✅ | **Same node!** Return |

**Return:** Node with value 8 ✓

Notice at step 8: both show value "1" but they're different nodes. At step 9, they meet at the actual intersection.

---

**No Intersection Case:** `A: 2 → 6 → 4` and `B: 1 → 5`

| Step | `pA` | `pB` | Same? | Action |
|------|------|------|-------|--------|
| Init | 2 | 1 | ❌ | start |
| 1 | 6 | 5 | ❌ | move |
| 2 | 4 | null | ❌ | move |
| 3 | null | 2 (headA) | ❌ | pB jumps |
| 4 | 1 (headB) | 6 | ❌ | pA jumps |
| 5 | 5 | 4 | ❌ | move |
| 6 | null | null | ✅ | **Both null!** Return |

**Return:** null (no intersection) ✓

---

## Visual Dry Run

![Dry Run](./assets/6-intersection-of-two-linked-list-dry-run.png)

---

## Complexity

| | Value | Why |
|--|-------|-----|
| **Time** | O(m + n) | Each pointer travels at most m + n nodes |
| **Space** | O(1) | Just two pointers, no extra data structures |

---

## Quick Recall Points

1. **Two pointers** - one starts at each head
2. **On reaching null** - jump to the OTHER list's head
3. **Why it works** - both pointers travel same total distance (a + b + c)
4. **Exit condition** - when both pointers are equal (intersection or both null)
5. **Same value ≠ intersection** - must be the same node in memory

---

## Alternative Approaches (For Reference)

### 1. HashSet Approach (O(n) space)
```js
// Store all nodes from list A in a set
// Walk through list B, return first node found in set
```

### 2. Length Difference Approach
```js
// Calculate lengths of both lists
// Move the longer list's pointer ahead by the difference
// Then walk both together until they meet
```

The two-pointer swap technique is the most elegant - same time, constant space.

---

## Common Mistakes to Avoid

- **Comparing values instead of nodes:** `pA.val === pB.val` is wrong. We need `pA === pB` (same reference)
- **Forgetting the null check:** Must handle `pA === null` before accessing `pA.next`
- **Wrong jump target:** When pA reaches null, jump to `headB` (not headA!)
