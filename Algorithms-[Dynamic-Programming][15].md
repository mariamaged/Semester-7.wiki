# Algorithms - Dynamic Programming
> Dynamic programming, like the divide-and-conquer method, solves by `combining the solutions to subproblems`.
> 1. Divide-and-conquer algorithms [1] partition the problem into ***disjoint subproblems***,  [2] solve the subproblems recursively, and then [3] combine their solutions to solve the original problem.
> 2. In contrast, dynamic programming applies when the ***subproblems overlap***- that is, when ***subproblems share subsubproblems***.
>    - In this context, a divide-and-conquer algorithm <u>does more work than necessary</u>, repeatedly solving the common subsubproblems.
>     - A dynamic programming algorithm solves each subsubproblem just once and then saves **`answer in a table`**, thereby avoiding the work of **`recomputing the answer`** every time it solves each subsubproblem.
***
- We typically apply dynamic programming to ***`optimization problems.`***
    - Such problems can have `many possible solutions`.
    - Each `solution` has a `value`, and we wish to find a solution with the `optimal (minimum or maximum) value`.
    - We call such solution ***an optimal*** solution to the problem, as opposed to ***the optimal*** solution, since there may be several solutions that achieve the optimal value.
***
- When developing a dynamic-programming algorithm, we follow a sequence of four steps:
   1. Characterize the structure of an optimal solution.
   2. Recursively define the value of an optimal solution.
   3. Compute the value of an optimal solution, typically in a bottom up fashion.
   4. Construct an optimal solution from computed information.

> **Step 1-3** form the basis of a dynamic-programming solution to a problem.
> > If we need only the <u>value</u> of an optimal solution, <u>and not the solution itself</u>, then we can **omit step 4**.
> - When we do **perform step 4**, we sometimes **`maintain additional information during step 3`** so that we can easily construct an optimal solution.

## 15.1 Rod cutting
- **Scenario:**
   - Serling Enterprise buys `long steel rods` and cuts them into `shorter rods`, which it then sells.
   - Each cut is ***free***.
   - The management of Serling Enterprise wants to know the best way to cut up the rods.\
&nbsp;
- **Assumption:** 
   - For *i = 1, 2, ...*, the price <img src="https://render.githubusercontent.com/render/math?math=p_i"> in dollars that Serling Enterprises charges for a rod of length *i* inches.
   - Rod lengths are ***always*** an **`integral number of inches`**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fEs9DNvubSqjeUivB3IOrBEYFGvJvplk1cBlUAyb4KDT_QKy4KoQm_ZmW0wzR0kBuoEzBtFMcGm7PgiLGRnqZXQQT5j_f4-RNiExvEYEEHYHe-5_dSoHeiP_ZAkGG-DL9-itXwSBKMCF3q6ccyXgSM=w904-h196-no?authuser=0)
- **Rod cutting problem:**
   - Given a road of length *n* inches and a table of prices <img src="https://render.githubusercontent.com/render/math?math=p_i"> for *i = 1, 2, ..., n*.
   - Determine the **`maximum revenue`** <img src="https://render.githubusercontent.com/render/math?math=r_n"> obtainable by cutting up the rod and selling the pieces.
   - Note that if the price <img src="https://render.githubusercontent.com/render/math?math=p_n"> for a rod length **n** is **large enough**, an optimal solution may require <u>no cutting at all</u>.
***
- **Example:**
   - Consider the case when `n = 4`.
   - We see that cutting a 4-inch rod into two 2-inch pieces produces revenue <img src="https://render.githubusercontent.com/render/math?math=p_2"> + <img src="https://render.githubusercontent.com/render/math?math=p_2"> = 5 + 5 = 10, which is optimal.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eN4AwiZ4kwEEvD0Zbuj_mL-CaM0a2cUxQgl8DTb2YwjIownD3g5Vm6pd6-PqwYwKBGtQLXwWEK8QgGFk6Xt_QktztPs2G-nr7xOzWy0iwEbpBzDyPAhbYrPyic9eLsQDgYv1w6hTzYQbMijGx-DKbm=w901-h293-no?authuser=0)
- We can cut up a rod of length *n* in <img src="https://render.githubusercontent.com/render/math?math=2^{n - 1}"> different ways.
- We denote a decomposition into pieces using **`ordinary additive notation`**, so that 7 =  2 + 2 + 3 indicates that a rod of length 7 is cut into three pieces.
   - Two of length 2 and one of length 3.
***
	A few observations
- If an optimal solution cuts the rod into ***k*** pieces, for some ***1<=k<=n***, then an optimal decomposition 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3csTCncn6grfVXMwVQePXoaGqoOjOXtp-_U5eck8oz2fjhVP8oEUsdd_AlIiRF42Dahe3EUCoVBc6U-IREVq9m0ufeDlIq0nhj0YvbM2eiUb2UHISRxzlQSla4gft8vZnWFLfMuEqDS_ybEa_1fDXxC=w225-h51-no?authuser=0)\
of the rod into pieces of lengths <img src="https://render.githubusercontent.com/render/math?math=i_1, i_2, ..., i_k"> provides maximum corresponding revenue:


