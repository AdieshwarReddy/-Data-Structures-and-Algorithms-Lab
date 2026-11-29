# Experiment 9: Binary Search Tree and Balanced Binary Tree

## Aim

### Experiment 9(A)

To write a Java program to implement a
Binary Search Tree and perform insertion,
searching and inorder traversal operations.

### Experiment 9(B)

To write a Java program to check whether
a given Binary Tree is height-balanced.

## Software Requirements

- Java Development Kit (JDK)
- Visual Studio Code or any Java IDE
- Command Prompt or Terminal

## Theory

### Tree

A tree is a non-linear hierarchical
data structure consisting of nodes
connected through edges.

The first node of a tree is called
the root node.

## Basic Tree Terminology

- Root: The topmost node of a tree.
- Parent: A node having child nodes.
- Child: A node connected below another node.
- Leaf: A node having no children.
- Edge: A connection between two nodes.
- Subtree: A tree formed from a node
  and its descendants.
- Depth: Number of edges from the root
  to a particular node.
- Height: Length of the longest downward
  path, measured here in number of nodes.
- Degree: Number of children of a node.

## Binary Tree

A Binary Tree is a tree in which each
node has at most two children.

These children are called:

1. Left child
2. Right child

## Binary Search Tree

A Binary Search Tree (BST) is a special
type of Binary Tree that maintains an
ordering property.

For every node:

- All values in the left subtree are
  smaller than the node's value.
- All values in the right subtree are
  greater than the node's value.
- Both subtrees satisfy the BST property.

Duplicate values are ignored in this
implementation.

## Node Structure

    class Node {
        int data;
        Node left;
        Node right;
    }

## Example Binary Search Tree

             50
            /  \
          30    70
         / \    / \
       20  40  60  80

## Basic BST Operations

- Insertion
- Searching
- Inorder traversal
- Preorder traversal
- Postorder traversal
- Finding minimum and maximum values
- Finding tree height

## BST Insertion

Insertion places a new value in the
appropriate position according to the
Binary Search Tree property.

## Algorithm: Insertion

1. Start.
2. Read the value to insert.
3. If the current node is null:
   - Create and return a new node.
4. If the value is smaller than
   the current node:
   - Recursively insert into the left subtree.
5. If the value is greater than
   the current node:
   - Recursively insert into the right subtree.
6. If the value is equal:
   - Ignore the duplicate.
7. Return the current node.
8. Stop.

## BST Searching

Searching uses the ordering property
to eliminate one subtree at each step.

## Algorithm: Searching

1. Start.
2. Read the search key.
3. If the current node is null:
   - Return false.
4. If the current node contains the key:
   - Return true.
5. If the key is smaller:
   - Search the left subtree.
6. Otherwise:
   - Search the right subtree.
7. Stop.

## Tree Traversal

Tree traversal is the process of
visiting every node of a tree.

The common depth-first traversal
techniques are:

1. Inorder traversal
2. Preorder traversal
3. Postorder traversal

## Inorder Traversal

Inorder traversal visits nodes in
the following order:

    Left -> Root -> Right

Inorder traversal of a Binary Search
Tree produces values in ascending order.

## Algorithm: Inorder Traversal

1. Start.
2. If the current node is not null:
   - Traverse the left subtree.
   - Display the current node.
   - Traverse the right subtree.
3. Stop.

## Preorder Traversal

Preorder traversal visits nodes in
the following order:

    Root -> Left -> Right

## Postorder Traversal

Postorder traversal visits nodes in
the following order:

    Left -> Right -> Root

## Traversal Example

             50
            /  \
          30    70
         / \    / \
       20  40  60  80

Inorder:

    20 30 40 50 60 70 80

Preorder:

    50 30 20 40 70 60 80

Postorder:

    20 40 30 60 80 70 50

## Finding Minimum Value

The minimum value of a non-empty BST
is stored in its leftmost node.

## Finding Maximum Value

The maximum value of a non-empty BST
is stored in its rightmost node.

## Height of a Binary Tree

The height of a Binary Tree is the
number of nodes on the longest path
from the root to a leaf in this
implementation.

Height of an empty tree = 0.

Height of a leaf node = 1.

The recursive height formula is:

    height(node) =
        1 + max(height(left), height(right))

## Balanced Binary Tree

A Binary Tree is height-balanced if,
for every node, the absolute difference
between the heights of its left and
right subtrees is at most one.

Both subtrees must also be balanced.

## Balance Factor

