# Binary Tree Preorder Traversal (Iteration)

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

## Why Iteration?

Recursion uses the call stack internally. With iteration, we manage our own stack explicitly. This gives us:
- More control over the process
- Avoids stack overflow for very deep trees
- Sometimes interviewers specifically ask for iterative solution

---

## My Approach

The idea is to simulate what recursion does, but using our own stack:

1. Start with root in the stack
2. While stack is not empty:
   - Pop a node from stack
   - Process it (add value to result)
   - Push RIGHT child first, then LEFT child

**Why push right before left?**

Stack is LIFO (Last In, First Out). We want to process left child first (preorder = Root → Left → Right). So we push right first, then left. This way, left will be on top and gets popped first!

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

var preorderTraversal = function(root) {
    if (!root) return [];
    
    let ans = [];
    let stack = [root];

    while (stack.length) {
        // Pop and process current node
        let curr = stack.pop();
        ans.push(curr.val);

        // Push right first, then left (so left is processed first - LIFO)
        if (curr.right) stack.push(curr.right);
        if (curr.left) stack.push(curr.left);
    }

    return ans;
};
```

---

## Why This Works

Think of the stack as your "to-do list":
1. You start with root in your to-do list
2. You pick the top item, process it, and add its children to the list
3. By adding right first then left, left ends up on top (because stack is LIFO)
4. Next iteration picks left child (which is on top)
5. This naturally gives us Root → Left → Right order

The stack remembers nodes we need to come back to (the right children) while we go deep into the left side.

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

| Step | Action | Stack (top→) | ans Array | Explanation |
|------|--------|--------------|-----------|-------------|
| Init | Push root | `[1]` | `[]` | Start with root |
| 1 | Pop 1, push children | `[2]` | `[1]` | 1 has no left, push right(2) |
| 2 | Pop 2, push children | `[3]` | `[1, 2]` | 2 has left(3), no right. Push left |
| 3 | Pop 3, push children | `[]` | `[1, 2, 3]` | 3 has no children |
| Done | Stack empty | `[]` | `[1, 2, 3]` | ✅ Return ans |

**Output:** `[1, 2, 3]`

---

## Dry Run with Bigger Tree

**Input Tree:**
```
        1
       / \
      2   3
     / \
    4   5
```

| Step | Pop | Push (right, left) | Stack (top→) | ans |
|------|-----|-------------------|--------------|-----|
| Init | - | 1 | `[1]` | `[]` |
| 1 | 1 | 3, 2 | `[3, 2]` | `[1]` |
| 2 | 2 | 5, 4 | `[3, 5, 4]` | `[1, 2]` |
| 3 | 4 | - | `[3, 5]` | `[1, 2, 4]` |
| 4 | 5 | - | `[3]` | `[1, 2, 4, 5]` |
| 5 | 3 | - | `[]` | `[1, 2, 4, 5, 3]` |

**Output:** `[1, 2, 4, 5, 3]`

Notice how 3 (right child of root) stays at the bottom of stack until we finish the entire left subtree!

---

## Visual Dry Run

![Preorder Traversal Iteration Dry Run](./assets/6-preorder-traversal-iteration-dry-run.png)

---

## Complexity

| Type | Value | Why |
|------|-------|-----|
| Time | O(n) | We visit each node exactly once |
| Space | O(h) | Stack holds at most h nodes (tree height). Worst case O(n) for skewed tree, O(log n) for balanced |

---

## Recursion vs Iteration

| Aspect | Recursion | Iteration |
|--------|-----------|-----------|
| Code | Cleaner, easier to write | More verbose |
| Stack | Uses call stack (implicit) | Uses our own stack (explicit) |
| Control | Less control | More control |
| Deep trees | May cause stack overflow | Safer (heap memory) |

---

## Key Takeaways

- Use a stack to simulate recursion
- **Push right child first, then left** - this is the trick! Stack is LIFO, so left gets processed first
- Process node immediately when you pop it (that's the "pre" in preorder)
- The stack remembers "where to go back to" - same job the call stack does in recursion

---

## Common Mistake

Don't push left before right! If you do:
```js
// WRONG - this gives Root → Right → Left
if (curr.left) stack.push(curr.left);
if (curr.right) stack.push(curr.right);
```

Right will be on top and processed first. Always remember: **push opposite order of what you want**.

---

## Related Problems

- [3. Preorder with Recursion](./3-preorder-traversal.md) - Compare with recursive approach
- [7. Inorder with Iteration](./7-inorder-traversal-with-iteration.md) - Different pattern needed
- [8. Postorder with Iteration](./8-postorder-traversal-with-iteration-two-stack.md) - Trickiest of all three
