
# Q1. Define algorithm and give an example to explain it.
 - "Algorithm refers to a sequence of finite steps to solve a particular problem."
 - "An Algorithm is a procedure to solve a particular problem in a finite number of steps for a finite-sized input."
 - "A set of rules to be followed in calculations or other problem-solving operations". 
 - "A procedure for solving a mathematical problem in a finite number of steps that frequently by recursive operations".
- "An algorithm is a well-defined sequential computational technique that accepts a value or a collection of values as input and produces output(s) needed to solve a problem. Or we can say that an algorithm is said to be accurate if and only if it stops with the proper output for each input instance."

Real-life examples that define the use of algorithms:
 - "Consider a box where no one can see what’s happening inside; we say a black box. We give input to the box and it gives us the output we need but the procedure that we might need to know behind the conversion of input to desired output is an ALGORITHM."
- "Seen someone cooking your favorite food for you? Is the recipe necessary for it? Yes, it is necessary as a recipe is a sequential procedure that turns a raw potato into a chilly potato. This is what an algorithm is: following a procedure to get the desired output. Is the sequence necessary to be followed? Yes, the sequence is the most important thing that has to be followed to get what we want as we know WYWIWYG (What you want is what you get)."


# Q2. Identify and Describe types of algorithms.

There are several types of algorithms available. Some important algorithms are:

