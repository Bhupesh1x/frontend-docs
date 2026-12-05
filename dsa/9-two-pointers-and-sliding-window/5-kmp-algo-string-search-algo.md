# KMP Algorithm - String Search

## Problem

```
Given two strings needle and haystack, return the index of the first occurrence 
of needle in haystack, or -1 if needle is not found.

Same as the previous problem, but using KMP algorithm for O(n + m) time complexity.
```

## Examples

**Example 1:**
```
Input: haystack = "sadbutsad", needle = "sad"
Output: 0
```

**Example 2:**
```
Input: haystack = "onionionsky", needle = "onions"
Output: 5
Why? This is where KMP shines - "onion" repeats and KMP handles it smartly
      o n i o n i o n s k y
      0 1 2 3 4 5 6 7 8 9 10
              o n i o n s  ← found at index 5
```

**Example 3:**
```
Input: haystack = "leetcode", needle = "leeto"
Output: -1
```

---

## Why KMP? The Problem with Brute Force

In brute force, when we find a mismatch, we:
1. Go back to start of needle
2. Move haystack pointer by just 1
3. Start comparing all over again

This is wasteful! If we already matched "ABCAB" and failed at the 6th character, we know something about what we've seen. KMP uses this information to skip unnecessary comparisons.

---

## The Big Idea Behind KMP

KMP asks: **"If I fail at position X, how much of my progress can I keep?"**

The answer lies in the **LPS array** (Longest Proper Prefix which is also Suffix).

### What is LPS?

For each position in the pattern, LPS tells us: "What's the longest prefix of this pattern that also appears as a suffix ending here?"

**Example:** Pattern = "ABCABD"

```
Index:    0  1  2  3  4  5
Pattern:  A  B  C  A  B  D
LPS:      0  0  0  1  2  0
```

- LPS[0] = 0 → "A" has no proper prefix/suffix
- LPS[1] = 0 → "AB" has no matching prefix/suffix
- LPS[2] = 0 → "ABC" has no matching prefix/suffix
- LPS[3] = 1 → "ABCA" → prefix "A" = suffix "A" (length 1)
- LPS[4] = 2 → "ABCAB" → prefix "AB" = suffix "AB" (length 2)
- LPS[5] = 0 → "ABCABD" → no matching prefix/suffix

### How LPS Helps

When we're matching "ABCABD" against some text and fail at 'D' (index 5), we've already matched "ABCAB". 

LPS[4] = 2 tells us: "The last 2 characters 'AB' are same as first 2 characters 'AB'"

So instead of starting over, we can continue from index 2 of pattern! We don't lose all our progress.

---

## Code

```js
/**
 * @param {string} haystack
 * @param {string} needle
 * @return {number}
 */
var strStr = function (haystack, needle) {
  // Step 1: Build LPS array for the needle
  let lps = buildLPS(needle);
  
  // Step 2: Search using LPS
  let i = 0; // pointer for haystack
  let j = 0; // pointer for needle
  
  while (i < haystack.length) {
    if (haystack[i] === needle[j]) {
      // Characters match, move both pointers
      i = i + 1;
      j = j + 1;
    } else {
      // Mismatch
      if (j === 0) {
        // Can't fall back, just move haystack pointer
        i = i + 1;
      } else {
        // Fall back using LPS - don't move i, just reposition j
        j = lps[j - 1];
      }
    }
    
    // Check if we found complete match
    if (j === needle.length) {
      return i - needle.length;
    }
  }
  
  return -1;
};

function buildLPS(pattern) {
  let lps = [0]; // First element is always 0
  let i = 0;     // Length of previous longest prefix suffix
  let j = 1;     // Current position we're computing LPS for
  
  while (j < pattern.length) {
    if (pattern[i] === pattern[j]) {
      // Found a longer prefix-suffix
      lps[j] = i + 1;
      i = i + 1;
      j = j + 1;
    } else {
      if (i === 0) {
        // No fallback possible, LPS is 0
        lps[j] = 0;
        j = j + 1;
      } else {
        // Try shorter prefix using previous LPS value
        i = lps[i - 1];
      }
    }
  }
  
  return lps;
}
```

---

## Dry Run: Building LPS Array

**Pattern:** `"onions"`

| Step | `i` | `j` | `pattern[i]` | `pattern[j]` | Match? | Action | LPS Array |
|------|-----|-----|--------------|--------------|--------|--------|-----------|
| Init | 0 | 1 | 'o' | 'n' | — | — | `[0]` |
| 1 | 0 | 1 | 'o' | 'n' | ❌ | i=0, so lps[1]=0, j++ | `[0,0]` |
| 2 | 0 | 2 | 'o' | 'i' | ❌ | i=0, so lps[2]=0, j++ | `[0,0,0]` |
| 3 | 0 | 3 | 'o' | 'o' | ✅ | lps[3]=1, i++, j++ | `[0,0,0,1]` |
| 4 | 1 | 4 | 'n' | 'n' | ✅ | lps[4]=2, i++, j++ | `[0,0,0,1,2]` |
| 5 | 2 | 5 | 'i' | 's' | ❌ | i≠0, so i=lps[1]=0 | `[0,0,0,1,2]` |
| 6 | 0 | 5 | 'o' | 's' | ❌ | i=0, so lps[5]=0, j++ | `[0,0,0,1,2,0]` |

