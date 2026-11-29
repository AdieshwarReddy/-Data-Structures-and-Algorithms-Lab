# Experiment 1: Output

## Program 1(A): Linear Search

### Test Case 1: Element Found

Input:

    Enter number of elements: 5
    Enter array elements:
    10 25 30 45 50
    Enter search key: 30

Expected Output:

    Element found at index: 2
    Element found at position: 3

### Test Case 2: Element Not Found

Input:

    Enter number of elements: 5
    Enter array elements:
    10 25 30 45 50
    Enter search key: 100

Expected Output:

    Element not found.

### Test Case 3: First Element

Input:

    Enter number of elements: 5
    Enter array elements:
    10 25 30 45 50
    Enter search key: 10

Expected Output:

    Element found at index: 0
    Element found at position: 1

### Test Case 4: Last Element

Input:

    Enter number of elements: 5
    Enter array elements:
    10 25 30 45 50
    Enter search key: 50

Expected Output:

    Element found at index: 4
    Element found at position: 5

### Test Case 5: Duplicate Elements

Input:

    Enter number of elements: 5
    Enter array elements:
    10 20 30 20 40
    Enter search key: 20

Expected Output:

    Element found at index: 1
    Element found at position: 2

### Test Case 6: Empty Array

Input:

    Enter number of elements: 0
    Enter array elements:
    Enter search key: 10

Expected Output:

    Element not found.

## Linear Search Observation Table

| Array | Key | Expected Index |
|-------|-----|----------------|
| [10,25,30,45,50] | 30 | 2 |
| [10,25,30,45,50] | 100 | -1 |
| [10,25,30,45,50] | 10 | 0 |
| [10,25,30,45,50] | 50 | 4 |
| [10,20,30,20,40] | 20 | 1 |
| [] | 10 | -1 |

## Program 1(B): Substring Search

### Test Case 1: Substring Found

Input:

    Enter the main string: Hello World
    Enter the substring: World

Expected Output:

    Substring found at index: 6
    Substring found at position: 7

### Test Case 2: Substring Not Found

Input:

    Enter the main string: Data Structures
    Enter the substring: Python

Expected Output:

    Substring not found.

### Test Case 3: Match at Beginning

Input:

    Enter the main string: Java Programming
    Enter the substring: Java

Expected Output:

    Substring found at index: 0
    Substring found at position: 1

### Test Case 4: Repeated Substring

Input:

    Enter the main string: banana
    Enter the substring: ana

Expected Output:

    Substring found at index: 1
    Substring found at position: 2

### Test Case 5: Pattern Longer Than Text

Input:

    Enter the main string: Java
    Enter the substring: Programming

Expected Output:

    Substring not found.

### Test Case 6: Case-Sensitive Search

Input:

    Enter the main string: Hello World
    Enter the substring: world

Expected Output:

    Substring not found.

### Test Case 7: Empty Substring

Input:

    Enter the main string: Hello World
    Enter the substring:

Expected Output:

    Substring found at index: 0
    Substring found at position: 1

## Substring Search Observation Table

| Main String | Substring | Expected Index |
|-------------|-----------|----------------|
| Hello World | World | 6 |
| Data Structures | Python | -1 |
| Java Programming | Java | 0 |
| banana | ana | 1 |
| Java | Programming | -1 |
| Hello World | world | -1 |
| Hello World | Empty String | 0 |

## Complexity Analysis

| Algorithm | Worst Case Time | Auxiliary Space |
|-----------|-----------------|-----------------|
| Linear Search | O(n) | O(1) |
| Substring Search | O(n*m) | O(1) |

## Observations

- Linear Search works on unsorted arrays.
- Both programs return the first matching index.
- Java follows zero-based indexing.
- Substring searching is case-sensitive.
- Both programs return -1 when no match exists.
- An empty substring is treated as a match at index 0.

## Result

Linear Search and Substring Search algorithms
have been implemented using Java.

The expected outputs demonstrate successful
searching and handling of unsuccessful searches.

## Verification Status

The outputs are illustrative expected results.
Actual execution is required to verify the programs.
