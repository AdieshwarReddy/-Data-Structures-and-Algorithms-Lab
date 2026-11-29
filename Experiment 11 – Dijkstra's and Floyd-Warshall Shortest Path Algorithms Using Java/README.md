# Experiment 11: Shortest Path Algorithms

## Aim

### Experiment 11(A)

To write a Java program to implement
Dijkstra's algorithm for finding the
shortest paths from a source vertex
to all other vertices in a weighted graph.

### Experiment 11(B)

To write a Java program to implement
the Floyd-Warshall algorithm for finding
the shortest paths between all pairs
of vertices in a weighted graph.

## Software Requirements

- Java Development Kit (JDK)
- Visual Studio Code or any Java IDE
- Command Prompt or Terminal

## Theory

### Weighted Graph

A weighted graph is a graph in which
each edge has an associated numerical
weight or cost.

The weight may represent:

- Distance
- Travel time
- Network latency
- Transportation cost
- Resource consumption

## Shortest Path

The shortest path between two vertices
is a path whose total edge weight is
minimum among all possible paths
between those vertices.

## Types of Shortest Path Problems

1. Single-source shortest path
2. Single-destination shortest path
3. Single-pair shortest path
4. All-pairs shortest path

## Dijkstra's Algorithm

Dijkstra's algorithm is a greedy
algorithm used to calculate shortest
paths from a single source vertex
to all reachable vertices in a graph
with non-negative edge weights.

It was developed by Edsger W. Dijkstra.

The algorithm repeatedly selects
the unprocessed vertex having the
smallest tentative distance and
updates the distances of its neighbors.

## Greedy Approach

A greedy algorithm makes a locally
optimal choice at each step.

Dijkstra's algorithm selects the
vertex with the smallest known
distance at every iteration.

## Relaxation

Relaxation is the process of updating
the shortest known distance to a vertex.

For an edge from u to v:

    if distance[u] + weight(u, v)
       < distance[v]:

        distance[v] =
            distance[u] + weight(u, v)

The predecessor of v is also updated
to reconstruct the shortest path.

## Algorithm: Dijkstra

1. Start.
2. Read the number of vertices.
3. Construct the weighted graph.
4. Read the source vertex.
5. Initialize all distances to infinity.
6. Set the source distance to zero.
7. Mark all vertices as unvisited.
8. Select the unvisited vertex having
   the smallest tentative distance.
9. If no reachable unvisited vertex
   remains, terminate the loop.
10. Mark the selected vertex as visited.
11. Examine its adjacent vertices.
12. Relax the edges whenever a shorter
    distance is discovered.
13. Repeat until all reachable vertices
    have been processed.
14. Display the shortest distances
    and corresponding paths.
15. Stop.

## Dijkstra Pseudocode

    Dijkstra(graph, source):

        distance[] = infinity
        visited[] = false
        parent[] = -1

        distance[source] = 0

        repeat V times:

            u = unvisited vertex
                with minimum distance

            if no such vertex exists:
                break

            visited[u] = true

            for each neighbor v of u:

                if v is not visited:

                    newDistance =
                        distance[u] + weight[u][v]

                    if newDistance < distance[v]:

                        distance[v] = newDistance

                        parent[v] = u

        return distance

## Example Weighted Graph

Edges:

    0 -- 1 : 4
    0 -- 2 : 1
    2 -- 1 : 2
    1 -- 3 : 1
    2 -- 3 : 5
    3 -- 4 : 3
    1 -- 4 : 7

Source Vertex: 0

## Dijkstra Dry Run

INF represents infinity.

| Selected Vertex | D[0] | D[1] | D[2] | D[3] | D[4] |
|-----------------|------|------|------|------|------|
| Initial | 0 | INF | INF | INF | INF |
| 0 | 0 | 4 | 1 | INF | INF |
| 2 | 0 | 3 | 1 | 6 | INF |
| 1 | 0 | 3 | 1 | 4 | 10 |
| 3 | 0 | 3 | 1 | 4 | 7 |
| 4 | 0 | 3 | 1 | 4 | 7 |

Final shortest distances:

    0 -> 0 = 0
    0 -> 1 = 3
    0 -> 2 = 1
    0 -> 3 = 4
    0 -> 4 = 7

## Floyd-Warshall Algorithm

The Floyd-Warshall algorithm is a
dynamic programming algorithm used
to calculate shortest paths between
every pair of vertices in a graph.

It supports positive, zero and negative
edge weights.

Finite shortest paths are not defined
for vertex pairs affected by reachable
negative-weight cycles.

## Dynamic Programming

Dynamic programming solves problems
by combining solutions to smaller
subproblems.

Floyd-Warshall progressively considers
each vertex as a possible intermediate
vertex between a source and destination.

## Recurrence Relation

    D[i][j] = min(
        D[i][j],
        D[i][k] + D[k][j]
    )

Where:

- i represents the source vertex.
- j represents the destination vertex.
- k represents the intermediate vertex.
- D[i][j] represents the shortest
  known distance from i to j.

## Initial Distance Matrix

The distance matrix is initialized
using the following rules:

