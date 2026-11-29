# Experiment 6: Queue and Circular Queue

## Aim

### Experiment 6(A)

To write a Java program to implement a queue
using an array and perform enqueue, dequeue,
peek and display operations.

### Experiment 6(B)

To write a Java program to implement a
Circular Queue and perform enqueue,
dequeue and display operations.

## Software Requirements

- Java Development Kit (JDK)
- Visual Studio Code or any Java IDE
- Command Prompt or Terminal

## Theory

### Queue

A queue is a linear data structure that
follows the First In First Out (FIFO)
principle.

The element inserted first is the first
element to be removed.

Insertion is performed at the rear end,
while deletion is performed at the front end.

## Queue Representation

    Dequeue                         Enqueue
       <--                             <--
          [10] [20] [30] [40] [50]
            ^                   ^
          Front                Rear

## Basic Queue Operations

### Enqueue

Inserts an element at the rear end
of the queue.

### Dequeue

Removes an element from the front
end of the queue.

### Peek

Returns the front element without
removing it.

### Display

Displays all elements from the front
to the rear of the queue.

### isEmpty

Checks whether the queue contains
no elements.

### isFull

Checks whether the queue has reached
its insertion limit.

## Queue Overflow

Queue overflow occurs when an insertion
is attempted but no available insertion
position exists.

## Queue Underflow

Queue underflow occurs when a deletion
is attempted on an empty queue.

## Linear Queue Using Array

A linear queue can be implemented using
an array and two integer variables:

- front
- rear

Initially:

    front = -1
    rear = -1

When the first element is inserted:

    front = 0
    rear = 0

During subsequent insertions:

    rear = rear + 1

During deletion:

    front = front + 1

When the last element is removed,
front and rear are reset to -1.

## Limitation of Linear Queue

In a simple array-based linear queue,
the rear index moves only forward.

Even if elements are removed from the
front, the unused positions cannot be
reused until the queue becomes empty
and its indices are reset.

This condition is sometimes called
false overflow.

## Example of False Overflow

Initial Queue:

    [10] [20] [30] [40] [50]
      F                   R

After removing two elements:

    [ ]  [ ]  [30] [40] [50]
                F         R

Although two positions are available,
the rear has reached the last index.

The linear queue cannot insert another
element without resetting or rearranging
its elements.

A Circular Queue solves this limitation.

## Algorithm: Linear Queue Enqueue

1. Start.
2. Check whether rear equals capacity - 1.
3. If true, report queue overflow.
4. If the queue is empty, set front to 0.
5. Increment rear.
6. Insert the element at queue[rear].
7. Stop.

## Algorithm: Linear Queue Dequeue

1. Start.
2. Check whether front equals -1.
3. If true, report queue underflow.
4. Retrieve queue[front].
5. If front equals rear:
   - Set front and rear to -1.
6. Otherwise, increment front.
7. Display the removed element.
8. Stop.

## Algorithm: Linear Queue Display

1. Start.
2. Check whether the queue is empty.
3. If empty, display an appropriate message.
4. Otherwise, traverse from front to rear.
5. Display each element.
6. Stop.

## Circular Queue

A Circular Queue is a queue in which
the last array position is logically
connected to the first position.

It is also known as a Ring Buffer.

Unlike a simple linear queue, a Circular
Queue can reuse positions made available
by previous dequeue operations.

The modulo operator is used to wrap
indices around the array.

## Circular Queue Representation

             [0]
          /       \
        [4]       [1]
         |         |
        [3]-------[2]

The index after the last position
returns to the first position.

## Circular Queue Conditions

### Empty Condition

    front == -1

### Full Condition

    (rear + 1) % capacity == front

### Rear Update

    rear = (rear + 1) % capacity

### Front Update

    front = (front + 1) % capacity

## Working Principle

1. Insert elements at the rear.
2. Remove elements from the front.
3. When an index reaches the last position,
   use modulo arithmetic to return to index 0.
4. Reuse available positions.
5. Prevent insertion when the queue is full.
6. Prevent deletion when the queue is empty.

## Circular Queue Example

Capacity:

    5

Initial Queue:

    [10, 20, 30, 40, 50]

    front = 0
    rear = 4

After removing 10 and 20:

    front = 2
    rear = 4

Insert 60:

    rear = (4 + 1) % 5
    rear = 0