1. [Brute Force Algorithm:](https://www.geeksforgeeks.org/brute-force-approach-and-its-pros-and-cons/) It is the simplest approach for a problem. A brute force algorithm is the first approach that comes to finding when we see a problem.

2. [Recursive Algorithm](https://www.geeksforgeeks.org/recursion/): A recursive algorithm is based on [recursion](http://www.geeksforgeeks.org/recursion/). In this case, a problem is broken into several sub-parts and called the same function again and again.

3. [Backtracking Algorithm](https://www.geeksforgeeks.org/backtracking-algorithms/): The backtracking algorithm basically builds the solution by searching among all possible solutions. Using this algorithm, we keep on building the solution following criteria. Whenever a solution fails we trace back to the failure point and build on the next solution and continue this process till we find the solution or all possible solutions are looked after.

4. [Searching Algorithm](https://www.geeksforgeeks.org/searching-algorithms/): Searching algorithms are the ones that are used for searching elements or groups of elements from a particular data structure. They can be of different types based on their approach or the data structure in which the element should be found.

5. [Sorting Algorithm](https://www.geeksforgeeks.org/sorting-algorithms/): Sorting is arranging a group of data in a particular manner according to the requirement. The algorithms which help in performing this function are called sorting algorithms. Generally sorting algorithms are used to sort groups of data in an increasing or decreasing manner.

6. [Hashing Algorithm](https://www.geeksforgeeks.org/hashing-set-1-introduction/): Hashing algorithms work similarly to the searching algorithm. But they contain an index with a key ID. In hashing, a key is assigned to specific data.

7. [Divide and Conquer Algorithm](http://www.geeksforgeeks.org/divide-and-conquer-introduction/): This algorithm breaks a problem into sub-problems, solves a single sub-problem and merges the solutions together to get the final solution. It consists of the following three steps: 1)Divide, 2)Solve, 3)Combine.

8. [Greedy Algorithm](http://www.geeksforgeeks.org/greedy-algorithms/): In this type of algorithm the solution is built part by part. The solution of the next part is built based on the immediate benefit of the next part. The one solution giving the most benefit will be chosen as the solution for the next part.

9. [Dynamic Programming Algorithm](https://www.geeksforgeeks.org/dynamic-programming/): This algorithm uses the concept of using the already found solution to avoid repetitive calculation of the same part of the problem. It divides the problem into smaller overlapping subproblems and solves them.

10. [Randomized Algorithm](https://www.geeksforgeeks.org/randomized-algorithms/): In the randomized algorithm we use a random number so it gives immediate benefit. The random number helps in deciding the expected outcome.


# Q2-1. Explain different ways of classifying algorithms into different types.
The algorithms can be classified in various ways. They are: 1) Implementation Method, 2) Design Method, 3) Design Approaches, 4) Other Classifications.

## Classification by Implementation Method: 
There are primarily three main categories into which an algorithm can be named in this type of classification. They are: 

1. Recursion or Iteration: A [recursive algorithm](https://www.geeksforgeeks.org/recursion/) is an algorithm which calls itself again and again until a base condition is achieved whereas iterative algorithms use [loops](https://www.geeksforgeeks.org/loops-in-c-and-cpp/) and/or [data structures](https://www.geeksforgeeks.org/data-structures/) like [stacks](https://www.geeksforgeeks.org/stack-data-structure/), [queues](https://www.geeksforgeeks.org/queue-data-structure/) to solve any problem. Every recursive solution can be implemented as an iterative solution and vice versa. 
Example: [The Tower of Hanoi](https://www.geeksforgeeks.org/c-program-for-tower-of-hanoi/) is implemented in a recursive fashion while [Stock Span](https://www.geeksforgeeks.org/the-stock-span-problem/) problem is implemented iteratively.

2. Exact or Approximate: Algorithms that are capable of finding an optimal solution for any problem are known as the exact algorithm. For all those problems, where it is not possible to find the most optimized solution, an approximation algorithm is used. Approximate algorithms are the type of algorithms that find the result as an average outcome of sub outcomes to a problem. 
Example: For [NP-Hard Problems](https://www.geeksforgeeks.org/np-completeness-set-1/), approximation algorithms are used. [Sorting algorithms](https://www.geeksforgeeks.org/sorting-algorithms/) are the exact algorithms.

3. Serial or Parallel or Distributed Algorithms: In serial algorithms, one instruction is executed at a time while parallel algorithms are those in which we divide the problem into subproblems and execute them on different processors. If parallel algorithms are distributed on different machines, then they are known as distributed algorithms.

## Classification by Design Method: 
There are primarily three main categories into which an algorithm can be named in this type of classification. They are: 
 
1. Greedy Method: In the [greedy method](https://www.geeksforgeeks.org/greedy-algorithms/), at each step, a decision is made to choose the local optimum, without thinking about the future consequences. 
Example: [Fractional Knapsack](https://www.geeksforgeeks.org/fractional-knapsack-problem/), [Activity Selection](https://www.geeksforgeeks.org/activity-selection-problem-greedy-algo-1/).

2. Divide and Conquer: The [Divide and Conquer](https://www.geeksforgeeks.org/divide-and-conquer-algorithm-introduction/) strategy involves dividing the problem into sub-problem, recursively solving them, and then recombining them for the final answer. 
Example: [Merge sort](https://www.geeksforgeeks.org/merge-sort/), [Quicksort](https://www.geeksforgeeks.org/quick-sort/).

3. Dynamic Programming: The approach of [Dynamic programming](https://www.geeksforgeeks.org/dynamic-programming/) is similar to [divide and conquer](https://www.geeksforgeeks.org/divide-and-conquer-algorithm-introduction/). The difference is that whenever we have recursive function calls with the same result, instead of calling them again we try to store the result in a data structure in the form of a table and retrieve the results from the table. Thus, the overall time complexity is reduced. “Dynamic” means we dynamically decide, whether to call a function or retrieve values from the table. 
Example: [0-1 Knapsack](https://www.geeksforgeeks.org/0-1-knapsack-problem-dp-10/), [subset-sum problem](https://www.geeksforgeeks.org/subset-sum-problem-dp-25/).

4. Linear Programming: In Linear Programming, there are inequalities in terms of inputs and maximizing or minimizing some linear functions of inputs. 
Example: Maximum flow of Directed Graph

5. Reduction(Transform and Conquer): In this method, we solve a difficult problem by transforming it into a known problem for which we have an optimal solution. Basically, the goal is to find a reducing algorithm whose complexity is not dominated by the resulting reduced algorithms. 
Example: Selection algorithm for finding the median in a list involves first sorting the list and then finding out the middle element in the sorted list. These techniques are also called transform and conquer.

6. Backtracking: This technique is very useful in solving combinatorial problems that have a single unique solution. Where we have to find the correct combination of steps that lead to fulfillment of the task.  Such problems have multiple stages and there are multiple options at each stage. This approach is based on exploring each available option at every stage one-by-one. While exploring an option if a point is reached that doesn’t seem to lead to the solution, the program control backtracks one step, and starts exploring the next option. In this way, the program explores all possible course of actions and finds the route that leads to the solution.  
Example: N-queen problem, maize problem.

7. Branch and Bound: This technique is very useful in solving combinatorial optimization problem that have multiple solutions and we are interested in find the most optimum solution. In this approach, the entire solution space is represented in the form of a state space tree. As the program progresses each state combination is explored, and the previous solution is replaced by new one if it is not the optimal than the current solution. 
Example: Job sequencing, Travelling salesman problem.

## Classification by Design Approaches : 
There are two approaches for designing an algorithm. these approaches include 

1. Top-Down Approach: In the top-down approach, a large problem is divided into small sub-problem. and keep                repeating the process of decomposing problems until the complex problem is solved.

2. Bottom-up approach: The bottom-up approach is also known as the reverse of top-down approaches.
In approach different, part of a complex program is solved using a programming language and then this is combined into a complete program.


## Other Classifications: 
Apart from classifying the algorithms into the above broad categories, the algorithm can be classified into other broad categories like: 

1. Randomized Algorithms: Algorithms that make random choices for faster solutions are known as [randomized algorithms](https://www.geeksforgeeks.org/randomized-algorithms/). 
Example: [Randomized Quicksort Algorithm](https://www.geeksforgeeks.org/quicksort-using-random-pivoting/).

2. Classification by complexity: Algorithms that are classified on the basis of time taken to get a solution to any problem for input size. This analysis is known as [time complexity analysis](https://www.geeksforgeeks.org/understanding-time-complexity-simple-examples/). 
Example: Some algorithms take O(n), while some take exponential time.

3. Classification by Research Area: In CS each field has its own problems and needs efficient algorithms. 
Example: Sorting Algorithm, Searching Algorithm, Machine Learning etc.

4. Branch and Bound Enumeration and Backtracking: These are mostly used in Artificial Intelligence.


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