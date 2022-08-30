
# Q1. Define algorithm and give an example to explain it.
 - "Algorithm refers to a sequence of finite steps to solve a particular problem."
 - "An Algorithm is a procedure to solve a particular problem in a finite number of steps for a finite-sized input."
 - "A set of rules to be followed in calculations or other problem-solving operations". 
 - "A procedure for solving a mathematical problem in a finite number of steps that frequently by recursive operations".
- "An algorithm is a well-defined sequential computational technique that accepts a value or a collection of values as input and produces output(s) needed to solve a problem. Or we can say that an algorithm is said to be accurate if and only if it stops with the proper output for each input instance."

Real-life examples that define the use of algorithms:
 - "Consider a box where no one can see what’s happening inside; we say a black box. We give input to the box and it gives us the output we need but the procedure that we might need to know behind the conversion of input to desired output is an ALGORITHM."
- "Seen someone cooking your favorite food for you? Is the recipe necessary for it? Yes, it is necessary as a recipe is a sequential procedure that turns a raw potato into a chilly potato. This is what an algorithm is: following a procedure to get the desired output. Is the sequence necessary to be followed? Yes, the sequence is the most important thing that has to be followed to get what we want as we know WYWIWYG (What you want is what you get)."



# Q3.Identify and explain the characteristics of algorithms.

In order for some instructions to be an algorithm, it must have the following characteristics:
1) Clear and Unambiguous: The algorithm should be clear and unambiguous. Each of its steps should be clear in all aspects and must lead to only one meaning.
2) Well-Defined Inputs: If an algorithm says to take inputs, it should be well-defined inputs. 
3) Well-Defined Outputs: The algorithm must clearly define what output will be yielded and it should be well-defined as well. 
4) Finite-ness: The algorithm must be finite, i.e. it should terminate after a finite time.
5) Feasible: The algorithm must be simple, generic, and practical, such that it can be executed with the available resources. It must not contain some future technology or anything.
6) Language Independent: The Algorithm designed must be language-independent, i.e. it must be just plain instructions that can be implemented in any language, and yet the output will be the same, as expected.

# Q4. State the properties of algorithm.

It should terminate after a finite time.
It should produce at least one output.
It should take zero or more input.
It should be deterministic means giving the same output for the same input case.
Every step in the algorithm must be effective i.e. every step should do some work.

# Q5. Why do we use algorithms?

Consider two kids, Aman and Rohon, solving the Rubik’s Cube. Aman knows how to solve it in a definite number of steps. On the other hand, Rohon knows that he will do it but is not aware of the procedure. Aman solves the cube within 2 minutes whereas Rohan is still stuck until the end of the day. So the time required to solve with a procedure/algorithm is much more effective than that without any procedure. Hence the need for an algorithm is a must.

# Q6. Explain algorithm complexity.

An algorithm is analysed using Time Complexity and Space Complexity. Writing an efficient algorithm help to consume minimum amount of time for processing the logic.

For an algorithm A, it is judged on the basis of two parameters for an input of size n :

Time Complexity: Time taken by the algorithm to solve the problem. It is measured by calculating the iteration of loops, number of comparisons etc.
Space Complexity: Space taken by the algorithm to solve the problem. It includes space used by necessary input variables and any extra space (excluding the space taken by inputs) that is used by the algorithm. For example, if we use a hash table (a kind of data structure), we need an array to store values so this is an extra space occupied, hence will count towards the space complexity of the algorithm. This extra space is known as Auxiliary Space.


# Q7. Describe algorithm analysis.

Algorithm analysis is an important part of computational complexity theory, which provides theoretical estimation for the required resources of an algorithm to solve a specific computational problem. Analysis of algorithms is the determination of the amount of time and space resources required to execute it.


# Q8. Why analysis of it is important?

In terms of designing a solution to an IT problem, computers are fast but not infinitely fast. The memory may be inexpensive but not free. So, computing time is therefore a bounded resource and so is the space in memory. So we should use these resources wisely and algorithms that are efficient in terms of time and space will help you do so. So, analysis is important for programmer to know if the program is efficient.

Here are few reasons:

1. To predict the behavior of an algorithm without implementing it on a specific computer.
2. It is much more convenient to have simple measures for the efficiency of an algorithm than to implement the algorithm and test the efficiency every time a certain parameter in the underlying computer system changes.
3. It is impossible to predict the exact behavior of an algorithm. There are too many influencing factors.
The analysis is thus only an approximation; it is not perfect.
4. More importantly, by analyzing different algorithms, we can compare them to determine the best one for our purpose.

In the analysis of the algorithm, it generally focused on CPU (time) usage, Memory usage, [Disk usage](https://www.geeksforgeeks.org/checking-disk-space-in-linux-using-command-line/), and Network usage. All are important, but the most concern is about the CPU time. Be careful to differentiate between:

Performance: How much time/memory/disk/etc. is used when a program is run. This depends on the machine, compiler, etc. as well as the code we write.

Complexity: How do the resource requirements of a program or algorithm scale, i.e. what happens as the size of the problem being solved by the code gets larger.

Note: Complexity affects performance but not vice-versa.

Q9. Identify and Describe the types of algorithm analysis
There are three types of algorithm analysis.

Best case: Define the input for which algorithm takes less time or minimum time. In the best case calculate the lower bound of an algorithm. Example: In the linear search when search data is present at the first location of large data then the best case occurs.

Worst Case: Define the input for which algorithm takes a long time or maximum time. In the worst calculate the upper bound of an algorithm. Example: In the linear search when search data is not present at all then the worst case occurs.

Average case: In the average case take all random inputs and calculate the computation time for all inputs.
And then we divide it by the total number of inputs. Average case = all random case time / total no of case.


# Reference:

https://www.geeksforgeeks.org/fundamentals-of-algorithms/?ref=shm
https://www.geeksforgeeks.org/introduction-to-algorithms/?ref=lbp
https://www.geeksforgeeks.org/what-is-an-algorithm-definition-types-complexity-examples/?ref=lbp
https://www.geeksforgeeks.org/algorithms-design-techniques/?ref=lbp
https://www.geeksforgeeks.org/what-is-algorithm-and-why-analysis-of-it-is-important/?ref=lbp