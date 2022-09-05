What is Timsort?

Timsort is a [hybrid](https://en.wikipedia.org/wiki/Hybrid_algorithm), [stable](https://en.wikipedia.org/wiki/Category:Stable_sorts) [sorting algorithm](https://en.wikipedia.org/wiki/Sorting_algorithm), derived from [merge sort](https://en.wikipedia.org/wiki/Merge_sort) and [insertion sort](https://en.wikipedia.org/wiki/Insertion_sort), designed to perform well on many kinds of real-world data. It was implemented by [Tim Peters](https://en.wikipedia.org/wiki/Tim_Peters_(software_engineer)) in 2002 for use in the [Python programming language](https://en.wikipedia.org/wiki/Python_(programming_language)). The algorithm finds subsequences of the data that are already ordered (runs) and uses them to sort the remainder more efficiently. This is done by merging runs until certain criteria are fulfilled. Timsort has been Python's standard sorting algorithm since version 2.3. It is also used to sort arrays of non-primitive type in [Java SE 7](https://en.wikipedia.org/wiki/Java_7),[[4]](https://en.wikipedia.org/wiki/Timsort#cite_note-4) on the [Android platform](https://en.wikipedia.org/wiki/Android_(operating_system)),[[5]](https://en.wikipedia.org/wiki/Timsort#cite_note-5) in [GNU Octave](https://en.wikipedia.org/wiki/GNU_Octave),[[6]](https://en.wikipedia.org/wiki/Timsort#cite_note-6) on [V8](https://en.wikipedia.org/wiki/V8_(JavaScript_engine)),[[7]](https://en.wikipedia.org/wiki/Timsort#cite_note-7) [Swift](https://en.wikipedia.org/wiki/Swift_(programming_language)),[[8]](https://en.wikipedia.org/wiki/Timsort#cite_note-8) and [Rust](https://en.wikipedia.org/wiki/Rust_(programming_language)).[[9]](https://en.wikipedia.org/wiki/Timsort#cite_note-9)

It uses techniques from Peter McIlroy's 1993 paper "Optimistic Sorting and Information Theoretic Complexity".[[10]](https://en.wikipedia.org/wiki/Timsort#cite_note-10)


[TimSort](https://en.wikipedia.org/wiki/Timsort) is a sorting algorithm based on [Insertion Sort](https://www.geeksforgeeks.org/insertion-sort/) and [Merge Sort](https://www.geeksforgeeks.org/iterative-merge-sort/).

Used in Java’s Arrays.sort() as well as Python’s sorted() and sort().
First sort small pieces using Insertion Sort, then merges the pieces using a merge of merge sort.
We divide the Array into blocks known as Run. We sort those runs using insertion sort one by one and then merge those runs using the combine function used in merge sort. If the size of the Array is less than run, then Array gets sorted just by using Insertion Sort. The size of the run may vary from 32 to 64 depending upon the size of the array. Note that the merge function performs well when size subarrays are powers of 2. The idea is based on the fact that insertion sort performs well for small arrays.

# Details of the below implementation:

We consider the size of the run as 32 and the input array is divided into sub-array.
We one-by-one sort pieces of size equal to run with a simple insertion sort.
After sorting individual pieces, we merge them one by one with the merge sort. We double the size of merged subarrays after every iteration.

[Timsort - Java Implementation](https://github.com/David-Chae/Algorithms_Notes_Solutions/blob/master/Sorting_Algorithms/Timsort/Timsort.java)

[Timsort - Python Implementation](https://github.com/David-Chae/Algorithms_Notes_Solutions/blob/master/Sorting_Algorithms/Timsort/timsort.py)

Complexity Analysis:

* Best Case    | O(n)
* Average Case | O(n*log(n))
* Worst Case   | O(n*log(n))
* Space        | O(n)
* Stable       | YES

![](https://scontent.fsyd4-1.fna.fbcdn.net/v/t39.30808-6/301517910_8939790819368126_4772204047641119735_n.jpg?_nc_cat=110&ccb=1-7&_nc_sid=730e14&_nc_ohc=R5k8_ZBfU2YAX-Ls2wC&tn=9IADvsBtHYMGspZc&_nc_ht=scontent.fsyd4-1.fna&oh=00_AT-PiDpBJKmV3Yn1RjkhaxyG1yslybF2-p8SxDUPyKYFcA&oe=631B409E)

Reference:
* https://en.wikipedia.org/wiki/Timsort
* https://www.geeksforgeeks.org/timsort/