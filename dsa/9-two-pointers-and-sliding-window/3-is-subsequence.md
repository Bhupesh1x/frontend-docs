# Is Subsequence

## Problem

```
Given two strings s and t, return true if s is a subsequence of t, or false otherwise.

A subsequence is formed by deleting some (or no) characters from a string 
WITHOUT changing the order of remaining characters.

Example: "ace" is a subsequence of "abcde" (delete b, d)
         "aec" is NOT a subsequence of "abcde" (order is wrong - c comes before e)
```

## Examples

**Example 1:**
```
Input: s = "abc", t = "ahbgdc"
Output: true
Why? a...b...c exists in order → a_h_b_g_d_c
```

**Example 2:**
```
Input: s = "axc", t = "ahbgdc"
Output: false
Why? 'x' doesn't exist in t at all
```

---

## How I Think About This Problem

The key word here is **"order matters"**. I need to find all characters of `s` inside `t`, but they must appear in the same sequence.

Simple approach with two pointers:
- Pointer `i` walks through `s` (the subsequence we're looking for)
- Pointer `j` walks through `t` (the main string)

The logic:
1. Move through `t` one character at a time
2. Whenever `t[j]` matches `s[i]`, move `i` forward (found one character!)
3. Always move `j` forward (keep scanning `t`)
4. At the end, if `i` reached the end of `s`, we found all characters in order

**Why this works:**

We're being greedy - whenever we find a matching character, we take it. Since we only move forward in both strings, we naturally maintain the order.

Think of it like checking off items from a shopping list while walking through a store - you only move forward through the aisles.

---

## Code

```js
/**
 * @param {string} s
 * @param {string} t
 * @return {boolean}
 */
var isSubsequence = function (s, t) {
  let i = 0; // pointer for s (subsequence)
  let j = 0; // pointer for t (main string)

  while (j < t.length) {
    if (s[i] === t[j]) {
      // Found a match, move to next character in s
      i = i + 1;
    }
    // Always move forward in t
    j = j + 1;
  }

  // If i reached the end of s, we found all characters
  return i === s.length;
};
```

---

## Dry Run

**Input:** `s = "abc"`, `t = "ahbgdc"`

| Step | `i` | `j` | `s[i]` | `t[j]` | Match? | Action |
|------|-----|-----|--------|--------|--------|--------|
| Init | 0 | 0 | 'a' | 'a' | — | start |
| 1 | 0 | 0 | 'a' | 'a' | ✅ Yes | i++, j++ |
| 2 | 1 | 1 | 'b' | 'h' | ❌ No | j++ |
| 3 | 1 | 2 | 'b' | 'b' | ✅ Yes | i++, j++ |
| 4 | 2 | 3 | 'c' | 'g' | ❌ No | j++ |
| 5 | 2 | 4 | 'c' | 'd' | ❌ No | j++ |
| 6 | 2 | 5 | 'c' | 'c' | ✅ Yes | i++, j++ |
| End | 3 | 6 | — | — | — | loop ends |

**Result:** `i = 3`, `s.length = 3` → `i === s.length` → **true** ✓

Found all characters of "abc" in order inside "ahbgdc"!

---

**Another Example:** `s = "axc"`, `t = "ahbgdc"`

| Step | `i` | `j` | `s[i]` | `t[j]` | Match? | Action |
|------|-----|-----|--------|--------|--------|--------|
| Init | 0 | 0 | 'a' | 'a' | — | start |
| 1 | 0 | 0 | 'a' | 'a' | ✅ Yes | i++, j++ |
| 2 | 1 | 1 | 'x' | 'h' | ❌ No | j++ |
| 3 | 1 | 2 | 'x' | 'b' | ❌ No | j++ |
| 4 | 1 | 3 | 'x' | 'g' | ❌ No | j++ |
| 5 | 1 | 4 | 'x' | 'd' | ❌ No | j++ |
| 6 | 1 | 5 | 'x' | 'c' | ❌ No | j++ |
| End | 1 | 6 | — | — | — | loop ends |

**Result:** `i = 1`, `s.length = 3` → `i !== s.length` → **false** ✓

Never found 'x', so "axc" is not a subsequence.

---

## Visual Dry Run

![Dry Run](./assets/3-is-subsequence-dry-run.png)

---

## Complexity

| | Value | Why |
|--|-------|-----|
| **Time** | O(n) | We go through `t` once, where n = length of t |
| **Space** | O(1) | Just two pointer variables |

---

## Quick Recall Points

1. **Two pointers** - one for each string, both move forward only
2. **Match found?** Move both pointers
3. **No match?** Only move the `t` pointer (keep searching)
4. **Final check:** Did `i` reach the end of `s`?
5. **Order is automatic** - since we only move forward, order is preserved

---

## Edge Cases

- **Empty `s`:** Always true (empty string is subsequence of anything)
- **Empty `t`:** False (unless `s` is also empty)
- **`s` longer than `t`:** Always false (can't find more characters than available)

---

## Common Mistakes to Avoid

- **Moving `i` even when no match:** Only increment `i` when characters match
- **Forgetting the final check:** The answer is `i === s.length`, not just whether loop completed
- **Confusing subsequence with substring:** Subsequence can skip characters, substring must be continuous
