# Tree Traversals

Tree traversal means visiting every node in the tree exactly once. There are 3 main ways to do this - Preorder, Inorder, and Postorder. The names tell you when you visit the root node.

Let's use this tree for all examples:

```
        1
       / \
      2   3
     / \
    4   5
```

---

## Preorder (Root → Left → Right)

**Simple rule:** Visit root first, then go left, then go right.

Think of it like: "I'll note down what I see first, then explore left side, then right side."

### Code

```js
function preorder(root, result = []) {
    if (root === null) return result;
    
    result.push(root.val);    // Visit root first
    preorder(root.left, result);   // Then go left
    preorder(root.right, result);  // Then go right
    
    return result;
}
```

### 🔍 Dry Run

```
        1
       / \
      2   3
     / \
    4   5
```

| Step | Current Node | Action | Output So Far | Next Call |
|------|--------------|--------|---------------|-----------|
| 1 | 1 | Print 1 | `1` | Go left → node 2 |
| 2 | 2 | Print 2 | `1 2` | Go left → node 4 |
| 3 | 4 | Print 4 | `1 2 4` | Go left → null |
| 4 | null | Return | `1 2 4` | Back to 4, go right → null |
| 5 | null | Return | `1 2 4` | Back to 2, go right → node 5 |
| 6 | 5 | Print 5 | `1 2 4 5` | Go left → null |
| 7 | null | Return | `1 2 4 5` | Back to 5, go right → null |
| 8 | null | Return | `1 2 4 5` | Back to 1, go right → node 3 |
| 9 | 3 | Print 3 | `1 2 4 5 3` | Go left → null |
| 10 | null | Return | `1 2 4 5 3` | Back to 3, go right → null |
| Done | — | — | `1 2 4 5 3` | Finished! |

**Output:** `1 2 4 5 3`

![preorder-traversal](./assets/preorder-traversal.png)

---

## Inorder (Left → Root → Right)

**Simple rule:** Go left first, then visit root, then go right.

Think of it like: "First finish the left side completely, then note down current node, then do right side."

**Fun fact:** For a Binary Search Tree (BST), inorder traversal gives nodes in sorted order!

### Code

```js
function inorder(root, result = []) {
    if (root === null) return result;
    
    inorder(root.left, result);    // First go left
    result.push(root.val);         // Then visit root
    inorder(root.right, result);   // Then go right
    
    return result;
}
```

### 🔍 Dry Run

```
        1
       / \
      2   3
     / \
    4   5
```

| Step | Current Node | Action | Output So Far | What's Happening |
|------|--------------|--------|---------------|------------------|
| 1 | 1 | Go left | `` | Don't print yet, go to node 2 |
| 2 | 2 | Go left | `` | Don't print yet, go to node 4 |
| 3 | 4 | Go left | `` | Go to null |
| 4 | null | Return | `` | Back to node 4 |
| 5 | 4 | Print 4 | `4` | Now print! Then go right → null |
| 6 | null | Return | `4` | Back to node 2 |
| 7 | 2 | Print 2 | `4 2` | Now print! Then go right → node 5 |
| 8 | 5 | Go left | `4 2` | Go to null |
| 9 | null | Return | `4 2` | Back to node 5 |
| 10 | 5 | Print 5 | `4 2 5` | Now print! Then go right → null |
| 11 | null | Return | `4 2 5` | Back to node 1 |
| 12 | 1 | Print 1 | `4 2 5 1` | Now print! Then go right → node 3 |
| 13 | 3 | Go left | `4 2 5 1` | Go to null |
| 14 | null | Return | `4 2 5 1` | Back to node 3 |
| 15 | 3 | Print 3 | `4 2 5 1 3` | Now print! Then go right → null |
| Done | — | — | `4 2 5 1 3` | Finished! |

**Output:** `4 2 5 1 3`

![inorder-traversal](./assets/inorder-traversal.png)

---

## Postorder (Left → Right → Root)

**Simple rule:** Go left first, then right, then visit root at the end.

Think of it like: "Finish all children first, then note down parent." This is useful when you want to delete a tree (delete children before parent) or calculate folder sizes (need child sizes first).

### Code

```js
function postorder(root, result = []) {
    if (root === null) return result;
    
    postorder(root.left, result);   // First go left
    postorder(root.right, result);  // Then go right
    result.push(root.val);          // Visit root at the end
    
    return result;
}
```

### 🔍 Dry Run

```
        1
       / \
      2   3
     / \
    4   5
```

| Step | Current Node | Action | Output So Far | What's Happening |
|------|--------------|--------|---------------|------------------|
| 1 | 1 | Go left | `` | Don't print, go to node 2 |
| 2 | 2 | Go left | `` | Don't print, go to node 4 |
| 3 | 4 | Go left | `` | Go to null |
| 4 | null | Return | `` | Back to node 4 |
| 5 | 4 | Go right | `` | Go to null |
| 6 | null | Return | `` | Back to node 4 |
| 7 | 4 | Print 4 | `4` | Left & right done, now print! |
| 8 | 2 | Go right | `4` | Back to 2, now go to node 5 |
| 9 | 5 | Go left | `4` | Go to null |
| 10 | null | Return | `4` | Back to node 5 |
| 11 | 5 | Go right | `4` | Go to null |
| 12 | null | Return | `4` | Back to node 5 |
| 13 | 5 | Print 5 | `4 5` | Left & right done, now print! |
| 14 | 2 | Print 2 | `4 5 2` | Left & right done, now print! |
| 15 | 1 | Go right | `4 5 2` | Back to 1, now go to node 3 |
| 16 | 3 | Go left | `4 5 2` | Go to null |
| 17 | null | Return | `4 5 2` | Back to node 3 |
| 18 | 3 | Go right | `4 5 2` | Go to null |
| 19 | null | Return | `4 5 2` | Back to node 3 |
| 20 | 3 | Print 3 | `4 5 2 3` | Left & right done, now print! |
| 21 | 1 | Print 1 | `4 5 2 3 1` | Left & right done, now print! |
| Done | — | — | `4 5 2 3 1` | Finished! |

**Output:** `4 5 2 3 1`

![postorder-traversal](./assets/postorder-traversal.png)

---

## Quick Summary

| Traversal | Order | When to Print | Output for Our Tree |
|-----------|-------|---------------|---------------------|
| Preorder | Root → Left → Right | Before going to children | `1 2 4 5 3` |
| Inorder | Left → Root → Right | After left, before right | `4 2 5 1 3` |
| Postorder | Left → Right → Root | After both children | `4 5 2 3 1` |

## Easy Way to Remember

- **Pre** = root comes **before** (pre) everything
- **In** = root comes **in** the middle
- **Post** = root comes **after** (post) everything

---

## Time & Space Complexity

For all three traversals:

| | Value | Why |
|--|-------|-----|
| Time | O(n) | We visit each node exactly once |
| Space | O(h) | Recursion stack goes as deep as tree height. Worst case O(n) for skewed tree, O(log n) for balanced tree |
