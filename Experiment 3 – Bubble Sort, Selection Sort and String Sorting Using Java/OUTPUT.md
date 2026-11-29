# Experiment 3: Output

## Program 3(A): Bubble Sort

### Test Case 1: Unsorted Array

Input:

    Enter number of elements: 5
    Enter array elements:
    64 34 25 12 22

Expected Output:

    Original Array: [64, 34, 25, 12, 22]
    Pass 1: [34, 25, 12, 22, 64]
    Pass 2: [25, 12, 22, 34, 64]
    Pass 3: [12, 22, 25, 34, 64]
    Pass 4: [12, 22, 25, 34, 64]
    Sorted Array: [12, 22, 25, 34, 64]

### Test Case 2: Already Sorted Array

Input:

    Enter number of elements: 5
    Enter array elements:
    10 20 30 40 50

Expected Output:

    Original Array: [10, 20, 30, 40, 50]
    Pass 1: [10, 20, 30, 40, 50]
    Sorted Array: [10, 20, 30, 40, 50]

### Test Case 3: Reverse-Sorted Array

Input:

    Enter number of elements: 5
    Enter array elements:
    50 40 30 20 10

Expected Output:

    Original Array: [50, 40, 30, 20, 10]
    Pass 1: [40, 30, 20, 10, 50]
    Pass 2: [30, 20, 10, 40, 50]
    Pass 3: [20, 10, 30, 40, 50]
    Pass 4: [10, 20, 30, 40, 50]
    Sorted Array: [10, 20, 30, 40, 50]

### Test Case 4: Duplicate Elements

Input:

    5
    30 10 20 10 30

Expected Final Output:

    Sorted Array: [10, 10, 20, 30, 30]

### Test Case 5: Negative Numbers

Input:

    5
    -5 10 -2 0 3

Expected Final Output:

    Sorted Array: [-5, -2, 0, 3, 10]

### Test Case 6: Empty Array

Input:

    0

Expected Final Output:

    Sorted Array: []

## Program 3(B): Selection Sort

### Test Case 1: Unsorted Array

Input:

    Enter number of elements: 5
    Enter array elements:
    64 25 12 22 11

Expected Output:

    Original Array: [64, 25, 12, 22, 11]
    Pass 1: [11, 25, 12, 22, 64]
    Pass 2: [11, 12, 25, 22, 64]
    Pass 3: [11, 12, 22, 25, 64]
    Pass 4: [11, 12, 22, 25, 64]
    Sorted Array: [11, 12, 22, 25, 64]

### Test Case 2: Already Sorted Array

Input:

    5
    10 20 30 40 50

Expected Final Output:

    Sorted Array: [10, 20, 30, 40, 50]

### Test Case 3: Reverse-Sorted Array

Input:

    5
    50 40 30 20 10

Expected Output:

    Original Array: [50, 40, 30, 20, 10]
    Pass 1: [10, 40, 30, 20, 50]
    Pass 2: [10, 20, 30, 40, 50]
    Pass 3: [10, 20, 30, 40, 50]
    Pass 4: [10, 20, 30, 40, 50]
    Sorted Array: [10, 20, 30, 40, 50]

### Test Case 4: Duplicate Elements

Input:

    5
    40 20 40 10 20

Expected Final Output:

    Sorted Array: [10, 20, 20, 40, 40]

### Test Case 5: Negative Numbers

Input:

    5
    -10 5 -3 0 2

Expected Final Output:

    Sorted Array: [-10, -3, 0, 2, 5]

### Test Case 6: Single Element

Input:

    1
    100

Expected Final Output:

    Sorted Array: [100]

## Program 3(C): String Sorting

### Test Case 1: Fruit Names

Input:

    Enter number of strings: 5
    Enter strings:
    Mango
    Apple
    Banana
    Orange
    Grapes

Expected Output:

    Original Strings: [Mango, Apple, Banana, Orange, Grapes]
    Strings in Alphabetical Order:
    Apple
    Banana
    Grapes
    Mango
    Orange

### Test Case 2: Mixed Case Strings

Input:

    4
    python
    Java
    apple
    Banana

Expected Output:

    Strings in Alphabetical Order:
    apple
    Banana
    Java
    python

### Test Case 3: Duplicate Strings

Input:

    4
    Mango
    Apple
    Mango
    Banana

Expected Output:

    Strings in Alphabetical Order:
    Apple
    Banana
    Mango
    Mango

### Test Case 4: Strings Containing Spaces

Input:

    3
    Data Science
    Artificial Intelligence
    Machine Learning

Expected Output:

    Strings in Alphabetical Order:
    Artificial Intelligence
    Data Science
    Machine Learning

## Integer Sorting Observation Table

| Input Array | Expected Sorted Array |
|-------------|-----------------------|
| [64,34,25,12,22] | [12,22,25,34,64] |
| [64,25,12,22,11] | [11,12,22,25,64] |
| [10,20,30,40,50] | [10,20,30,40,50] |
| [50,40,30,20,10] | [10,20,30,40,50] |
| [30,10,20,10,30] | [10,10,20,30,30] |
| [-5,10,-2,0,3] | [-5,-2,0,3,10] |
| [] | [] |
| [100] | [100] |

## Complexity Analysis

| Algorithm | Best Case | Worst Case | Auxiliary Space |
|-----------|-----------|------------|-----------------|
| Bubble Sort | O(n) | O(n^2) | O(1) |
| Selection Sort | O(n^2) | O(n^2) | O(1) |
| String Sorting | O(n*L) | O(n^2*L) | O(1) |

L represents the maximum string length.

The complexity table describes the sorting
algorithms themselves, excluding input,
output and diagnostic pass printing.

## Observations

- Bubble Sort compares adjacent elements.
- Selection Sort selects the minimum element.
- Both algorithms sort integers in ascending order.
- Optimized Bubble Sort stops when no swaps occur.
- Selection Sort performs fewer swaps in general.
- Both algorithms support duplicate elements.
- Both algorithms support negative integers.
- String sorting uses compareToIgnoreCase().
- Original capitalization is preserved.
- Bubble Sort is stable.
- Standard Selection Sort is generally unstable.

## Result

Bubble Sort, Selection Sort and String Sorting
algorithms have been implemented using Java.

The expected outputs demonstrate correct
arrangement of integer arrays and strings.

## Verification Status

The documented outputs are expected results.
Actual compilation and execution are required
for verification.
