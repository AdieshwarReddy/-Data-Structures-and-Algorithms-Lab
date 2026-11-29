# Experiment 10: Graph Traversal Using DFS and BFS

## Aim

### Experiment 10(A)

To write a Java program to implement
Depth First Search (DFS) traversal
on a graph.

### Experiment 10(B)

To write a Java program to implement
Breadth First Search (BFS) traversal
on a graph.

## Software Requirements

- Java Development Kit (JDK)
- Visual Studio Code or any Java IDE
- Command Prompt or Terminal

## Theory

### Graph

A graph is a non-linear data structure
consisting of vertices and edges.

A graph is mathematically represented as:

    G = (V, E)

Where:

- V represents the set of vertices.
- E represents the set of edges.

Graphs are used to represent relationships
between different objects.

## Graph Terminology

- Vertex: An individual node in a graph.
- Edge: A connection between two vertices.
- Degree: Number of incident edges in
  an undirected graph.
- Path: A sequence of connected vertices.
- Cycle: A closed path with no repeated
  vertices except its starting and ending vertex.
- Connected Graph: A graph in which every
  pair of vertices is connected by a path.
- Disconnected Graph: A graph containing
  multiple connected components.

## Types of Graphs

### Directed Graph

A graph in which edges have a direction.

### Undirected Graph

A graph in which edges connect vertices
in both directions.

### Weighted Graph

A graph in which edges have associated
weights or costs.

### Unweighted Graph

A graph in which edges do not have
explicit weights.

## Graph Representation

Graphs can be represented using:

1. Adjacency Matrix
2. Adjacency List

## Adjacency Matrix

An adjacency matrix is a two-dimensional
array of size V x V.

If an edge exists between vertices i and j,
the corresponding entry is set to 1
for an unweighted graph.

Otherwise, it is set to 0.

Space Complexity: O(V^2)

## Adjacency List

An adjacency list stores a list of
neighboring vertices for each vertex.

Example:

    0 -> 1, 2
    1 -> 0, 3, 4
    2 -> 0, 5
    3 -> 1
    4 -> 1
    5 -> 2

Space Complexity: O(V + E)

Both programs use adjacency lists.

## Example Graph

          0
         / \
        1   2
       / \   \
      3   4   5

Vertices: 6

Edges:

    (0, 1)
    (0, 2)
    (1, 3)
    (1, 4)
    (2, 5)

## Graph Traversal

Graph traversal is the process of
systematically visiting vertices
in a graph.

The two fundamental graph traversal
algorithms are:

1. Depth First Search (DFS)
2. Breadth First Search (BFS)

## Depth First Search (DFS)

Depth First Search is a graph traversal
algorithm that explores a path as deeply
as possible before backtracking.

DFS can be implemented using:

- Recursion
- Explicit Stack

This experiment uses recursion.

A visited array prevents repeated visits
and infinite traversal in cyclic graphs.

## Algorithm: DFS

1. Start.
2. Create an adjacency list.
3. Initialize all vertices as unvisited.
4. Read the starting vertex.
5. Mark the starting vertex as visited.
6. Display the current vertex.
7. Visit each adjacent unvisited vertex
   recursively.
8. Backtrack when no unvisited adjacent
   vertices remain.
9. Continue until all reachable vertices
   have been visited.
10. Stop.

## DFS Pseudocode

    DFS(vertex):

        visited[vertex] = true

        print vertex

        for each neighbor of vertex:

            if neighbor is not visited:

                DFS(neighbor)

## DFS Dry Run

Starting Vertex: 0

Step 1: Visit 0.
Step 2: Visit 1.
Step 3: Visit 3.
Step 4: Backtrack to 1.
Step 5: Visit 4.
Step 6: Backtrack to 0.
Step 7: Visit 2.
Step 8: Visit 5.

DFS Traversal:

    0 1 3 4 2 5

## Breadth First Search (BFS)

Breadth First Search is a graph traversal
algorithm that explores vertices in
increasing order of their distance
from the starting vertex.

BFS uses a Queue data structure.

The queue follows the First In First Out
(FIFO) principle.

Vertices are marked as visited when they
are inserted into the queue to prevent
duplicate insertion.

## Algorithm: BFS

