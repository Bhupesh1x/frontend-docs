# Longest Repeating Character Replacement

## Problem

```
You are given a string s and an integer k. You can choose any character of the 
string and change it to any other uppercase English character. You can perform 
this operation at most k times.

Return the length of the longest substring containing the same letter you can 
get after performing the above operations.
```

## Examples

**Example 1:**
```
Input: s = "AABEAFAABEAFA", k = 2
Output: 5

Why? Replace one 'B' and one 'E' in the middle to get "AAAAAFA"
     The substring "AAAAA" has 5 repeating letters
```

**Example 2:**
```
Input: s = "ABAB", k = 2
Output: 4

Why? Replace both 'A's with 'B's (or both 'B's with 'A's)
     You get "BBBB" or "AAAA" - length 4
```

**Example 3:**
```
Input: s = "AABABBA", k = 1
Output: 4

Why? Replace the middle 'A' with 'B' to get "AABBBBA"
     The substring "BBBB" has 4 repeating letters
```

---

## How I Think About This Problem

This is a **sliding window** problem. The idea is simple - we want to find the longest window where we can make all characters the same by changing at most `k` characters.

### The Key Insight

For any window to be valid:
- We keep the most frequent character as it is
- We replace all other characters with that frequent one
- The number of replacements needed = `windowSize - maxFrequency`
- If replacements needed <= k, the window is valid

So the check becomes: `windowSize - maxCount <= k`

### The Strategy

1. Use two pointers `i` (left) and `j` (right) for the window
2. Use a map to track frequency of each character in current window
3. If window is valid, expand by moving `j` right
4. If window is invalid, shrink by moving `i` right
5. Keep track of the maximum valid window size

---

## Code

```js
/**
 * @param {string} s
 * @param {number} k
 * @return {number}
 */
var characterReplacement = function (s, k) {
  let i = 0;
  let j = 0;
  let maxWs = 0;

  let map = new Map();
  map.set(s[0], 1);

  while (j < s.length) {
    // Check if current window is valid
    // If valid, expand window by moving j ahead
    if (isWindowValid(map, k)) {
      j = j + 1;
      const val = map.get(s[j]);
      map.set(s[j], val ? val + 1 : 1);
      maxWs = Math.max(maxWs, j - i);
    } else {
      // Window is invalid, shrink from left
      // First decrement count of s[i] from map
      const val = map.get(s[i]);
      map.set(s[i], val ? val - 1 : 0);
      i = i + 1;
    }
  }

  return maxWs;
};

function isWindowValid(map, k) {
  let totalCount = 0;
  let maxCount = 0;

  for (let [_, values] of map) {
    totalCount = totalCount + values;
    maxCount = Math.max(maxCount, values);
  }

  // Window is valid if characters to replace <= k
  return totalCount - maxCount <= k;
}
```

---

## 🔍 Dry Run

**Input:** `s = "AABABBA"`, `k = 1`

| Step | `i` | `j` | Window | Map State | Total | Max | Replace Needed | Valid? | `maxWs` | Action |
|------|-----|-----|--------|-----------|-------|-----|----------------|--------|---------|--------|
| Init | 0 | 0 | "A" | {A:1} | 1 | 1 | 0 | ✅ | 0 | start |
| 1 | 0 | 1 | "AA" | {A:2} | 2 | 2 | 0 | ✅ | 1 | expand, j→1 |
| 2 | 0 | 2 | "AAB" | {A:2, B:1} | 3 | 2 | 1 | ✅ | 2 | expand, j→2 |
| 3 | 0 | 3 | "AABA" | {A:3, B:1} | 4 | 3 | 1 | ✅ | 3 | expand, j→3 |
| 4 | 0 | 4 | "AABAB" | {A:3, B:2} | 5 | 3 | 2 | ❌ | 4 | shrink, i→1 |
| 5 | 1 | 4 | "ABAB" | {A:2, B:2} | 4 | 2 | 2 | ❌ | 4 | shrink, i→2 |
| 6 | 2 | 4 | "BAB" | {A:1, B:2} | 3 | 2 | 1 | ✅ | 4 | expand, j→4 |
| 7 | 2 | 5 | "BABB" | {A:1, B:3} | 4 | 3 | 1 | ✅ | 4 | expand, j→5 |
| 8 | 2 | 6 | "BABBA" | {A:2, B:3} | 5 | 3 | 2 | ❌ | **4** | shrink, i→3 |
| 9 | 3 | 6 | "ABBA" | {A:2, B:2} | 4 | 2 | 2 | ❌ | 4 | shrink, i→4 |
| 10 | 4 | 6 | "BBA" | {A:1, B:2} | 3 | 2 | 1 | ✅ | 4 | j→7 (exit) |

