# Permutation in String

## Problem

```
Given two strings s1 and s2, return true if s2 contains a permutation of s1, 
or false otherwise.

A permutation is a rearrangement of all the characters of a string.
In other words, return true if one of s1's permutations is a substring of s2.
```

## Examples

**Example 1:**
```
Input: s1 = "ab", s2 = "eidbaooo"
Output: true

Why? s2 contains "ba" which is a permutation of "ab"
     "ba" has same characters as "ab", just rearranged
```

**Example 2:**
```
Input: s1 = "ab", s2 = "eidboaoo"
Output: false

Why? No substring of s2 has exactly one 'a' and one 'b' together
     "oa" is there but that's 'o' and 'a', not 'a' and 'b'
```

**Example 3:**
```
Input: s1 = "adc", s2 = "dcda"
Output: true

Why? "dcd" - no, "cda" - yes! Same as "adc" rearranged
```

---

## How I Think About This Problem

This is a **fixed-size sliding window** problem. The window size is always equal to `s1.length`.

### The Key Insight

Two strings are permutations of each other if they have **exactly the same character frequencies**. So:
- "ab" → {a:1, b:1}
- "ba" → {b:1, a:1}
- Same frequencies = permutation!

### The Strategy

1. Create a frequency map for s1 (this is what we're looking for)
2. Create a frequency map for the first window of s2 (size = s1.length)
3. Compare the two maps - if same, found it!
4. Slide the window: add new char on right, remove old char on left
5. Compare again after each slide
6. If any window matches, return true

---

## Code

```js
/**
 * @param {string} s1
 * @param {string} s2
 * @return {boolean}
 */
var checkInclusion = function (s1, s2) {
  let mapW = new Map();  // map for s1 (what we want)
  let mapS = new Map();  // map for current window in s2

  const winLength = s1.length;

  // Edge case: s1 longer than s2
  if (winLength > s2.length) return false;

  // Build frequency map for s1
  for (let i = 0; i < winLength; i++) {
    const val = mapW.get(s1[i]);
    mapW.set(s1[i], val ? val + 1 : 1);
  }

  // Build frequency map for initial window in s2
  for (let i = 0; i < winLength; i++) {
    const valS = mapS.get(s2[i]);
    mapS.set(s2[i], valS ? valS + 1 : 1);
  }

  // Check if initial window matches
  if (isMapSame(mapS, mapW)) {
    return true;
  }

  // Slide the window
  let i = 0;
  let j = winLength - 1;

  while (j < s2.length - 1) {
    // Move window right
    j = j + 1;
    
    // Add new char (s2[j]) to window map
    const rightVal = mapS.get(s2[j]);
    mapS.set(s2[j], rightVal ? rightVal + 1 : 1);

    // Remove old char (s2[i]) from window map
    const leftVal = mapS.get(s2[i]);
    if (leftVal > 1) {
      mapS.set(s2[i], leftVal - 1);
    } else {
      mapS.delete(s2[i]);  // remove key if count becomes 0
    }

    i = i + 1;

    // Check if current window matches
    if (isMapSame(mapS, mapW)) {
      return true;
    }
  }

  return false;
};

function isMapSame(mapS, mapW) {
  // Different sizes = definitely not same
  if (mapS.size !== mapW.size) {
    return false;
  }

  // Check each key-value pair
  for (let [key, val] of mapS) {
    if (mapW.get(key) !== val) {
      return false;
    }
  }

  return true;
}
```

---

## 🔍 Dry Run

**Input:** `s1 = "ab"`, `s2 = "eidbaooo"`

**Step 1: Build maps**
- `mapW` (s1): `{a:1, b:1}`
- Window size: 2

| Step | `i` | `j` | Window | `mapS` State | Match? | Action |
|------|-----|-----|--------|--------------|--------|--------|
| Init | 0 | 1 | "ei" | {e:1, i:1} | ❌ | initial window |
| 1 | 1 | 2 | "id" | {i:1, d:1} | ❌ | add 'd', remove 'e' |
| 2 | 2 | 3 | "db" | {d:1, b:1} | ❌ | add 'b', remove 'i' |
| 3 | 3 | 4 | "ba" | {b:1, a:1} | ✅ | add 'a', remove 'd' |

**Return:** `true` ✓

### Step-by-step breakdown:

```
s2 = "e i d b a o o o"
      0 1 2 3 4 5 6 7

Window 1: [e,i] → {e:1, i:1} vs {a:1, b:1} → ❌
Window 2: [i,d] → {i:1, d:1} vs {a:1, b:1} → ❌
Window 3: [d,b] → {d:1, b:1} vs {a:1, b:1} → ❌
Window 4: [b,a] → {b:1, a:1} vs {a:1, b:1} → ✅ Found!
```

---

**Another Example:** `s1 = "ab"`, `s2 = "eidboaoo"`

| Step | `i` | `j` | Window | `mapS` State | Match? | Action |
|------|-----|-----|--------|--------------|--------|--------|
| Init | 0 | 1 | "ei" | {e:1, i:1} | ❌ | initial window |
| 1 | 1 | 2 | "id" | {i:1, d:1} | ❌ | slide |
| 2 | 2 | 3 | "db" | {d:1, b:1} | ❌ | slide |
| 3 | 3 | 4 | "bo" | {b:1, o:1} | ❌ | slide |
| 4 | 4 | 5 | "oa" | {o:1, a:1} | ❌ | slide |
| 5 | 5 | 6 | "ao" | {a:1, o:1} | ❌ | slide |
| 6 | 6 | 7 | "oo" | {o:2} | ❌ | slide |

**Return:** `false` ✓

Notice: "oa" has 'a' but no 'b'. "bo" has 'b' but no 'a'. They never appear together!

---

## Visual Dry Run

![Dry Run](./assets/12-permutation-in-string-dry-run.png)

---

## Complexity

| | Value | Why |
|--|-------|-----|
| **Time** | O(n × 26) | We slide through s2 once, but map comparison takes O(26) worst case |
| **Space** | O(26) → O(1) | Maps store at most 26 lowercase letters |

Where n = length of s2

**Note:** Can be optimized to O(n) using a "matches" counter instead of comparing maps.

---

## Quick Recall Points

1. **Fixed-size sliding window** - window size = s1.length
2. **Two frequency maps** - one for s1 (target), one for current window
3. **Slide operation:** add new char on right, remove old char on left
4. **Delete key** when count becomes 0 (important for map comparison!)
5. **Maps are equal** if same size AND all key-value pairs match

---

## Why Delete Key When Count is 0?

```js
// Without deletion:
mapS = {a:1, b:0}  // size = 2
mapW = {a:1}       // size = 1
// sizes differ → returns false (even though functionally same)

// With deletion:
mapS = {a:1}       // size = 1
mapW = {a:1}       // size = 1
// sizes match, values match → returns true ✓
```

This is why we delete the key instead of setting it to 0.

---

## Common Mistakes to Avoid

- **Forgetting edge case:** s1 longer than s2 → impossible, return false
- **Not deleting zero-count keys:** Causes wrong map comparison
- **Off-by-one in loop:** Loop should run while `j < s2.length - 1` since we do `j+1` inside
- **Wrong window size:** Window must be exactly s1.length

---

## Optimized Version (O(n) Time)

Instead of comparing maps every time, track how many characters have matching counts:

```js
var checkInclusion = function(s1, s2) {
    if (s1.length > s2.length) return false;
    
    const s1Count = new Array(26).fill(0);
    const s2Count = new Array(26).fill(0);
    
    // Build initial counts
    for (let i = 0; i < s1.length; i++) {
        s1Count[s1.charCodeAt(i) - 97]++;
        s2Count[s2.charCodeAt(i) - 97]++;
    }
    
    // Count matching character frequencies
    let matches = 0;
    for (let i = 0; i < 26; i++) {
        if (s1Count[i] === s2Count[i]) matches++;
    }
    
    // Slide window
    for (let i = 0; i < s2.length - s1.length; i++) {
        if (matches === 26) return true;
        
        // Add right char
        let rightIdx = s2.charCodeAt(i + s1.length) - 97;
        s2Count[rightIdx]++;
        if (s2Count[rightIdx] === s1Count[rightIdx]) matches++;
        else if (s2Count[rightIdx] === s1Count[rightIdx] + 1) matches--;
        
        // Remove left char
        let leftIdx = s2.charCodeAt(i) - 97;
        s2Count[leftIdx]--;
        if (s2Count[leftIdx] === s1Count[leftIdx]) matches++;
        else if (s2Count[leftIdx] === s1Count[leftIdx] - 1) matches--;
    }
    
    return matches === 26;
};
```

**Key idea:** Instead of comparing 26 values every time, just track how many are currently matching. When we add/remove a char, only update the match count for that specific character.

---

## Pattern: Fixed-Size Sliding Window

This is a classic fixed-size window pattern. Similar problems:
- Find all anagrams in a string
- Minimum window substring (variable size)
- Longest repeating character replacement

The template for fixed-size window:
```js
// Build initial window
for (let i = 0; i < windowSize; i++) {
    // add s[i] to window state
}

// Check initial window
if (isValid()) return result;

// Slide window
for (let i = windowSize; i < n; i++) {
    // add s[i] to window (right side)
    // remove s[i - windowSize] from window (left side)
    // check if valid
}
```
