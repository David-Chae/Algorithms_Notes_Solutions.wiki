# Q1. Identify and Describe types of algorithms.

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


# Q2. Explain different ways of classifying algorithms into different types.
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

