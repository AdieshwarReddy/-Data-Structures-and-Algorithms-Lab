# Experiment 2: Output

## Program 2(A): Binary Search

### Test Case 1: Element Found

Input:

    Enter number of elements: 7
    Enter elements in ascending order:
    10 20 30 40 50 60 70
    Enter search key: 60

Expected Output:

    Element found at index: 5
    Element found at position: 6

### Test Case 2: Element Not Found

Input:

    Enter number of elements: 5
    Enter elements in ascending order:
    10 20 30 40 50
    Enter search key: 35

Expected Output:

    Element not found.

### Test Case 3: First Element

Input:

    Enter number of elements: 5
    Enter elements in ascending order:
    10 20 30 40 50
    Enter search key: 10

Expected Output:

    Element found at index: 0
    Element found at position: 1

### Test Case 4: Last Element

Input:

    Enter number of elements: 5
    Enter elements in ascending order:
    10 20 30 40 50
    Enter search key: 50

Expected Output:

    Element found at index: 4
    Element found at position: 5

### Test Case 5: Duplicate Elements

Input:

    Enter number of elements: 5
    Enter elements in ascending order:
    10 20 20 20 30
    Enter search key: 20

Expected Output:

    Element found at index: 2
    Element found at position: 3

### Test Case 6: Empty Array

Input:

    Enter number of elements: 0
    Enter elements in ascending order:
    Enter search key: 10

Expected Output:

    Element not found.

### Test Case 7: Unsorted Array

Input:

    Enter number of elements: 5
    Enter elements in ascending order:
    30 10 50 20 40

Expected Output:

    Error: Array must be sorted.

## Binary Search Observation Table

| Array | Key | Expected Index |
|-------|-----|----------------|
| [10,20,30,40,50,60,70] | 60 | 5 |
| [10,20,30,40,50] | 35 | -1 |
| [10,20,30,40,50] | 10 | 0 |
| [10,20,30,40,50] | 50 | 4 |
| [10,20,20,20,30] | 20 | 2 |
| [] | 10 | -1 |

## Program 2(B): Square Root Using Binary Search

### Test Case 1: Perfect Square

Input:

    Enter a number: 25

Expected Output:

    Integer Square Root: 5
    Decimal Square Root: 5.000000

### Test Case 2: Non-Perfect Square

Input:

    Enter a number: 27

Expected Output:

    Integer Square Root: 5
    Decimal Square Root: 5.196152

### Test Case 3: Square Root of Zero

Input:

    Enter a number: 0

Expected Output:

    Integer Square Root: 0
    Decimal Square Root: 0.000000

### Test Case 4: Square Root of One

Input:

    Enter a number: 1

Expected Output:

    Integer Square Root: 1
    Decimal Square Root: 1.000000

### Test Case 5: Large Perfect Square

Input:

    Enter a number: 10000

Expected Output:

    Integer Square Root: 100
    Decimal Square Root: 100.000000

### Test Case 6: Negative Number

Input:

    Enter a number: -16

Expected Output:

    Square root is not real for negative numbers.

### Test Case 7: Maximum Java Integer

Input:

    Enter a number: 2147483647

Expected Output:

    Integer Square Root: 46340
    Decimal Square Root: 46340.950001

## Square Root Observation Table

| Number | Integer Square Root | Decimal Square Root |
|--------|---------------------|---------------------|
| 0 | 0 | 0.000000 |
| 1 | 1 | 1.000000 |
| 2 | 1 | 1.414214 |
| 16 | 4 | 4.000000 |
| 25 | 5 | 5.000000 |
| 27 | 5 | 5.196152 |
| 100 | 10 | 10.000000 |
| 10000 | 100 | 100.000000 |
| 2147483647 | 46340 | 46340.950001 |

## Complexity Analysis

| Operation | Time Complexity | Auxiliary Space |
|-----------|-----------------|-----------------|
| Binary Search | O(log n) | O(1) |
| Sorted Array Validation | O(n) | O(1) |
| Integer Square Root | O(log(N+1)) | O(1) |
| Decimal Square Root | O(k) | O(1) |

The complete Binary Search program takes O(n)
time when input reading and sorted array
validation are included.

The searching function itself takes O(log n).

The decimal square root function uses
at most 100 iterations.

## Observations

- Binary Search requires sorted data.
- The search interval is reduced by half.
- Binary Search returns -1 for an absent key.
- With duplicates, the algorithm returns a
  matching index, not necessarily the first.
- Square roots can be calculated without Math.sqrt().
- Integer square root returns the floor value.
- Decimal square root provides an approximation.
- Negative numbers do not have real square roots.
- Using long for integer multiplication prevents
  overflow for non-negative Java int inputs.

## Result

Binary Search and Square Root algorithms
have been implemented using Java.

The expected outputs demonstrate efficient
searching and numerical computation.

## Verification Status

The outputs are expected results.
Actual execution is required for verification.
