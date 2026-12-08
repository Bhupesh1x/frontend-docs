# Container With Most Water

## Problem

```
Given an array of heights, find two lines that form a container that holds the most water.

The container is formed by:
- Two vertical lines (at index i and j)
- The x-axis (bottom)

Water = min(height[i], height[j]) × (j - i)

Note: Water level is limited by the SHORTER line (it would overflow otherwise).
```

## Examples

**Example 1:**

![container_with_most_water_example](https://s3-lc-upload.s3.amazonaws.com/uploads/2018/07/17/question_11.jpg)

```
Input: height = [1, 8, 6, 2, 5, 4, 8, 3, 7]
Output: 49

Why? Lines at index 1 (height 8) and index 8 (height 7)
     Water = min(8, 7) × (8 - 1) = 7 × 7 = 49
```

**Example 2:**
```
Input: height = [1, 1]
Output: 1

Why? Only two lines available
     Water = min(1, 1) × (1 - 0) = 1 × 1 = 1
```

---

## How I Think About This Problem

Brute force would check every pair - O(n²). But we can do better with two pointers.

### The Key Insight

Start with the **widest container** (left = 0, right = n-1). This gives us maximum width.

Now, to find a bigger container, we need **more height** (since width will only decrease as we move pointers inward).

**Which pointer should we move?**

Move the **shorter** one! Here's why:

- The water level is limited by the shorter line
- If we move the taller line, we lose width AND the water level stays the same (still limited by the short one)
- If we move the shorter line, we lose width BUT we might find a taller line that increases water level

So moving the shorter line is our only chance to find a bigger container.

---

## Visual Understanding

```
height = [1, 8, 6, 2, 5, 4, 8, 3, 7]
index:    0  1  2  3  4  5  6  7  8

Initial: left = 0, right = 8
         |                       |
    8    |  █                 █  |
    7    |  █              █  █  █
    6    |  █  █           █  █  █
    5    |  █  █     █     █  █  █
    4    |  █  █     █  █  █  █  █
    3    |  █  █     █  █  █  █  █  █
    2    |  █  █  █  █  █  █  █  █  █
    1    █  █  █  █  █  █  █  █  █
         0  1  2  3  4  5  6  7  8
         L                       R

Water = min(1, 7) × 8 = 1 × 8 = 8
height[L] < height[R], so move L →
```

---

## Code

```js
/**
 * @param {number[]} height
 * @return {number}
 */
var maxArea = function (height) {
  let left = 0;
  let right = height.length - 1;
  let maxWater = 0;

  while (left < right) {
    // Calculate water for current container
    const minHeight = Math.min(height[left], height[right]);
    const width = right - left;
    const water = minHeight * width;

    // Update max if current is bigger
    maxWater = Math.max(maxWater, water);

    // Move the shorter line (only way to potentially find more water)
    if (height[left] < height[right]) {
      left = left + 1;
    } else {
      right = right - 1;
    }
  }

  return maxWater;
};
```

---

## Dry Run

**Input:** `height = [1, 8, 6, 2, 5, 4, 8, 3, 7]`

| Step | `left` | `right` | `h[left]` | `h[right]` | `minHeight` | `width` | `water` | `maxWater` | Move |
|------|--------|---------|-----------|------------|-------------|---------|---------|------------|------|
| Init | 0 | 8 | — | — | — | — | — | 0 | — |
| 1 | 0 | 8 | 1 | 7 | 1 | 8 | 8 | 8 | L→ (1 < 7) |
| 2 | 1 | 8 | 8 | 7 | 7 | 7 | 49 | **49** | R← (8 > 7) |
| 3 | 1 | 7 | 8 | 3 | 3 | 6 | 18 | 49 | R← (8 > 3) |
| 4 | 1 | 6 | 8 | 8 | 8 | 5 | 40 | 49 | R← (8 = 8) |
| 5 | 1 | 5 | 8 | 4 | 4 | 4 | 16 | 49 | R← (8 > 4) |
| 6 | 1 | 4 | 8 | 5 | 5 | 3 | 15 | 49 | R← (8 > 5) |
| 7 | 1 | 3 | 8 | 2 | 2 | 2 | 4 | 49 | R← (8 > 2) |
| 8 | 1 | 2 | 8 | 6 | 6 | 1 | 6 | 49 | R← (8 > 6) |
| End | 1 | 1 | — | — | — | — | — | — | left = right, stop |

**Return:** `49` ✓

The maximum was found at step 2: lines at index 1 and 8, with heights 8 and 7.

---

## Visual Dry Run

![Dry Run](./assets/7-container-with-most-water-dry-run.png)

---

## Complexity

| | Value | Why |
|--|-------|-----|
| **Time** | O(n) | Each pointer moves at most n times, we visit each index at most once |
| **Space** | O(1) | Just a few variables |

---

## Quick Recall Points

1. **Formula:** `water = min(height[left], height[right]) × (right - left)`
2. **Start wide:** Begin with left = 0, right = n-1 (maximum width)
3. **Move the shorter one:** Only way to potentially increase water
4. **Why move shorter?** Water is limited by shorter line, moving taller one can only decrease area
5. **Track maximum:** Update maxWater at each step

---

## Why This Greedy Approach Works

The two-pointer approach works because we're not missing any potentially optimal solutions:

- Starting at max width ensures we consider the widest container
- Moving the shorter pointer is the only way we could find a better answer
- Moving the taller pointer would definitely give a smaller or equal area (less width, same height limit)

So every container we "skip" by moving a pointer is guaranteed to be worse than what we've already seen.

---

## Common Mistakes to Avoid

- **Using `max` instead of `min` for height:** Water overflows from the shorter side!
- **Moving the wrong pointer:** Always move the shorter one, not the taller one
- **Forgetting to track max:** We need to keep updating maxWater, the final container isn't necessarily the biggest
- **Off-by-one in width:** It's `right - left`, not `right - left + 1` (we're measuring distance between lines, not counting lines)
