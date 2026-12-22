# Binary Tree Preorder Traversal (Recursion)

## Problem

Given the root of a binary tree, return the preorder traversal of its nodes' values.

**Examples:**

```
Input: root = [1,null,2,3]
Output: [1,2,3]

Input: root = [1,2,3,4,5,null,8,null,null,6,7,9]
Output: [1,2,4,5,6,7,3,8,9]

Input: root = []
Output: []

Input: root = [1]
Output: [1]
```

![tree-question](./assets/tree-question.png)

---

## What is Preorder Traversal?

In preorder, we visit nodes in this order: **Root → Left → Right**

Think of it like this - you first look at yourself, then go left as far as you can, then come back and go right.

The word "pre" means before - so we process the current node BEFORE going to its children.

---

## My Approach

The idea is simple:

1. Create an empty array to store results
2. For each node, do three things:
   - Add current node's value to array (this is the "pre" part - we do it first)
   - Go to left child (if exists)
   - Go to right child (if exists)
3. Base case: if node is null, just return (nothing to do)

We use recursion because it naturally handles the "go deep, then come back" pattern of tree traversal.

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

var preorderTraversal = function (root) {
  let ans = [];

  function traversal(node) {
    // Base case: nothing to process
    if (!node) return;

    // Step 1: Process current node first (PRE-order)
    ans.push(node.val);

    // Step 2: Go left
    if (node.left) traversal(node.left);

    // Step 3: Go right
    if (node.right) traversal(node.right);
  }

  traversal(root);
  return ans;
};
```

---

## Why This Works

The recursion automatically handles the backtracking for us. When we call `traversal(node.left)`, it will:
- Go to the left child
- Process that entire left subtree (following the same preorder rule)
- Return back to us
- Then we call `traversal(node.right)` to do the same for right side

It's like telling someone: "First write down your name, then ask everyone on your left to do the same, then ask everyone on your right."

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

| Step | Current Node | Action | ans Array | Next |
|------|--------------|--------|-----------|------|
| 1 | 1 | Push 1, go left | `[1]` | left is null, skip |
| 2 | 1 | Go right | `[1]` | move to node 2 |
| 3 | 2 | Push 2, go left | `[1, 2]` | move to node 3 |
| 4 | 3 | Push 3, go left | `[1, 2, 3]` | left is null, skip |
| 5 | 3 | Go right | `[1, 2, 3]` | right is null, skip |
| 6 | 3 | Return to 2 | `[1, 2, 3]` | backtrack |
| 7 | 2 | Go right | `[1, 2, 3]` | right is null, skip |
| 8 | 2 | Return to 1 | `[1, 2, 3]` | backtrack |
| Done | - | Return ans | `[1, 2, 3]` | ✅ |

**Output:** `[1, 2, 3]`

---

## Visual Dry Run

![Preorder Traversal Dry Run](./assets/3-preorder-traversal-dry-run.png)

---

## Complexity

| Type | Value | Why |
|------|-------|-----|
| Time | O(n) | We visit each node exactly once |
| Space | O(h) | Recursion stack goes as deep as tree height (h). Worst case O(n) for skewed tree, O(log n) for balanced tree |

---

## Key Takeaways

- **Preorder = Root → Left → Right** (process yourself first, then children)
- Use recursion when you need to "go deep and come back" - it handles backtracking automatically
- The base case `if (!node) return` stops us from going into null nodes
- We push the value BEFORE recursive calls - that's what makes it "pre" order

---

## Related Problems

- [4. Inorder Traversal](./4-inorder-traversal.md) - Left → Root → Right
- [5. Postorder Traversal](./5-postorder-traversal.md) - Left → Right → Root
- [6. Preorder with Iteration](./6-preorder-traversal-with-iteration.md) - Same logic but using stack