- Distance from a vertex to itself is 0.
- Distance between directly connected
  vertices equals the edge weight.
- Distance between vertices without
  a direct edge is infinity.

## Algorithm: Floyd-Warshall

1. Start.
2. Read the number of vertices.
3. Initialize the distance matrix.
4. Read all weighted edges.
5. Consider each vertex k as an
   intermediate vertex.
6. For every source vertex i:
7. For every destination vertex j:
8. Check whether paths from i to k
   and k to j exist.
9. Update the distance using:

       D[i][j] = min(
           D[i][j],
           D[i][k] + D[k][j]
       )

10. Repeat for every intermediate vertex.
11. Check the diagonal entries for
    negative-weight cycles.
12. Display the shortest distance matrix
    if no negative cycle is detected.
13. Stop.

## Floyd-Warshall Pseudocode

    for k = 0 to V - 1:

        for i = 0 to V - 1:

            for j = 0 to V - 1:

                if D[i][k] != INF
                   and D[k][j] != INF:

                    D[i][j] = min(
                        D[i][j],
                        D[i][k] + D[k][j]
                    )

## Example Initial Distance Matrix

    0    3    INF  7
    8    0    2    INF
    5    INF  0    1
    2    INF  INF  0

## Final Shortest Distance Matrix

    0    3    5    6
    5    0    2    3
    3    6    0    1
    2    5    7    0

## Negative Edge Weights

Dijkstra's algorithm requires
non-negative edge weights.

Floyd-Warshall supports negative
edge weights and can detect
negative-weight cycles.

## Negative Cycle

A negative-weight cycle is a cycle
whose total edge weight is negative.

Repeatedly traversing such a cycle
can reduce the path cost indefinitely.

After Floyd-Warshall execution,
a negative diagonal entry indicates
the presence of a negative cycle.

    D[i][i] < 0

## Complexity Analysis

### Dijkstra's Algorithm

This experiment uses an adjacency
matrix and linear minimum selection.

| Operation | Complexity |
|-----------|------------|
| Time Complexity | O(V^2) |
| Graph Storage | O(V^2) |
| Auxiliary Space | O(V) |

A priority queue and adjacency list
can improve performance for sparse graphs.

### Floyd-Warshall Algorithm

| Operation | Complexity |
|-----------|------------|
| Time Complexity | O(V^3) |
| Distance Matrix | O(V^2) |
| Additional Working Space | O(1) |

## Dijkstra vs Floyd-Warshall

| Feature | Dijkstra | Floyd-Warshall |
|---------|----------|----------------|
| Approach | Greedy | Dynamic Programming |
| Problem Type | Single Source | All Pairs |
| Time Complexity | O(V^2) in this implementation | O(V^3) |
| Negative Edges | Not Supported | Supported |
| Negative Cycle Detection | Not Supported | Supported |
| Main Storage | Graph and Distance Array | Distance Matrix |
| Output | Source-to-Vertex Distances | All-Pairs Distance Matrix |

## Advantages of Dijkstra

- Efficient for single-source problems.
- Finds optimal paths with non-negative
  edge weights.
- Supports path reconstruction.
- Useful in routing and navigation.

## Disadvantages of Dijkstra

- Does not support negative edge weights.
- Matrix implementation requires
  quadratic graph storage.
- Must be repeated for multiple sources.

## Advantages of Floyd-Warshall

- Calculates all-pairs shortest paths.
- Simple dynamic programming structure.
- Supports negative edge weights.
- Detects negative-weight cycles.
- Works with directed and undirected graphs.

## Disadvantages of Floyd-Warshall

- Requires O(V^3) execution time.
- Requires O(V^2) matrix storage.
- Expensive for very large graphs.
- Finite shortest paths are undefined
  for pairs affected by negative cycles.

## Applications of Dijkstra

- GPS navigation systems.
- Network routing protocols.
- Transportation route optimization.
- Robot path planning.
- Communication networks.
- Game pathfinding.

## Applications of Floyd-Warshall

- All-pairs network routing.
- Transportation cost analysis.
- Network distance matrices.
- Graph optimization.
- Transitive closure variants.
- Multi-location route analysis.

## Edge Cases

- Single vertex.
- Disconnected graph.
- Zero-weight edges.
- Duplicate edges.
- Negative edge weights.
- Negative-weight cycles.
- Invalid source vertex.
- Unreachable destination vertices.

## Implementation Notes

- Vertices are numbered from 0 to V - 1.
- Dijkstra uses an undirected graph.
- Floyd-Warshall uses a directed graph.
- Both programs accept weighted edge lists.
- Long integers are used for distances.
- Infinity represents unreachable vertices.
- Duplicate edges retain the minimum weight.
- Dijkstra rejects negative edge weights.
- Floyd-Warshall detects negative cycles.

## Result

Dijkstra's and Floyd-Warshall shortest
path algorithms have been implemented
using Java.

The programs demonstrate single-source
and all-pairs shortest path calculations
using greedy and dynamic programming
approaches respectively.

## Verification

Compile and execute both programs
locally to verify the documented
expected outputs.
