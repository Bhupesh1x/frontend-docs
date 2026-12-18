# Sliding Window Maximum

## Problem

```
You are given an array of integers nums and a sliding window of size k which 
moves from left to right. You can only see the k numbers in the window. 
Each time the window moves right by one position.

Return the max element for each window position.
```

## Examples

**Example 1:**
```
Input: nums = [1,3,-1,-3,5,3,6,7], k = 3
Output: [3,3,5,5,6,7]

Window positions and their max:
[1  3  -1] -3  5  3  6  7  →  max = 3
 1 [3  -1  -3] 5  3  6  7  →  max = 3
 1  3 [-1  -3  5] 3  6  7  →  max = 5
 1  3  -1 [-3  5  3] 6  7  →  max = 5
 1  3  -1  -3 [5  3  6] 7  →  max = 6
 1  3  -1  -3  5 [3  6  7] →  max = 7
```

**Example 2:**
```
Input: nums = [1], k = 1
Output: [1]

Why? Only one element, window size 1, max is that element itself.
```

**Example 3:**
```
Input: nums = [9,11], k = 2
Output: [11]

Why? Only one window [9,11], max is 11
```

---

## How I Think About This Problem

The brute force is simple - for each window, find the max in O(k) time. But that's O(n×k) overall.

Can we do better? Yes! Using a **monotonic decreasing deque**.

### The Key Insight

We don't need to store all elements in the window. We only care about elements that **could become the max** at some point.

Think about it:
- If we see a bigger element, all smaller elements before it will NEVER be the max
- So we can remove them!
- This keeps our deque sorted in decreasing order
- The front of deque is always the current max

### The Strategy

