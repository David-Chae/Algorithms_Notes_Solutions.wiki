# Summary

* Arrays.sort works an array and Collections.sort works on Lists.
* Collections.sort converts Lists into arrays then calls Arrays.sort.
* Arrays.sort has two different sorting algorithms. Quicksort, a non-stable algorithm, and Timsort, a stable algorithm. Both share a time complexity of O(n log n), where n is the total number of items in the array.
* Including the comparator is O(n * (log n) * c), where c is the time complexity of the comparator.
* Arrays.sort determines which sorting algorithm to use based on the type of parameter. Quicksort for primitive data types and Timsort for objects.
* A stable sorting algorithm means items of equal value stay in the same order after sorting.

# With a Comparator
The time complexity including the comparator is O(n * (log n) * c), where c is the time complexity of the comparator. By default, Arrays.sort uses a comparator following the [natural ordering](https://docs.oracle.com/javase/tutorial/collections/interfaces/order.html) of the content for an O(1) time complexity. Programmer-defined comparators with little computational work also resolve to an O(1) time complexity.

Let's say you define a comparator that had to search through files for a time complexity of O(f), where f is the number of files. The time complexity for sorting results to O(n * (log n) * (O(f) + O(f)) or O(n * (log n) * O(f)), accounting for the O(f) algorithm that runs on each comparison.

# Which Algorithm is Used
The parameter type decides the chosen sorting algorithm. Take note of Arrays.sorts method signatures below.
Quicksort is used on following primitive data types.

![](https://scontent.fsyd4-1.fna.fbcdn.net/v/t39.30808-6/305197216_8939705296043345_1220309725867350417_n.jpg?stp=dst-jpg_s640x640&_nc_cat=101&ccb=1-7&_nc_sid=730e14&_nc_ohc=_h4oQF6GLnUAX80p9Mc&_nc_oc=AQn-uaqT2aI6o-L29v5QBnLpYJaMCgTo4T4MSAiWGwwSLrrVmYwDj8yqvX5pZM69AFM&tn=9IADvsBtHYMGspZc&_nc_ht=scontent.fsyd4-1.fna&oh=00_AT_tCBgNxcjQbFxZ2ArV2TfYVwRN4SSG-X27v42gXVT1TQ&oe=631B5938)

We learn that Quicksort accepts primitive data types while Timsort accepts generics. The reason being Timsort is a stable sorting algorithm while Quicksort isn't. A stable sorting algorithm means if two items of equal value sit next to each other, they will maintain the same order after sorting.

When dealing with primitive data types, two integers swapping positions doesn't matter since they are essentially equal and you can't notice a difference. On the other hand, when sorting objects, equal objects unnecessarily swapping positions can cause harmful effects. Not to mention objects can contain distinct properties which can identify when a swap is made.


# Reference:
* https://www.gregorygaines.com/blog/what-is-the-time-complexity-arrays-and-collections-sort/