# Experiment 4: Output

## Program 4(A): Quick Sort

### Test Case 1: Unsorted Array

Input:

    Enter number of elements: 6
    Enter array elements:
    10 7 8 9 1 5

Expected Output:

    Original Array: [10, 7, 8, 9, 1, 5]
    Pivot: 5 | Array: [1, 5, 8, 9, 10, 7]
    Pivot: 7 | Array: [1, 5, 7, 9, 10, 8]
    Pivot: 8 | Array: [1, 5, 7, 8, 10, 9]
    Pivot: 9 | Array: [1, 5, 7, 8, 9, 10]
    Sorted Array: [1, 5, 7, 8, 9, 10]

### Test Case 2: Already Sorted Array

Input:

    5
    10 20 30 40 50

Expected Output:

    Original Array: [10, 20, 30, 40, 50]
    Pivot: 50 | Array: [10, 20, 30, 40, 50]
    Pivot: 40 | Array: [10, 20, 30, 40, 50]
    Pivot: 30 | Array: [10, 20, 30, 40, 50]
    Pivot: 20 | Array: [10, 20, 30, 40, 50]
    Sorted Array: [10, 20, 30, 40, 50]

### Test Case 3: Reverse-Sorted Array

Input:

    5
    50 40 30 20 10

Expected Final Output:

    Sorted Array: [10, 20, 30, 40, 50]

### Test Case 4: Duplicate Elements

Input:

    6
    30 10 20 10 30 20

Expected Final Output:

    Sorted Array: [10, 10, 20, 20, 30, 30]

### Test Case 5: Negative Numbers

Input:

    5
    -5 10 -2 0 3

Expected Final Output:

    Sorted Array: [-5, -2, 0, 3, 10]

### Test Case 6: Empty Array

Input:

    0

Expected Output:

    Original Array: []
    Sorted Array: []

### Test Case 7: Single Element

Input:

    1
    100

Expected Output:

    Original Array: [100]
    Sorted Array: [100]

### Test Case 8: All Elements Equal

Input:

    5
    7 7 7 7 7

Expected Final Output:

    Sorted Array: [7, 7, 7, 7, 7]

## Program 4(B): Merge Sort

### Test Case 1: Unsorted Array

Input:

    Enter number of elements: 7
    Enter array elements:
    38 27 43 3 9 82 10

Expected Output:

    Original Array: [38, 27, 43, 3, 9, 82, 10]
    Merged: [27, 38]
    Merged: [3, 43]
    Merged: [3, 27, 38, 43]
    Merged: [9, 82]
    Merged: [9, 10, 82]
    Merged: [3, 9, 10, 27, 38, 43, 82]
    Sorted Array: [3, 9, 10, 27, 38, 43, 82]

### Test Case 2: Already Sorted Array

Input:

    5
    10 20 30 40 50

Expected Output:

    Original Array: [10, 20, 30, 40, 50]
    Merged: [10, 20]
    Merged: [10, 20, 30]
    Merged: [40, 50]
    Merged: [10, 20, 30, 40, 50]
    Sorted Array: [10, 20, 30, 40, 50]

### Test Case 3: Reverse-Sorted Array

Input:

    5
    50 40 30 20 10

Expected Final Output:

    Sorted Array: [10, 20, 30, 40, 50]

### Test Case 4: Duplicate Elements

Input:

    6
    40 20 40 10 20 30

Expected Final Output:

    Sorted Array: [10, 20, 20, 30, 40, 40]

### Test Case 5: Negative Numbers

Input:

    5
    -10 5 -3 0 2

Expected Final Output:

    Sorted Array: [-10, -3, 0, 2, 5]

### Test Case 6: Empty Array

Input:

    0

Expected Output:

    Original Array: []
    Sorted Array: []

### Test Case 7: Single Element

Input:

    1
    100

Expected Output:

    Original Array: [100]
    Sorted Array: [100]

### Test Case 8: All Elements Equal

Input:

    5
    8 8 8 8 8

Expected Final Output:

    Sorted Array: [8, 8, 8, 8, 8]

## Observation Table

| Input Array | Expected Sorted Array |
|-------------|-----------------------|
| [10,7,8,9,1,5] | [1,5,7,8,9,10] |
| [38,27,43,3,9,82,10] | [3,9,10,27,38,43,82] |
| [10,20,30,40,50] | [10,20,30,40,50] |
| [50,40,30,20,10] | [10,20,30,40,50] |
| [30,10,20,10,30,20] | [10,10,20,20,30,30] |
| [-5,10,-2,0,3] | [-5,-2,0,3,10] |
| [] | [] |
| [100] | [100] |
| [7,7,7,7,7] | [7,7,7,7,7] |

## Complexity Analysis

| Algorithm | Best Case | Average Case | Worst Case |
|-----------|-----------|--------------|------------|
| Quick Sort | O(n log n) | O(n log n) | O(n^2) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) |

## Auxiliary Space

| Algorithm | Auxiliary Space |
|-----------|-----------------|
| Quick Sort - Average | O(log n) |
| Quick Sort - Worst | O(n) |
| Merge Sort | O(n) |

The complexity analysis describes the sorting
algorithms without diagnostic output.

Printing the complete array after each Quick
Sort partition adds additional processing
and output overhead.

## Observations

- Both algorithms use Divide and Conquer.
- Quick Sort partitions the array using a pivot.
- Merge Sort divides the array into two halves.
- Quick Sort performance depends on pivot selection.
- Merge Sort provides guaranteed O(n log n) time.
- Merge Sort preserves the relative order
  of elements with equal sorting keys.
- Standard Quick Sort is generally unstable.
- Both algorithms support duplicate values.
- Both algorithms support negative integers.
- Both algorithms handle empty arrays.
- Merge Sort requires additional temporary arrays.
- Quick Sort uses recursive stack memory.

## Result

Quick Sort and Merge Sort algorithms have
been implemented using Java.

The expected outputs demonstrate sorting
of integer arrays in ascending order.

## Verification Status

The documented outputs are expected results.
Actual compilation and execution are required
for verification.
