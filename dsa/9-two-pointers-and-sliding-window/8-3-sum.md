# 3 Sum

## Problem

```
Given an integer array nums, return all unique triplets [nums[i], nums[j], nums[k]] 
such that i != j != k and nums[i] + nums[j] + nums[k] = 0.

The result must NOT contain duplicate triplets.
```

## Examples

**Example 1:**
```
Input: nums = [-1, 0, 1, 2, -1, -4]
Output: [[-1, -1, 2], [-1, 0, 1]]

Explanation:
  (-1) + 0 + 1 = 0  ✓
  (-1) + (-1) + 2 = 0  ✓
  
Note: [-1, 0, 1] appears only once even though -1 appears twice in input
```

**Example 2:**
```
Input: nums = [0, 1, 1]
Output: []

Why? No three numbers sum to 0
```

**Example 3:**
```
Input: nums = [0, 0, 0]
Output: [[0, 0, 0]]

Why? 0 + 0 + 0 = 0, and this is the only valid triplet
```

---

## How I Think About This Problem

This is basically **Two Sum II** (sorted array, two pointers) but with an extra loop.

### The Strategy

1. **Sort the array** - this lets us use two pointers AND easily skip duplicates
2. **Fix one number** - loop through array, treat current element as the "first" number
3. **Find two numbers that sum to negative of first** - this is Two Sum II!
   - If `a + b + c = 0`, then `b + c = -a`

### Handling Duplicates

Duplicates are the tricky part. We skip them at two levels:
1. **Skip duplicate first numbers** - if `arr[i] === arr[i-1]`, skip (we already processed this value)
2. **Skip duplicate pairs** - after finding a valid triplet, skip same values for both pointers

---

## Code

```js
/**
 * @param {number[]} nums
 * @return {number[][]}
 */
var threeSum = function (nums) {
  // Step 1: Sort the array
  nums.sort((a, b) => a - b);

  let result = [];

  // Step 2: Fix the first number and find pairs
  for (let i = 0; i < nums.length - 2; i++) {
    // Skip duplicate first numbers
    if (i > 0 && nums[i] === nums[i - 1]) {
      continue;
    }

    // Step 3: Two Sum II for remaining elements
    twoSumForTarget(nums, i, result);
  }

  return result;
};

function twoSumForTarget(nums, fixedIndex, result) {
  let left = fixedIndex + 1;
  let right = nums.length - 1;
  let target = -nums[fixedIndex]; // We need two numbers that sum to -nums[fixedIndex]

  while (left < right) {
    const sum = nums[left] + nums[right];

    if (sum === target) {
      // Found a triplet!
      result.push([nums[fixedIndex], nums[left], nums[right]]);

      // Move both pointers
      left++;
      right--;

      // Skip duplicates on left
      while (left < right && nums[left] === nums[left - 1]) {
        left++;
      }

      // Skip duplicates on right
      while (left < right && nums[right] === nums[right + 1]) {
        right--;
      }
    } else if (sum < target) {
      left++; // Need bigger sum
    } else {
      right--; // Need smaller sum
    }
  }
}
```

---

## Dry Run

**Input:** `nums = [-1, 0, 1, 2, -1, -4]`

**After sorting:** `[-4, -1, -1, 0, 1, 2]`

### i = 0, nums[i] = -4, target = 4

| `left` | `right` | `nums[left]` | `nums[right]` | `sum` | Compare | Action |
|--------|---------|--------------|---------------|-------|---------|--------|
| 1 | 5 | -1 | 2 | 1 | 1 < 4 | left++ |
| 2 | 5 | -1 | 2 | 1 | 1 < 4 | left++ |
| 3 | 5 | 0 | 2 | 2 | 2 < 4 | left++ |
| 4 | 5 | 1 | 2 | 3 | 3 < 4 | left++ |
| 5 | 5 | — | — | — | left = right | done |

No triplet found with -4.

---

### i = 1, nums[i] = -1, target = 1

| `left` | `right` | `nums[left]` | `nums[right]` | `sum` | Compare | Action |
|--------|---------|--------------|---------------|-------|---------|--------|
| 2 | 5 | -1 | 2 | 1 | 1 = 1 ✅ | **Found [-1, -1, 2]** |
| 3 | 4 | 0 | 1 | 1 | 1 = 1 ✅ | **Found [-1, 0, 1]** |
| 4 | 3 | — | — | — | left > right | done |

Found two triplets!

---

### i = 2, nums[i] = -1

Skip! Same as previous (-1 === -1)

---

### i = 3, nums[i] = 0, target = 0

| `left` | `right` | `nums[left]` | `nums[right]` | `sum` | Compare | Action |
|--------|---------|--------------|---------------|-------|---------|--------|
| 4 | 5 | 1 | 2 | 3 | 3 > 0 | right-- |
| 4 | 4 | — | — | — | left = right | done |

No triplet found with 0.

---

**Final Result:** `[[-1, -1, 2], [-1, 0, 1]]` ✓

---

## Visual Dry Run

![Dry Run](./assets/8-3-sum-dry-run.png)

---

## Complexity

| | Value | Why |
|--|-------|-----|
| **Time** | O(n²) | O(n log n) for sort + O(n) outer loop × O(n) two-pointer = O(n²) |
| **Space** | O(1) or O(n) | O(1) extra space (excluding output), but sort may use O(n) |

---

## Quick Recall Points

1. **Sort first** - enables two pointers AND duplicate skipping
2. **Fix one, find two** - outer loop fixes first number, inner does Two Sum II
3. **Target for two sum** - if first number is `a`, find `b + c = -a`
4. **Skip duplicates at TWO levels:**
   - Skip duplicate `i` values (outer loop)
   - Skip duplicate `left` and `right` values (after finding match)
5. **Loop limit** - outer loop goes till `length - 2` (need at least 3 elements)

---

## Duplicate Skipping - Why It Works

```
Sorted: [-1, -1, 0, 1, 2]
         i

If we process i=0 (value -1), we find all triplets starting with -1.
When i=1 (also -1), we'd find the SAME triplets again.
So we skip when nums[i] === nums[i-1].

Same logic for left/right pointers after finding a match.
```

---

## Common Mistakes to Avoid

- **Forgetting to sort:** Two pointers only work on sorted array
- **Wrong duplicate check:** It's `nums[i] === nums[i-1]`, not `nums[i] === nums[i+1]` (we look backward)
- **Not skipping duplicates after match:** After finding a triplet, must skip both left and right duplicates
- **Wrong loop bounds:** Outer loop should stop at `length - 2`, not `length - 1`
- **Skipping first element:** The check `i > 0 && nums[i] === nums[i-1]` ensures we don't skip i=0

---

## Variation: 3Sum with Different Target

If target is not 0, just change:
```js
let target = -nums[fixedIndex];  // becomes
let target = targetSum - nums[fixedIndex];
```