![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3drxr1dipwMEOGk4Auejm0Wvry3tjgmkfUy18iycurr1e5GfGsJuNj0spCRUKR2QSGSMLCQC1uF1gZCjEDkNLTeDYuzVR4CH1pVxHr-W1zsiAubnVJGZWU9lNymVLmEr9PLcNHIMu3vMVnUi6khHwTC=w268-h42-no?authuser=0)
- For our sample problem, we can determine the optimal revenue figure <img src="https://render.githubusercontent.com/render/math?math=r_1, r_2, ..., r_10"> by inspection, with the corresponding optimal decompositions.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dojkVc5aS3_oe02Yja5ZeaNCUhr0D5E0WgQvJaeije3Y7h9ff67U4KYpyqrMmhRFPd0roWFnvpCLstRhXFY3j0P8ZVxrvgaeTXG7zoHOLqDD0X6laDi3O0Xjs-PtbGqtqNgKWcvTVrrVZX6MLJGggA=w560-h274-no?authuser=0)
- More generally, we can frame the values <img src="https://render.githubusercontent.com/render/math?math=r_n"> for n >= 1 in terms of **`optimal revenues`** from shorter rods:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cTA7hOLHTI4D5rE1nNeupKF8ChHlEwaUvx6MOPoKBaQ2H9OaDCn8FsCHCjLtLsYDj1EExOWaivJdFLlTe_5DMN2blNhcUPP6I-JVhEfvHTGItQ_A8odtQHZf0KxbUn5B8pUqUnlXMtPEmJj6fLe398=w757-h45-no?authuser=0)
- The `first argument`, <img src="https://render.githubusercontent.com/render/math?math=p_n">, corresponds to making `no cuts at all` and selling the rod of length ***n*** as is.
- The `other n - 1` arguments to max correspond to the **`maximum revenue`** obtained by making an **`initial cut`** of the rod into **`two pieces`** of `size i` and `n - i` for each `i = 1, 2, ..., n - 1`.    
    - And then optimally cutting up those pieces further, obtaining revenues <img src="https://render.githubusercontent.com/render/math?math=r_i"> and <img src="https://render.githubusercontent.com/render/math?math=r_{n - i}">.
> Since we don't know ahead of time which value of *i* optimizes revenue, we have to consider ***all possible values*** for ***i*** and pick the one that maximizes the revenue.
> > We also have the option of picking no ***i*** at all if we can obtain more revenue by selling the rod uncut.
***
	More observations
- Note that to solve the original problem of size ***n***, we solve <u>smaller problems</u> of the <u>same type</u>, but of <u>smaller sizes</u>.
- Once we make the first cut, we may consider the two pieces as **independent instances** of the rod-cutting problem.
- The **overall optimal solution** incorporates **optimal solutions**  to the two related subproblems, maximizing revenue from each of those two subproblems.
> We say that the rod-cutting problems exhibits **`optimal substructure`**: 
> - Optimal solutions to a problem incorporate optimal solutions to related subproblems, which we may solve <u>independently</u>.
- In a related, but slightly simpler, way to arrange a **<u>recursive structure</u>** for the rod-cutting problem, we view a **<u>decomposition</u>** as consisting of:
    1. A first piece of length ***i*** cut off the left-hand end.
    2. And then a right-hand remainder of length ***n - i***.
- Only the `remainder`, and *not* the *first piece*, may be `further divided`.
- We may view every decomposition of a length-*n* rod in this way:
   1. As a first piece.
   2. Followed by some decomposition of the remainder.

> When doing so, we can couch the `solution with no cuts` at all as saying that the first piece has size `i = n` and revenue <img src="https://render.githubusercontent.com/render/math?math=p_n"> and that the remainder has size 0 with corresponding revenue <img src="https://render.githubusercontent.com/render/math?math=r_0"> = 0.
> - We thus obtain the following simpler version of equation (15.1):

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eBQEYv_0d03MRh9qHgp1emS2K7CAyEXbCY2qtDd-vmiP2zfxowk6UssWRaIopqA_YACTuvQfdvHx-g6hUHyJh97wGlPf4vH9UbRj57ao8L5xCvuvd6OaxMghtMdjjv5Ln8nDgM2rDXuEVfdlHYm4iz=w988-h94-no?authuser=0)
- In this formulation, an optimal solution embodies the solution to ***only one*** related subproblem-the- `remainder` -rather than two.

#### Recursive top-down implementation
- The following procedure implements the computation implicit in **equation (15.2)** in a straightforward, top down, recursive manner.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ei79fUFpnxu1zMfL_mh_kYnP-1nbGPhSTnJEAdqovST1O3Z5Rbnd9bf3n5Gs9MywUEgBxq0nGlylk2Q5-s2NWEfgAp01EMyqCFYTdnpTPlMh9hfSWqbOPbbdhxYE8zfh2fCUlzGz-8EiDptulROo1F=w665-h252-no?authuser=0)
> **Input:**  Procedure **CUT-ROD** takes as input an array `p[1..n]` of prices and an `integer n`.

> **Output:** It returns the maximum revenue possible for a rod of length ***n***.

> **Base case:** If n = 0, no revenue is possible, and so **CUT-ROD** returns 0 in **`line 2`**. 
- **`Line 3`** initializes the maximum revenue *q* to <img src="https://render.githubusercontent.com/render/math?math=-\inf">, so that the for loop in **`lines 4-5`** correctly computes <img src="https://render.githubusercontent.com/render/math?math=q = max_{1 <= i <= n}(q, p_i %2B CUT_ROD(p, n - i)">;
- **`Line 6`** then returns this value.
***
	Time
> If you were to code up CUT_ROD in your favorite programming language and run it on your computer, you would find that once the `input size` becomes `moderately large`, you program would take a <u>long time to run</u>.
- For **n = 40**, you would find that your program takes `at least several minutes`, and most likely `more than an hour`.
  - In fact, you would find that each time you increase ***n*** by ***1***, your program's running time would <u>approximately double</u>.

> Why is **CUT_ROD** is so inefficient?
> > The problem is that **CUT_ROD** calls itself `recursively` over and over again with the <u>`same parameter values`</u>.
> - It solves the same problems repeatedly.
- To analyze the `running time` of **CUT_ROD**,    
   - Let **T(n)** denote the <u>total number of calls</u> made to **CUT_ROD** when called with its second parameter equal to n.
   - This expression equals the `number of nodes` in a `subtree` whose `root` is labeled **n** in the **`recursion tree`**.
   - The count includes the initial call at its root.
   - Thus, T(0) = 1.
   - And  <img src="https://render.githubusercontent.com/render/math?math=T(n) = 1 %2B \sum_{j = 0}^{n - 1}T(j)">.
   - The initial 1 is for the call at the root.
   - The term **T(j)** counts the number of calls (including recursive calls) due to the call **CUT-ROD(p, n - i)**, where j = n - 1.\
