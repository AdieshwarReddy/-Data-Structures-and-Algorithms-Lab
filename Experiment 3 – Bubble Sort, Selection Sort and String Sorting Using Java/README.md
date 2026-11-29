# Experiment 3: Basic Sorting Algorithms

## Aim

### Experiment 3(A)

To write a Java program to sort a given list
of integers using the Bubble Sort algorithm.

### Experiment 3(B)

To write a Java program to sort a given list
of integers using the Selection Sort algorithm.

### Experiment 3(C)

To write a Java program using a sorting
algorithm to sort an array of strings
in alphabetical order.

## Software Requirements

- Java Development Kit (JDK)
- Visual Studio Code or any Java IDE
- Command Prompt or Terminal

## Theory

### Sorting

Sorting is the process of arranging data
in a particular order.

Data can be arranged in ascending order,
descending order or alphabetical order.

Sorting improves the efficiency of searching,
data processing and information retrieval.

## Bubble Sort

Bubble Sort is a comparison-based sorting
algorithm that repeatedly compares adjacent
elements and swaps them if they are in
the wrong order.

After each complete pass, the largest
remaining element moves to its correct
position at the end of the unsorted portion.

This process continues until the entire
array is sorted.

## Working Principle

1. Compare two adjacent elements.
2. Swap them if the first element is greater.
3. Move to the next adjacent pair.
4. Continue until the end of the unsorted portion.
5. Repeat the process for the remaining elements.
6. Stop when no swaps are required.

## Bubble Sort Example

Initial Array:

    [64, 34, 25, 12, 22]

Pass 1:

    [34, 25, 12, 22, 64]

Pass 2:

    [25, 12, 22, 34, 64]

Pass 3:

    [12, 22, 25, 34, 64]

Pass 4:

    [12, 22, 25, 34, 64]

Sorted Array:

    [12, 22, 25, 34, 64]

## Algorithm: Bubble Sort

1. Start.
2. Read the number of elements.
3. Read the array elements.
4. Initialize the outer loop.
5. Compare adjacent elements.
6. Swap elements if they are in the wrong order.
7. Repeat comparisons for the unsorted portion.
8. Stop early if no swaps occur.
9. Display the sorted array.
10. Stop.

## Pseudocode

    BubbleSort(array):

        n = length(array)

        for i = 0 to n - 2:

            swapped = false

            for j = 0 to n - i - 2:

                if array[j] > array[j+1]:

                    swap(array[j], array[j+1])
                    swapped = true

            if swapped == false:
                break

## Selection Sort

Selection Sort is a comparison-based
sorting algorithm that repeatedly selects
the smallest element from the unsorted
portion of an array and places it in
its correct position.

The array is divided into two portions:

- Sorted portion
- Unsorted portion

Initially, the sorted portion is empty.

After every pass, the smallest remaining
element is moved to the beginning of
the unsorted portion.

## Working Principle

1. Assume the first unsorted element is minimum.
2. Compare it with the remaining elements.
3. Find the actual minimum element.
4. Swap it with the first unsorted element.
5. Increase the size of the sorted portion.
6. Repeat until the array is sorted.

## Selection Sort Example

Initial Array:

    [64, 25, 12, 22, 11]

Pass 1:

    [11, 25, 12, 22, 64]

Pass 2:

    [11, 12, 25, 22, 64]

Pass 3:

    [11, 12, 22, 25, 64]

Pass 4:

    [11, 12, 22, 25, 64]

Sorted Array:

    [11, 12, 22, 25, 64]

## Algorithm: Selection Sort

1. Start.
2. Read the number of elements.
3. Read the array elements.
4. Initialize the current index.
5. Assume the current element is minimum.
6. Search the remaining unsorted elements.
7. Identify the minimum element.
8. Swap it with the current element if necessary.
9. Move to the next index.
10. Repeat until the array is sorted.
11. Display the sorted array.
12. Stop.

## Pseudocode

    SelectionSort(array):

        n = length(array)

        for i = 0 to n - 2:

            minIndex = i

            for j = i + 1 to n - 1:

                if array[j] < array[minIndex]:
                    minIndex = j

            if minIndex != i:
                swap(array[i], array[minIndex])

## String Sorting

