# Experiment 8: Doubly Linked List and Linked List Queue

## Aim

### Experiment 8(A)

To write a Java program to implement a
Doubly Linked List and perform creation,
insertion, deletion and traversal operations.

### Experiment 8(B)

To write a Java program to implement a
Queue using a Linked List and perform
enqueue, dequeue, peek and display operations.

## Software Requirements

- Java Development Kit (JDK)
- Visual Studio Code or any Java IDE
- Command Prompt or Terminal

## Theory

### Doubly Linked List

A Doubly Linked List is a linear data
structure in which each node contains
three components:

1. Previous reference
2. Data
3. Next reference

The previous reference points to the
preceding node, while the next reference
points to the succeeding node.

Unlike a Singly Linked List, a Doubly
Linked List supports traversal in both
forward and backward directions.

## Node Structure

    class Node {
        int data;
        Node prev;
        Node next;
    }

## Representation

    Head                         Tail
      |                            |
      v                            v
    null <- [10] <-> [20] <-> [30] -> null

## Head and Tail

- Head points to the first node.
- Tail points to the last node.
- The previous reference of head is null.
- The next reference of tail is null.
- Both references are null when the list
  is empty.

## Basic Operations

- Creation
- Insertion at beginning
- Insertion at end
- Insertion at a specified position
- Deletion from beginning
- Deletion from end
- Deletion by value
- Forward traversal
- Backward traversal
- Searching
- Counting nodes

## Creation

Initially, both head and tail are null.

Nodes are created dynamically using
the new keyword and connected through
previous and next references.

## Insertion at Beginning

A new node is inserted before the
current first node.

Before insertion:

    null <- 10 <-> 20 <-> 30 -> null

Insert 5:

    null <- 5 <-> 10 <-> 20 <-> 30 -> null

## Algorithm: Insertion at Beginning

1. Start.
2. Create a new node.
3. If the list is empty:
   - Set head and tail to newNode.
4. Otherwise:
   - Set newNode.next = head.
   - Set head.prev = newNode.
   - Set head = newNode.
5. Stop.

## Insertion at End

A new node is appended after the
current last node.

Before insertion:

    null <- 10 <-> 20 <-> 30 -> null

Insert 40:

    null <- 10 <-> 20 <-> 30 <-> 40 -> null

## Algorithm: Insertion at End

1. Start.
2. Create a new node.
3. If the list is empty:
   - Set head and tail to newNode.
4. Otherwise:
   - Set newNode.prev = tail.
   - Set tail.next = newNode.
   - Set tail = newNode.
5. Stop.

## Insertion at a Specified Position

A new node is inserted at a valid
one-based position.

The previous and next references
of adjacent nodes must be updated.

## Algorithm: Insertion at Position

1. Start.
2. Read the value and position.
3. Validate the position.
4. If position equals 1:
   - Insert at the beginning.
5. If position equals size + 1:
   - Insert at the end.
6. Otherwise:
   - Traverse to the node currently
     occupying the specified position.
   - Set newNode.prev = current.prev.
   - Set newNode.next = current.
   - Set current.prev.next = newNode.
   - Set current.prev = newNode.
7. Stop.

## Deletion from Beginning

The first node is removed by updating
the head reference.

## Algorithm: Deletion from Beginning

1. Start.
2. Check whether the list is empty.
3. If empty, display an error message.
4. If only one node exists:
   - Set head and tail to null.
5. Otherwise:
   - Set head = head.next.
   - Set head.prev = null.
6. Stop.

## Deletion from End

The last node is removed by updating
the tail reference.

## Algorithm: Deletion from End

1. Start.
2. Check whether the list is empty.
3. If empty, display an error message.
4. If only one node exists:
   - Set head and tail to null.
5. Otherwise:
   - Set tail = tail.prev.
   - Set tail.next = null.
6. Stop.

## Deletion by Value

The first occurrence of a specified
value is located and removed.

Before deletion:

    null <- 10 <-> 20 <-> 30 -> null

Delete 20:

    null <- 10 <-> 30 -> null

## Algorithm: Deletion by Value

1. Start.
2. Traverse the list to locate the value.
3. If the value is not found:
   - Display an appropriate message.
4. If the node is head:
   - Delete from the beginning.
5. If the node is tail:
   - Delete from the end.
6. Otherwise:
   - Set current.prev.next = current.next.
   - Set current.next.prev = current.prev.
7. Stop.

## Forward Traversal

Forward traversal starts from head
and follows the next references.

## Algorithm: Forward Traversal

1. Start.
2. Initialize temp = head.
3. While temp is not null:
   - Display temp.data.
   - Set temp = temp.next.
4. Stop.

## Backward Traversal

Backward traversal starts from tail
and follows the previous references.

## Algorithm: Backward Traversal

1. Start.
2. Initialize temp = tail.
3. While temp is not null:
   - Display temp.data.
   - Set temp = temp.prev.