&nbsp;
- **Conclusion:** 
   - <img src="https://render.githubusercontent.com/render/math?math=T(n) = 2 ^ n">.
   - And so the running time is exponential in n.
> In retrospect, this exponential running time is not surprising.
> > **CUT-ROD** explicitly considers all the <img src="https://render.githubusercontent.com/render/math?math=2^{n-1}"> possible ways of cutting up a rod of length *n*.
> - The tree of recursive calls has <img src="https://render.githubusercontent.com/render/math?math=2^{n-1}"> **`leaves`**, one for each possible way of cutting up the rod.
> - The labels on the simple path from the root to a leaf give the sizes of each remaining right-hand piece before making each cut.
>     - That is, the labels give the corresponding cut points, measured from right hand end of the rod.

### Using dynamic programming for optimal rod cutting
> Having observed that a naive recursion solution is inefficient because it solves the same subproblems repeatedly, we arrange for each subproblem to be solved ***only once***, saving its solution.
> - If we need to refer to this subproblem's solution again later, we can just `look it up` rather than `recompute it`.

- Dynamic programming thus uses **`additional memory`** to save **`computation time`**.
   - It serves as an example of ***time-memory tradeoff***.
   - The savings may be dramatic: an <u>exponential time solution</u> may be transformed into a <u>polynomial time solution</u>..
   - A dynamic programming approach runs in polynomial time when:
       - The `number of distinct subproblems` involved is polynomial in the input size.
       - We can solve each such subproblem in polynomial time.
***
	Approaches
- The first approach is ***top-down memoization.***
   - This is not a misspelling. 
   - The word really is *memoization*, not *memorization*. 
   - Memoization comes from **`memo,`** since the technique consists of **`recording a value`** so that we can look it up later.
- In this approach, we write the procedure **`recursively`** in a **`natural manner`**.
   - But modified to save the the result of each subproblem.
   - Usually in an `array` or `hash table`.\
   &nbsp;
   - The procedure now first checks to see whether it has previously solved this subproblem.
   - If so, it returns the saved value, saving further computation at this level.
   - If not, the procedure computes the value in the usual manner.\
   &nbsp;
    -  We say that the recursive procedure has been ***memoized***.
    -  It "remembers" what results it has computed previously.\
&nbsp;
- The second approach is the ***bottom-up method***.
    - This approach typically depends on some `natural notion` of the `"size"` of a `subproblem`.
    - Such that solving any particular subproblem <u>depends</u> only on solving **`"smaller" subproblems`**.\
    &nbsp;
    - We **sort** the subproblems by **size** and solve them in <u>size order</u>, smallest first.\
    &nbsp;
    - When solving a particular subproblem, we have already solved all of the smaller subproblems its solution depends on, and we have saved their solutions.
    - We solve `each subproblem only once`, and when we first see it, we have already solved **all of its preqruisite subproblems**.
***
	Top-down vs bottom up
- These two approaches yield algorithms with the `same asymptotic running time`.
   - Except in **unusual circumstances** where the top-down approach does not actually recurse to examine all possible subproblems.\
&nbsp;
- The bottom-up approach often has `much better constant factors`, since it has `less overhead` for **procedure calls**.

#### Top-down CUT-ROD Procedure, with memoization added:
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c6Gv1zqrU-YvR7zP0-JZyicYNnQeDxqWmbnLy6GmIneTyJQ6-Ol_Q9LhgGpgycCyyQVgBC3tyNDWiLNd-Lr68PSTDLmwjchYzaHMbiQ1b8su7Je3XZgOpHvrcLeTc02T9LgY0yATstFcq3sFmagepr=w680-h222-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cdtVyDgotN_-lynPBUxtlit1rGuSeRiZ2e5QKKrmmWN169CySBhoYfeoE1M9qk9rW981UB4gQPUegMHt6ef2-WV6NWPtaEA6QZZfoh07jLsKV6DxqDoAyrSS09rTtT43_9-IL1SAHA4AURpaJm2t5n=w994-h389-no?authuser=0)
- Here, the main procedure **MEMOIZED-CUT-ROD** initializes a new auxiliary array **`r[0..n]`** with the value  <img src="https://render.githubusercontent.com/render/math?math=-\infty">, a convenient choice with which to denote "unknown".
   - Known revenue values are always nonnegative.
- It then calls its helper routine, **MEMOIZED-CUT-ROD-AUX**.
   - The procedure **MEMOIZED-CUT-ROD-AUX** is just the `memoized version` of our previous procedure, **CUT-ROD**.\
   &nbsp;
   - It first checks in **`line 1`** to see whether the desired value is already known and, if it is, then **`line 2`** returns it.\
   &nbsp;
   - Otherwise, **`lines 3-7`** compute the desired value *q* in the usual manner.
   - **`Line 8`** saves it in **r[n]**.
   - **`Line 9`** returns it.

#### Bottom-up CUT-ROD procedure 
- The bottom-up version is even simpler:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eHSyjBhF6e0fOFi73NQOdxe9TvvLVRBEn5uF4Cj5zrwiFamk_H1zRYqd3XMk4hgf5tEQg5ehI0STCSsGMEEKve_cjAkx5uIE5T10hPotOH82ddagRaxsAPM-HupmEF29G79aO2KE0Sm3w4yVYKFLpW=w923-h356-no?authuser=0)
- For the bottom-up dynamic-programming approach, **BOTTOM-UP-CUT-ROD** uses the natural ordering of the subproblems:
   - A subproblem of size ***i*** is **`"smaller"`** than a subproblem of size ***j*** if `i < j`.
   - Thus, the procedure solves subproblems of sizes j = 0, 1, ..., n in that order.
