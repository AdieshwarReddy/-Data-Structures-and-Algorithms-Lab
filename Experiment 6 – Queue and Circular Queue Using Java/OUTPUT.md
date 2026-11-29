# Experiment 6: Output

## Program 6(A): Linear Queue Using Array

### Test Case 1: Enqueue Operation

Queue Capacity:

    3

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

    Queue elements (Front to Rear): 10 20 30

### Test Case 3: Peek Operation

Expected Output:

    Front element: 10

### Test Case 4: Queue Overflow

Operation:

    Enqueue 40

Expected Output:

    Queue Overflow!

### Test Case 5: Dequeue Operation

Expected Output:

    10 removed from the queue.

### Test Case 6: Display After Dequeue

Expected Output:

    Queue elements (Front to Rear): 20 30

### Test Case 7: False Overflow

Operation:

    Enqueue 40

Expected Output:

    Queue Overflow!

Explanation:

Although index 0 is no longer occupied,
rear has reached the final array index.

### Test Case 8: Queue Size

Expected Output:

    Queue size: 2

### Test Case 9: Queue Underflow

Remove the remaining elements and
perform another dequeue operation.

Expected Output:

    20 removed from the queue.
    30 removed from the queue.
    Queue Underflow!

### Test Case 10: Empty Queue

Perform peek or display on an empty queue.

Expected Output:

    Queue is empty.

### Test Case 11: Reuse After Emptying

Operation:

    Enqueue 100
    Display

Expected Output:

    100 inserted into the queue.
    Queue elements (Front to Rear): 100

## Linear Queue Observation Table

| Operation | Logical Queue | Front | Rear |
|-----------|---------------|-------|------|
| Initial | Empty | -1 | -1 |
| Enqueue 10 | 10 | 0 | 0 |
| Enqueue 20 | 10,20 | 0 | 1 |
| Enqueue 30 | 10,20,30 | 0 | 2 |
| Enqueue 40 | Overflow | 0 | 2 |
| Dequeue | 20,30 | 1 | 2 |
| Enqueue 40 | False Overflow | 1 | 2 |
| Dequeue | 30 | 2 | 2 |
| Dequeue | Empty | -1 | -1 |
| Dequeue | Underflow | -1 | -1 |

## Program 6(B): Circular Queue

### Test Case 1: Enqueue Operation

Queue Capacity:

    5

Operations:

    Enqueue 10
    Enqueue 20
    Enqueue 30
    Enqueue 40
    Enqueue 50

Expected Output:

    10 inserted into the circular queue.
    20 inserted into the circular queue.
    30 inserted into the circular queue.
    40 inserted into the circular queue.
    50 inserted into the circular queue.

### Test Case 2: Display Operation

Expected Output:

    Circular Queue elements: 10 20 30 40 50
    Front index: 0
    Rear index: 4

### Test Case 3: Dequeue Operation

Operations:

    Dequeue
    Dequeue

Expected Output:

    10 removed from the circular queue.
    20 removed from the circular queue.

### Test Case 4: Display After Dequeue

Expected Output:

    Circular Queue elements: 30 40 50
    Front index: 2
    Rear index: 4

### Test Case 5: Rear Wrap-Around

Operation:

    Enqueue 60

Expected Output:

    60 inserted into the circular queue.

Rear Calculation:

    rear = (4 + 1) % 5
    rear = 0

### Test Case 6: Reuse Available Position

Operation:

    Enqueue 70

Expected Output:

    70 inserted into the circular queue.

### Test Case 7: Display After Wrap-Around

Expected Output:

    Circular Queue elements: 30 40 50 60 70
    Front index: 2
    Rear index: 1

### Test Case 8: Circular Queue Overflow

Operation:

    Enqueue 80

Expected Output:

    Circular Queue Overflow!

### Test Case 9: Peek Operation

Expected Output:

    Front element: 30

### Test Case 10: Queue Size

Expected Output:

    Queue size: 5

### Test Case 11: Front Wrap-Around

Operations:

    Dequeue
    Dequeue
    Dequeue

Expected Output:

    30 removed from the circular queue.
    40 removed from the circular queue.
    50 removed from the circular queue.

Display:

    Circular Queue elements: 60 70
    Front index: 0
    Rear index: 1

### Test Case 12: Circular Queue Underflow

Remove the remaining elements and
perform another dequeue operation.

Expected Output:

    60 removed from the circular queue.
    70 removed from the circular queue.
    Circular Queue Underflow!

### Test Case 13: Empty Queue

Expected Output:

    Circular Queue is empty.

### Test Case 14: Capacity of One

Queue Capacity:

    1

Operations:

    Enqueue 100
    Enqueue 200
    Display
    Dequeue
    Dequeue

Expected Output:

    100 inserted into the circular queue.
    Circular Queue Overflow!
    Circular Queue elements: 100
    Front index: 0
    Rear index: 0
    100 removed from the circular queue.
    Circular Queue Underflow!

## Circular Queue Observation Table

| Operation | Logical Queue | Front | Rear |
|-----------|---------------|-------|------|
| Initial | Empty | -1 | -1 |
| Enqueue 10 | 10 | 0 | 0 |
| Enqueue 20 | 10,20 | 0 | 1 |
| Enqueue 30 | 10,20,30 | 0 | 2 |
| Enqueue 40 | 10,20,30,40 | 0 | 3 |
| Enqueue 50 | 10,20,30,40,50 | 0 | 4 |
| Dequeue | 20,30,40,50 | 1 | 4 |
| Dequeue | 30,40,50 | 2 | 4 |
| Enqueue 60 | 30,40,50,60 | 2 | 0 |
| Enqueue 70 | 30,40,50,60,70 | 2 | 1 |
| Enqueue 80 | Overflow | 2 | 1 |
| Dequeue | 40,50,60,70 | 3 | 1 |
| Dequeue | 50,60,70 | 4 | 1 |
| Dequeue | 60,70 | 0 | 1 |
| Dequeue | 70 | 1 | 1 |
| Dequeue | Empty | -1 | -1 |

## Complexity Analysis

| Operation | Linear Queue | Circular Queue |
|-----------|--------------|----------------|
| Enqueue | O(1) | O(1) |
| Dequeue | O(1) | O(1) |
| Peek | O(1) | O(1) |
| Display | O(n) | O(n) |
| Size | O(1) | O(1) |
| Storage | O(capacity) | O(capacity) |

## Observations

- Both queues follow the FIFO principle.
- Enqueue inserts elements at the rear.
- Dequeue removes elements from the front.
- Peek retrieves the front element.
- Linear Queue may encounter false overflow.
- Circular Queue reuses available positions.
- Modulo arithmetic enables wrap-around.
- Both queues handle overflow and underflow.
- Front and rear reset when the queue becomes empty.
- Circular Queue maintains FIFO order even
  when the rear index is smaller than front.

## Result

Linear Queue and Circular Queue have been
implemented using Java arrays.

The expected outputs demonstrate queue
operations, FIFO ordering, overflow,
underflow and circular index movement.

## Verification Status

The documented outputs are expected results.

Actual compilation and execution are
required for verification.