1. Start.
2. Create an adjacency list.
3. Initialize all vertices as unvisited.
4. Create an empty queue.
5. Read the starting vertex.
6. Mark the starting vertex as visited.
7. Insert the starting vertex into the queue.
8. While the queue is not empty:
   - Remove the front vertex.
   - Display the removed vertex.
   - Examine all its adjacent vertices.
   - Mark each unvisited neighbor as visited.
   - Insert each newly visited neighbor
     into the queue.
9. Continue until the queue becomes empty.
10. Stop.

## BFS Pseudocode

    BFS(start):

        create an empty queue

        visited[start] = true

        enqueue(start)

        while queue is not empty:

            vertex = dequeue()

            print vertex

            for each neighbor of vertex:

                if neighbor is not visited:

                    visited[neighbor] = true

                    enqueue(neighbor)

## BFS Dry Run

Starting Vertex: 0

| Step | Vertex Processed | Queue |
|------|------------------|-------|
| Initial | None | 0 |
| 1 | 0 | 1, 2 |
| 2 | 1 | 2, 3, 4 |
| 3 | 2 | 3, 4, 5 |
| 4 | 3 | 4, 5 |
| 5 | 4 | 5 |
| 6 | 5 | Empty |

BFS Traversal:

    0 1 2 3 4 5

## Complexity Analysis

Using an adjacency list:

| Algorithm | Worst-Case Time | Auxiliary Space |
|-----------|-----------------|-----------------|
| DFS | O(V + E) | O(V) |
| BFS | O(V + E) | O(V) |

Where:

- V is the number of vertices.
- E is the number of edges.

DFS requires auxiliary space for the
visited array and recursion stack.

BFS requires auxiliary space for the
visited array and queue.

Graph storage requires O(V + E) space.

Using an adjacency matrix, both traversal
algorithms require O(V^2) time in the
worst case.

## DFS vs BFS

| Feature | DFS | BFS |
|---------|-----|-----|
| Full Form | Depth First Search | Breadth First Search |
| Data Structure | Stack or Recursion | Queue |
| Traversal | Depth-wise | Level-wise |
| Principle | LIFO | FIFO |
| Unweighted Shortest Path | Not Guaranteed | Guaranteed |
| Worst-Case Time | O(V + E) | O(V + E) |
| Auxiliary Space | O(V) | O(V) |
| Backtracking | Supported Naturally | Not Typically Used |

## Advantages of DFS

- Simple recursive implementation.
- Useful for exploring paths.
- Supports backtracking.
- Useful for detecting cycles.
- Can identify connected components.
- Useful for topological sorting of DAGs.

## Disadvantages of DFS

- Does not guarantee shortest paths.
- Deep recursion may cause stack overflow.
- Traversal order depends on neighbor order.

## Advantages of BFS

- Finds shortest paths in unweighted graphs.
- Explores vertices level by level.
- Useful for finding minimum edge distances.
- Does not require recursion.

## Disadvantages of BFS

- May require a large queue.
- Can consume considerable memory
  in wide graphs.
- Does not directly solve shortest paths
  in arbitrary weighted graphs.

## Applications of DFS

- Maze solving.
- Cycle detection.
- Topological sorting.
- Connected component detection.
- Backtracking problems.
- Dependency analysis.
- Strongly connected component algorithms.

## Applications of BFS

- Shortest paths in unweighted graphs.
- Social network analysis.
- Network broadcasting.
- Web crawling.
- Level-order tree traversal.
- Minimum-move problems.
- Bipartite graph checking.

## Edge Cases

- Graph containing a single vertex.
- Graph containing no edges.
- Graph containing cycles.
- Disconnected graph.
- Invalid starting vertex.
- Self-loops.
- Duplicate edges.

## Implementation Notes

- Vertices are numbered from 0 to V - 1.
- Both programs implement undirected graphs.
- Neighbors are visited in edge insertion order.
- Traversal visits only vertices reachable
  from the selected starting vertex.
- A visited array prevents repeated visits.

## Result

Depth First Search and Breadth First
Search algorithms have been implemented
using Java.

The programs demonstrate depth-wise
and level-wise graph traversal using
recursion and queues respectively.

## Verification

Compile and execute both programs
locally to verify the expected outputs.