- **`Line 1`** of procedure **BOTTOM-UP-CUT-ROD** creates a new array r[0..n] in which to save the results of the subproblems.
- **`Line 2`** initializes the array r[0] to 0, since a rod of length 0 earns no revenue.
- **`Lines 3-6`** solve each subproblem of size ***j***, for j = 1, 2, ..., n, in order of increasing size.
   - The approach used to solve a problem of a particular size ***j*** is the same as that used by **CUT-ROD**.
      - Except that **`line 6`** now directly references array entry ***r[i - j]*** instead of making a `recursive call` to solve the subproblem of size ***j - i***.
- **`Line 7`** saves in ***r[j]*** the solution to the subproblem of size ***j***.
- **`Line 8`** finally returns ***r[n]*** which equals the optimal value <img src="https://render.githubusercontent.com/render/math?math=r_n">.
***
	Time analysis again
- The bottom-up and top-down versions have the **same asymptotic running time**.\
&nbsp;
- The running time of procedure **BOTTOM-UP-CUT-ROD** is <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)">, due to the `doubly-nested loop structure`.
   - The **`number of iterations`** of its **inner for loop**, in **`lines 5-6`**, forms an <u>arithmetic series</u>.\
&nbsp;
- The running time of its top-down counterpart, **MEMOIZED-CUT-ROD**, is also <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)">, although this running time may be a little harder to see.
  - Because a recursive call to solve a previously solved subproblem returns immediately, **MEMOIZED-CUT-ROD** solves `each subproblem just once`.
  - It solves subproblems for sizes 0, 1, ..., n.
  - To solve a subproblem of size ***n***, the **for loop** of **`lines 6 - 7`** iterates ***n times***.
  - Thus, the **`total number of iterations`** of this **for loop**, over all recursive calls of **MEMOIZED-CUT-ROD**, forms an `arithmetic series`, giving a total of <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)"> iterations.

### Subproblems graphs
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e6dHeYYuEeslTZ0tx8jZBdj7KpWtGNPUHfaLH5SEIcqgXCwDXt0jCrm81GDN09Sauz6AM4OJlPKy0A7spq3Fta_iuG5HiPQz-zIpR-6iFBs704EbX8x9vuANi4j1lEf122TiqLnkZnJNNoQP6gRqr_=w856-h438-no?authuser=0)

> When we think of a dynamic programming problem, we should understand
>    - The set of subproblems involved.
>    - How subproblems depend on each other.
>> ***The subproblem graph*** for the problem embodies this exact information.
- **Figure 15.4** shows the subproblem graph for the `rod-cutting problem` with `n = 4`.
   - It is a <u>directed graph</u>, containing <u>one vertex</u> for <u>each distinct subproblem</u>.
   - The subproblem graph has a <u>directed edge</u> `from the vertex for subproblem x to the vertex for subproblem y` if:
      - Determining an <u>optimal solution</u> for ***subproblem x*** involves directly considering an <u>optimal solution</u> for ***subproblem y***.
      - For example, the sub-problem graph contains an edge from x to y if if a top-down recursive procedure for solving *x* directly calls itself to solve *y*.

> We can think of the subproblem graph as a **`"reduced" or "collapsed"`** version of the `recursion tree` for the top-down recursion method.
>    - In which we **coalesce** all nodes for the same subproblem into a `single vertex` and ***direct all edges from parent to child***.
- The `bottom-up method for dynamic programming` considers the `vertices` of the `subproblem graph` in <u>such an order</u> that we solve the subproblems y adjacent to a given subproblem x **`before we solve subproblem x`**.
> In a <u>bottom-up dynamic programming algorithm</u>, using the terminology in Chapter 22, we consider the vertices of the subproblem graph in an order that is:
>    - **A "reverse topological" sort**.
>    - **A "topological sort of the transpose"** of the subproblem graph.
>    > In other words, no subproblem is considered until `all of the subproblems it depends upon` have been solved.

>  In a <u>top-down dynamic programming algorithm</u>, using the terminology in the same chapter, we can view the top-down method (with memoization) for dynamic programming as:
>    - **A "depth first search"** of the subproblem graph.
***
	Time analysis using the subproblem graph
- The size of the subproblem graph ***G = (V, E)*** can help us determine the running time of the dynamic programming algorithm.
- Since we solve *each subproblem just once*, the running time is the **sum** of **the times** needed to solve each subproblem.\
&nbsp;
- Typically, the ***time*** to compute the solution to a subproblem is ***proportional*** to the ***degree (number of outgoing edges)*** of the corresponding vertex in the in the subproblem graph.
- The ***number of subproblems*** is ***equal*** to the ***number of vertices*** in the subproblem graph.

> In the common case, the running time of dynamic programming is `linear` in the number of vertices and edges.

#### Reconstructing a Solution
- Our dynamic-programming solutions to the rod-cutting problem return the the value of an optimal solution, but they do not return an `actual solution`:
   - A list of piece sizes.
- We can extend the dynamic-programming approach to record not only the optimal value computed for each subproblem, but also a ***choice*** that led to the optimal value.
> With this information, we can readily print an optimal solution.
***
> Here is an extended version of **BOTTOM-UP-CUT-ROD** that computes, for each rod size ***j***, 
>   - Not only the maximum <img src="https://render.githubusercontent.com/render/math?math=r_j">, 
>    - But also <img src="https://render.githubusercontent.com/render/math?math=s_j">, the optimal size of the first piece to cut off:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fWe-9PYp5QEM2ghe5FCYCXgo01CmkYlz8u7WhTY0p3Qpe0XVCi8VPwCsxhgt_eh-RJ0qevXdl54whljLT6eKRd351SSfMJuTsELgucJ8iSleqjsWLMgoHD1cgmxE0bi5jbMD0scDBh0wT8gfKIdkUO=w797-h364-no?authuser=0)
- The procedure is similar to **BOTTOM-UP-CUT-ROD**, except that it:
   - Creates the array ***s*** in **` line 1`**.
   - It updates ***s[j]*** in **`line 8`** to hold the optimal size ***i*** of the first piece to cut off when solving a subproblem of size ***j***.\
