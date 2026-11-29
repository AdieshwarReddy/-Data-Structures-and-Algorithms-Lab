# Experiment 4: Quick Sort and Merge Sort

## Aim

### Experiment 4(A)

To write a Java program to sort a given list
of integers using the Quick Sort algorithm.

### Experiment 4(B)

To write a Java program to sort a given list
of integers using the Merge Sort algorithm.

## Software Requirements

- Java Development Kit (JDK)
- Visual Studio Code or any Java IDE
- Command Prompt or Terminal

## Theory

### Divide and Conquer

Divide and Conquer is an algorithmic technique
that divides a problem into smaller subproblems,
solves them independently and combines their
results when necessary.

The three major steps are:

1. Divide: Divide the problem into subproblems.
2. Conquer: Solve the subproblems recursively.
3. Combine: Combine the solutions.

Quick Sort and Merge Sort are comparison-based
sorting algorithms that use Divide and Conquer.

## Quick Sort

Quick Sort is a sorting algorithm that selects
an element called the pivot and partitions
the array around that pivot.

Elements smaller than or equal to the pivot
are placed on its left side, while elements
greater than the pivot are placed on its
right side.

The same process is recursively applied
to both partitions.

## Pivot

A pivot is an element selected to partition
the array.

Different pivot selection techniques include:

- First element as pivot.
- Last element as pivot.
- Middle element as pivot.
- Random element as pivot.
- Median-of-three pivot selection.

In this experiment, the last element is
selected as the pivot using the Lomuto
partitioning scheme.

## Working Principle

1. Select the last element as the pivot.
2. Compare remaining elements with the pivot.
3. Move smaller or equal elements to the left.
4. Move greater elements to the right.
5. Place the pivot in its correct position.
6. Recursively sort the left partition.
7. Recursively sort the right partition.
8. Stop when a partition contains zero
   or one element.

## Quick Sort Example

Initial Array:

    [10, 7, 8, 9, 1, 5]

Pivot: 5

After first partition:

    [1, 5, 8, 9, 10, 7]

Pivot 5 is now in its final position.

After subsequent partitions:

    [1, 5, 7, 9, 10, 8]
    [1, 5, 7, 8, 10, 9]
    [1, 5, 7, 8, 9, 10]

Sorted Array:

    [1, 5, 7, 8, 9, 10]

## Algorithm: Quick Sort

1. Start.
2. Read the number of elements.
3. Read the array elements.
4. Set low = 0 and high = n - 1.
5. Check whether low is less than high.
6. Partition the array using a pivot.
7. Obtain the final pivot index.
8. Apply Quick Sort to the left partition.
9. Apply Quick Sort to the right partition.
10. Display the sorted array.
11. Stop.

## Algorithm: Partition

1. Select array[high] as the pivot.
2. Initialize i = low - 1.
3. Traverse the array from low to high - 1.
4. If array[j] is less than or equal
   to the pivot:
   - Increment i.
   - Swap array[i] and array[j].
5. Swap array[i+1] and array[high].
6. Return i + 1 as the pivot index.

## Pseudocode

    QuickSort(array, low, high):

        if low < high:

            p = Partition(array, low, high)

            QuickSort(array, low, p-1)

            QuickSort(array, p+1, high)

    Partition(array, low, high):

        pivot = array[high]

        i = low - 1

        for j = low to high - 1:

            if array[j] <= pivot:

                i = i + 1

                swap(array[i], array[j])

        swap(array[i+1], array[high])

        return i + 1

## Merge Sort

Merge Sort is a stable comparison-based
sorting algorithm that recursively divides
an array into two halves.

Each half is sorted independently, and
the sorted halves are merged to produce
a completely sorted array.

Unlike Quick Sort, Merge Sort performs
its main sorting work during the merging
phase.

## Working Principle

1. Divide the array into two halves.
2. Recursively divide each half.
3. Continue until each subarray contains
   only one element.
4. Compare elements from adjacent sorted
   subarrays.
5. Merge them in ascending order.
6. Repeat until the complete array is sorted.

## Merge Sort Example

Initial Array:

    [38, 27, 43, 3, 9, 82, 10]

Division:

    [38, 27, 43, 3]    [9, 82, 10]

    [38, 27] [43, 3]  [9, 82] [10]

    [38] [27] [43] [3] [9] [82] [10]

Merging:

    [27, 38] [3, 43] [9, 82] [10]

    [3, 27, 38, 43] [9, 10, 82]

Final Sorted Array:

    [3, 9, 10, 27, 38, 43, 82]

## Algorithm: Merge Sort