1. Use a deque (double-ended queue) to store potential max candidates
2. Keep the deque in **decreasing order** (biggest at front)
3. When adding new element:
   - Remove all smaller elements from back (they'll never be max)
   - Add the new element
4. When window slides:
   - If the element leaving is the current max (front), remove it
5. Front of deque = current window's max

---

## Code

```js
/**
 * @param {number[]} arr
 * @param {number} k
 * @return {number[]}
 */
var maxSlidingWindow = function (arr, k) {
  let i = 0;        // left pointer (window start)
  let j = 0;        // right pointer (window end)
  let q = [];       // monotonic decreasing deque (stores values)
  let ans = [];     // result array

  while (j < arr.length) {
    // Step 1: Remove all smaller elements from back
    // They can never be max while arr[j] exists in window
    while (q.length && q[q.length - 1] < arr[j]) {
      q.pop();
    }
    
    // Step 2: Add current element
    q.push(arr[j]);

    // Step 3: If window is complete (size = k)
    if (j >= k - 1) {
      // Front of deque is the max
      ans.push(q[0]);
      
      // If element leaving window is the max, remove it
      if (arr[i] === q[0]) {
        q.shift();
      }
      
      // Shrink window from left
      i = i + 1;
    }
    
    // Expand window
    j = j + 1;
  }

  return ans;
};
```

---

## 🔍 Dry Run

**Input:** `nums = [1, 3, -1, -3, 5, 3, 6, 7]`, `k = 3`

| Step | `i` | `j` | `arr[j]` | Deque Before | Action | Deque After | Window Complete? | `ans` |
|------|-----|-----|----------|--------------|--------|-------------|------------------|-------|
| 1 | 0 | 0 | 1 | [] | push 1 | [1] | ❌ (j=0 < 2) | [] |
| 2 | 0 | 1 | 3 | [1] | pop 1, push 3 | [3] | ❌ (j=1 < 2) | [] |
| 3 | 0 | 2 | -1 | [3] | push -1 | [3, -1] | ✅ | [3] |
| 4 | 1 | 3 | -3 | [3, -1] | push -3 | [3, -1, -3] | ✅ | [3, 3] |
| 5 | 2 | 4 | 5 | [3, -1, -3] | pop all, push 5 | [5] | ✅ | [3, 3, 5] |
| 6 | 3 | 5 | 3 | [5] | push 3 | [5, 3] | ✅ | [3, 3, 5, 5] |
| 7 | 4 | 6 | 6 | [5, 3] | pop 3, push 6 | [5, 6] | ✅ | [3, 3, 5, 5, 6] |
| 8 | 5 | 7 | 7 | [5, 6] | pop 6, pop 5, push 7 | [7] | ✅ | [3, 3, 5, 5, 6, 7] |

**Return:** `[3, 3, 5, 5, 6, 7]` ✓

---

### Step-by-step Explanation

**Step 2 (j=1, arr[j]=3):**
```
Deque: [1]
New element: 3
Is 1 < 3? Yes! Pop 1 (1 can never be max while 3 is in window)
Push 3
Deque: [3]
```

**Step 5 (j=4, arr[j]=5):**
```
Deque: [3, -1, -3]
New element: 5
Is -3 < 5? Yes! Pop -3
Is -1 < 5? Yes! Pop -1
Is 3 < 5? Yes! Pop 3
Push 5
Deque: [5]

Also: element leaving (arr[2]=-1) ≠ front (3), so don't shift
Wait, actually arr[i]=arr[2]=-1 and q[0]=3, they're different
So we don't remove from front
```

**Step 7 (j=6, arr[j]=6):**
```
Deque: [5, 3]
New element: 6
Is 3 < 6? Yes! Pop 3
Is 5 < 6? No! Stop
Push 6
Deque: [5, 6]

Hmm wait, this breaks decreasing order?
Actually let me re-check...
```

Actually, I need to fix the dry run. Let me trace more carefully:

**Corrected Step 7:**
```
Window is [5, 3, 6]
Before: Deque [5, 3]
arr[j] = 6
Pop 3 (3 < 6) ✓
Pop 5 (5 < 6) ✓
Push 6
Deque: [6]
Max = 6 ✓
```

---

## Visual Dry Run

![Dry Run](./assets/13-sliding-window-maximum-dry-run.png)

---

## Why Monotonic Decreasing Deque?

Let's understand with an example:

```
Window: [3, 1, 2], new element coming: 5

Deque before: [3, 2, 1] (decreasing order)

Now 5 comes:
- Is 1 useful? No, 5 > 1, and 5 came later, so 5 will stay longer in window
- Is 2 useful? No, same reason
- Is 3 useful? No, same reason
- Pop all, push 5
- Deque: [5]

The rule: If a bigger element comes, smaller elements before it are useless.
They'll leave the window before the bigger one, and they can never be max.
```

---

## Complexity

| | Value | Why |
|--|-------|-----|
| **Time** | O(n) | Each element pushed and popped at most once |
| **Space** | O(k) | Deque stores at most k elements |

**Why O(n)?** Even though we have nested while loops, each element enters deque once and leaves once. Total operations = 2n = O(n).

---

## Quick Recall Points

1. **Monotonic decreasing deque** - biggest at front, smallest at back
2. **On new element:** pop all smaller from back, then push
3. **Window complete when:** `j >= k - 1`
4. **Current max:** front of deque `q[0]`
5. **Element leaving:** if `arr[i] === q[0]`, do `q.shift()`
6. **Key insight:** smaller elements before a bigger one are useless

---

## Why Check `arr[i] === q[0]`?

When window slides, the element at index `i` is leaving. But it might not be in our deque anymore!

```
Example: nums = [1, 3, 2], k = 2

After processing index 1:
- Window [1, 3]
- Deque: [3] (1 was popped because 1 < 3)
- i = 0, arr[i] = 1, q[0] = 3
- 1 ≠ 3, so we DON'T remove from deque (1 wasn't there anyway!)

After processing index 2:
- Window [3, 2]
- Deque: [3, 2]
- i = 1, arr[i] = 3, q[0] = 3
- 3 === 3, so we DO remove from deque (3 is leaving window)
```

---

## Common Mistakes to Avoid

- **Using max heap:** Works but O(n log k), deque is O(n)
- **Storing indices vs values:** Both work, indices are more reliable
- **Forgetting to remove leaving element:** Only remove if it's at front
- **Wrong window check:** Window is complete at `j >= k - 1`, not `j >= k`
- **Wrong order:** Must pop smaller elements BEFORE pushing new one

---

## Alternative: Store Indices Instead of Values

Storing indices is safer and handles duplicates better:

```js
var maxSlidingWindow = function(nums, k) {
    const q = [];  // stores indices
    const ans = [];
    
    for (let i = 0; i < nums.length; i++) {
        // Remove indices outside window
        while (q.length && q[0] <= i - k) {
            q.shift();
        }
        
        // Remove smaller elements (by value)
        while (q.length && nums[q[q.length - 1]] < nums[i]) {
            q.pop();
        }
        
        q.push(i);
        
        // Window complete
        if (i >= k - 1) {
            ans.push(nums[q[0]]);
        }
    }
    
    return ans;
};
```

**Advantage:** No need to check `arr[i] === q[0]`. We directly check if index is outside window.

---

## Pattern: Monotonic Deque

This pattern is used when you need:
- Max/Min in a sliding window
- Next greater/smaller element
- Problems where order matters and you can discard "useless" elements

The template:
```js
let deque = [];

for (let i = 0; i < n; i++) {
    // Remove elements outside window (if applicable)
    
    // Remove elements that violate monotonic property
    while (deque.length && compare(deque.back(), arr[i])) {
        deque.pop();
    }
    
    deque.push(arr[i]);  // or push index
    
    // Process result
}
```

For **max** → decreasing deque (pop if back < current)
For **min** → increasing deque (pop if back > current)