&nbsp;
- The following procedure takes a price table ***p*** and a rod size ***n***, 
   - And it calls **EXTENDED-BOTTOM-UP-CUT-ROD** to compute the array **s[1..n]** of optimal first-piece sizes.
   - Then prints the complete list of piece sizes in an optimal decomposition of a rod of length ***n***.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f-Zs8kl8-OIURyorjShT9bcsLt4pMxRh6lvcp6GJ0L7mkAg551X6R6KL4p4sC-6dy4qfbHC5CLPKIMVmRIpAlYs7fQ0_jhWfizSQiQWjYC2V1MyHlRbNXI0K2k-1biOAI2C7poQ3iZJ229XvCvfJJI=w804-h191-no?authuser=0)
- In our rod-cutting example, the call **EXTENDED-BOTTOM-UP-CUT-ROD(p, 10)**  would return the following arrays:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f5BInVFx4mi5DPyRd94WLpHndt7NTCVbAp7oPKhV2mZDuxtvv6R3HVSLT94_Y6QWfD0DaY-wbcnGMjWy2zm8Q6Oa4JuRVXPxrztES2bzNplC1rz3jnwlo1S2z7f-eVSY-JLcf5jG_lSC0O2v2poFvs=w832-h114-no?authuser=0)
- A call to **PRINT-CUT-ROD-SOLUTION(p, 10)** would:
  - Print just 10.
- But a call to n = 7 would:
   - Print the cuts 1 and 6\
   corresponding to the first optimal decomposition for <img src="https://render.githubusercontent.com/render/math?math=r_7"> given earlier.

## 15.2 Elements of Dynamic Programming
> Although we have just worked through two examples of the dynamic-programming method, you might still be wondering just when the method applies.
- From an engineering perspective, when should we look for a dynamic-programming solution to a problem?

### Optimal Substructure
- The <u>first step</u> in solving an **optimization problem** by dynamic programming is to **`characterize`** the **`structure`** of an **`optimal solution`**.
- Recall that a problem exhibits ***optimal substructure*** if an `optimal solution` to the `problem` contains within it `optimal solutions` to `subproblems`.
> Whenever a problem exhibits optimal substructure, we have a `good clue` that dynamic programming might apply.
> - Consequently, we must take care to ensure that the range of subproblems we consider includes those used in an optimal solution.
- In **Section 15.1**, 
   - We observed that the optimal way of cutting up a rod of length ***n*** (if we may any cuts at all) involves:
      - Optimally cutting up the two pieces resulting from the first cut.
***
	You will find yourself following a common pattern in discovering optimal substructure:
1. You show that a solution to the problem consists of making a ***choice***:
   - **Such as:**
      - Choosing an initial cut in a rod.
     - Choosing an index at which to split the matrix chain.
   - Making this choice leaves one or more subproblems to be solved.
2. You suppose that for a given problem, you are given the choice that leads to an optimal solution.
   - You do not concern yourself yet with how to determine this choice.
   - You just assume that it has been given you.
3. Given this choice, you determine which subproblems ensue and how to best characterize the resulting space of subproblems.
4. You show that the solutions to the subproblems used within an optimal solution to the problem must themselves by optimal by using a **"cut-and-paste"** technique.
   - You do so by **`supposing`** that each of the **`subproblem solutions`** is **`not optimal`** and then **`deriving a contradiction`**.
   - In particular, 
       - By ***"cutting out"*** the nonoptimal solution to each subproblem.
       - And ***"pasting in"*** the optimal one, 
       - You show that you can get a better solution to the original problem,
       - thus contradicting your supposition that you already had an optimal solution.
       > If an optimal solution gives rise to more than one subproblem, they are typically so similar that you can modify the cut-and-paste argument for one to apply to the others with little effort.
***
	Space of subproblems
- A good rule of thumb says to try to keep the space `as simple as possible`.
   - And then `expand` it as `necessary`.
- For example, the space of subproblems that we considered for the rod-cutting problem contained the problems of optimally cutting up a rod length ***i*** for each size ***i***.

> Optimal substructure varies across problem domains in two ways:
>   1. How many subproblems an optimal solution to the original problem uses.
>   2. How many choices we have in determining which subproblem(s) to use in an optimal solution.
- In the rod-cutting problem, an optimal solution for cutting up a rod of ***size n*** uses ***just one subproblem (of size n - i).***
   - But we must consider ***n*** choices for ***i*** in order to determine which one yields an optimal solution.
***
	Running time of a dynamic-programming algorithm
- It depends on the **product** of **two factors**:
   - The number of subproblems overall.
   - How many choices we look at for each subproblem.
- In rod cutting, we had:
   - <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)">  subproblems overall.
   - And ***at most n*** choices to examine for each.
   - Yielding an <img src="https://render.githubusercontent.com/render/math?math=O(n^2)"> running time.\
&nbsp;
- Usually, the subproblem graph gives an alternative way to perform the same analysis.
   - Each vertex corresponds to a subproblem.
   - The choices for a subproblem are the edges incident to that subproblem.
> Recall that in rod-cutting, the subproblem graph had ***n*** vertices and at most ***n*** edges per vertex, yielding an <img src="https://render.githubusercontent.com/render/math?math=O(n^2)"> running time.


## 15.4 Longest Common Subsequence
> Biological application often need to *compare* the **DNA** of two (or more) **different organisms**.
- A **`strand of DNA`** consists of a `string` of `molecules` called ***bases***, where the possible bases are:
   - Adenine.
   - Guanine.
   - Cytosine.
   - Thymine.
- Representing each of these bases by its initial letter, we can express a strand of DNA as a string over the finite set **`{A, C, G, T}`** .
- For example, the DNA of one organism may be:
  - **S1 = ACCGGTCGAGTGCGCGGAAGCCGGCCGAA**.
  - **S2 =  GTCGTTCGGAATGCCGTTGCTCTGTAAA**.
