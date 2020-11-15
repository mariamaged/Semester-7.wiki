# Algorithms - Dynamic Programming
> Dynamic programming, like the divide-and-conquer method, solves by `combining the solutions to subproblems`.
> 1. Divide-and-conquer algorithms [1] partition the problem into ***disjoint subproblems***,  [2] solve the subproblems recursively, and then [3] combine their solutions to solve the original problem.
> 2. In contrast, dynamic programming applies when the ***subproblems overlap***- that is, when ***subproblems share subsubproblems***.
>    - In this context, a divide-and-conquer algorithm <u>does more work than necessary</u>, repeatedly solving the common subsubproblems.
>    A dynamic programming algorithm solves each subsubproblem just once and then saves **`answer in a table`**, thereby avoiding the work of **`recomputing the answer`** every time it solves each subsubproblem.
***
- We typically apply dynamic programming to ***`optimization problems.`***
    - Such problems can have many possible solutions.
    - Each `solution` has a `value`, and we wish to find a solution with the `optimal (minimum or maximum) value`.
    - We such solution ***an optimal*** solution to the problem, as opposed to ***the optimal*** solution, since there may be several solutions that achieve the optimal value.
***
- When developing a dynamic-programming algorithm, we follow a sequence of four steps:
   1. Characterize the structure of an optimal solution.
   2. Recursively define the value of an optimal solution.
   3. Compute the value of an optimal solution, typically in a bottom fashion.
   4. Construct an optimal solution from computed information.

> **Step 1-3** form the basis of a dynamic-programming solution to a problem.
> > If we need only the value of an optimal solution, <u>and not the solution itself</u>, then we can **omit step 4**.
> - When we do perform step 4, we sometimes **maintain additional information during step 3** so that we can easily construct an optimal solution.