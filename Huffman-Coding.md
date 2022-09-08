# Huffman Coding
In this tutorial, you will learn how Huffman Coding works. Also, you will find working examples of Huffman Coding in C, C++, Java and Python.

Huffman Coding is a technique of compressing data to reduce its size without losing any of the details. It was first developed by David Huffman.

Huffman Coding is generally useful to compress the data in which there are frequently occurring characters.

# How Huffman Coding works?
Suppose the string below is to be sent over a network.

![](https://cdn.programiz.com/sites/tutorial2program/files/hf-string.png)

Each character occupies 8 bits. There are a total of 15 characters in the above string. Thus, a total of 8 * 15 = 120 bits are required to send this string.

Using the Huffman Coding technique, we can compress the string to a smaller size.

Huffman coding first creates a tree using the frequencies of the character and then generates code for each character.

Once the data is encoded, it has to be decoded. Decoding is done using the same tree.

Huffman Coding prevents any ambiguity in the decoding process using the concept of prefix code ie. a code associated with a character should not be present in the prefix of any other code. The tree created above helps in maintaining the property.

Huffman coding is done with the help of the following steps.

* 1. Calculate the frequency of each character in the string.

![](https://cdn.programiz.com/sites/tutorial2program/files/hf-character-frequency.png)

* 2. Sort the characters in increasing order of the frequency. These are stored in a priority queue Q.

![](https://cdn.programiz.com/sites/tutorial2program/files/hf-character-frequency-sorted.png)

* 3. Make each unique character as a leaf node.

* 4. Create an empty node z. Assign the minimum frequency to the left child of z and assign the second minimum frequency to the right child of z. Set the value of the z as the sum of the above two minimum frequencies.

![](https://cdn.programiz.com/sites/tutorial2program/files/hf-encoding-1.png)

* 5. Remove these two minimum frequencies from Q and add the sum into the list of frequencies (* denote the internal nodes in the figure above).

* 6. Insert node z into the tree.

* 7. Repeat steps 3 to 5 for all the characters.

![](https://cdn.programiz.com/sites/tutorial2program/files/hf-encoding-2.png)
Repeat steps 3 to 5 for all the characters.

![](https://cdn.programiz.com/sites/tutorial2program/files/hf-encoding-3.png)
Repeat steps 3 to 5 for all the characters.

* 8. For each non-leaf node, assign 0 to the left edge and 1 to the right edge.

![](https://cdn.programiz.com/sites/tutorial2program/files/hf-encoding-4.png)
Assign 0 to the left edge and 1 to the right edge.

For sending the above string over a network, we have to send the tree as well as the above compressed-code. The total size is given by the table below.

![](https://scontent.fsyd4-1.fna.fbcdn.net/v/t39.30808-6/305565419_8952449084768966_4487207813351180240_n.jpg?_nc_cat=100&ccb=1-7&_nc_sid=730e14&_nc_ohc=U3pftqTFKrMAX9BvdhN&_nc_ht=scontent.fsyd4-1.fna&oh=00_AT_BxfC_dSVDKWvoVsOOicz5uJYYfQ6V3ryLTMuArjAYFg&oe=631E45C5)

Without encoding, the total size of the string was 120 bits. After encoding the size is reduced to 32 + 15 + 28 = 75.

# Decoding the code
For decoding the code, we can take the code and traverse through the tree to find the character.

Let 101 is to be decoded, we can traverse from the root as in the figure below.

![](https://cdn.programiz.com/sites/tutorial2program/files/hf-decoding.png)


# Huffman Coding Algorithm

create a priority queue Q consisting of each unique character.
sort then in ascending order of their frequencies.
for all the unique characters:
    create a newNode
    extract minimum value from Q and assign it to leftChild of newNode
    extract minimum value from Q and assign it to rightChild of newNode
    calculate the sum of these two minimum values and assign it to the value of newNode
    insert this newNode into the tree
return rootNode

# Huffman Coding - Implementations

[Huffman Coding Algorithm - Python Implementation](https://github.com/David-Chae/Algorithms_Notes_Solutions/blob/master/Greedy_Algorithms/huffman_coding.py)

[Huffman Coding Algorithm - Java Implementation](https://github.com/David-Chae/Algorithms_Notes_Solutions/blob/master/Greedy_Algorithms/Huffman.java)

# Huffman Coding Complexity
The time complexity for encoding each unique character based on its frequency is O(nlog n).

Extracting minimum frequency from the priority queue takes place 2*(n-1) times and its complexity is O(log n). Thus the overall complexity is O(nlog n).

# Huffman Coding Applications
Huffman coding is used in conventional compression formats like GZIP, BZIP2, PKZIP, etc.
For text and fax transmissions.


Reference:
https://www.programiz.com/dsa/huffman-coding

