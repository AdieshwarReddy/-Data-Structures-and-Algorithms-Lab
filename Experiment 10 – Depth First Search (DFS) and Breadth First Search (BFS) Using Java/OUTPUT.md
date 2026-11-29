# Experiment 10: Output

## Program 10(A): Depth First Search

### Test Case 1: Connected Graph

Input:

    6
    5
    0 1
    0 2
    1 3
    1 4
    2 5
    0

Graph Representation:

          0
         / \
        1   2
       / \   \
      3   4   5

Expected Output:

    Adjacency List:
    0 -> 1 2
    1 -> 0 3 4
    2 -> 0 5
    3 -> 1
    4 -> 1
    5 -> 2

    DFS Traversal: 0 1 3 4 2 5

### Test Case 2: Graph Containing a Cycle

Input:

    4
    4
    0 1
    1 2
    2 3
    3 0
    0

Expected Output:

    DFS Traversal: 0 1 2 3

The visited array prevents infinite
traversal around the cycle.

### Test Case 3: Disconnected Graph

Input:

    5
    3
    0 1
    1 2
    3 4
    0

Expected Output:

    DFS Traversal: 0 1 2

Vertices 3 and 4 are not reachable
from starting vertex 0.

### Test Case 4: Single Vertex

Input:

    1
    0
    0

Expected Output:

    DFS Traversal: 0

### Test Case 5: Graph Without Edges

Input:

    4
    0
    2

Expected Output:

    DFS Traversal: 2

### Test Case 6: Invalid Starting Vertex

Input:

    3
    2
    0 1
    1 2
    5

Expected Output:

    Invalid starting vertex.

### Test Case 7: Self-Loop

Input:

    3
    3
    0 0
    0 1
    1 2
    0

Expected Output:

    DFS Traversal: 0 1 2

### Test Case 8: Different Starting Vertex

Input:

    6
    5
    0 1
    0 2
    1 3
    1 4
    2 5
    2

Expected Output:

    DFS Traversal: 2 0 1 3 4 5

## DFS Observation Table

| Step | Visited Vertex | Traversal |
|------|----------------|-----------|
| 1 | 0 | 0 |
| 2 | 1 | 0,1 |
| 3 | 3 | 0,1,3 |
| 4 | 4 | 0,1,3,4 |
| 5 | 2 | 0,1,3,4,2 |
| 6 | 5 | 0,1,3,4,2,5 |

## Program 10(B): Breadth First Search

### Test Case 1: Connected Graph

Input:

    6
    5
    0 1
    0 2
    1 3
    1 4
    2 5
    0

Expected Output:

    Adjacency List:
    0 -> 1 2
    1 -> 0 3 4
    2 -> 0 5
    3 -> 1
    4 -> 1
    5 -> 2

    BFS Traversal: 0 1 2 3 4 5

### Test Case 2: Graph Containing a Cycle

Input:

    4
    4
    0 1
    1 2
    2 3
    3 0
    0

Expected Output:

    BFS Traversal: 0 1 3 2

### Test Case 3: Disconnected Graph

Input:

    5
    3
    0 1
    1 2
    3 4
    0

Expected Output:

    BFS Traversal: 0 1 2

### Test Case 4: Single Vertex

Input:

    1
    0
    0

Expected Output:

    BFS Traversal: 0

### Test Case 5: Graph Without Edges

Input:

    4
    0
    2

Expected Output:

    BFS Traversal: 2

### Test Case 6: Invalid Starting Vertex

Input:

    3
    2
    0 1
    1 2
    5

Expected Output:

    Invalid starting vertex.

### Test Case 7: Self-Loop

Input:

    3
    3
    0 0
    0 1
    1 2
    0

Expected Output:

    BFS Traversal: 0 1 2

### Test Case 8: Different Starting Vertex

Input:

    6
    5
    0 1
    0 2
    1 3
    1 4
    2 5
    2

Expected Output:

    BFS Traversal: 2 0 5 1 3 4

## BFS Observation Table

| Step | Processed Vertex | Queue | Traversal |
|------|------------------|-------|-----------|
| Initial | None | 0 | Empty |
| 1 | 0 | 1,2 | 0 |
| 2 | 1 | 2,3,4 | 0,1 |
| 3 | 2 | 3,4,5 | 0,1,2 |
| 4 | 3 | 4,5 | 0,1,2,3 |
| 5 | 4 | 5 | 0,1,2,3,4 |
| 6 | 5 | Empty | 0,1,2,3,4,5 |

## DFS and BFS Comparison

| Test Case | DFS | BFS |
|-----------|-----|-----|
| Connected Graph | 0,1,3,4,2,5 | 0,1,2,3,4,5 |
| Cyclic Graph | 0,1,2,3 | 0,1,3,2 |
| Disconnected Graph | 0,1,2 | 0,1,2 |
| Single Vertex | 0 | 0 |
| No Edges | 2 | 2 |
| Self-Loop | 0,1,2 | 0,1,2 |
| Starting Vertex 2 | 2,0,1,3,4,5 | 2,0,5,1,3,4 |

## Complexity Analysis

| Algorithm | Time Complexity | Auxiliary Space |
|-----------|-----------------|-----------------|
| DFS | O(V + E) | O(V) |
| BFS | O(V + E) | O(V) |

These are worst-case bounds for
adjacency-list implementations.

## Observations

- DFS explores vertices depth-wise.
- BFS explores vertices level-wise.
- DFS uses recursion or a stack.
- BFS uses a queue.
- Both algorithms use a visited array.
- Each reachable vertex is visited once.
- Cycles do not cause infinite traversal.
- Traversal order depends on starting
  vertex and adjacency list ordering.
- BFS can find shortest paths in
  unweighted graphs.
- DFS does not guarantee shortest paths.
- Disconnected components are not visited
  unless a traversal is started from them.

## Result

Depth First Search and Breadth First
Search have been implemented using Java.

The expected outputs demonstrate
systematic graph traversal using
recursion and queues.

## Verification Status

The documented outputs are expected
results based on logical dry runs.

Actual compilation and execution are
required for verification.