Insert 70:

    rear = (0 + 1) % 5
    rear = 1

Physical Array:

    [60, 70, 30, 40, 50]

Logical Queue Order:

    30 40 50 60 70

## Algorithm: Circular Queue Enqueue

1. Start.
2. Check whether:
   (rear + 1) % capacity == front.
3. If true, report queue overflow.
4. If the queue is empty:
   - Set front = 0.
   - Set rear = 0.
5. Otherwise:
   - Set rear = (rear + 1) % capacity.
6. Insert the element at queue[rear].
7. Stop.

## Algorithm: Circular Queue Dequeue

1. Start.
2. Check whether front equals -1.
3. If true, report queue underflow.
4. Retrieve queue[front].
5. If front equals rear:
   - Set front = -1.
   - Set rear = -1.
6. Otherwise:
   - Set front = (front + 1) % capacity.
7. Display the removed element.
8. Stop.

## Algorithm: Circular Queue Display

1. Start.
2. Check whether the queue is empty.
3. Initialize i = front.
4. Display queue[i].
5. If i equals rear, terminate traversal.
6. Otherwise, update:
   i = (i + 1) % capacity.
7. Repeat from step 4.
8. Stop.

## Pseudocode: Circular Queue

    Enqueue(value):

        if (rear + 1) % capacity == front:

            print "Queue Overflow"

        else:

            if front == -1:

                front = 0
                rear = 0

            else:

                rear = (rear + 1) % capacity

            queue[rear] = value

    Dequeue():

        if front == -1:

            print "Queue Underflow"

        else:

            value = queue[front]

            if front == rear:

                front = -1
                rear = -1

            else:

                front = (front + 1) % capacity

            return value

## Complexity Analysis

| Operation | Linear Queue | Circular Queue |
|-----------|--------------|----------------|
| Enqueue | O(1) | O(1) |
| Dequeue | O(1) | O(1) |
| Peek | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| isFull | O(1) | O(1) |
| Display | O(n) | O(n) |
| Size | O(1) | O(1) |
| Storage | O(capacity) | O(capacity) |

## Linear Queue vs Circular Queue

| Feature | Linear Queue | Circular Queue |
|---------|--------------|----------------|
| Principle | FIFO | FIFO |
| Structure | Linear | Circular |
| Index movement | Forward | Wrap-around |
| Memory utilization | Limited | Efficient |
| Reuse of deleted positions | Not immediately | Yes |
| False overflow | Possible | Avoided |
| Modulo operation | Not required | Required |
| Implementation | Simple | Slightly complex |

## Advantages of Linear Queue

- Simple implementation.
- Constant-time insertion and deletion.
- Maintains FIFO ordering.
- Suitable for basic scheduling tasks.

## Disadvantages of Linear Queue

- Fixed storage capacity.
- Possible false overflow.
- Inefficient reuse of deleted positions.

## Advantages of Circular Queue

- Efficient memory utilization.
- Reuses previously occupied positions.
- Avoids false overflow.
- Constant-time insertion and deletion.
- Suitable for continuous data processing.

## Disadvantages of Circular Queue

- More complex index management.
- Requires modulo arithmetic.
- Fixed capacity in array implementation.
- Full and empty conditions require care.

## Applications of Queue

- CPU process scheduling.
- Printer job scheduling.
- Customer service systems.
- Breadth First Search.
- Network packet management.
- Task scheduling.
- Message processing.

## Applications of Circular Queue

- Round Robin CPU scheduling.
- Circular buffers.
- Streaming data processing.
- Keyboard input buffers.
- Audio and video buffering.
- Network communication.
- Embedded systems.
- Producer-consumer systems.

## Edge Cases

- Empty queue.
- Full queue.
- Single-element queue.
- Capacity of one.
- Repeated insertion and deletion.
- Invalid capacity.
- Invalid menu choice.
- Rear index wrap-around.
- Front index wrap-around.

## Result

Linear Queue and Circular Queue have been
implemented using arrays in Java.

The programs demonstrate FIFO ordering,
enqueue, dequeue, peek, display, overflow
and underflow conditions.

The Circular Queue demonstrates efficient
reuse of available array positions using
modulo arithmetic.

## Verification

Compile and execute both programs locally
to verify their behavior against the
documented expected outputs.