>**Purpose:** One reason to compare two strands of DNA is to determine how "similar" the two strands are.
>    - As some measure of how <u>closely related</u> the two organisms are.
- **Similarity 1:** For example, we can say that two DNA strands are similar if one is a **<u>substring of the other</u>**.
   - In our example, neither <img src="https://render.githubusercontent.com/render/math?math=S_1"> nor <img src="https://render.githubusercontent.com/render/math?math=S_2"> is a substring of the other.
- **Similarity 2:** Alternatively, we could say that two strands are similar if the `number of changes` needed to turn `one` into the `other` is `small`.
- **Similarity 3:** By finding a strand <img src="https://render.githubusercontent.com/render/math?math=S_3"> in which the bases in <img src="https://render.githubusercontent.com/render/math?math=S_3"> appear in each of <img src="https://render.githubusercontent.com/render/math?math=S_1"> and <img src="https://render.githubusercontent.com/render/math?math=S_2">.
   - These bases must appear in the ***same order***.
   - But not necessarily ***consecutively***.
   - The `longer` the strand <img src="https://render.githubusercontent.com/render/math?math=S_3"> we can find, the more similar <img src="https://render.githubusercontent.com/render/math?math=S_1"> and <img src="https://render.githubusercontent.com/render/math?math=S_2"> are.
   - In our example, the longest strand <img src="https://render.githubusercontent.com/render/math?math=S_3"> is **GTCGTCGGAAGCCGGCCGAA**.
***
	We formalize this notion of similarity as the longest-common-subsequence problem.
- A subsequence of a given sequence is just the **given sequence** with **`zero`** or **`more`** elements **`left out`**.
- Formally,
   -  Given a sequence <img src="https://render.githubusercontent.com/render/math?math=X = <x_1, x_2, ..., x_m>">.
   - Another sequence <img src="https://render.githubusercontent.com/render/math?math=Z = <z_1, z_2, ...., z_k"> is a ***subsequence*** of **X**
   - If there exists a `strictly increasing sequence` <img src="https://render.githubusercontent.com/render/math?math=<i_1, i_2, ..., i_k"> of indices of **X** such that
   - For all j = 1, 2, ..., k, we have x_ij = z_j.
- For example, <img src="https://render.githubusercontent.com/render/math?math=Z = <B, C, D, B>"> is a subsequence of <img src="https://render.githubusercontent.com/render/math?math=X = <A, B, C, B, D, A, B>">.
   - With corresponding index sequence <img src="https://render.githubusercontent.com/render/math?math=<2, 3, 5, 7>">.
***
	The problem formally defined
- Given two subsequences **X** and **Y**, we say that a subsequence **Z** is a **`common subsequence`**  of **X** and **Y** if **Z** is a `subsequence of both X and Y`.
- **For example,**
   - If <img src="https://render.githubusercontent.com/render/math?math=X = <A, B, C, B, D, A, B>">.
   - And <img src="https://render.githubusercontent.com/render/math?math=Y = <B, D, C, A, B, A>"> .
   - The sequence <img src="https://render.githubusercontent.com/render/math?math=<B, C, A>"> is a common subsequence of both **X** and **Y**.
   - The sequence <img src="https://render.githubusercontent.com/render/math?math=<B, C, A>"> is not a ***longest common subsequence (LCS)*** of **X** and **Y**, however, since it has length `3`.
   - And the sequence  The sequence <img src="https://render.githubusercontent.com/render/math?math=<B, C, B, A>">, which is also common to both **X** and **Y**, has length `4`. 

### Step 1: Characterizing a longest common subsequence 
> In a **brute force approach** to solve the LCS problem, 
>    1. We would enumerate all subsequences of **X**.
>    2. Check each subsequence to see whether it is also a subsequence of Y.
>    3. Keeping track of the longest subsequence we find.
- Each subsequence of **X** corresponds to a `subset` of the `indices` **`{1, 2, ..., m}`** of **X**. 
- Because **X** has <img src="https://render.githubusercontent.com/render/math?math=2^m"> subsequences, this approach requires **`exponential time`**, making it impractical for long sequences.
> The LCS problem has an **optimal-substructure property**, however, as the following theorem shows.
> > As we shall see, the natural classes of subproblems corresponds to **pairs of "prefixes"** of the two input sequences.
> - To be precise, given a sequence <img src="https://render.githubusercontent.com/render/math?math=X = <x_1, x_2, ..., x_m>">.
> - We define the *i*th prefix of **X**, for i = 0, 1, ..., m.
> - As <img src="https://render.githubusercontent.com/render/math?math=X_i = <x_1, x_2, ..., x_i>">.
> - For example, if <img src="https://render.githubusercontent.com/render/math?math=X = <A, B, C, B, D, A, B>">, then <img src="https://render.githubusercontent.com/render/math?math=X_4 = <A, B, C, B>"> and <img src="https://render.githubusercontent.com/render/math?math=X_0"> is the empty sequence.

### Theorem 15.1 (Optimal Substructure of an LCS)
- Let <img src="https://render.githubusercontent.com/render/math?math=X = <x_1, x_2, ..., x_m>">.
- And <img src="https://render.githubusercontent.com/render/math?math=Y = <y_1, y_2, ..., y_n>"> be **sequences**.
- Let <img src="https://render.githubusercontent.com/render/math?math=Z = <z_1, z_2, ..., z_k>"> be any LCS of ***X*** and ***Y***.
1. If <img src="https://render.githubusercontent.com/render/math?math=x_m = y_n">, then <img src="https://render.githubusercontent.com/render/math?math=z_k = x_m = y_n"> and <img src="https://render.githubusercontent.com/render/math?math=Z_{k-1}"> is an LCS of <img src="https://render.githubusercontent.com/render/math?math=X_{m-1}"> and <img src="https://render.githubusercontent.com/render/math?math=Y_{n-1}">.
2. If <img src="https://render.githubusercontent.com/render/math?math=x_m \neq y_n">, then <img src="https://render.githubusercontent.com/render/math?math=z_k \neq x_m"> implies that Z is an LCS of <img src="https://render.githubusercontent.com/render/math?math=X_{m-1}"> and <img src="https://render.githubusercontent.com/render/math?math=Y">.
3. If <img src="https://render.githubusercontent.com/render/math?math=x_m \neq y_n">, then <img src="https://render.githubusercontent.com/render/math?math=z_k \neq y_n"> implies that Z is an LCS of <img src="https://render.githubusercontent.com/render/math?math=X"> and <img src="https://render.githubusercontent.com/render/math?math=Y_{n-1}">.

