# Experiment 1: Linear Search and Substring Search

## Aim

### Experiment 1(A)

To write a Java program to perform Linear Search
to search for a key value in a given list of integers.

### Experiment 1(B)

To write a Java program to search for a substring
within a given string and return the starting index
of the substring if found using the linear search concept.

## Software Requirements

- Java Development Kit (JDK)
- Visual Studio Code or any Java IDE
- Command Prompt or Terminal

## Theory

### Searching

Searching is the process of locating a particular
element within a collection of data.

Searching algorithms determine whether a required
element exists and return its position if found.

### Linear Search

Linear Search is a simple searching algorithm
that examines each element sequentially until
the required element is found or the entire
collection has been examined.

Linear Search works on both sorted and unsorted arrays.

### Working Principle

1. Start from the first element of the array.
2. Compare the current element with the search key.
3. If both values are equal, return the index.
4. Otherwise, move to the next element.
5. Repeat until the element is found.
6. Return -1 if the element is not present.

## Example

Array: [10, 25, 30, 45, 50]

Search Key: 30

| Index | Element | Comparison |
|-------|---------|------------|
| 0 | 10 | Not Equal |
| 1 | 25 | Not Equal |
| 2 | 30 | Equal |

Result: Element found at index 2.

## Algorithm: Linear Search

1. Start.
2. Read the number of elements.
3. Read the array elements.
4. Read the search key.
5. Initialize index i = 0.
6. Compare array[i] with the key.
7. If equal, return i.
8. Otherwise, increment i.
9. Repeat until all elements are examined.
10. Return -1 if the key is not found.
11. Stop.

## Pseudocode

    LinearSearch(array, key):
        for i = 0 to length(array) - 1:
            if array[i] == key:
                return i
        return -1

## Substring Search

A substring is a contiguous sequence of
characters within another string.

Substring searching determines whether a
given pattern occurs within a larger string.

The naive substring search algorithm compares
the pattern with every possible starting
position in the main string.

## Example

Main String: Hello World

Substring: World

Starting Index: 6

## Algorithm: Substring Search

1. Start.
2. Read the main string.
3. Read the substring.
4. Find the lengths of both strings.
5. Consider each possible starting position.
6. Compare the substring characters with
   the corresponding main string characters.
7. If all characters match, return the
   starting index.
8. Otherwise, move to the next position.
9. Return -1 if no match is found.
10. Stop.

## Pseudocode

    SubstringSearch(text, pattern):
        n = length(text)
        m = length(pattern)

        for i = 0 to n - m:
            j = 0

            while j < m and text[i+j] == pattern[j]:
                j = j + 1

            if j == m:
                return i

        return -1

## Complexity Analysis

### Linear Search

| Case | Time Complexity |
|------|-----------------|
| Best Case | O(1) |
| Average Case | O(n) |
| Worst Case | O(n) |
| Auxiliary Space | O(1) |

### Substring Search

| Case | Complexity |
|------|------------|
| Best Case | O(m) for a match at the first position |
| Worst Case | O((n-m+1) * m) |
| Auxiliary Space | O(1) |

Where:

- n represents the array or main string length.
- m represents the substring length.

## Advantages

- Simple to understand and implement.
- Works with unsorted data.
- Requires no preprocessing.
- Uses constant auxiliary space.
- Suitable for small datasets.

## Disadvantages

- Inefficient for large datasets.
- May require examining every element.
- Slower than binary search on large sorted arrays.
- Naive substring search may repeat comparisons.

## Applications

- Searching elements in unsorted arrays.
- Finding student records in small collections.
- Searching text documents.
- Finding keywords in strings.
- Basic pattern matching.
- Input validation.

## Edge Cases

- Empty array.
- Search key not present.
- Search key at the first position.
- Search key at the last position.
- Duplicate elements.
- Empty substring.
- Substring longer than the main string.
- Case-sensitive string comparisons.

## Result

Java programs for Linear Search and Substring
Search have been implemented.

The programs return the first matching index
when the required element or substring is found,
and return -1 when no match exists.

## Verification

Compile and execute both programs locally
to verify their behavior against the sample outputs.
