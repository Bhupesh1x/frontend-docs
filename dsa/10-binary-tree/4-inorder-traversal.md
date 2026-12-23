# Binary Tree Inorder Traversal (Recursion)

## Problem

Given the root of a binary tree, return the inorder traversal of its nodes' values.

**Examples:**

```
Input: root = [1,null,2,3]
Output: [1,3,2]

Input: root = [1,2,3,4,5,null,8,null,null,6,7,9]
Output: [4,2,6,5,7,1,3,9,8]

Input: root = []
Output: []

Input: root = [1]
Output: [1]
```

![tree-question](./assets/tree-question.png)

---

## What is Inorder Traversal?

In inorder, we visit nodes in this order: **Left → Root → Right**

Think of it like this - you first go as far left as possible, then look at yourself, then go right.

The word "in" means in-between - so we process the current node IN BETWEEN its left and right children.

**Fun fact:** For a Binary Search Tree (BST), inorder traversal gives you nodes in sorted order!

---

## My Approach

The idea is straightforward:

1. Create an empty array to store results
2. For each node, do three things in this exact order:
   - Go to left child first (if exists)
   - Add current node's value to array (this is the "in" part - we do it in the middle)
   - Go to right child (if exists)
3. Base case: if node is null, just return

The key difference from preorder is WHEN we push the value - here we push AFTER going left but BEFORE going right.

---

## Code

```js
/**
 * Definition for a binary tree node.
 * function TreeNode(val, left, right) {
 *     this.val = (val===undefined ? 0 : val)
 *     this.left = (left===undefined ? null : left)
 *     this.right = (right===undefined ? null : right)
 * }
 */

var inorderTraversal = function (root) {
  let ans = [];

  function traversal(node) {
    // Base case: nothing to process
    if (!node) return;

    // Step 1: Go left first
    if (node.left) traversal(node.left);

    // Step 2: Process current node (IN-order - in the middle)
    ans.push(node.val);

    // Step 3: Go right
    if (node.right) traversal(node.right);
  }

  traversal(root);
  return ans;
};
```

---

## Why This Works

The recursion handles the "go deep left, come back, then go right" pattern for us. When we call `traversal(node.left)`:
- It goes all the way down the left side
- Processes nodes as it comes back up
- Then we add our current node
- Then we go right and repeat

It's like saying: "First let everyone on your left speak, then you speak, then let everyone on your right speak."

---

## Dry Run

**Input Tree:**
```
        1
         \
          2
         /
        3
```

This is `[1, null, 2, 3]` in array form.

| Step | Current Node | Action | ans Array | What's Happening |
|------|--------------|--------|-----------|------------------|
| 1 | 1 | Go left | `[]` | left is null, skip |
| 2 | 1 | Push 1 | `[1]` | now process myself |
| 3 | 1 | Go right | `[1]` | move to node 2 |
| 4 | 2 | Go left | `[1]` | move to node 3 |
| 5 | 3 | Go left | `[1]` | left is null, skip |
| 6 | 3 | Push 3 | `[1, 3]` | now process myself |
| 7 | 3 | Go right | `[1, 3]` | right is null, skip |
| 8 | 3 | Return to 2 | `[1, 3]` | backtrack |
| 9 | 2 | Push 2 | `[1, 3, 2]` | now process myself |
| 10 | 2 | Go right | `[1, 3, 2]` | right is null, skip |
| Done | - | Return ans | `[1, 3, 2]` | ✅ |

**Output:** `[1, 3, 2]`

Notice how node 1 was processed BEFORE node 3 because 1 has no left child, so it immediately processes itself.

---

## Visual Dry Run

![Inorder Traversal Dry Run](./assets/4-inorder-traversal-dry-run.png)

---

## Complexity

| Type | Value | Why |
|------|-------|-----|
| Time | O(n) | We visit each node exactly once |
| Space | O(h) | Recursion stack depth equals tree height. Worst case O(n) for skewed tree, O(log n) for balanced tree |

---

## Preorder vs Inorder - Quick Comparison

| Aspect | Preorder | Inorder |
|--------|----------|---------|
| Order | Root → Left → Right | Left → Root → Right |
| When to push | BEFORE going to children | AFTER left, BEFORE right |
| Use case | Copy a tree, prefix expression | BST gives sorted order |

The only code difference is the position of `ans.push(node.val)` - before or after the left recursive call.

---

## Key Takeaways

- **Inorder = Left → Root → Right** (go left first, process yourself in the middle)
- For BST, inorder gives you sorted values - this is a common interview question!
- The only difference from preorder is WHERE we put the `push` statement
- We push AFTER the left recursion returns, but BEFORE going right

---

## Related Problems

- [3. Preorder Traversal](./3-preorder-traversal.md) - Root → Left → Right
- [5. Postorder Traversal](./5-postorder-traversal.md) - Left → Right → Root
- [7. Inorder with Iteration](./7-inorder-traversal-with-iteration.md) - Same logic but using stack
