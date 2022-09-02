Quicksort is [a sorting algorithm](https://www.programiz.com/dsa/sorting-algorithm) based on the divide and conquer approach where An array is divided into subarrays by selecting a pivot element (element selected from the array).
There are many different versions of quickSort that pick pivot in different ways. 

While dividing the array, the pivot element should be positioned in such a way that elements less than pivot are kept on the left side and elements greater than pivot are on the right side of the pivot.
The left and right subarrays are also divided using the same approach. This process continues until each subarray contains a single element.
At this point, elements are already sorted. Finally, elements are combined to form a sorted array.

[Gayle Laakmann McDowell's Explanation on QuickSort](https://www.youtube.com/watch?v=SLauY6PpjW4)

The pivot value divides the list into two parts. And recursively, we find the pivot for each sub-lists until all lists contains only one element.

![Parititioning](https://www.tutorialspoint.com/data_structures_algorithms/images/quick_sort_partition_animation.gif)

# Quick Sort Pivot Algorithm
Based on our understanding of partitioning in quick sort, we will now try to write an algorithm for it, which is as follows.

Step 1 − Choose the highest index value has pivot

Step 2 − Take two variables to point left and right of the list excluding pivot

Step 3 − left points to the low index

Step 4 − right points to the high

Step 5 − while value at left is less than pivot move right

Step 6 − while value at right is greater than pivot move left

Step 7 − if both step 5 and step 6 does not match swap left and right

Step 8 − if left ≥ right, the point where they met is new pivot


# Quick Sort Algorithm
Using pivot algorithm recursively, we end up with smaller possible partitions. Each partition is then processed for quick sort. We define recursive algorithm for quicksort as follows −

Step 1 − Make the right-most index value pivot

Step 2 − partition the array using pivot value

Step 3 − quicksort left partition recursively

Step 4 − quicksort right partition recursively


# Implementations

[Quick Sort - Java Implementation ](https://github.com/David-Chae/Algorithms_Notes_Solutions/blob/master/Sorting_Algorithms/Quick_Sort/QuickSort.java)

[Quick Sort - Python  Implementation](https://github.com/David-Chae/Algorithms_Notes_Solutions/blob/master/Sorting_Algorithms/Quick_Sort/quick_sort.py)



# Reference:

https://www.programiz.com/dsa/quick-sort
https://www.geeksforgeeks.org/quick-sort/?ref=lbp
https://www.tutorialspoint.com/data_structures_algorithms/quick_sort_algorithm.htm