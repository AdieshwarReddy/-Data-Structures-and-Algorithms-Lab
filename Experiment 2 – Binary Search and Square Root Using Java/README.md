# Experiment 2: Binary Search and Square Root

## Aim

### Experiment 2(A)

To write a Java program to perform Binary Search
to search for a key value in a given sorted
list of integers.

### Experiment 2(B)

To write a Java program to find the square root
of a number using Binary Search.

## Software Requirements

- Java Development Kit (JDK)
- Visual Studio Code or any Java IDE
- Command Prompt or Terminal

## Theory

### Binary Search

Binary Search is an efficient searching algorithm
that finds the position of a target element
within a sorted collection.

It follows the divide-and-conquer technique
by repeatedly dividing the search interval
into two halves.

Unlike Linear Search, Binary Search does not
examine every element sequentially.

## Working Principle

Binary Search maintains three variables:

- low: Starting index of the search interval.
- high: Ending index of the search interval.
- mid: Middle index of the search interval.

The middle index is calculated using:

    mid = low + (high - low) / 2

If the middle element is equal to the search
key, the algorithm returns its index.

If the search key is smaller than the middle
element, searching continues in the left half.

If the search key is greater than the middle
element, searching continues in the right half.

The process continues until the element is
found or the search interval becomes empty.

## Example

Array: [10, 20, 30, 40, 50, 60, 70]

Search Key: 60

| Iteration | Low | High | Mid | Element | Action |
|-----------|-----|------|-----|---------|--------|
| 1 | 0 | 6 | 3 | 40 | Search right half |
| 2 | 4 | 6 | 5 | 60 | Element found |

Result: Element found at index 5.

## Algorithm: Binary Search

1. Start.
2. Read the number of elements.
3. Read the sorted array elements.
4. Read the search key.
5. Initialize low = 0.
6. Initialize high = n - 1.
7. Repeat while low <= high.
8. Calculate the middle index.
9. If array[mid] equals the key, return mid.
10. If array[mid] is smaller than the key,
    set low = mid + 1.
11. Otherwise, set high = mid - 1.
12. Return -1 if the element is not found.
13. Stop.

## Pseudocode

    BinarySearch(array, key):

        low = 0
        high = length(array) - 1

        while low <= high:

            mid = low + (high - low) / 2

            if array[mid] == key:
                return mid

            else if array[mid] < key:
                low = mid + 1

            else:
                high = mid - 1

        return -1

## Square Root Using Binary Search

The square root of a non-negative number N
is a value whose square is equal to N.

Binary Search can be applied to find the
square root without using Math.sqrt().

For integer inputs, the algorithm searches
for the largest integer whose square is
less than or equal to N.

This is known as the floor square root.

## Example

Number: 25

| Iteration | Low | High | Mid | Mid Squared |
|-----------|-----|------|-----|-------------|
| 1 | 0 | 25 | 12 | 144 |
| 2 | 0 | 11 | 5 | 25 |

Square Root: 5

For a non-perfect square:

    Number = 27
    Floor Square Root = 5
    Approximate Square Root = 5.196152

## Algorithm: Integer Square Root

1. Start.
2. Read a non-negative integer N.
3. Initialize low = 0 and high = N.
4. Initialize answer = 0.
5. Calculate the middle value.
6. Calculate the square of the middle value.
7. If mid squared equals N, return mid.
8. If mid squared is smaller than N,
   store mid as the current answer and
   search the right half.
9. Otherwise, search the left half.
10. Repeat until low becomes greater than high.
11. Return the stored answer.
12. Stop.

## Pseudocode

    SquareRoot(N):

        low = 0
        high = N
        answer = 0

        while low <= high:

            mid = low + (high - low) / 2

            if mid * mid == N:
                return mid

            else if mid * mid < N:
                answer = mid
                low = mid + 1

            else:
                high = mid - 1

        return answer

## Decimal Square Root

Binary Search can also approximate the
square root of a number using decimal values.

The search interval is repeatedly divided
until the required precision is achieved.

In this experiment, 100 iterations are used
to obtain a floating-point approximation.

The final result is displayed to six
decimal places.

## Complexity Analysis

### Binary Search

| Case | Time Complexity |
|------|-----------------|
| Best Case | O(1) |
| Average Case | O(log n) |
| Worst Case | O(log n) |
| Auxiliary Space | O(1) |

### Integer Square Root

| Parameter | Complexity |
|-----------|------------|
| Best Case | O(1) |
| Worst Case | O(log(N+1)) |
| Auxiliary Space | O(1) |

### Decimal Square Root

| Parameter | Complexity |
|-----------|------------|
| Time Complexity | O(k) |
| Auxiliary Space | O(1) |

Here, k is the number of binary search
iterations used to approximate the result.

## Linear Search vs Binary Search

| Feature | Linear Search | Binary Search |
|---------|---------------|---------------|
| Technique | Sequential | Divide and Conquer |
| Sorted Data Required | No | Yes |
| Best Case | O(1) | O(1) |
| Worst Case | O(n) | O(log n) |
| Auxiliary Space | O(1) | O(1) |
| Large Sorted Arrays | Less Efficient | More Efficient |

## Advantages

- Efficient for large sorted datasets.
- Reduces the search interval by half.
- Requires fewer comparisons.
- Uses constant auxiliary memory when iterative.
- Can solve numerical search problems.
- Suitable for finding square roots and boundaries.

## Disadvantages

- Requires sorted data for array searching.
- Sorting may introduce additional overhead.
- Not efficient on ordinary linked lists.
- Incorrect boundary updates may cause infinite loops.

## Applications

- Searching sorted arrays.
- Searching ordered records.
- Finding square roots.
- Finding lower and upper bounds.
- Finding insertion positions.
- Numerical optimization.
- Searching monotonic functions.
- Competitive programming.

## Edge Cases

- Empty array.
- Single-element array.
- Search key not present.
- Search key at the first or last index.
- Duplicate elements.
- Unsorted array input.
- Square root of zero.
- Square root of one.
- Perfect squares.
- Non-perfect squares.
- Negative numbers.
- Large integer values.

## Result

Java programs for Binary Search and Square Root
using Binary Search have been implemented.

The programs demonstrate efficient searching
in sorted arrays and numerical computation
without using the built-in square root function.

## Verification

Compile and execute the programs locally
to verify their behavior.