#### *Proof*
- **(1)** 
   - If <img src="https://render.githubusercontent.com/render/math?math=z_k \neq x_m">, then we could append <img src="https://render.githubusercontent.com/render/math?math=x_m = y_n"> to Z.
   - To obtain a common subsequence of *X* and *Y* of length **`k + 1`**.
   - Contradicting the supposition that Z is a ***longest*** common subsequence of *X* and *Y*.
   - Thus, we must have <img src="https://render.githubusercontent.com/render/math?math=x_m = y_n = z_k">.\
   &nbsp;
   - Now, the prefix <img src="https://render.githubusercontent.com/render/math?math=Z_{k-1}"> is a length-(k-1) common subsequence of <img src="https://render.githubusercontent.com/render/math?math=X_{m-1}"> and <img src="https://render.githubusercontent.com/render/math?math=Y_{n-1}">.
   - We wish to show that it is an **LCS**.
   - Suppose for the purpose of contradiction that there exists a common subsequence *W* of <img src="https://render.githubusercontent.com/render/math?math=X_{m-1}"> and <img src="https://render.githubusercontent.com/render/math?math=Y_{n-1}"> with length **greater than k - 1**.
   - Then, appending <img src="https://render.githubusercontent.com/render/math?math=x_m = y_n"> to *W* produces a common subsequence of *X* and *Y* with length **greater than k**, which is a <u>contradiction</u>.
- **(2)** 
   - If <img src="https://render.githubusercontent.com/render/math?math=x_m \neq z_k">, then **Z** is a common subsequence of <img src="https://render.githubusercontent.com/render/math?math=X_{m-1}"> and Y.
   - If there were a common subsequence *W* of <img src="https://render.githubusercontent.com/render/math?math=X_{m-1}"> and <img src="https://render.githubusercontent.com/render/math?math=Y"> with length **greater than k**, then *W* would also be a common subsequence of <img src="https://render.githubusercontent.com/render/math?math=X_m"> and <img src="https://render.githubusercontent.com/render/math?math=Y">.
   - Contradicting the assumption that *Z* is an LCS of *X* and *Y*.
- **(3)** The proof is symmetric to (2).

> The way that theorem 15.1 characterizes longest common subsequences tells us that an LCS of two sequences contains within it:
>   - An LCS of prefixes of the two sequences.
>   > Thus, the LCS problem has an **optimal substructure** property.
>   - A recursive solution also has the **overlapping-subproblems** property.

### Step 2: A Recursive Solution
#### Depending on Optimal Substructure
> **Theorem 15.1** implies that we should examine *either* `one` or `two` <u>subproblems</u> when finding an LCS of:
>    - <img src="https://render.githubusercontent.com/render/math?math=X = <x_1, x_2, ... , x_m>">.
>    - <img src="https://render.githubusercontent.com/render/math?math=Y = <y_1, y_2, ..., y_n>">.
- **Case 1:** <img src="https://render.githubusercontent.com/render/math?math=x_m = y_n"> -->
   - We must find an LCS of <img src="https://render.githubusercontent.com/render/math?math=X_{m-1}"> and <img src="https://render.githubusercontent.com/render/math?math=Y_{n - 1}">.
   - Appending <img src="https://render.githubusercontent.com/render/math?math=x_m = y_n"> to this LCS yields an LCS of ***X*** and ***Y***.
- **Case 2:** <img src="https://render.githubusercontent.com/render/math?math=x_m \neq y_n"> -->
   - Then we must solve two subproblems:\
   &nbsp;
   1. Finding an LCS of <img src="https://render.githubusercontent.com/render/math?math=X_{m-1}"> and <img src="https://render.githubusercontent.com/render/math?math=Y">
   2. Finding an LCS of <img src="https://render.githubusercontent.com/render/math?math=X"> and <img src="https://render.githubusercontent.com/render/math?math=Y_{n-1}">.
   - Whichever of these two LCSs is longer is an LCS of ***X*** and ***Y***.

> Because these cases exhaust all possibilities, we known that one of the optimal subproblem solutions must appear within an LCS of ***X*** and ***Y***.
#### Depending on Overlapping Subproblems
> We can readily see the overlapping-subproblems property in the LCS problem.
- To find an LCS of ***X*** and ***Y***, 
   - We may need to find the LCSs of <img src="https://render.githubusercontent.com/render/math?math=X"> and <img src="https://render.githubusercontent.com/render/math?math=Y_{n-1}">.
   - We may need to find the LCS of <img src="https://render.githubusercontent.com/render/math?math=X_{m - 1}"> and <img src="https://render.githubusercontent.com/render/math?math=Y">.
- But each of these subproblems has the subsubproblem of finding an LCS of <img src="https://render.githubusercontent.com/render/math?math=X_{m - 1}"> and <img src="https://render.githubusercontent.com/render/math?math=Y_{n-1}">.
- Many other subproblems share subsubproblems.

#### Recurrence
> As in the matrix-chain multiplication problem, our recursive solution to the LCS problem involves establishing a **recurrence** for the value of an optimal solution.
- let us define **c[i, j]** to be the **`length`** of an LCS of the sequences <img src="https://render.githubusercontent.com/render/math?math=X_i"> and <img src="https://render.githubusercontent.com/render/math?math=Y_j">.
- If either  i = 0 or j = 0 --> 
    - One of the sequences has length 0.
    - And so the LCS has length 0.
