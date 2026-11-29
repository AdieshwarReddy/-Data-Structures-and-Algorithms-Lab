# Experiment 7: Singly Linked List and Linked List Stack

## Aim

### Experiment 7(A)

To write a Java program to implement a
Singly Linked List and perform creation,
insertion, deletion and traversal operations.

### Experiment 7(B)

To write a Java program to implement
a Stack using a Linked List and perform
push, pop, peek and display operations.

## Software Requirements

- Java Development Kit (JDK)
- Visual Studio Code or any Java IDE
- Command Prompt or Terminal

## Theory

### Linked List

A linked list is a linear data structure
consisting of a collection of nodes.

Unlike arrays, linked list nodes do not
need to occupy contiguous memory locations.

Each node contains data and a reference
to another node.

## Singly Linked List

A Singly Linked List is a linked list
in which each node contains two parts:

1. Data: Stores the value.
2. Next: Stores the reference to the next node.

The first node is accessed through a
reference called head.

The next reference of the last node is null.

## Node Structure

    class Node {
        int data;
        Node next;
    }

## Representation

    Head
      |
      v
    [10|next] --> [20|next] --> [30|null]

## Basic Linked List Operations

- Creation
- Insertion at beginning
- Insertion at end
- Insertion at a specified position
- Deletion from beginning
- Deletion from end
- Deletion by value
- Traversal
- Searching
- Counting nodes

## Creation

A linked list is created by allocating
nodes dynamically and connecting them
using next references.

Initially, head is null.

## Insertion at Beginning

A new node is created and connected
before the current first node.

The head reference is updated to point
to the new node.

Example:

Before insertion:

    Head --> 10 --> 20 --> 30 --> null

Insert 5:

    Head --> 5 --> 10 --> 20 --> 30 --> null

## Algorithm: Insertion at Beginning

1. Start.
2. Create a new node.
3. Store the given value in the node.
4. Set newNode.next = head.
5. Set head = newNode.
6. Stop.

## Insertion at End

A new node is appended after the
last node of the linked list.

Example:

    Head --> 10 --> 20 --> 30 --> null

Insert 40:

    Head --> 10 --> 20 --> 30 --> 40 --> null

## Algorithm: Insertion at End

1. Start.
2. Create a new node.
3. If head is null:
   - Set head = newNode.
4. Otherwise:
   - Initialize temp = head.
   - Traverse until temp.next is null.
   - Set temp.next = newNode.
5. Stop.

## Insertion at a Specified Position

A new node is inserted at a given
one-based position in the linked list.

Example:

    Head --> 10 --> 20 --> 30 --> null

Insert 15 at position 2:

    Head --> 10 --> 15 --> 20 --> 30 --> null

## Algorithm: Insertion at Position

1. Start.
2. Read the value and position.
3. Check whether the position is valid.
4. If position equals 1:
   - Insert at the beginning.
5. Otherwise, traverse to the node
   immediately before the required position.
6. Set newNode.next = temp.next.
7. Set temp.next = newNode.
8. Stop.

## Deletion from Beginning

The first node is removed by updating
head to point to the second node.

Before deletion:

    Head --> 10 --> 20 --> 30 --> null

After deletion:

    Head --> 20 --> 30 --> null

## Algorithm: Deletion from Beginning

1. Start.
2. Check whether head is null.
3. If true, report an empty list.
4. Otherwise, store head.data.
5. Set head = head.next.
6. Display the removed value.
7. Stop.

## Deletion from End

The last node is removed by setting
the next reference of the second-last
node to null.

## Algorithm: Deletion from End

1. Start.
2. Check whether the list is empty.
3. If the list contains one node:
   - Set head = null.
4. Otherwise, traverse to the
   second-last node.
5. Set its next reference to null.
6. Stop.

## Deletion by Value

The first occurrence of a specified
value is removed from the linked list.

Example:

    Head --> 10 --> 20 --> 30 --> null

Delete 20:

    Head --> 10 --> 30 --> null

## Algorithm: Deletion by Value

1. Start.
2. Check whether the list is empty.
3. If head contains the required value:
   - Set head = head.next.
4. Otherwise, traverse the list until
   the required node is found.
5. Update the previous node's next
   reference to skip the required node.
6. If the value is not found,
   display an appropriate message.
7. Stop.

## Traversal

Traversal is the process of visiting
each node of a linked list.

