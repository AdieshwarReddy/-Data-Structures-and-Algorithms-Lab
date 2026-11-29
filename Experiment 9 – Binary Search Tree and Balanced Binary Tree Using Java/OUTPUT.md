# Experiment 9: Output

## Program 9(A): Binary Search Tree

### Test Case 1: BST Creation

Input values in insertion order:

    50 30 70 20 40 60 80

Expected Output:

    50 inserted into BST.
    30 inserted into BST.
    70 inserted into BST.
    20 inserted into BST.
    40 inserted into BST.
    60 inserted into BST.
    80 inserted into BST.

### Tree Representation

             50
            /  \
          30    70
         / \    / \
       20  40  60  80

### Test Case 2: Inorder Traversal

Expected Output:

    Inorder Traversal: 20 30 40 50 60 70 80

### Test Case 3: Preorder Traversal

Expected Output:

    Preorder Traversal: 50 30 20 40 70 60 80

### Test Case 4: Postorder Traversal

Expected Output:

    Postorder Traversal: 20 40 30 60 80 70 50

### Test Case 5: Successful Search

Input:

    Search key: 60

Expected Output:

    60 found in BST.

### Test Case 6: Unsuccessful Search

Input:

    Search key: 100

Expected Output:

    100 not found in BST.

### Test Case 7: Minimum Value

Expected Output:

    Minimum value: 20

### Test Case 8: Maximum Value

Expected Output:

    Maximum value: 80

### Test Case 9: Tree Height

Expected Output:

    Height of tree: 3

### Test Case 10: Node Count

Expected Output:

    Number of nodes: 7

### Test Case 11: Duplicate Value

Input:

    Insert 50

Expected Output:

    Duplicate value ignored.

### Test Case 12: Empty Tree

Start a new execution without
inserting any values.

Expected Output for traversal:

    Tree is empty.

Expected Output for height:

    Height of tree: 0

Expected Output for node count:

    Number of nodes: 0

### Test Case 13: Single-Node Tree

Input:

    Insert 25

Expected Output:

    25 inserted into BST.
    Inorder Traversal: 25
    Minimum value: 25
    Maximum value: 25
    Height of tree: 1
    Number of nodes: 1

### Test Case 14: Negative Values

Start a new tree.

Input:

    0 -10 10 -20 20

Expected Output:

    Inorder Traversal: -20 -10 0 10 20

### Test Case 15: Right-Skewed BST

Start a new tree.

Input:

    10 20 30 40 50

Expected Output:

    Inorder Traversal: 10 20 30 40 50
    Height of tree: 5
    Number of nodes: 5

## BST Observation Table

| Inserted Value | Position |
|----------------|----------|
| 50 | Root |
| 30 | Left of 50 |
| 70 | Right of 50 |
| 20 | Left of 30 |
| 40 | Right of 30 |
| 60 | Left of 70 |
| 80 | Right of 70 |

## Traversal Observation Table

| Traversal | Visiting Order |
|-----------|----------------|
| Inorder | 20,30,40,50,60,70,80 |
| Preorder | 50,30,20,40,70,60,80 |
| Postorder | 20,40,30,60,80,70,50 |

## Program 9(B): Balanced Binary Tree

Each test case requires a separate
execution of BalancedTree.java.

### Test Case 1: Perfectly Balanced Tree

Input:

    50 30 70 20 40 60 80

Expected Output:

    Inorder Traversal: 20 30 40 50 60 70 80
    Height of tree: 3
    Left subtree height: 2
    Right subtree height: 2
    Root balance factor: 0
    The Binary Tree is Balanced.

### Test Case 2: Right-Skewed Tree

Input:

    10 null 20 null 30 null 40

Expected Output:

    Inorder Traversal: 10 20 30 40
    Height of tree: 4
    Left subtree height: 0
    Right subtree height: 3
    Root balance factor: -3
    The Binary Tree is Not Balanced.

### Test Case 3: Left-Skewed Tree

