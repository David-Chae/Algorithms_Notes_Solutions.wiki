# Counting Sort

[Counting sort](http://en.wikipedia.org/wiki/Counting_sort) is a sorting technique based on keys between a specific range. It works by counting the number of objects having distinct key values (kind of hashing). Then do some arithmetic to calculate the position of each object in the output sequence.

# Characteristics of counting sort:

* Counting sort makes assumptions about the data, for example, it assumes that values are going to be in the range of 0 to 10 or 10 – 99 etc, Some other assumptions counting sort makes are input data will be all real numbers.
* Like other algorithms this sorting algorithm is not a comparison-based algorithm, it hashes the value in a temporary count array and uses them for sorting.
* It uses a temporary array making it a non [In Place algorithm](https://www.geeksforgeeks.org/in-place-algorithm/).

# Let us understand it with the help of an example.

* For simplicity, consider the data in the range 0 to 9. 
* Input data: {1, 4, 1, 2, 7, 5, 2}
* Take a count array to store the count of each unique object.

![Count Sort 1](https://media.geeksforgeeks.org/wp-content/cdn-uploads/scene00721.jpg)

Now, store the count of each unique element in the count array
If any element repeats itself, simply increase its count.

![Count Sort 2](https://media.geeksforgeeks.org/wp-content/cdn-uploads/scene00865.jpg)

Here, the count of each unique element in the count array is as shown below:
Index:     0  1  2  3  4  5  6  7  8  9
Count:     0  2  2  0  1  1  0  1  0  0

![Count Sort 3](https://media.geeksforgeeks.org/wp-content/cdn-uploads/scene01153.jpg)

Modify the count array such that each element at each index stores the sum of previous counts.
Index:      0  1  2  3  4  5  6  7  8  9
Count:      0  2  4  4  5  6  6  7  7  7
The modified count array indicates the position of each object in the output sequence.
Find the index of each element of the original array in the count array. This gives the cumulative count.

![Count Sort 4](https://media.geeksforgeeks.org/wp-content/cdn-uploads/scene01297.jpg)

![Count Sort 5](https://media.geeksforgeeks.org/wp-content/cdn-uploads/scene01369.jpg)

Rotate the array clockwise for one time.
Index:     0 1 2 3 4 5 6 7 8 9 
Count:     0 0 2 4 4 5 6 6 7 7

![Count Sort 6](https://media.geeksforgeeks.org/wp-content/cdn-uploads/scene02881.jpg)

* Output each object from the input sequence followed by increasing its count by 1.
* Process the input data: 1, 4, 1, 2, 7, 5, 2. Position of 1 is 0.
* Put data 1 at index 0 in output. Increase count by 1 to place next data 1 at an index 1 greater than this index.

![Count Sort 7](https://media.geeksforgeeks.org/wp-content/cdn-uploads/scene02521.jpg)

* After placing each element at its correct position, decrease its count by one.

# Strengths & Weaknesses
![Strengths and Weaknesses](https://scontent.fsyd4-1.fna.fbcdn.net/v/t39.30808-6/302703681_8937757019571506_3865304151065121180_n.jpg?_nc_cat=105&ccb=1-7&_nc_sid=730e14&_nc_ohc=kqxqTIt74vIAX-7Loka&_nc_ht=scontent.fsyd4-1.fna&oh=00_AT8QVasJI39ysyZ9ygGk72vIOBcysWebEW_tXFs-r9yhcQ&oe=631AEF7E)

# The High-Level Idea
Counting sort works by iterating through the input, counting the number of times each item occurs, and using those counts to compute an item's index in the final, sorted array.

# Counting How Many Times Each Item Occurs
Say we have this array:
![Counting how many times each item occurs](https://scontent.fsyd4-1.fna.fbcdn.net/v/t39.30808-6/305297685_8937839496229925_8716253261461717310_n.jpg?stp=dst-jpg_s720x720&_nc_cat=101&ccb=1-7&_nc_sid=730e14&_nc_ohc=t7IEKvTrMJAAX_rQfV7&_nc_ht=scontent.fsyd4-1.fna&oh=00_AT-spP5aQiF-eJBvPW5mCTgSksJ0tPgNReEhhzt2Y7c-XQ&oe=631954B6)

# Building the Sorted Output
Now that we know how many times each item appears, we can fill in our sorted array. Looking at counts, we don't have any 0's or 1's, but we've got two 2's. So, those go at the start of our sorted array.

![Build sorted output](https://scontent.fsyd4-1.fna.fbcdn.net/v/t39.30808-6/302191171_8937846266229248_7084649688063886545_n.jpg?_nc_cat=108&ccb=1-7&_nc_sid=730e14&_nc_ohc=ScJO_9iFCEkAX_pItyL&_nc_ht=scontent.fsyd4-1.fna&oh=00_AT9MrizYXm4s0vT25rt63n4c_tb2fz2JQ5grnj_gmLKbxA&oe=6319D9DB)

And, with that, we're done!

Final sorted output: [2, 2, 4, 4, 6, 8, 9, 9, 9].

# Building a Next Index Array

Using our counts array, we can pre-compute where each item from the input should go. Then we'll just iterate through the input, using the pre-computed indices to place each item in the right spot.

We'll use our counts array to build up another array, nextIndex, that will track where the next occurrence of a price goes in our sorted output. For instance, nextIndex[4] would hold the index for the next item with a price of $4.

Hold up. Doesn't this add O(k)O(k) space to our algorithm?

Hang tight ... we'll see that with some cleverness we won't need a separate array for nextIndex after all.

We can initialize nextIndex from our counts array.

The lowest price is $2, so the $2 items will start at index 0. (Nothing costs $0 or $1, so we'll just set those to 0.)

![counting_sort__next_index_with_zero_values](https://www.interviewcake.com/images/svgs/counting_sort__next_index_with_zero_values.svg?bust=210)

Items that cost $3 go after all the items that cost $2. Two items in the array cost $2, so they'll take up indices 0 and 1. That means the first $3 item would go at index 2.

![counting_sort__input_with_item_3_at_index_2](https://www.interviewcake.com/images/svgs/counting_sort__input_with_item_3_at_index_2.svg?bust=210)

Notice how nextIndex[3] = nextIndex[2] + counts[2]. **That makes sense, because we're taking the starting point for the  items and moving forward to make room for each of them.** In general:

nextIndex[i] = nextIndex[i - 1] + counts[i - 1]

We can keep iterating through counts using this formula to fill in nextIndex.

![counting_sort__next_input_4th_item](https://www.interviewcake.com/images/svgs/counting_sort__next_input_4th_item.svg?bust=210)

![counting_sort__next_input_5th_item](https://www.interviewcake.com/images/svgs/counting_sort__next_input_5th_item.svg?bust=210)

![counting_sort__next_input_6th_item](https://www.interviewcake.com/images/svgs/counting_sort__next_input_6th_item.svg?bust=210)

![counting_sort__next_input_7th_item](https://www.interviewcake.com/images/svgs/counting_sort__next_input_7th_item.svg?bust=210)

![counting_sort__next_input_8th_item](https://www.interviewcake.com/images/svgs/counting_sort__next_input_8th_item.svg?bust=210)

![counting_sort__next_input_9th_item](https://www.interviewcake.com/images/svgs/counting_sort__next_input_9th_item.svg?bust=210)

![counting_sort__next_input_10th_item](https://www.interviewcake.com/images/svgs/counting_sort__next_input_10th_item.svg?bust=210)

As we'll see, we actually don't need counts anymore after we've built nextIndex.

So instead of creating a separate array for nextIndex, we can just modify counts in-place in one pass to get our nextIndex array. It's slightly trickier, but it can be done :)

# Building Our Sorted array With nextIndex

![](https://scontent.fsyd4-1.fna.fbcdn.net/v/t39.30808-6/301960948_8937968652883676_7220625953080191992_n.jpg?stp=dst-jpg_p552x414&_nc_cat=103&ccb=1-7&_nc_sid=730e14&_nc_ohc=XRHkOZA-26kAX85YxP6&_nc_ht=scontent.fsyd4-1.fna&oh=00_AT-OeLo1wNldfBWxMdh9SsFx-zRpJ0ZWzvr5dmHI9Ggnxg&oe=6319E799)

![](https://scontent.fsyd4-1.fna.fbcdn.net/v/t39.30808-6/302170419_8937975686216306_5899223393867208563_n.jpg?stp=dst-jpg_p526x296&_nc_cat=101&ccb=1-7&_nc_sid=730e14&_nc_ohc=X946YJVTfCgAX-0Lqa_&_nc_ht=scontent.fsyd4-1.fna&oh=00_AT_NOZP5VaOQFJ4FuOxn7hJGr41Da-msL9vQzmMltzw3wA&oe=63198E4B)

![](https://scontent.fsyd4-1.fna.fbcdn.net/v/t39.30808-6/301557172_8937978329549375_8706666426821517209_n.jpg?stp=dst-jpg_s600x600&_nc_cat=105&ccb=1-7&_nc_sid=730e14&_nc_ohc=A4WwgxDABcYAX8qQ4DL&_nc_ht=scontent.fsyd4-1.fna&oh=00_AT8dBaoFV0cPJFcDbNXowcqQ9sKaF85oHegQEJsNyYU7fg&oe=631AB0AA)


# Complexity

Counting sort takes O(n + k)O(n+k) time and O(n + k)O(n+k) space, where nn is the number of items we're sorting and kk is the number of possible values.

We iterate through the input items twice—once to populate counts and once to fill in the output array. Both iterations are O(n)O(n) time. Additionally, we iterate through counts once to fill in nextIndex, which is O(k)O(k) time.

The algorithm allocates three additional arrays: one for counts, one for nextIndex, and one for the output. The first two are O(k)O(k) space and the final one is O(n)O(n) space.

You can actually combine counts and nextIndex into one array. No asymptotic changes, but it does save O(k)O(k) space.

In many cases cases, k is O(n) (i.e.: the number of items to be sorted is not asymptotically different than the number of values those items can take on. Because of this, counting sort is often said to be O(n) time and space.



# Reference:
https://www.geeksforgeeks.org/counting-sort/?ref=lbp
https://www.interviewcake.com/concept/java/counting-sort