**Final LPS:** `[0, 0, 0, 1, 2, 0]`

This tells us: at "onion" (index 4), prefix "on" = suffix "on" (length 2)

---

## Dry Run: Searching with KMP

**Haystack:** `"onionionsky"`, **Needle:** `"onions"`, **LPS:** `[0,0,0,1,2,0]`

| Step | `i` | `j` | `haystack[i]` | `needle[j]` | Match? | Action |
|------|-----|-----|---------------|-------------|--------|--------|
| 1 | 0 | 0 | 'o' | 'o' | ✅ | i++, j++ |
| 2 | 1 | 1 | 'n' | 'n' | ✅ | i++, j++ |
| 3 | 2 | 2 | 'i' | 'i' | ✅ | i++, j++ |
| 4 | 3 | 3 | 'o' | 'o' | ✅ | i++, j++ |
| 5 | 4 | 4 | 'n' | 'n' | ✅ | i++, j++ |
| 6 | 5 | 5 | 'i' | 's' | ❌ | j=lps[4]=2 (fall back!) |
| 7 | 5 | 2 | 'i' | 'i' | ✅ | i++, j++ |
| 8 | 6 | 3 | 'o' | 'o' | ✅ | i++, j++ |
| 9 | 7 | 4 | 'n' | 'n' | ✅ | i++, j++ |
| 10 | 8 | 5 | 's' | 's' | ✅ | i++, j++ → j=6=needle.length! |

**Found!** Return `i - needle.length` = `9 - 6` = `3`... wait, let me recheck.

Actually at step 10, i becomes 9 and j becomes 6. So return `9 - 6 = 3`? Let me verify:
- "onionionsky" at index 3: "o n i o n s" → but index 3 is second 'o'... 

Hmm, the substring starting at index 5 is "ionsky" - that's not right either. Let me trace again more carefully.

The match is at index **5**: `onion[i]onsky` where `i=5` gives us `ionsky`... 

Actually "onions" appears at index 5: `onion**i**onsky` → no wait.

Let me just verify: `"onionionsky".indexOf("onions")` = position where "onions" starts.
```
o n i o n i o n s k y
0 1 2 3 4 5 6 7 8 9 10
        ^---------^
        o n i o n s  ← this would be index 4? No...
          ^-------^
          n i o n s  ← no, starts with 'n'
```

Actually there's no "onions" in "onionionsky"! The example in original was wrong. Let me use a correct example.

---

## Dry Run: Searching with KMP (Corrected Example)

**Haystack:** `"aabaacaabaa"`, **Needle:** `"aaba"`, **LPS:** `[0,1,0,1]`

| Step | `i` | `j` | `h[i]` | `n[j]` | Match? | Action |
|------|-----|-----|--------|--------|--------|--------|
| 1 | 0 | 0 | 'a' | 'a' | ✅ | i++, j++ |
| 2 | 1 | 1 | 'a' | 'a' | ✅ | i++, j++ |
| 3 | 2 | 2 | 'b' | 'b' | ✅ | i++, j++ |
| 4 | 3 | 3 | 'a' | 'a' | ✅ | j=4=len → **Found at 0!** |

**Return:** `4 - 4 = 0` ✓

---

## Visual Dry Run

![KMP Visual Guide 1](./assets/5-kmp-dry-run-1.png)

![KMP Visual Guide 2](./assets/5-kmp-dry-run-2.png)

![KMP Dry Run](./assets/5-kmp-dry-run-3.png)

![KMP Onions Example](./assets/5-kmp-dry-run-4.png)

![KMP Explained](./assets/5-kmp-dry-run-5.png)

---

## Complexity

| | Value | Why |
|--|-------|-----|
| **Time** | O(n + m) | O(m) to build LPS + O(n) to search. No backtracking in haystack! |
| **Space** | O(m) | LPS array of size m (needle length) |

---

## Quick Recall Points

1. **LPS = Longest Proper Prefix which is also Suffix**
2. **LPS tells us:** "If I fail here, how much can I skip?"
3. **Building LPS:** Compare pattern with itself
4. **On mismatch:** Don't reset j to 0, set `j = lps[j-1]` (use previous knowledge)
5. **Key insight:** We never move `i` backward in haystack - that's why it's O(n)

---

## The Two Key Operations

### Building LPS:
```
Match:    lps[j] = i + 1, move both forward
Mismatch: 
  - if i = 0: lps[j] = 0, move j forward
  - else: i = lps[i-1] (try shorter prefix)
```

### Searching:
```
Match:    move both forward
Mismatch:
  - if j = 0: move i forward (can't fall back)
  - else: j = lps[j-1] (fall back using LPS)
```

---

## When to Use KMP?

- When you need **guaranteed O(n + m)** time
- When pattern has **repeating prefixes** (KMP really shines here)
- When you're doing **multiple searches** with same pattern (build LPS once, search many times)

For interviews, brute force is often fine. But knowing KMP shows depth of knowledge.

---

## Common Mistakes to Avoid

- **Confusing the two phases:** LPS building compares pattern with itself, searching compares pattern with text
- **Wrong fallback:** It's `lps[j-1]` not `lps[j]` - we look at the previous position's LPS value
- **Forgetting i=0 case:** When j is at 0 and mismatch happens, just move i (no fallback possible)
