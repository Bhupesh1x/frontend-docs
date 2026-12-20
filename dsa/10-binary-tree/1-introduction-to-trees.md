## Introduction to trees

- Tree is a non-linear, hierarchal data structure.

- It means that it's not stored in contagious memory location like array. So it has different nodes which are stored separately in memory. And hierarchy means the single node in tree can be connected to the different other nodes. And they can other children nodes and so on.

![tree-img](./assets/tree.png)

- **Node:** A node is a memory location where we have some value. And the location of other nodes it is connected to.
  - A node can have zero or more children's connected to it.
  - But each node can only have one parent.

- A Tree cannot have cycles in it. 

- And from one node to another node there is exactly one path available in trees.

![tree-path](./assets/tree-path.png)

**Use cases**:

- If we already have the array and linked list why do we need tree?

- Tress are best in storing and performing action on hierarchial data.
  - **Example use cases of trees:**
  - File systems
  - Html DOM
  - Databases
  - Any hierarchal data

**Types of trees**

- General tree: A tree with any number of children's.
- Binary tree: A tree with at most 2 nodes is binary tree.
- Binary search tree: A tree with "left node < root < right node"
- Complete binary tree: A tree where all the values are filled except the last one's.
- Full binary tree: A tree with either 0 or 2 children nodes.
- Perfect binary tree: A full binary tree with all the leaves at same level forms a perfect binary tree.
- Balanced binary tree: A tree with "height = O(log n)".

**Common terminologies with trees**

- root: A starting point of the tree is known as tree.
- lead: A node without any child is leaf node.
- level: Each step from node is a level of the tree.
- node: A location which has a value and reference to the next node is node in a tree.
- Parent: A node which has child node is know as parent node.
- Child: A node which reference to another node that is it's child node.
- sibling: The node with the same parent node is sibling nodes.
- height: The levels from the root child to the deepest leaf node is height of the tree.
- subtree: A part of the tree is know as it's subtree

![common-terminologies-with-tree](./assets/common-terminologies-with-tree.png)


**Binary Tree Representation**

```js
const root = Node();

// To access it's value
console.log(root.val); // -> 1

// To access it's left child node
console.log(root.left) // -> Node(2)

// To access it's right child node
console.log(root.right) // -> Node(3)
```

![tree-representation](./assets/tree-representation.png)