- The optimal substructure of the LCS problem gives the **<u>recursive formula</u>**:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eekOhYPyR8wueLJoHZVpbq8pwDs4j0BldLVK8HOeSJUR01XT83MNgacRVgwOxLQFuolkaC2MAOKj6ssG1Wg6zV150J2b0VrcyGR7WwmiUKfHoFgxob-k-Tr02aPpCbENuQBRFRUGDQRqHssVqj-ZMh=w1005-h158-no?authuser=0)

> Observe that in this recursive formulation, a **condition** in the problem **`restricts`** which **subproblems** we may consider.
> - **Case 1:** When <img src="https://render.githubusercontent.com/render/math?math=X_{i-1}"> and <img src="https://render.githubusercontent.com/render/math?math=Y{j-1}">.
> - **Case 2:** Otherwise, we instead consider the two subproblems of finding an LCS of:
>    -  <img src="https://render.githubusercontent.com/render/math?math=X_i"> and <img src="https://render.githubusercontent.com/render/math?math=Y_{j - 1}">.
>    -  <img src="https://render.githubusercontent.com/render/math?math=X_{i-1}"> and <img src="https://render.githubusercontent.com/render/math?math=Y_j">.
- In the previous dynamic-programming algorithms we have examined - for **rod cutting** and **matrix-chain multiplication** - we `ruled out no subproblems` due to conditions in the problem.
> Finding an LCS is not the only dynamic-programming algorithm that rules out subproblems based on conditions in the problem.

### Step 3: Computing the Length of an LCS
> Based on equation (15.9), we could easily write an **`exponential-time recursive algorithm`** to compute the length of an LCS of two sequences.
- Since the LCS problem has <img src="https://render.githubusercontent.com/render/math?math=\Theta(mn)"> distinct subproblems, however, we can use dynamic programming to compute the solutions bottom up.
##### *Procedure*
- **Procedure LCS-LENGTH** takes two sequences
   - <img src="https://render.githubusercontent.com/render/math?math=X = <x_1, x_2, ..., x_m>">.
   - <img src="https://render.githubusercontent.com/render/math?math=Y = <y_1, y_2, ..., y_n>">.\
   as inputs.
- It stores the **c[i, j]** values in a table **c[0..m, 0..n]**.
- It computes the entries in ***row-major order***. That is, the procedure:
   - Fills in the first row of ***c*** from left to right.
   - Then the second row.
   - And so on.
- The procedure maintains that tables **b[1..m][1..n]** to help us construct an optimal solution.
   - Intuitively, **b[i, j]** points to the table entry corresponding to the optimal subproblem solution.
- The procedure `returns` the ***c*** and ***b*** tables.
   - **c[m, n]** contains the **`length`** of an **`LCS`** of *X* and *Y*.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fLTghZzCFn4cjgS0PPKrWNzN3off54XYAKCQ7_Bz_XXWI085sC2RhtxMoh1E4W3M9u1Pr7XKDtRlUcPBwFWcLr1rCCQwyz8_qN9fLYqIvWGA630E7URijDhMoWd71Opp7kkXmbFGEthZiKqLn1_wNR=w678-h428-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d-I5hbELRw-KZC-oyP8_EFU1u6gn8XUD-ZDAjUNQ44Yy8t5NeTNxMGpbnNni4z7HpqRE0LKpsxfs_TEWk1HAcFEHa9UCmNO8ayqfl4NcLj4I25yaeBFmiuVk2PiYcmWfIP_Po6iqwoUqS1ANo8S8Vd=w659-h509-no?authuser=0)

> The running time of the procedure is <img src="https://render.githubusercontent.com/render/math?math=\Theta(mn)">, since <u>each table entry</u> takes <img src="https://render.githubusercontent.com/render/math?math=\Theta(1)"> time to compute.

### Step 4: Constructing an LCS
- The *b* table returned by **LCS-LENGTH** enables us to quickly construct an LCS of:
  - <img src="https://render.githubusercontent.com/render/math?math=X = <x_1, x_2, ..., x_m>">.
  - <img src="https://render.githubusercontent.com/render/math?math=Y = <y_1, y_2, ..., y_n>">.
- We simply begin at **b[m ,n]** and trace through the table by `following the arrows`.
   - Whenever we encounter a `diagonal one` in entry **[b, j]**, it implies that <img src="https://render.githubusercontent.com/render/math?math=x_i = y_j"> is an element of the LCS that LCS-LENGTH found.
- With this method, we encounter the elements of this LCS is **`reverse order`**.
> The following **recursive procedure** prints out an ***LCS*** of ***X*** and ***Y*** in the `proper, forward order`.
> > The initial call is PRINT-LCS(b, X, X.length Y.length).


![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ePnTgJjOGkLdbowFYWd7fj2IMTZhWVdCURMLqzW6Yp0aTi3r0p_bpjwc6VOmV_b5eeKbjOxFCL37HLBl6BzRzPqWKjVmB_N8RY_r3LuYY2GMLYozh_qOxSqXnPMpqnFHW3rusnCUDiINM1zfhCBsT0=w644-h354-no?authuser=0)
- For the *b* table in **Figure 15.8**, this procedure prints ***BCBA***.
- The procedure takes <img src="https://render.githubusercontent.com/render/math?math=O(m %2B n)">, since it <u>decrements</u> at least  one of *i*  and *j* in each recursive call.

### Improving the Code
> Once you have developed an algorithm, you will often find that you can <u>improve</u> the `time` or `space` it uses.
> - Some changes can:
>     1. Simplify the code.
>     2. Improve constant factors.
>  - By otherwise yield **`no asymptotic improvement in performance`**.\
> &nbsp;
> - Others can yield **`substantial asymptotic savings in time and space`**.