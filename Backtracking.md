In this tutorial, you will learn what a backtracking algorithm is. Also, you will find an example of a backtracking approach.

A backtracking algorithm is a problem-solving algorithm that uses a brute force approach for finding the desired output.

The Brute force approach tries out all the possible solutions and chooses the desired/best solutions.

The term backtracking suggests that if the current solution is not suitable, then backtrack and try other solutions. Thus, recursion is used in this approach.

This approach is used to solve problems that have multiple solutions. If you want an optimal solution, you must go for [dynamic programming](https://www.programiz.com/dsa/dynamic-programming).

# State Space Tree
A space state tree is a tree representing all the possible states (solution or nonsolution) of the problem from the root as an initial state to the leaf as a terminal state.

![State Space Tree](https://cdn.programiz.com/sites/tutorial2program/files/ba-state-space-tree.png)

![](https://scontent.fsyd4-1.fna.fbcdn.net/v/t39.30808-6/305843168_8974529765894231_5005666163238858602_n.jpg?_nc_cat=107&ccb=1-7&_nc_sid=730e14&_nc_ohc=-NoQdiVs8sQAX89Wi9E&_nc_ht=scontent.fsyd4-1.fna&oh=00_AT-3IRiTpHy1Y4HLbOqEbi-yqpgiOscf-JsMikg0K0UzBA&oe=632426FF)

# Example Backtracking Approach
Problem: You want to find all the possible ways of arranging 2 boys and 1 girl on 3 benches. Constraint: Girl should not be on the middle bench.

Solution: There are a total of 3! = 6 possibilities. We will try all the possibilities and get the possible solutions. We recursively try all the possibilities.

All the possibilities are:

![All the possibilities](https://cdn.programiz.com/sites/tutorial2program/files/ba-possibilities.png)

The following [state space tree](http://none/) shows the possible solutions.

![State tree with all the solutions](https://cdn.programiz.com/sites/tutorial2program/files/ba-state-state-tree-example.png)

# Backtracking Algorithm Applications
* To find all [Hamiltonian Paths](https://en.wikipedia.org/wiki/Hamiltonian_path_problem) present in a graph.
* To solve the [N Queen problem](https://en.wikipedia.org/wiki/Eight_queens_puzzle).
* [Maze solving problem](https://en.wikipedia.org/wiki/Maze_solving_algorithm).
* [The Knight's tour problem](https://en.wikipedia.org/wiki/Knight%27s_tour).

# Reference:
* https://www.programiz.com/dsa/backtracking-algorithm

