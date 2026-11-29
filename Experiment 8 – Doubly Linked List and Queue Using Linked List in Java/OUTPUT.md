# Experiment 8: Output

## Program 8(A): Doubly Linked List

### Test Case 1: Creation and Insertion

Operations:

    Insert 10 at end
    Insert 20 at end
    Insert 30 at end

Expected Output:

    10 inserted at end.
    20 inserted at end.
    30 inserted at end.

### Test Case 2: Forward Traversal

Expected Output:

    Forward Traversal: 10 <-> 20 <-> 30

### Test Case 3: Backward Traversal

Expected Output:

    Backward Traversal: 30 <-> 20 <-> 10

### Test Case 4: Insertion at Beginning

Operation:

    Insert 5 at beginning

Expected Output:

    5 inserted at beginning.
    Forward Traversal: 5 <-> 10 <-> 20 <-> 30

### Test Case 5: Insertion at Position

Input:

    Value: 15
    Position: 3

Expected Output:

    15 inserted at position 3.
    Forward Traversal: 5 <-> 10 <-> 15 <-> 20 <-> 30

### Test Case 6: Backward Traversal After Insertion

Expected Output:

    Backward Traversal: 30 <-> 20 <-> 15 <-> 10 <-> 5

### Test Case 7: Search Operation

Input:

    Search value: 20

Expected Output:

    20 found at position 4.

### Test Case 8: Search Missing Value

Input:

    Search value: 100

Expected Output:

    Value not found.

### Test Case 9: Deletion by Value

Input:

    Delete value: 15

Expected Output:

    15 deleted.
    Forward Traversal: 5 <-> 10 <-> 20 <-> 30

### Test Case 10: Deletion from Beginning

Expected Output:

    5 deleted from beginning.
    Forward Traversal: 10 <-> 20 <-> 30

### Test Case 11: Deletion from End

Expected Output:

    30 deleted from end.
    Forward Traversal: 10 <-> 20

### Test Case 12: Backward Traversal After Deletion

Expected Output:

    Backward Traversal: 20 <-> 10

### Test Case 13: Count Nodes

Expected Output:

    Number of nodes: 2

### Test Case 14: Invalid Position

Input:

    Value: 50
    Position: 10

Expected Output:

    Invalid position.

### Test Case 15: Delete Missing Value

Input:

    Delete value: 100

Expected Output:

    Value not found.

### Test Case 16: Empty Linked List

Operations:

    Delete from beginning
    Delete from end
    Forward traversal

Expected Output:

    10 deleted from beginning.
    20 deleted from end.
    Linked List is empty.

### Test Case 17: Deletion from Empty List

Expected Output:

    Linked List is empty.

### Test Case 18: Duplicate Values

Starting with an empty list:

    Insert 10 at end
    Insert 20 at end
    Insert 10 at end
    Delete value 10
    Forward traversal

Expected Output:

    10 inserted at end.
    20 inserted at end.
    10 inserted at end.
    10 deleted from beginning.
    Forward Traversal: 20 <-> 10

Only the first occurrence is deleted.

## Doubly Linked List Observation Table

| Operation | Forward Order | Backward Order |
|-----------|---------------|----------------|
| Initial | Empty | Empty |
| Insert 10 | 10 | 10 |
| Insert 20 | 10,20 | 20,10 |
| Insert 30 | 10,20,30 | 30,20,10 |
| Insert Beginning 5 | 5,10,20,30 | 30,20,10,5 |
| Insert 15 at Position 3 | 5,10,15,20,30 | 30,20,15,10,5 |
| Delete Value 15 | 5,10,20,30 | 30,20,10,5 |
| Delete Beginning | 10,20,30 | 30,20,10 |
| Delete End | 10,20 | 20,10 |
| Delete Beginning | 20 | 20 |
| Delete End | Empty | Empty |

## Program 8(B): Queue Using Linked List

### Test Case 1: Enqueue Operation

Operations:

    Enqueue 10
    Enqueue 20
    Enqueue 30

