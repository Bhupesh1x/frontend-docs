# Trapping Rain Water

## Problem

```
Given n non-negative integers representing an elevation map where each bar has width 1,
compute how much water can be trapped after raining.

Think of it as: bars of different heights, rain falls, water gets trapped in valleys.
```

## Examples

**Example 1:**

![trapping_rain_water_example](https://assets.leetcode.com/uploads/2018/10/22/rainwatertrap.png)

```
Input: height = [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]
Output: 6

The blue sections in the image show trapped water = 6 units total
```

**Example 2:**
```
Input: height = [4, 2, 0, 3, 2, 5]
Output: 9

    5         █
    4 █       █
    3 █   █   █
    2 █ █ █ █ █
    1 █ █ █ █ █
    0 █ █ █ █ █
      0 1 2 3 4 5
      
Water at each position:
- index 1: min(4,5) - 2 = 2
- index 2: min(4,5) - 0 = 4
- index 3: min(4,5) - 3 = 1
- index 4: min(4,5) - 2 = 2
Total = 2 + 4 + 1 + 2 = 9
```

---

## How I Think About This Problem

The key insight: **Water at any position depends on the walls on both sides.**

For each bar at index `i`:
- Water level = minimum of (tallest bar on left, tallest bar on right)
- Water trapped = water level - height of current bar

```
Water at position i = min(maxLeft[i], maxRight[i]) - height[i]
```

Why `min`? Water will overflow from the shorter side. So water level is limited by the shorter of the two walls.

---

## Approach: Pre-compute Left and Right Maximums

1. **Build maxLeft array** - for each index, store the tallest bar from left (including current)
2. **Build maxRight array** - for each index, store the tallest bar from right (including current)
3. **Calculate water** - at each index, water = `min(maxLeft, maxRight) - height`

---

## Code

```js
/**
 * @param {number[]} height
 * @return {number}
 */
var trap = function (height) {
  const n = height.length;
  if (n === 0) return 0;

  // Step 1: Build maxLeft array
  let maxLeft = [];
  maxLeft[0] = height[0];
  for (let i = 1; i < n; i++) {
    maxLeft[i] = Math.max(height[i], maxLeft[i - 1]);
  }

  // Step 2: Build maxRight array
  let maxRight = [];
  maxRight[n - 1] = height[n - 1];
  for (let i = n - 2; i >= 0; i--) {
    maxRight[i] = Math.max(height[i], maxRight[i + 1]);
  }

  // Step 3: Calculate total water
  let totalWater = 0;
  for (let i = 0; i < n; i++) {
    const waterLevel = Math.min(maxLeft[i], maxRight[i]);
    const waterAtPosition = waterLevel - height[i];
    totalWater += waterAtPosition;
  }

  return totalWater;
};
```

---

## Dry Run

**Input:** `height = [4, 2, 0, 3, 2, 5]`

### Step 1: Build maxLeft (tallest bar from left up to index i)

| Index | 0 | 1 | 2 | 3 | 4 | 5 |
|-------|---|---|---|---|---|---|
| height | 4 | 2 | 0 | 3 | 2 | 5 |
| maxLeft | 4 | 4 | 4 | 4 | 4 | 5 |

```
maxLeft[0] = 4 (itself)
maxLeft[1] = max(2, 4) = 4
maxLeft[2] = max(0, 4) = 4
maxLeft[3] = max(3, 4) = 4
maxLeft[4] = max(2, 4) = 4
maxLeft[5] = max(5, 4) = 5
```

### Step 2: Build maxRight (tallest bar from right up to index i)

| Index | 0 | 1 | 2 | 3 | 4 | 5 |
|-------|---|---|---|---|---|---|
| height | 4 | 2 | 0 | 3 | 2 | 5 |
| maxRight | 5 | 5 | 5 | 5 | 5 | 5 |

```
maxRight[5] = 5 (itself)
maxRight[4] = max(2, 5) = 5
maxRight[3] = max(3, 5) = 5
maxRight[2] = max(0, 5) = 5
maxRight[1] = max(2, 5) = 5
maxRight[0] = max(4, 5) = 5
```

### Step 3: Calculate water at each position

| Index | height | maxLeft | maxRight | waterLevel = min(L,R) | water = level - height |
|-------|--------|---------|----------|----------------------|------------------------|
| 0 | 4 | 4 | 5 | 4 | 4 - 4 = **0** |
| 1 | 2 | 4 | 5 | 4 | 4 - 2 = **2** |
| 2 | 0 | 4 | 5 | 4 | 4 - 0 = **4** |
| 3 | 3 | 4 | 5 | 4 | 4 - 3 = **1** |
| 4 | 2 | 4 | 5 | 4 | 4 - 2 = **2** |
| 5 | 5 | 5 | 5 | 5 | 5 - 5 = **0** |

**Total:** 0 + 2 + 4 + 1 + 2 + 0 = **9** ✓

---

## Visual Dry Run

![Dry Run](./assets/9-trapping-rain-water-dry-run.png)

---

## Complexity

| | Value | Why |
|--|-------|-----|
| **Time** | O(n) | Three passes through array (maxLeft, maxRight, calculate) |
| **Space** | O(n) | Two extra arrays of size n |

---

## Optimized: Two Pointers (O(1) Space)

We can avoid the extra arrays using two pointers:

```js
var trap = function (height) {
  let left = 0, right = height.length - 1;
  let maxLeft = 0, maxRight = 0;
  let water = 0;

  while (left < right) {
    if (height[left] < height[right]) {
      // Left side is limiting factor
      if (height[left] >= maxLeft) {
        maxLeft = height[left];
      } else {
        water += maxLeft - height[left];
      }
      left++;
    } else {
      // Right side is limiting factor
      if (height[right] >= maxRight) {
        maxRight = height[right];
      } else {
        water += maxRight - height[right];
      }
      right--;
    }
  }

  return water;
};
```

**Why this works:** We always process the smaller side because water is limited by the minimum. If `height[left] < height[right]`, we know the left side determines the water level for that position.

---

## Quick Recall Points

1. **Formula:** `water[i] = min(maxLeft[i], maxRight[i]) - height[i]`
2. **Why min?** Water overflows from shorter wall
3. **maxLeft[i]** = tallest bar from index 0 to i
4. **maxRight[i]** = tallest bar from index i to n-1
5. **Edge bars** (first and last) can never trap water (no wall on one side)

---

## Common Mistakes to Avoid

- **Forgetting the min:** It's `min(maxLeft, maxRight)`, not max! Water level = shorter wall
- **Not including current bar in max calculation:** maxLeft[i] should include height[i], not just bars before it
- **Negative water:** If water level < height, water would be negative. But with correct max calculation, this won't happen (water would just be 0)
- **Empty array:** Handle edge case where array is empty

---

## Similar Problems

- **Container With Most Water:** Different! That finds best pair of walls, this sums water at ALL positions
- **Largest Rectangle in Histogram:** Uses similar left/right boundary concept but for area, not water
