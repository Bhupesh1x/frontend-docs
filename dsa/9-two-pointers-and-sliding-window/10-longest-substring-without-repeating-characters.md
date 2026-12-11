# Longest Substring Without Repeating Characters

## Problem

```
Given a string s, find the length of the longest substring without repeating characters.

Substring = continuous sequence of characters
No repeating = each character appears only once in the substring
```

## Examples

**Example 1:**
```
Input: s = "abcabcbb"
Output: 3

Why? "abc" is the longest substring without repeating characters
     Other valid substrings: "bca", "cab" (all length 3)
```

**Example 2:**
```
Input: s = "bbbbb"
Output: 1

Why? Every character is 'b', so longest unique substring is just "b"
```

**Example 3:**
```
Input: s = "pwwkew"
Output: 3

Why? "wke" is the answer (length 3)
     Note: "pwke" is a subsequence, not a substring (not continuous)
```

**Example 4:**
```
Input: s = "abcdeafbdgcbb"
Output: 7

Why? "eafbdgc" is the longest unique substring
```

---

## How I Think About This Problem

This is a classic **sliding window** problem. We maintain a window of unique characters and try to expand it as much as possible.

### The Strategy

1. Use two pointers: `left` (window start) and `right` (window end)
2. Expand window by moving `right`
3. When we hit a duplicate, shrink window by moving `left`
4. Track the maximum window size seen

### The Key Insight

We use a **HashMap** to store each character's last seen index. This lets us:
- Check if a character is duplicate in O(1)
- Know exactly where to move `left` when we find a duplicate

**Important:** A character is only a "problem" if its previous occurrence is **inside** our current window. If it's outside the window, we don't care.

---

## Code

```js
/**
 * @param {string} s
 * @return {number}
 */
var lengthOfLongestSubstring = function (s) {
  let left = 0;
  let right = 0;
  let maxLength = 0;
  let charIndex = new Map(); // stores character -> last seen index

  while (right < s.length) {
    const char = s[right];
    const lastSeenAt = charIndex.get(char);

    // If character was seen AND its last position is within our window
    if (charIndex.has(char) && lastSeenAt >= left) {
      // Move left pointer past the duplicate
      left = lastSeenAt + 1;
    }

    // Update character's position
    charIndex.set(char, right);
    
    // Move right pointer
    right++;

    // Update max length
    const windowSize = right - left;
    maxLength = Math.max(maxLength, windowSize);
  }

  return maxLength;
};
```

---

## Dry Run

**Input:** `s = "abcabcbb"`

| Step | `left` | `right` | `char` | `lastSeenAt` | In Window? | Action | Window | `maxLength` |
|------|--------|---------|--------|--------------|------------|--------|--------|-------------|
| Init | 0 | 0 | — | — | — | — | "" | 0 |
| 1 | 0 | 0 | 'a' | undefined | — | set a→0 | "a" | 1 |
| 2 | 0 | 1 | 'b' | undefined | — | set b→1 | "ab" | 2 |
| 3 | 0 | 2 | 'c' | undefined | — | set c→2 | "abc" | **3** |
| 4 | 0 | 3 | 'a' | 0 | ✅ (0 >= 0) | left=1, set a→3 | "bca" | 3 |
| 5 | 1 | 4 | 'b' | 1 | ✅ (1 >= 1) | left=2, set b→4 | "cab" | 3 |
| 6 | 2 | 5 | 'c' | 2 | ✅ (2 >= 2) | left=3, set c→5 | "abc" | 3 |
| 7 | 3 | 6 | 'b' | 4 | ✅ (4 >= 3) | left=5, set b→6 | "cb" | 3 |
| 8 | 5 | 7 | 'b' | 6 | ✅ (6 >= 5) | left=7, set b→7 | "b" | 3 |

**Return:** `3` ✓

---

**Another Example:** `s = "abba"`

| Step | `left` | `right` | `char` | `lastSeenAt` | In Window? | Action | Window | `maxLength` |
|------|--------|---------|--------|--------------|------------|--------|--------|-------------|
| 1 | 0 | 0 | 'a' | — | — | set a→0 | "a" | 1 |
| 2 | 0 | 1 | 'b' | — | — | set b→1 | "ab" | 2 |
| 3 | 0 | 2 | 'b' | 1 | ✅ | left=2, set b→2 | "b" | 2 |
| 4 | 2 | 3 | 'a' | 0 | ❌ (0 < 2) | set a→3 | "ba" | 2 |

**Key moment at step 4:** 'a' was seen at index 0, but our window starts at index 2. So index 0 is **outside** our window - we don't need to shrink!

**Return:** `2` ✓

---

## Visual Dry Run

![Dry Run](./assets/10-longest-substring-without-repeating-characters-dry-run.png)

---

## Complexity

| | Value | Why |
|--|-------|-----|
| **Time** | O(n) | Each character is visited at most twice (once by right, once by left) |
| **Space** | O(min(n, m)) | HashMap stores at most min(string length, alphabet size) entries |

---

## Quick Recall Points

1. **Sliding window** with two pointers (left, right)
2. **HashMap stores** `character → last seen index`
3. **Duplicate check:** `map.has(char) && lastSeenAt >= left`
4. **On duplicate:** Move `left = lastSeenAt + 1`
5. **Window size:** `right - left` (after incrementing right)
6. **Important:** Only care about duplicates INSIDE current window

---

## Why `lastSeenAt >= left` Matters

```
String: "abba"
        0123

After processing "abb":
- Window is [2, 2] = "b"
- Map: {a: 0, b: 2}

Now at index 3, we see 'a':
- lastSeenAt = 0
- left = 2
- Is 0 >= 2? NO!
- So 'a' at index 0 is OUTSIDE our window, we ignore it

Without this check, we'd wrongly move left to 1, breaking our logic.
```

---

## Common Mistakes to Avoid

- **Forgetting the window check:** Must check `lastSeenAt >= left`, not just if character exists in map
- **Wrong window size calculation:** It's `right - left` after incrementing right, or `right - left + 1` before incrementing
- **Not updating map:** Even when character is duplicate, update its position to current index
- **Off-by-one:** When moving left, it's `lastSeenAt + 1` (move PAST the duplicate)

---

## Pattern: Sliding Window with HashMap

This pattern appears in many problems:
- Longest substring with at most K distinct characters
- Minimum window substring
- Find all anagrams

The template:
```js
while (right < n) {
  // Add s[right] to window
  
  // While window is invalid, shrink from left
  
  // Update result
  
  right++;
}
```