4. Stop.

## Queue Using Linked List

A queue is a linear data structure
that follows the First In First Out
(FIFO) principle.

A queue can be implemented using
a Singly Linked List with two references:

- Front: Points to the first node.
- Rear: Points to the last node.

Insertion takes place at the rear,
while deletion takes place at the front.

## Queue Representation

    Front                    Rear
      |                        |
      v                        v
    [10] --> [20] --> [30] --> null

## Enqueue Operation

A new node is inserted at the rear
of the queue.

## Algorithm: Enqueue

1. Start.
2. Create a new node.
3. If rear is null:
   - Set front = newNode.
   - Set rear = newNode.
4. Otherwise:
   - Set rear.next = newNode.
   - Set rear = newNode.
5. Increment the queue size.
6. Stop.

## Dequeue Operation

The first node is removed from
the queue.

## Algorithm: Dequeue

1. Start.
2. Check whether front is null.
3. If true, report queue underflow.
4. Otherwise:
   - Store front.data.
   - Set front = front.next.
5. If front becomes null:
   - Set rear = null.
6. Decrement the queue size.
7. Display the removed element.
8. Stop.

## Peek Operation

Returns the value stored in the
front node without removing it.

## Algorithm: Peek

1. Start.
2. Check whether front is null.
3. If true, display an empty queue message.
4. Otherwise, display front.data.
5. Stop.

## Algorithm: Queue Display

1. Start.
2. Initialize temp = front.
3. While temp is not null:
   - Display temp.data.
   - Set temp = temp.next.
4. Stop.

## Complexity Analysis

### Doubly Linked List

| Operation | Time Complexity |
|-----------|-----------------|
| Insert at Beginning | O(1) |
| Insert at End | O(1) |
| Insert at Position | O(n) |
| Delete from Beginning | O(1) |
| Delete from End | O(1) |
| Delete by Value | O(n) |
| Searching | O(n) |
| Forward Traversal | O(n) |
| Backward Traversal | O(n) |
| Size | O(1) |
| Storage | O(n) |

### Linked List Queue

| Operation | Time Complexity |
|-----------|-----------------|
| Enqueue | O(1) |
| Dequeue | O(1) |
| Peek | O(1) |
| isEmpty | O(1) |
| Size | O(1) |
| Display | O(n) |
| Storage | O(n) |

## Singly vs Doubly Linked List

| Feature | Singly Linked List | Doubly Linked List |
|---------|--------------------|--------------------|
| References per Node | One | Two |
| Forward Traversal | Supported | Supported |
| Backward Traversal | Not Directly Supported | Supported |
| Memory Requirement | Lower | Higher |
| Delete Last Node | O(n) | O(1) with tail |
| Reference Management | Simpler | More Complex |

## Array Queue vs Linked List Queue

| Feature | Array Queue | Linked List Queue |
|---------|-------------|-------------------|
| Capacity | Fixed in basic implementation | Dynamic |
| Enqueue | O(1) | O(1) |
| Dequeue | O(1) | O(1) |
| Memory Allocation | Preallocated | Per node |
| False Overflow | Possible in linear queue | Not Applicable |
| Reference Overhead | No per-element link | Required |

## Advantages of Doubly Linked List

- Supports bidirectional traversal.
- Efficient insertion at both ends.
- Efficient deletion at both ends.
- Dynamic memory allocation.
- Easier removal of a known node.

## Disadvantages of Doubly Linked List

- Additional memory for previous references.
- More complex implementation.
- Multiple references must be updated.
- No constant-time random access.

## Advantages of Linked List Queue

- Dynamic growth.
- No predefined array capacity.
- Constant-time enqueue and dequeue.
- No shifting of elements.
- No false overflow.

## Disadvantages of Linked List Queue

- Additional memory for node references.
- Dynamic object allocation overhead.
- Growth is limited by available memory.

## Applications of Doubly Linked List

- Browser forward and backward navigation.
- Music playlists.
- Undo and redo systems.
- LRU cache implementation.
- Deque implementation.
- Navigation systems.
- Image viewers.

## Applications of Linked List Queue

- CPU process scheduling.
- Breadth First Search.
- Printer scheduling.
- Message processing.
- Network packet management.
- Customer service systems.
- Task scheduling.

## Edge Cases

- Empty linked list.
- Single-node linked list.
- Invalid insertion position.
- Duplicate values.
- Deletion of a missing value.
- Forward and backward traversal.
- Empty queue.
- Single-element queue.
- Queue underflow.
- Repeated enqueue and dequeue.

## Result

Doubly Linked List and Queue using
Linked List have been implemented
using Java.

The programs demonstrate dynamic node
creation, insertion, deletion,
bidirectional traversal and FIFO
queue operations.

## Verification

Compile and execute both programs
locally to verify their behavior
against the documented expected outputs.
