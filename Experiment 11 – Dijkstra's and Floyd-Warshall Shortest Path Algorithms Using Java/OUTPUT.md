# Experiment 11: Output

## Program 11(A): Dijkstra's Algorithm

### Test Case 1: Connected Weighted Graph

Input:

    5
    7
    0 1 4
    0 2 1
    2 1 2
    1 3 1
    2 3 5
    3 4 3
    1 4 7
    0

Expected Output:

    Vertex  Distance  Path
    0       0         0
    1       3         0 -> 2 -> 1
    2       1         0 -> 2
    3       4         0 -> 2 -> 1 -> 3
    4       7         0 -> 2 -> 1 -> 3 -> 4

### Test Case 2: Disconnected Graph

Input:

    4
    2
    0 1 5
    1 2 3
    0

Expected Output:

    Vertex  Distance  Path
    0       0         0
    1       5         0 -> 1
    2       8         0 -> 1 -> 2
    3       INF       Unreachable

### Test Case 3: Single Vertex

Input:

    1
    0
    0

Expected Output:

    Vertex  Distance  Path
    0       0         0

### Test Case 4: Zero-Weight Edge

Input:

    3
    3
    0 1 0
    1 2 2
    0 2 5
    0

Expected Output:

    Vertex  Distance  Path
    0       0         0
    1       0         0 -> 1
    2       2         0 -> 1 -> 2

### Test Case 5: Negative Edge Weight

Input:

    3
    2
    0 1 4
    1 2 -3

Expected Output:

    Dijkstra does not support negative edge weights.

### Test Case 6: Duplicate Edges

Input:

    3
    3
    0 1 10
    0 1 2
    1 2 3
    0

Expected Output:

    Vertex  Distance  Path
    0       0         0
    1       2         0 -> 1
    2       5         0 -> 1 -> 2

### Test Case 7: Invalid Source Vertex

Input:

    3
    2
    0 1 4
    1 2 5
    5

Expected Output:

    Invalid source vertex.

### Test Case 8: Graph Without Edges

Input:

    3
    0
    0

Expected Output:

    Vertex  Distance  Path
    0       0         0
    1       INF       Unreachable
    2       INF       Unreachable

## Dijkstra Observation Table

| Iteration | Selected Vertex | D[0] | D[1] | D[2] | D[3] | D[4] |
|-----------|-----------------|------|------|------|------|------|
| Initial | None | 0 | INF | INF | INF | INF |
| 1 | 0 | 0 | 4 | 1 | INF | INF |
| 2 | 2 | 0 | 3 | 1 | 6 | INF |
| 3 | 1 | 0 | 3 | 1 | 4 | 10 |
| 4 | 3 | 0 | 3 | 1 | 4 | 7 |
| 5 | 4 | 0 | 3 | 1 | 4 | 7 |

## Program 11(B): Floyd-Warshall Algorithm

### Test Case 1: Directed Weighted Graph

Input:

    4
    7
    0 1 3
    0 3 7
    1 0 8
    1 2 2
    2 0 5
    2 3 1
    3 0 2

Initial Distance Matrix:

    0    3    INF  7
    8    0    2    INF
    5    INF  0    1
    2    INF  INF  0

Expected Final Distance Matrix:

    0    3    5    6
    5    0    2    3
    3    6    0    1
    2    5    7    0

### Test Case 2: Negative Edge Without Negative Cycle

Input:

    3
    3
    0 1 4
    1 2 -2
    0 2 5

Expected Final Distance Matrix:

    0    4    2
    INF  0   -2
    INF  INF  0

### Test Case 3: Negative-Weight Cycle

Input:

    3
    3
    0 1 1
    1 2 -3
    2 0 1

Expected Output:

    Negative-weight cycle detected.
    Finite shortest paths are undefined for affected pairs.

### Test Case 4: Disconnected Graph

Input:

    3
    1
    0 1 5

Expected Final Distance Matrix:

    0    5    INF
    INF  0    INF
    INF  INF  0

### Test Case 5: Single Vertex

Input:

    1
    0

Expected Final Distance Matrix:

    0

### Test Case 6: Zero-Weight Edges

Input:

    3
    3
    0 1 0
    1 2 0
    0 2 5

Expected Final Distance Matrix:

    0    0    0
    INF  0    0
    INF  INF  0

### Test Case 7: Duplicate Edges

Input:

    3
    3
    0 1 8
    0 1 3
    1 2 2

Expected Final Distance Matrix:

    0    3    5
    INF  0    2
    INF  INF  0

### Test Case 8: Graph Without Edges

Input:

    3
    0

Expected Final Distance Matrix:

    0    INF  INF
    INF  0    INF
    INF  INF  0

### Test Case 9: Negative Self-Loop

Input:

    1
    1
    0 0 -1

Expected Output:

    Negative-weight cycle detected.

## Floyd-Warshall Observation Matrices

### Initial Matrix

    0    3    INF  7
    8    0    2    INF
    5    INF  0    1
    2    INF  INF  0

### After Intermediate Vertex 0

    0    3    INF  7
    8    0    2    15
    5    8    0    1
    2    5    INF  0

### After Intermediate Vertex 1

    0    3    5    7
    8    0    2    15
    5    8    0    1
    2    5    7    0

### After Intermediate Vertex 2

    0    3    5    6
    7    0    2    3
    5    8    0    1
    2    5    7    0

### After Intermediate Vertex 3

    0    3    5    6
    5    0    2    3
    3    6    0    1
    2    5    7    0

## Complexity Analysis

| Algorithm | Time Complexity | Main Storage |
|-----------|-----------------|--------------|
| Dijkstra | O(V^2) | O(V^2) |
| Floyd-Warshall | O(V^3) | O(V^2) |

## Observations

- Dijkstra follows a greedy approach.
- Floyd-Warshall follows dynamic programming.
- Dijkstra calculates single-source
  shortest paths.
- Floyd-Warshall calculates all-pairs
  shortest paths.
- Relaxation improves tentative distances.
- Dijkstra requires non-negative weights.
- Floyd-Warshall supports negative weights.
- Negative diagonal entries indicate
  negative-weight cycles.
- Unreachable vertices retain infinity.
- Zero-weight edges are valid.
- Duplicate edges retain the minimum weight.
- Predecessor references reconstruct
  shortest paths in Dijkstra's algorithm.

## Result

Dijkstra's and Floyd-Warshall algorithms
have been implemented using Java.

The expected outputs demonstrate
single-source shortest paths, path
reconstruction, all-pairs shortest
distances and negative-cycle detection.

## Verification Status

The documented outputs are expected
results based on logical dry runs.

Actual compilation and execution are
required for verification.