Input:

    40 30 null 20 null 10

Expected Output:

    Inorder Traversal: 10 20 30 40
    Height of tree: 4
    Left subtree height: 3
    Right subtree height: 0
    Root balance factor: 3
    The Binary Tree is Not Balanced.

### Test Case 4: Single-Node Tree

Input:

    25

Expected Output:

    Inorder Traversal: 25
    Height of tree: 1
    Left subtree height: 0
    Right subtree height: 0
    Root balance factor: 0
    The Binary Tree is Balanced.

### Test Case 5: Empty Tree

Input:

    null

Expected Output:

    Inorder Traversal:
    Height of tree: 0
    Left subtree height: 0
    Right subtree height: 0
    Root balance factor: 0
    The Binary Tree is Balanced.

### Test Case 6: Balanced but Not Perfect Tree

Input:

    10 20 30 40

Expected Output:

    Inorder Traversal: 40 20 10 30
    Height of tree: 3
    Left subtree height: 2
    Right subtree height: 1
    Root balance factor: 1
    The Binary Tree is Balanced.

### Test Case 7: Unbalanced Internal Subtree

Input:

    1 2 3 4 null null 5 6 null null 7

Tree Representation:

             1
            / \
           2   3
          /     \
         4       5
        /         \
       6           7

Expected Output:

    Inorder Traversal: 6 4 2 1 3 5 7
    Height of tree: 4
    Left subtree height: 3
    Right subtree height: 3
    Root balance factor: 0
    The Binary Tree is Not Balanced.

Although the root balance factor is
zero, internal nodes violate the
height-balance condition.

### Test Case 8: General Binary Tree

Input:

    10 50 5

Expected Output:

    Inorder Traversal: 50 10 5
    Height of tree: 2
    Left subtree height: 1
    Right subtree height: 1
    Root balance factor: 0
    The Binary Tree is Balanced.

A Binary Tree does not need to be a
Binary Search Tree to be balanced.

## Balanced Tree Observation Table

| Tree Type | Height | Root Balance Factor | Result |
|-----------|--------|---------------------|--------|
| Perfect Tree | 3 | 0 | Balanced |
| Right-Skewed | 4 | -3 | Not Balanced |
| Left-Skewed | 4 | 3 | Not Balanced |
| Single Node | 1 | 0 | Balanced |
| Empty Tree | 0 | 0 | Balanced |
| Non-Perfect Tree | 3 | 1 | Balanced |
| Unbalanced Internal Nodes | 4 | 0 | Not Balanced |
| General Binary Tree | 2 | 0 | Balanced |

## Complexity Analysis

| Operation | Time Complexity |
|-----------|-----------------|
| BST Insertion | O(h) |
| BST Searching | O(h) |
| Inorder Traversal | O(n) |
| Preorder Traversal | O(n) |
| Postorder Traversal | O(n) |
| Minimum Lookup | O(h) |
| Maximum Lookup | O(h) |
| Height Calculation | O(n) |
| Node Counting | O(n) |
| Balance Checking | O(n) |
| Level-Order Tree Construction | O(n) |

Here, n is the number of nodes and
h is the height of the tree.

## Observations

- Binary Search Trees maintain an
  ordering property.
- Smaller values are inserted into
  the left subtree.
- Larger values are inserted into
  the right subtree.
- Inorder traversal of a BST produces
  values in ascending order.
- BST performance depends on tree height.
- A skewed BST may behave like a linked list.
- Balanced trees have logarithmic height.
- An empty tree is considered balanced.
- A single-node tree is always balanced.
- Checking only the root is insufficient.
- The optimized balance algorithm uses
  a single postorder traversal.
- The value -1 indicates an unbalanced
  subtree.

## Result

Binary Search Tree operations and
height-balance verification have been
implemented using Java.

The expected outputs demonstrate
insertion, searching, tree traversal,
height calculation and balance checking.

## Verification Status

The documented outputs are expected results.

Actual compilation and execution are
required for verification.
