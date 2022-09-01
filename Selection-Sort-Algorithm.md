Selection sorts array by repeatedly finding minimum element and placing it in the starting point of loop.
Starting point moves to right, incrementing it by 1.

To the left of the starting point is the sorted subarray.
To the right of the starting point is the unsorted subarray.


The selection sort algorithm sorts an array by repeatedly finding the minimum element (considering ascending order) from unsorted part and putting it at the beginning. The algorithm maintains two subarrays in a given array.

* The subarray which is already sorted. 
* Remaining subarray which is unsorted.

In every iteration of selection sort, the minimum element (considering ascending order) from the unsorted subarray is picked and moved to the sorted subarray. 


# How selection sort works?

[Selection Sort Algorithm - Java Implementation](https://github.com/David-Chae/Algorithms_Notes_Solutions/blob/master/Sorting_Algorithms/SelectionSort.java)

[Selection Sort Algorithm - Python Implementation](https://github.com/David-Chae/Algorithms_Notes_Solutions/blob/master/Sorting_Algorithms/selection_sort.py)


## Complexity Analysis of Selection Sort:
Time Complexity: The time complexity of Selection Sort is O(N2) as there are two nested loops:

One loop to select an element of Array one by one = O(N)
Another loop to compare that element with every other Array element = O(N)
Therefore overall complexity = O(N)*O(N) = O(N*N) = O(N2)

Auxiliary Space: O(1) as the only extra memory used is for temporary variable while swapping two values in Array. The good thing about selection sort is it never makes more than O(n) swaps and can be useful when memory write is a costly operation. 


Is Selection Sort Algorithm stable?
[Stability : ](https://www.geeksforgeeks.org/stability-in-sorting-algorithms/)
The default implementation is not stable. However it can be made stable. 


Is Selection Sort Algorithm in-place?
Yes, it does not require extra space.



## Program to sort an array of strings using Selection Sort

[Selection Sort Strings - Java Implementation](https://github.com/David-Chae/Algorithms_Notes_Solutions/blob/master/Sorting_Algorithms/SelectionSortStrings.java)

[Selection Sort Strings - Python Implementation](https://github.com/David-Chae/Algorithms_Notes_Solutions/blob/master/Sorting_Algorithms/selection_sort_strings.py)

Time Complexity: O(n2), where n represents the size of the character array.
Auxiliary Space: O(100), no extra space is required, so it is a constant.



# Reference:

https://www.geeksforgeeks.org/selection-sort/?ref=lbp
https://www.geeksforgeeks.org/program-to-sort-an-array-of-strings-using-selection-sort/

