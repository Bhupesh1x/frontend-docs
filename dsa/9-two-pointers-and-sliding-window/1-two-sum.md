# Two Sum

## Problem

```
Given an array of integers nums and an integer target, return indices of the two numbers that add up to target.

You can assume there's exactly one solution, and you can't use the same element twice.
Return the answer in any order.
```

## Examples

**Example 1:**
```
Input: nums = [2, 7, 11, 15], target = 9
Output: [0, 1]
Why? nums[0] + nums[1] = 2 + 7 = 9
```

**Example 2:**
```
Input: nums = [3, 2, 4], target = 6
Output: [1, 2]
Why? nums[1] + nums[2] = 2 + 4 = 6
```

**Example 3:**
```
Input: nums = [3, 3], target = 6
Output: [0, 1]
Why? nums[0] + nums[1] = 3 + 3 = 6
```

---

## How I Think About This Problem

The brute force way is to check every pair - pick one number, then loop through the rest to find the other. That's O(n²) and slow.

But here's the key insight: **if I need two numbers that add to target, and I know one number, I can calculate what the other number should be.**

```
target - currentNumber = numberWeNeed
```

So instead of searching for a pair, I flip the question:
> "Have I seen the number I need before?"

This is where HashMap comes in. As I go through the array:
1. Calculate what number I need: `needed = target - nums[i]`
2. Check if I've already seen that number
3. If yes → found the answer!
4. If no → store current number in map for future lookups

The map stores `{number: index}` so I can return both indices.

---

## Why HashMap Works Here

- **Lookup is O(1):** Checking if a number exists in HashMap is instant
- **One pass:** I only go through the array once
- **Store as I go:** Each number becomes available for future elements to find

The trick is that when I'm at index `i`, all numbers before `i` are already in the map. So if the answer pair is at indices `[1, 4]`, when I reach index 4, index 1's value is already stored.

---

## Code

```js
/**
 * @param {number[]} nums
 * @param {number} target
 * @return {number[]}
 */
var twoSum = function (nums, target) {
  let map = new Map();

  for (let i = 0; i < nums.length; i++) {
    const needed = target - nums[i];
    
    if (map.has(needed)) {
      // Found it! Return current index and the stored index
      return [i, map.get(needed)];
    } else {
      // Store current number with its index for future lookups
      map.set(nums[i], i);
    }
  }
};
```

---

## Dry Run

**Input:** `nums = [2, 7, 11, 15]`, `target = 9`

| Step | `i` | `nums[i]` | `needed` (target - nums[i]) | Map Has `needed`? | Map State | Action |
|------|-----|-----------|----------------------------|-------------------|-----------|--------|
| Init | — | — | — | — | `{}` | start |
| 1 | 0 | 2 | 9 - 2 = **7** | ❌ No | `{2: 0}` | store 2 at index 0 |
| 2 | 1 | 7 | 9 - 7 = **2** | ✅ Yes! (index 0) | — | return `[1, 0]` |

**Found!** Index 1 (value 7) + Index 0 (value 2) = 9 ✓

---

**Another Example:** `nums = [3, 2, 4]`, `target = 6`

| Step | `i` | `nums[i]` | `needed` | Map Has `needed`? | Map State | Action |
|------|-----|-----------|----------|-------------------|-----------|--------|
| Init | — | — | — | — | `{}` | start |
| 1 | 0 | 3 | 6 - 3 = **3** | ❌ No | `{3: 0}` | store 3 |
| 2 | 1 | 2 | 6 - 2 = **4** | ❌ No | `{3: 0, 2: 1}` | store 2 |
| 3 | 2 | 4 | 6 - 4 = **2** | ✅ Yes! (index 1) | — | return `[2, 1]` |

**Found!** Index 2 (value 4) + Index 1 (value 2) = 6 ✓

---

## Visual Dry Run

![Dry Run](./assets/1-two-sum-dry-run.png)

---

## Complexity

| | Value | Why |
|--|-------|-----|
| **Time** | O(n) | Single pass through array, HashMap lookup is O(1) |
| **Space** | O(n) | In worst case, we store all n elements in HashMap |

---

## Quick Recall Points

1. **Core idea:** Instead of finding a pair, ask "have I seen what I need?"
2. **Formula:** `needed = target - currentNumber`
3. **HashMap stores:** `{number: index}` - value as key, index as value
4. **Why it works:** When we reach any element, all previous elements are already in map
5. **Return format:** `[currentIndex, storedIndex]`

---

## Common Mistakes to Avoid

- **Don't use the same element twice:** The problem says you can't. That's why we check the map *before* adding current element.
- **Return indices, not values:** The question asks for indices, not the actual numbers.
- **Order doesn't matter:** `[0, 1]` or `[1, 0]` - both are correct.
