# Experiment 7: Output

## Program 7(A): Singly Linked List

### Test Case 1: Creation and Insertion at End

Operations:

    Insert 10 at end
    Insert 20 at end
    Insert 30 at end
    Display

Expected Output:

    10 inserted at end.
    20 inserted at end.
    30 inserted at end.
    Linked List: 10 -> 20 -> 30 -> null

### Test Case 2: Insertion at Beginning

Operation:

    Insert 5 at beginning

Expected Output:

    5 inserted at beginning.
    Linked List: 5 -> 10 -> 20 -> 30 -> null

### Test Case 3: Insertion at Position

Input:

    Value: 15
    Position: 3

Expected Output:

    15 inserted at position 3.
    Linked List: 5 -> 10 -> 15 -> 20 -> 30 -> null

### Test Case 4: Searching

Input:

    Search value: 20

Expected Output:

    20 found at position 4.

### Test Case 5: Search Missing Value

Input:

    Search value: 100

Expected Output:

    Value not found.

### Test Case 6: Deletion by Value

Input:

    Delete value: 15

Expected Output:

    15 deleted.
    Linked List: 5 -> 10 -> 20 -> 30 -> null

### Test Case 7: Deletion from Beginning

Expected Output:

    5 deleted from beginning.
    Linked List: 10 -> 20 -> 30 -> null

### Test Case 8: Deletion from End

Expected Output:

    30 deleted from end.
    Linked List: 10 -> 20 -> null

### Test Case 9: Count Nodes

Expected Output:

    Number of nodes: 2

### Test Case 10: Invalid Position

Input:

    Value: 50
    Position: 10

Expected Output:

    Invalid position.

### Test Case 11: Delete Missing Value

Input:

    Delete value: 100

Expected Output:

    Value not found.

### Test Case 12: Empty Linked List

Operations:

    Delete from beginning
    Delete from beginning
    Display

Expected Output:

    10 deleted from beginning.
    20 deleted from beginning.
    Linked List is empty.

### Test Case 13: Deletion from Empty List

Expected Output:

    Linked List is empty.

### Test Case 14: Duplicate Values

Starting with an empty list:

    Insert 10 at end
    Insert 20 at end
    Insert 10 at end
    Delete value 10
    Display

Expected Output:

    10 inserted at end.
    20 inserted at end.
    10 inserted at end.
    10 deleted.
    Linked List: 20 -> 10 -> null

Only the first occurrence of the
specified value is deleted.

## Linked List Observation Table

| Operation | Linked List |
|-----------|-------------|
| Initial | Empty |
| Insert End 10 | 10 |
| Insert End 20 | 10,20 |
| Insert End 30 | 10,20,30 |
| Insert Beginning 5 | 5,10,20,30 |
| Insert 15 at Position 3 | 5,10,15,20,30 |
| Delete Value 15 | 5,10,20,30 |
| Delete Beginning | 10,20,30 |
| Delete End | 10,20 |
| Delete Beginning | 20 |
| Delete Beginning | Empty |

## Program 7(B): Stack Using Linked List

### Test Case 1: Push Operation

Operations:

    Push 10
    Push 20
    Push 30

Expected Output:

    10 pushed into the stack.
    20 pushed into the stack.
    30 pushed into the stack.

### Test Case 2: Display Operation

Expected Output:

    Stack elements (Top to Bottom):
    30
    20
    10

### Test Case 3: Peek Operation

Expected Output:

    Top element: 30

### Test Case 4: Pop Operation

Expected Output:

    30 popped from the stack.

### Test Case 5: Display After Pop

Expected Output:

    Stack elements (Top to Bottom):
    20
    10

### Test Case 6: Stack Size

Expected Output:

    Stack size: 2

### Test Case 7: Remove Remaining Elements

Expected Output:

    20 popped from the stack.
    10 popped from the stack.

### Test Case 8: Stack Underflow

Perform another pop operation.

Expected Output:

    Stack Underflow!

### Test Case 9: Peek Empty Stack

Expected Output:

    Stack is empty.

### Test Case 10: Empty Stack Size

Expected Output:

    Stack size: 0

### Test Case 11: Negative Value

Operation:

    Push -10
    Peek

Expected Output:

    -10 pushed into the stack.
    Top element: -10

### Test Case 12: Dynamic Growth

Starting with an empty stack:

    Push 10
    Push 20
    Push 30
    Push 40
    Push 50
    Display

Expected Output:

    Stack elements (Top to Bottom):
    50
    40
    30
    20
    10

The stack does not require a predefined
array capacity.

## Stack Observation Table

| Operation | Stack (Top to Bottom) | Size |
|-----------|-----------------------|------|
| Initial | Empty | 0 |
| Push 10 | 10 | 1 |
| Push 20 | 20,10 | 2 |
| Push 30 | 30,20,10 | 3 |
| Peek | 30,20,10 | 3 |
| Pop | 20,10 | 2 |
| Pop | 10 | 1 |
| Pop | Empty | 0 |
| Pop | Underflow | 0 |

## Complexity Analysis

| Operation | Singly Linked List | Linked List Stack |
|-----------|--------------------|-------------------|
| Insert at Beginning | O(1) | O(1) |
| Insert at End | O(n) | Not Applicable |
| Delete Beginning | O(1) | O(1) |
| Delete End | O(n) | Not Applicable |
| Search | O(n) | Not Implemented |
| Display | O(n) | O(n) |
| Size | O(n) | O(1) |
| Storage | O(n) | O(n) |

## Observations

- Linked lists consist of dynamically
  allocated nodes.
- Each node contains data and a next reference.
- Head identifies the first node.
- The last node points to null.
- Insertion and deletion modify references.
- Searching requires sequential traversal.
- The stack follows the LIFO principle.
- Stack push and pop operate at the head.
- The linked list stack does not require
  a predefined capacity.
- Removed nodes become eligible for garbage
  collection when no references remain.
- Empty data structures are handled correctly.

## Result

Singly Linked List and Stack using
Linked List have been implemented
using Java.

The expected outputs demonstrate
insertion, deletion, searching,
traversal and LIFO stack operations.

## Verification Status

The documented outputs are expected results.

Actual compilation and execution are
required for verification.