Expected Output:

    10 inserted into the queue.
    20 inserted into the queue.
    30 inserted into the queue.

### Test Case 2: Display Operation

Expected Output:

    Queue elements (Front to Rear): 10 -> 20 -> 30

### Test Case 3: Peek Front

Expected Output:

    Front element: 10

### Test Case 4: Get Rear

Expected Output:

    Rear element: 30

### Test Case 5: Dequeue Operation

Expected Output:

    10 removed from the queue.

### Test Case 6: Display After Dequeue

Expected Output:

    Queue elements (Front to Rear): 20 -> 30

### Test Case 7: Enqueue After Dequeue

Operation:

    Enqueue 40

Expected Output:

    40 inserted into the queue.
    Queue elements (Front to Rear): 20 -> 30 -> 40

### Test Case 8: Queue Size

Expected Output:

    Queue size: 3

### Test Case 9: Remove Remaining Elements

Expected Output:

    20 removed from the queue.
    30 removed from the queue.
    40 removed from the queue.

### Test Case 10: Queue Underflow

Perform another dequeue operation.

Expected Output:

    Queue Underflow!

### Test Case 11: Peek Empty Queue

Expected Output:

    Queue is empty.

### Test Case 12: Empty Queue Size

Expected Output:

    Queue size: 0

### Test Case 13: Reuse After Emptying

Operations:

    Enqueue 100
    Display
    Peek Front
    Get Rear

Expected Output:

    100 inserted into the queue.
    Queue elements (Front to Rear): 100
    Front element: 100
    Rear element: 100

### Test Case 14: Negative Value

Starting with an empty queue:

    Enqueue -10
    Peek Front

Expected Output:

    -10 inserted into the queue.
    Front element: -10

## Linked List Queue Observation Table

| Operation | Queue | Front | Rear | Size |
|-----------|-------|-------|------|------|
| Initial | Empty | null | null | 0 |
| Enqueue 10 | 10 | 10 | 10 | 1 |
| Enqueue 20 | 10,20 | 10 | 20 | 2 |
| Enqueue 30 | 10,20,30 | 10 | 30 | 3 |
| Dequeue | 20,30 | 20 | 30 | 2 |
| Enqueue 40 | 20,30,40 | 20 | 40 | 3 |
| Dequeue | 30,40 | 30 | 40 | 2 |
| Dequeue | 40 | 40 | 40 | 1 |
| Dequeue | Empty | null | null | 0 |
| Dequeue | Underflow | null | null | 0 |

## Complexity Analysis

| Operation | Doubly Linked List | Linked List Queue |
|-----------|--------------------|-------------------|
| Insert at Beginning | O(1) | Not Supported |
| Insert at End | O(1) | O(1) |
| Delete Beginning | O(1) | O(1) |
| Delete End | O(1) | Not Supported |
| Search | O(n) | Not Implemented |
| Display | O(n) | O(n) |
| Size | O(1) | O(1) |
| Storage | O(n) | O(n) |

## Observations

- Doubly Linked List nodes contain
  previous and next references.
- Head identifies the first node.
- Tail identifies the last node.
- Forward traversal uses next references.
- Backward traversal uses prev references.
- Both references must be maintained
  during insertion and deletion.
- Maintaining tail enables constant-time
  insertion and deletion at the end
  of a Doubly Linked List.
- Linked List Queue follows FIFO.
- Enqueue inserts at the rear.
- Dequeue removes from the front.
- Both queue operations take O(1) time.
- Linked List Queue grows dynamically.
- Front and rear become null when
  the last queue element is removed.
- Removed nodes become eligible for
  garbage collection when unreachable.

## Result

Doubly Linked List and Queue using
Linked List have been implemented
using Java.

The expected outputs demonstrate
dynamic node creation, insertion,
deletion, bidirectional traversal
and FIFO queue operations.

## Verification Status

The documented outputs are expected results.

Actual compilation and execution are
required for verification.