1. Start.
2. Read the number of elements.
3. Read the array elements.
4. Set left = 0 and right = n - 1.
5. Check whether left is less than right.
6. Calculate the middle index.
7. Recursively sort the left half.
8. Recursively sort the right half.
9. Merge both sorted halves.
10. Display the sorted array.
11. Stop.

## Algorithm: Merge

1. Determine the sizes of both subarrays.
2. Create temporary left and right arrays.
3. Copy elements into the temporary arrays.
4. Initialize indices i, j and k.
5. Compare elements of both temporary arrays.
6. Copy the smaller element into the original array.
7. Increment the corresponding indices.
8. Copy remaining elements from the left array.
9. Copy remaining elements from the right array.
10. Complete the merging process.

## Pseudocode

    MergeSort(array, left, right):

        if left < right:

            mid = left + (right-left)/2

            MergeSort(array, left, mid)

            MergeSort(array, mid+1, right)

            Merge(array, left, mid, right)

    Merge(array, left, mid, right):

        create temporary arrays L and R

        copy left half into L

        copy right half into R

        i = 0
        j = 0
        k = left

        while i < length(L) and j < length(R):

            if L[i] <= R[j]:

                array[k] = L[i]
                i = i + 1

            else:

                array[k] = R[j]
                j = j + 1

            k = k + 1

        copy remaining elements of L

        copy remaining elements of R

## Complexity Analysis

### Quick Sort

| Case | Time Complexity |
|------|-----------------|
| Best Case | O(n log n) |
| Average Case | O(n log n) |
| Worst Case | O(n^2) |
| Average Auxiliary Space | O(log n) |
| Worst Auxiliary Space | O(n) |

Quick Sort achieves its best performance
when the pivot divides the array into
approximately equal partitions.

The worst case occurs when partitions
are consistently highly unbalanced.

### Merge Sort

| Case | Complexity |
|------|------------|
| Best Case | O(n log n) |
| Average Case | O(n log n) |
| Worst Case | O(n log n) |
| Auxiliary Space | O(n) |
| Recursion Stack | O(log n) |

Merge Sort maintains O(n log n) time
complexity regardless of the original
ordering of the input.

## Recurrence Relations

Quick Sort with balanced partitions:

    T(n) = 2T(n/2) + O(n)

    T(n) = O(n log n)

Quick Sort with unbalanced partitions:

    T(n) = T(n-1) + O(n)

    T(n) = O(n^2)

Merge Sort:

    T(n) = 2T(n/2) + O(n)

    T(n) = O(n log n)

## Quick Sort vs Merge Sort

| Feature | Quick Sort | Merge Sort |
|---------|------------|------------|
| Technique | Partitioning | Merging |
| Best Case | O(n log n) | O(n log n) |
| Average Case | O(n log n) | O(n log n) |
| Worst Case | O(n^2) | O(n log n) |
| Stable | Generally no | Yes |
| In-place Partitioning | Yes | No |
| Average Auxiliary Space | O(log n) | O(n) |
| External Sorting | Less suitable | Suitable |
| Pivot Required | Yes | No |

## Advantages of Quick Sort

- Efficient average-case performance.
- Suitable for sorting arrays.
- Performs partitioning in-place.
- Requires no temporary merging arrays.
- Good practical performance with suitable
  pivot selection.

## Disadvantages of Quick Sort

- Worst-case time complexity is O(n^2).
- Standard implementation is unstable.
- Performance depends on pivot selection.
- Unbalanced partitions may cause deep recursion.

## Advantages of Merge Sort

- Guaranteed O(n log n) time complexity.
- Stable sorting algorithm.
- Suitable for large datasets.
- Suitable for external sorting.
- Can be efficiently adapted to linked lists.

## Disadvantages of Merge Sort

- Requires additional memory for arrays.
- Uses recursive function calls.
- May introduce temporary array allocation overhead.
- Can be less efficient for very small arrays.

## Applications

### Quick Sort

- General-purpose array sorting.
- Competitive programming.
- Numerical data processing.
- Internal sorting.
- Partition-based selection algorithms.

### Merge Sort

- External file sorting.
- Sorting large datasets.
- Sorting linked lists.
- Stable record sorting.
- Counting inversions in arrays.
- Database and data processing operations.

## Edge Cases

- Empty array.
- Single-element array.
- Already sorted array.
- Reverse-sorted array.
- Duplicate elements.
- All elements equal.
- Negative integers.
- Large integer values.

## Result

Java programs for Quick Sort and Merge Sort
have been implemented using the Divide and
Conquer technique.

Both programs arrange integer arrays in
ascending order.

Quick Sort demonstrates partition-based
sorting, while Merge Sort demonstrates
recursive division and merging.

## Verification

Compile and execute both programs locally
to verify their behavior against the
documented expected outputs.
