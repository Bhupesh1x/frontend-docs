# Two Sum II - Input Array Is Sorted

## Problem

```
Given a 1-indexed array of integers that is already sorted in non-decreasing order, find two numbers that add up to a specific target.

Return the indices of the two numbers (1-indexed), as an array [index1, index2].

Constraints:
- Exactly one solution exists
- Can't use the same element twice
- Must use only constant extra space (no HashMap allowed!)
```

## Examples

**Example 1:**
```
Input: numbers = [2, 7, 11, 15], target = 9
Output: [1, 2]
Why? numbers[1] + numbers[2] = 2 + 7 = 9 (1-indexed)
```

**Example 2:**
```
Input: numbers = [2, 3, 4], target = 6
Output: [1, 3]
Why? numbers[1] + numbers[3] = 2 + 4 = 6
```

**Example 3:**
```
Input: numbers = [-1, 0], target = -1
Output: [1, 2]
Why? numbers[1] + numbers[2] = -1 + 0 = -1
```

---

## How I Think About This Problem

This is similar to Two Sum, but with two important differences:
1. **Array is sorted** - this is a big hint!
2. **Constant space required** - can't use HashMap

When array is sorted, **two pointers** is usually the way to go.

Here's the idea:
- Put one pointer at the start (`left`), one at the end (`right`)
- Calculate sum of both elements
- If sum is too small → move `left` forward (we need a bigger number)
- If sum is too big → move `right` backward (we need a smaller number)
- If sum equals target → found it!

**Why does this work?**

Since array is sorted:
- Moving `left` forward always increases the sum (we pick a larger number)
- Moving `right` backward always decreases the sum (we pick a smaller number)

So we can "control" the sum by moving the right pointer. It's like having two knobs - one only increases, one only decreases.

---

## Code

```js
/**
 * @param {number[]} numbers
 * @param {number} target
 * @return {number[]}
 */
var twoSum = function (numbers, target) {
  let left = 0;
  let right = numbers.length - 1;

  while (left < right) {
    const sum = numbers[left] + numbers[right];

    if (sum === target) {
      // Found it! Return 1-indexed positions
      return [left + 1, right + 1];
    }

    if (sum < target) {
      // Sum too small, need bigger number, move left forward
      left = left + 1;
    } else {
      // Sum too big, need smaller number, move right backward
      right = right - 1;
    }
  }
};
```

---

## Dry Run

**Input:** `numbers = [2, 7, 11, 15]`, `target = 9`

| Step | `left` | `right` | `numbers[left]` | `numbers[right]` | `sum` | Compare with target | Action |
|------|--------|---------|-----------------|------------------|-------|---------------------|--------|
| Init | 0 | 3 | 2 | 15 | — | — | start |
| 1 | 0 | 3 | 2 | 15 | 17 | 17 > 9 (too big) | move right ← |
| 2 | 0 | 2 | 2 | 11 | 13 | 13 > 9 (too big) | move right ← |
| 3 | 0 | 1 | 2 | 7 | 9 | 9 == 9 ✅ | return [1, 2] |

**Found!** Indices 1 and 2 (1-indexed) → values 2 + 7 = 9 ✓

---

**Another Example:** `numbers = [2, 3, 4]`, `target = 6`

| Step | `left` | `right` | `numbers[left]` | `numbers[right]` | `sum` | Compare | Action |
|------|--------|---------|-----------------|------------------|-------|---------|--------|
| Init | 0 | 2 | 2 | 4 | — | — | start |
| 1 | 0 | 2 | 2 | 4 | 6 | 6 == 6 ✅ | return [1, 3] |

**Found on first try!** Indices 1 and 3 (1-indexed) → values 2 + 4 = 6 ✓

---

## Visual Dry Run

![Dry Run](./assets/2-two-sum-2-dry-run.png)

---

## Complexity

| | Value | Why |
|--|-------|-----|
| **Time** | O(n) | Each pointer moves at most n times, and they only move inward |
| **Space** | O(1) | Just two pointer variables, no extra data structure |

---

## Two Sum vs Two Sum II - Quick Comparison

| Aspect | Two Sum (Unsorted) | Two Sum II (Sorted) |
|--------|-------------------|---------------------|
| Array | Unsorted | Sorted |
| Approach | HashMap | Two Pointers |
| Space | O(n) | O(1) |
| Time | O(n) | O(n) |
| Return | 0-indexed | 1-indexed |

**Key insight:** Sorting unlocks the two-pointer technique. If you're allowed to sort first, you can convert any Two Sum into Two Sum II.

---

## Quick Recall Points

1. **Sorted array = think two pointers**
2. **Left pointer at start, right pointer at end**
3. **Sum too small?** Move left forward (get bigger number)
4. **Sum too big?** Move right backward (get smaller number)
5. **Return 1-indexed** - add 1 to both indices before returning

---

## Common Mistakes to Avoid

- **Forgetting 1-indexed return:** This problem wants `[left + 1, right + 1]`, not `[left, right]`
- **Using HashMap:** Works but violates the O(1) space constraint
- **Wrong pointer movement:** Remember - left goes right (increases sum), right goes left (decreases sum)