**Return:** `4` ✓

### Understanding Step 4-5:
- Window "AABAB" has 3 A's and 2 B's
- To make all same, we need to replace 2 chars (the B's)
- But k=1, so we can only replace 1
- Window invalid → shrink from left

---

## Visual Dry Run

![Dry Run](./assets/11-longest-repeating-character-replacement-dry-run.png)

---

## Complexity

| | Value | Why |
|--|-------|-----|
| **Time** | O(n × 26) | Each char visited once, but `isWindowValid` loops through map (max 26 letters) |
| **Space** | O(26) → O(1) | Map stores at most 26 uppercase letters |

**Note:** Can be optimized to O(n) by tracking maxCount without recalculating each time.

---

## Quick Recall Points

1. **Sliding window** with two pointers (i, j)
2. **Map stores** character frequencies in current window
3. **Valid window check:** `totalCount - maxCount <= k`
4. **If valid:** expand window (move j right)
5. **If invalid:** shrink window (move i right, decrease count)
6. **Answer:** track maximum valid window size

---

## Why `totalCount - maxCount <= k` Works

Think about it this way:
```
Window: "AABAB"
Counts: A=3, B=2
Total = 5, Max = 3

To make all characters same:
- Keep the most frequent (A appears 3 times)
- Replace everything else (5 - 3 = 2 characters)
- Need 2 replacements, but k=1
- Not possible, window invalid!
```

The most frequent character is our "best bet" - we keep those and change the rest.

---

## Common Mistakes to Avoid

- **Forgetting to update map:** When shrinking window, must decrement the leaving character's count
- **Off-by-one in window size:** Window size is `j - i` when j is at the end of window
- **Not handling empty string:** Edge case to consider
- **Recalculating max every time:** Works but slower - can optimize by tracking running max

---

## Optimized Version (O(n) Time)

```js
var characterReplacement = function(s, k) {
    let map = new Map();
    let maxFreq = 0;
    let maxLength = 0;
    let left = 0;
    
    for (let right = 0; right < s.length; right++) {
        // Add current char to map
        map.set(s[right], (map.get(s[right]) || 0) + 1);
        
        // Update max frequency seen
        maxFreq = Math.max(maxFreq, map.get(s[right]));
        
        // If window invalid, shrink from left
        // windowSize - maxFreq > k means too many replacements needed
        while ((right - left + 1) - maxFreq > k) {
            map.set(s[left], map.get(s[left]) - 1);
            left++;
        }
        
        // Update result
        maxLength = Math.max(maxLength, right - left + 1);
    }
    
    return maxLength;
};
```

**Key optimization:** We don't need to recalculate maxFreq when shrinking. Even if the max frequency character left the window, keeping the old maxFreq only makes our window shrink more (which is fine). We only care when maxFreq increases.

---

## Pattern: Sliding Window with Frequency Map

This pattern shows up in similar problems:
- Longest substring with at most K distinct characters
- Minimum window substring
- Permutation in string

The template:
```js
while (right < n) {
  // Add s[right] to frequency map
  
  // While window is invalid, shrink from left
  
  // Update result if window is valid
  
  right++;
}
```