## Algorithm: Traversal

1. Start.
2. Initialize temp = head.
3. While temp is not null:
   - Display temp.data.
   - Set temp = temp.next.
4. Stop.

## Searching

Searching is the process of locating
a specified value in the linked list.

The list is traversed sequentially
until the value is found or the end
of the list is reached.

## Stack Using Linked List

A stack is a linear data structure
that follows the Last In First Out
(LIFO) principle.

A linked list can be used to implement
a stack without specifying a fixed
array capacity.

The first node of the linked list
represents the top of the stack.

## Stack Representation

    Top
     |
     v
    [30|next]
        |
        v
    [20|next]
        |
        v
    [10|null]

## Push Operation

A new node is inserted at the
beginning of the linked list.

## Algorithm: Push

1. Start.
2. Create a new node.
3. Store the given value.
4. Set newNode.next = top.
5. Set top = newNode.
6. Stop.

## Pop Operation

The first node is removed from
the linked list.

## Algorithm: Pop

1. Start.
2. Check whether top is null.
3. If true, report stack underflow.
4. Otherwise, retrieve top.data.
5. Set top = top.next.
6. Display the removed value.
7. Stop.

## Peek Operation

Returns the data stored in the
top node without removing it.

## Algorithm: Peek

1. Start.
2. Check whether top is null.
3. If true, report an empty stack.
4. Otherwise, display top.data.
5. Stop.

## Complexity Analysis

### Singly Linked List

| Operation | Time Complexity |
|-----------|-----------------|
| Insert at Beginning | O(1) |
| Insert at End | O(n) |
| Insert at Position | O(n) |
| Delete from Beginning | O(1) |
| Delete from End | O(n) |
| Delete by Value | O(n) |
| Searching | O(n) |
| Traversal | O(n) |
| Count Nodes | O(n) |
| Storage | O(n) |

Insertion at the end requires O(n)
time because this implementation
does not maintain a tail reference.

### Linked List Stack

| Operation | Time Complexity |
|-----------|-----------------|
| Push | O(1) |
| Pop | O(1) |
| Peek | O(1) |
| isEmpty | O(1) |
| Size | O(1) |
| Display | O(n) |
| Storage | O(n) |

## Array vs Linked List

| Feature | Array | Linked List |
|---------|-------|-------------|
| Memory Layout | Contiguous | Non-contiguous allowed |
| Size | Fixed after allocation | Dynamic |
| Random Access | O(1) | O(n) |
| Insertion at Beginning | O(n) | O(1) |
| Deletion at Beginning | O(n) | O(1) |
| Reference Overhead | No per-element link | Required |
| Cache Locality | Generally better | Generally lower |

## Array Stack vs Linked List Stack

| Feature | Array Stack | Linked List Stack |
|---------|-------------|-------------------|
| Capacity | Fixed in basic implementation | Dynamic |
| Push | O(1) | O(1) |
| Pop | O(1) | O(1) |
| Peek | O(1) | O(1) |
| Memory Allocation | Preallocated | Per node |
| Overflow | When array is full | When memory is exhausted |

## Advantages of Linked List

- Dynamic memory allocation.
- Efficient insertion at the beginning.
- Efficient deletion at the beginning.
- No requirement for contiguous memory.
- Useful for implementing other data structures.

## Disadvantages of Linked List

- Additional memory for node references.
- No direct random access.
- Sequential searching is required.
- More complex reference management.
- Reverse traversal is not directly supported.

## Applications of Linked List

- Dynamic data management.
- Stack and queue implementation.
- Graph adjacency lists.
- Polynomial representation.
- Hash table chaining.
- Memory management.
- Sparse matrix representation.

## Applications of Linked List Stack

- Expression evaluation.
- Function call management.
- Backtracking.
- Depth First Search.
- Undo operations.
- Syntax parsing.

## Edge Cases

- Empty linked list.
- Single-node linked list.
- Insertion at the beginning.
- Insertion at the end.
- Invalid insertion position.
- Deletion of a missing value.
- Duplicate values.
- Stack underflow.
- Repeated push and pop operations.

## Result

A Singly Linked List and a Stack using
a Linked List have been implemented
using Java.

The programs demonstrate dynamic node
creation, insertion, deletion, traversal,
searching and LIFO stack operations.

## Verification

Compile and execute both programs
locally to verify their behavior
against the documented expected outputs.
