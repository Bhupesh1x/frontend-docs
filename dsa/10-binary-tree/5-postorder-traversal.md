# Binary Tree Postorder Traversal (Recursion)

## Problem

Given the root of a binary tree, return the postorder traversal of its nodes' values.

**Examples:**

```
Input: root = [1,null,2,3]
Output: [3,2,1]

Input: root = [1,2,3,4,5,null,8,null,null,6,7,9]
Output: [4,6,7,5,2,9,8,3,1]

Input: root = []
Output: []

Input: root = [1]
Output: [1]
```

![tree-question](./assets/tree-question.png)

---

## What is Postorder Traversal?

In postorder, we visit nodes in this order: **Left → Right → Root**

Think of it like this - you first handle all your children (left then right), and only then you deal with yourself.

The word "post" means after - so we process the current node AFTER processing both children.

**Use case:** Postorder is useful when you need to process children before the parent - like calculating folder sizes (you need subfolder sizes first) or deleting a tree (delete children before parent).

---

## My Approach

The idea is simple:

1. Create an empty array to store results
2. For each node, do three things in this exact order:
   - Go to left child first (if exists)
   - Go to right child (if exists)
   - Add current node's value to array (this is the "post" part - we do it last)
3. Base case: if node is null, just return

The key thing is we push the value AFTER both recursive calls are done. That's what makes it "post" order.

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

var postorderTraversal = function (root) {
  let ans = [];

  function traversal(node) {
    // Base case: nothing to process
    if (!node) return;

    // Step 1: Go left first
    if (node.left) traversal(node.left);

    // Step 2: Go right
    if (node.right) traversal(node.right);

    // Step 3: Process current node LAST (POST-order)
    ans.push(node.val);
  }

  traversal(root);
  return ans;
};
```

---

## Why This Works

The recursion handles the "finish all children first, then process yourself" pattern. When we call the recursive functions:
- First, we completely finish the left subtree
- Then, we completely finish the right subtree
- Only after BOTH are done, we add our value

It's like saying: "Let everyone on your left speak, then everyone on your right speak, and only after everyone is done, you speak last."

This is why the root is always LAST in postorder output - it waits for everyone else!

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
| 2 | 1 | Go right | `[]` | move to node 2 |
| 3 | 2 | Go left | `[]` | move to node 3 |
| 4 | 3 | Go left | `[]` | left is null, skip |
| 5 | 3 | Go right | `[]` | right is null, skip |
| 6 | 3 | Push 3 | `[3]` | both children done, now process myself |
| 7 | 3 | Return to 2 | `[3]` | backtrack |
| 8 | 2 | Go right | `[3]` | right is null, skip |
| 9 | 2 | Push 2 | `[3, 2]` | both children done, now process myself |
| 10 | 2 | Return to 1 | `[3, 2]` | backtrack |
| 11 | 1 | Push 1 | `[3, 2, 1]` | both children done, now process myself |
| Done | - | Return ans | `[3, 2, 1]` | ✅ |

**Output:** `[3, 2, 1]`

Notice how node 1 (root) is processed LAST - it had to wait for all its children to finish first.

---

## Visual Dry Run

![Postorder Traversal Dry Run](./assets/5-postorder-traversal-dry-run.png)

---

## Complexity

| Type | Value | Why |
|------|-------|-----|
| Time | O(n) | We visit each node exactly once |
| Space | O(h) | Recursion stack depth equals tree height. Worst case O(n) for skewed tree, O(log n) for balanced tree |

---

## All Three Traversals - Quick Comparison

| Traversal | Order | When to Push | Root Position in Output |
|-----------|-------|--------------|------------------------|
| Preorder | Root → Left → Right | Before both children | First |
| Inorder | Left → Root → Right | After left, before right | Middle |
| Postorder | Left → Right → Root | After both children | Last |

The ONLY code difference is where you put `ans.push(node.val)`:
- **Preorder:** Before both recursive calls
- **Inorder:** Between the two recursive calls  
- **Postorder:** After both recursive calls

---

## Key Takeaways

- **Postorder = Left → Right → Root** (handle children first, process yourself last)
- Root is always the LAST element in postorder output
- Useful for "bottom-up" problems - when you need child results before processing parent
- Common use cases: tree deletion, calculating subtree sizes, expression tree evaluation

---

## Related Problems

- [3. Preorder Traversal](./3-preorder-traversal.md) - Root → Left → Right
- [4. Inorder Traversal](./4-inorder-traversal.md) - Left → Root → Right
- [8. Postorder with Iteration (Two Stacks)](./8-postorder-traversal-with-iteration-two-stack.md)
- [9. Postorder with Iteration (One Stack)](./9-postorder-traversal-with-iteration-one-stack.md)
