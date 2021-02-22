	4.4
- **Recall factorial n! = n * (n - 1)!**

```java
int factorial(int n) {
	if(n <= 1) 
		return 1;
	else return (n * factorial(n - 1));
}
```
> We will use **`a recurrence relation/function`** to describe <u>performance</u> of such a recursive code. Why?

- **T(n) = O(1)** --> if `n = 0` or `n = 1`.
- **T(n) = T(n - 1) + O(1)** --> if `n > 1`.  
> Or
- **T(n) = c** --> if `n = 0` or `n = 1`.
- **T(n) = T(n - 1) + c** --> if `n > 1`.  
***
	4.4 The recursion-tree method for solving recurrences
> `Note:` Although you can use the **`substitution method`** to provide a **succinct proof** that a <u>solution</u> to a <u>recurrence</u> is <u>correct</u>.
>   - You might have trouble coming up with a good guess.

- In a ***recursion tree***, each **node** represents the **cost** of a **single subproblem** somewhere in the set of recursive function invocations.
   - We **`sum`** the costs within **`each level`** of the tree to obtain a set of **`per-level costs`** .
   - And then we **`sum`** all the **`per-level costs`** to determine the **`total cost`** of all levels of the recursion.

> `Advantage:` A recursion tree is best used to generate a <u>good guess</u>, which you can then verify by the substitution method.
> - When using a recursion tree to generate a good guess, you can often **`tolerate`** a <u>small amount</u> of **`"sloppiness"`**, since you will be verifying your guess later on.

- For example, let us see how a recursion tree would provide a good guess for the recurrence <img src="https://render.githubusercontent.com/render/math?math=T(n) = 3T(\lfloor{n/4}\rfloor) %2B \Theta(n^2)">.
   - We start by focusing on finding an **`upper bound`** for the solution.
   - Because we know that **floors** and **ceilings** usually **`do not matter`** when solving recurrences.
   > Here is an example of sloppiness that we can tolerate. 
   - We create a recursion tree for the recurrence <img src="https://render.githubusercontent.com/render/math?math=T(n) = 3T(n/4) %2B + cn^2">, having written out the implied constant coefficient **`c > 0`**.
   - For convenience, we assume that ***n*** is an ***exact power of 4*** (another example of tolerable sloppiness) so that all subproblem sizes are integers.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cIJKCK3d02HY-g5kuEIKz6TZrJQ00opjfTOQi4_clqUTtbJPIg5WdzEahbeudiE5mejbd0CNLxapii2jNqf-tJ7_8j0JT8B1HpmvxgbfIhFdrZsrBGIf_JZGtYqS0BI75WjTS8SEyazdKS3ltwswZ0=w482-h519-no?authuser=0)
- **Part (a)** of the figure --> shows ***T(n).***
- **Part (b)** of the figure --> expands into an equivalent tree representing the recurrence.
> The <img src="https://render.githubusercontent.com/render/math?math=cn^2"> term at the root represents the cost at the top level of recursion, and the three subtrees of the root represent the costs incurred by the subproblems of size n/4.
- **Part \(c\)** shows this process carried one step further by expanding each node with cost ***T(n/4)*** from part (b).
   - The cost for each of the three children of the root is <img src="https://render.githubusercontent.com/render/math?math=c(n/4)^2">.

> `Conclusion:` We continue expanding each node in the tree by breaking it into its constituent parts as determined by the recurrence.
- Because subproblem sizes decrease by a factor of 4 each time we go down one level, we eventually must reach a **boundary condition**.

> How far from the root do we reach one?
> - The subproblem size for a node at depth ***i*** is <img src="https://render.githubusercontent.com/render/math?math=n/4^i = 1"> or, equivalently, when <img src="https://render.githubusercontent.com/render/math?math=i = log_4(n)">.
> - Thus, the tree has <img src="https://render.githubusercontent.com/render/math?math=i = log_4(n + 1)"> levels (at depths 0, 1, 2, ..., <img src="https://render.githubusercontent.com/render/math?math=i = log_4(n)">.

- Next we determine the cost at each level of the tree.
  - Each level has **three times more nodes** than the level above.
  - And so the number of nodes at depth ***i*** is <img src="https://render.githubusercontent.com/render/math?math=3^i">.\
  &nbsp;
  - Because subproblem sizes reduce by a **`factor of 4 for each level`** we go down from the root, each node at depth ***i***, for i = 0, 1, 2, ..., <img src="https://render.githubusercontent.com/render/math?math=log_4(n - 1)">, is <img src="https://render.githubusercontent.com/render/math?math=3^ic(n/4^i)^2 = cn^2(3/16)^i">.
  - The bottom level, at depth <img src="https://render.githubusercontent.com/render/math?math=log_4(n)">, has <img src="https://render.githubusercontent.com/render/math?math=3^{log_4(n)} = n^{log_4(3)}"> nodes, each contributing cost T(1), for a total cost of <img src="https://render.githubusercontent.com/render/math?math=n^{log_4(3)}T(1)">, which is <img src="https://render.githubusercontent.com/render/math?math=\Theta(nlog_4(3))">, since we assume that ***T(1)*** is a ***constant***.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cpMZlmcImf0CBwXJRWiNvVTuEGuOcruxCmq7BwzQt1NUUtRZOPAPCDg3dHhh6GS97Xn7EH--zIkO24pWwEn-jVUbT7F_KUxHytL6_UVMq8u7_CcSso-fz0C6ZKLiWutLDIfgJqQanVWp6-_pIt1pBD=w1000-h278-no?authuser=0)
- This last formula looks somewhat messy until we realize that we can again take advantage of small amounts of sloppiness and use an **infinite decreasing geometric series** as an **`upper bound`**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cjIPWMgWHzIYzfhUHCjZymGzZzW7IdI0eBfu4c29tux_gVMluKfa2h7jigqTDuGvx9VTnqiX2ovxbnmWy5dn87C-TqvA_HQXCN4no8YKELwVgZ8g22_lPkHIaWGTLVdOW_pq5S-AJdUcrHOlIvoU6w=w557-h396-no?authuser=0)
- Thus, we have derived a guess of <img src="https://render.githubusercontent.com/render/math?math=T(n) = O(n^2)"> for our original recurrence <img src="https://render.githubusercontent.com/render/math?math=T(n) = 3T(\lfloor{n/4}\rfloor) + \Theta(n^2)">.