String sorting is the process of arranging
strings in a specified alphabetical or
lexicographical order.

In Java, strings can be compared using
the compareTo() method.

For case-insensitive comparison, Java
provides compareToIgnoreCase().

## String Comparison

The compareToIgnoreCase() method returns:

- A negative value if the first string
  precedes the second string.
- Zero if both strings are equivalent
  under case-insensitive comparison.
- A positive value if the first string
  follows the second string.

In this experiment, Bubble Sort is used
to arrange strings in case-insensitive
lexicographical order.

## Example

Original Strings:

    Mango
    Apple
    Banana
    Orange
    Grapes

Sorted Strings:

    Apple
    Banana
    Grapes
    Mango
    Orange

## Algorithm: String Sorting

1. Start.
2. Read the number of strings.
3. Read all strings into an array.
4. Compare adjacent strings using
   compareToIgnoreCase().
5. Swap the strings if the first string
   follows the second string.
6. Repeat the comparisons.
7. Stop early if no swaps occur.
8. Display the sorted strings.
9. Stop.

## Pseudocode

    StringSort(strings):

        n = length(strings)

        for i = 0 to n - 2:

            swapped = false

            for j = 0 to n - i - 2:

                if strings[j].compareToIgnoreCase(
                    strings[j+1]) > 0:

                    swap(strings[j], strings[j+1])
                    swapped = true

            if swapped == false:
                break

## Complexity Analysis

| Algorithm | Best Case | Average Case | Worst Case | Auxiliary Space |
|-----------|-----------|--------------|------------|-----------------|
| Optimized Bubble Sort | O(n) | O(n^2) | O(n^2) | O(1) |
| Selection Sort | O(n^2) | O(n^2) | O(n^2) | O(1) |
| String Bubble Sort | O(n*L) | O(n^2*L) | O(n^2*L) | O(1) |

Where:

- n is the number of elements.
- L is the maximum string length.

## Bubble Sort vs Selection Sort

| Feature | Bubble Sort | Selection Sort |
|---------|-------------|----------------|
| Technique | Adjacent comparisons | Minimum selection |
| Best Case | O(n), optimized | O(n^2) |
| Worst Case | O(n^2) | O(n^2) |
| Maximum Swaps | O(n^2) | O(n) |
| Stable | Yes | Generally no |
| In-place | Yes | Yes |
| Adaptive | Yes, optimized | No |

## Stable Sorting

A sorting algorithm is stable if it
preserves the original relative order
of elements having equal sorting keys.

Bubble Sort is stable when equal elements
are not swapped.

Standard Selection Sort is generally
not stable.

## In-place Sorting

An in-place sorting algorithm rearranges
elements within the original array using
a small amount of additional memory.

Bubble Sort and Selection Sort both
perform in-place sorting.

## Advantages of Bubble Sort

- Simple to understand.
- Easy to implement.
- Stable sorting algorithm.
- Requires constant auxiliary memory.
- Can terminate early for sorted arrays.

## Disadvantages of Bubble Sort

- Inefficient for large datasets.
- Requires many comparisons and swaps.
- Quadratic worst-case time complexity.

## Advantages of Selection Sort

- Simple implementation.
- Requires relatively few swaps.
- Uses constant auxiliary memory.
- Suitable for small datasets.

## Disadvantages of Selection Sort

- Quadratic time complexity in all cases.
- Generally unstable.
- Does not adapt to already sorted input.

## Applications

- Sorting student marks.
- Arranging employee records.
- Sorting numerical datasets.
- Alphabetical arrangement of names.
- Organizing product lists.
- Preparing data for Binary Search.
- Educational algorithm demonstrations.

## Edge Cases

- Empty array.
- Single-element array.
- Already sorted array.
- Reverse-sorted array.
- Duplicate elements.
- Negative numbers.
- Empty strings.
- Strings containing spaces.
- Uppercase and lowercase strings.

## Result

Java programs for Bubble Sort, Selection Sort
and alphabetical String Sorting have been
implemented.

The programs demonstrate sorting integer
arrays in ascending order and arranging
strings in case-insensitive alphabetical order.

## Verification

Compile and execute all programs locally
to verify their behavior against the
expected outputs.