The balance factor of a node is:

    Balance Factor =
        Height of Left Subtree
        - Height of Right Subtree

For a height-balanced tree, every
node has a balance factor of:

    -1, 0 or +1

## Example of a Balanced Tree

             50
            /  \
          30    70
         / \    / \
       20  40  60  80

The left and right subtree heights
are equal.

Every node satisfies the height
balance condition.

## Example of an Unbalanced Tree

       10
         \
          20
            \
             30
               \
                40

The height difference at the root
is greater than one.

Therefore, the tree is unbalanced.

## Checking Whether a Tree Is Balanced

A naive approach calculates subtree
heights separately at every node.

This may require O(n^2) time in
the worst case.

An optimized approach calculates
height and checks balance during
a single postorder traversal.

## Optimized Algorithm: Balanced Tree

1. Start.
2. If the current node is null:
   - Return 0.
3. Recursively calculate the left
   subtree height.
4. If the left subtree returns -1:
   - Return -1.
5. Recursively calculate the right
   subtree height.
6. If the right subtree returns -1:
   - Return -1.
7. If the absolute difference between
   the two heights is greater than 1:
   - Return -1.
8. Otherwise, return:
   - 1 + max(leftHeight, rightHeight).
9. If the final result is -1:
   - The tree is not balanced.
10. Otherwise:
   - The tree is balanced.
11. Stop.

## Complexity Analysis

### Binary Search Tree

Let n be the number of nodes and
h be the height of the tree.

| Operation | Balanced Tree | Worst Case |
|-----------|---------------|------------|
| Insertion | O(log n) | O(n) |
| Searching | O(log n) | O(n) |
| Inorder Traversal | O(n) | O(n) |
| Preorder Traversal | O(n) | O(n) |
| Postorder Traversal | O(n) | O(n) |
| Find Minimum | O(log n) | O(n) |
| Find Maximum | O(log n) | O(n) |
| Find Height | O(n) | O(n) |
| Tree Storage | O(n) | O(n) |

Insertion and searching require O(h)
time in general.

Recursive operations require O(h)
auxiliary stack space.

### Balanced Tree Checking

| Approach | Worst-Case Time | Auxiliary Space |
|----------|-----------------|-----------------|
| Naive Approach | O(n^2) | O(h) |
| Optimized Approach | O(n) | O(h) |

The optimized approach visits each
node at most once during balance
checking.

## Binary Tree vs Binary Search Tree

| Feature | Binary Tree | Binary Search Tree |
|---------|-------------|--------------------|
| Maximum Children | Two | Two |
| Ordering Property | Not Required | Required |
| Inorder Output | Not Necessarily Sorted | Sorted |
| Searching | O(n) Generally | O(h) |
| Main Purpose | Hierarchical Representation | Ordered Data Management |

## Balanced BST vs Unbalanced BST

| Feature | Balanced BST | Unbalanced BST |
|---------|--------------|----------------|
| Height | O(log n) | Can Reach O(n) |
| Search | O(log n) | Can Reach O(n) |
| Insertion | O(log n) | Can Reach O(n) |
| Structure | Relatively Balanced | May Be Skewed |

## Advantages of Binary Search Tree

- Efficient searching when balanced.
- Dynamic insertion of elements.
- Maintains an ordering property.
- Inorder traversal produces sorted data.
- Efficient minimum and maximum lookup.
- Useful for ordered data management.

## Disadvantages of Binary Search Tree

- May become skewed.
- Worst-case searching takes O(n) time.
- Requires additional node references.
- Ordinary BSTs do not automatically
  maintain balance.
- Deep recursion may cause stack overflow.

## Applications

- Ordered dictionaries.
- Symbol tables.
- Searching and sorting.
- Range queries.
- In-memory indexing.
- Ordered sets and maps.
- Hierarchical data representation.

## Applications of Balanced Search Trees

- AVL trees.
- Red-black trees.
- Ordered collections.
- Efficient dynamic searching.
- In-memory indexing.
- Scheduling and resource management.

## Edge Cases

- Empty tree.
- Single-node tree.
- Duplicate values.
- Negative values.
- Search for a missing value.
- Left-skewed tree.
- Right-skewed tree.
- Perfectly balanced tree.
- Unbalanced internal subtree.

## Result

A Binary Search Tree and a height
balance checking algorithm have been
implemented using Java.

The programs demonstrate insertion,
searching, tree traversal, minimum
and maximum lookup, height calculation
and efficient balance verification.

## Verification

Compile and execute both programs
locally to verify their behavior
against the documented expected outputs.
