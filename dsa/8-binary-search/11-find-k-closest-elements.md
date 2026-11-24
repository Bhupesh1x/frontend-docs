## Find K Closest Elements

```md
Given a sorted integer array arr, two integers k and x, return the k closest integers to x in the array. The result should also be sorted in ascending order.

An integer a is closer to x than an integer b if:

- |a - x| < |b - x|, or
- |a - x| == |b - x| and a < b

Examples

Input: arr = [1,2,3,4,5], k = 4, x = 3

Output: [1,2,3,4]

---

Input: arr = [1,1,2,3,4,5], k = 4, x = -1

Output: [1,1,2,3]
```

---

## 💡 Core Idea

The k closest elements are **always consecutive** in a sorted array. They can't be scattered around.

So instead of finding k individual elements, we just find **where the window of k elements should start**.

---

## 🧠 Code

```js
var findClosestElements = function (arr, k, x) {
  let l = 0;
  let r = arr.length - k;

  while (l < r) {
    const m = l + Math.floor((r - l) / 2);
    const leftSub = x - arr[m];
    const rightSub = arr[m + k] - x;

    if (leftSub > rightSub) {
      l = m + 1;
    } else {
      r = m;
    }
  }

  return arr.slice(l, l + k);
};
```

---

## 🔍 Visual Dry Run

![Dry Run Visualization](./assets/find-k-closest-elements-dry-run-1.png)

---

## 🔍 Dry Run Table

**Input:** `arr = [1,2,3,4,5]`, `k = 4`, `x = 3`

| Step | `l` | `r` | `m` | `arr[m]` | `arr[m+k]` | leftSub | rightSub | Compare | Action |
|------|-----|-----|-----|----------|------------|---------|----------|---------|--------|
| Init | 0   | 1   | —   | —        | —          | —       | —        | —       | start  |
| 1    | 0   | 1   | 0   | 1        | 5          | 2       | 2        | 2 > 2? ❌ | r = 0 |
| Done | 0   | 0   | —   | —        | —          | —       | —        | l == r  | exit   |

**Result:** `arr.slice(0, 4)` → **[1,2,3,4]** ✅

---

## ⏱️ Complexity

- **Time:** `O(log(n-k) + k)` — binary search + slicing
- **Space:** `O(k)` — for output array

---

## 🎯 Quick Revision

1. **Search for window start** (0 to n-k), not for x
2. **Compare edges:** `leftSub = x - arr[m]` vs `rightSub = arr[m+k] - x`
3. **Decision:** leftSub > rightSub → move right, else → move left
4. **Ties prefer smaller numbers** automatically
5. **Works when x is outside array** — math handles it

---
