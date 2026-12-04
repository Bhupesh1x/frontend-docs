# Find the Index of the First Occurrence in a String

## Problem

```
Given two strings needle and haystack, return the index of the first occurrence 
of needle in haystack, or -1 if needle is not found.

This is basically implementing the indexOf() or strStr() function.
```

## Examples

**Example 1:**
```
Input: haystack = "sadbutsad", needle = "sad"
Output: 0
Why? "sad" appears at index 0 and 6, we return the first one (0)
      s a d b u t s a d
      0 1 2 3 4 5 6 7 8
      ^^^
```

**Example 2:**
```
Input: haystack = "racecar", needle = "ace"
Output: 1
Why? "ace" starts at index 1
      r a c e c a r
      0 1 2 3 4 5 6
        ^^^
```

**Example 3:**
```
Input: haystack = "leetcode", needle = "leeto"
Output: -1
Why? "leeto" doesn't exist anywhere in "leetcode"
```

---

## How I Think About This Problem

This is a classic **sliding window** problem. I'm looking for an exact match of `needle` somewhere inside `haystack`.

The approach:
1. Slide a window of size `needle.length` across `haystack`
2. At each position, check if the window matches `needle` exactly
3. If yes → return current position
4. If no match found after checking all positions → return -1

**Key optimization:**

No point checking positions where the remaining characters are less than `needle` length. If `needle` is 3 characters and I'm at position 7 of a 9-character `haystack`, there's only 2 characters left - can't fit a 3-character needle.

So loop only till `haystack.length - needle.length`.

---

## Code

```js
/**
 * @param {string} haystack
 * @param {string} needle
 * @return {number}
 */
var strStr = function (haystack, needle) {
  let hl = haystack.length;
  let nl = needle.length;

  // Only check positions where needle can fit
  for (let i = 0; i <= hl - nl; i++) {
    let j = 0;

    // Compare each character of needle with current window
    while (j < nl) {
      if (haystack[i + j] !== needle[j]) {
        break; // Mismatch found, stop checking this window
      }
      j = j + 1;
    }

    // If j reached needle length, all characters matched!
    if (j === nl) {
      return i;
    }
  }

  return -1; // No match found
};
```

---

## Dry Run

**Input:** `haystack = "sadbutsad"`, `needle = "sad"`

| Step | Window Start `i` | Window | Compare with "sad" | `j` reached | Result |
|------|------------------|--------|-------------------|-------------|--------|
| 1 | 0 | "sad" | s=s ✅, a=a ✅, d=d ✅ | j=3 (full match!) | return 0 |

**Found at first position!** Return `0` ✓

---

**Another Example:** `haystack = "racecar"`, `needle = "ace"`

| Step | Window Start `i` | Window | Compare with "ace" | Match? | Action |
|------|------------------|--------|--------------------|--------|--------|
| 1 | 0 | "rac" | r≠a ❌ | No | next window |
| 2 | 1 | "ace" | a=a ✅, c=c ✅, e=e ✅ | Yes! | return 1 |

**Found!** Return `1` ✓

---

**Failure Case:** `haystack = "leetcode"`, `needle = "leeto"`

| Step | Window Start `i` | Window | Compare with "leeto" | Match? | Action |
|------|------------------|--------|----------------------|--------|--------|
| 1 | 0 | "leetc" | l=l ✅, e=e ✅, e=e ✅, t=t ✅, c≠o ❌ | No | next |
| 2 | 1 | "eetco" | e≠l ❌ | No | next |
| 3 | 2 | "etcod" | e≠l ❌ | No | next |
| 4 | 3 | "tcode" | t≠l ❌ | No | done |

**Not found!** Return `-1` ✓

Note: We only check 4 windows because `8 - 5 = 3`, so `i` goes from 0 to 3.

---

## Visual Dry Run

![Dry Run Part 1](./assets/4-find-first-occurrence-dry-run-1.png)

![Dry Run Part 2](./assets/4-find-first-occurrence-dry-run-2.png)

---

## Complexity

| | Value | Why |
|--|-------|-----|
| **Time** | O(n × m) | For each of n positions, we might compare up to m characters (n = haystack length, m = needle length) |
| **Space** | O(1) | Just a few variables, no extra data structures |

---

## Quick Recall Points

1. **Sliding window** of size `needle.length`
2. **Loop limit:** `i <= haystack.length - needle.length` (don't check positions where needle can't fit)
3. **Inner loop:** Compare character by character, break on first mismatch
4. **Success check:** If inner pointer `j` reaches `needle.length`, all matched
5. **Return -1** if no match found after all windows

---

## Edge Cases

- **Empty needle:** Usually return 0 (empty string is found at start)
- **Needle longer than haystack:** Return -1 immediately
- **Same strings:** Return 0
- **Needle at the very end:** Still works because we check till `hl - nl`

---

## Common Mistakes to Avoid

- **Off-by-one in loop:** Use `<=` not `<` in `i <= hl - nl` (otherwise you miss the last valid position)
- **Wrong index in comparison:** It's `haystack[i + j]` not `haystack[j]` (need to offset by window position)
- **Forgetting to break:** On mismatch, break immediately - don't keep comparing

---

## Note on Better Algorithms

This is the **brute force** approach. For interviews, this is usually fine. But know that better algorithms exist:

- **KMP Algorithm** - O(n + m) time, uses a prefix table to skip unnecessary comparisons
- **Rabin-Karp** - Uses hashing for faster average case

For most cases, brute force is acceptable and easier to code correctly under pressure.
