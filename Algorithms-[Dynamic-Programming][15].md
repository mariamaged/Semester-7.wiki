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
   - Rod lengths are ***always*** and **`integral number of inches`**.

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
- If an optimal solution cuts the rod into ***k*** pieces, for some ***1<=k<=n***, then an optimal decomposition 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3csTCncn6grfVXMwVQePXoaGqoOjOXtp-_U5eck8oz2fjhVP8oEUsdd_AlIiRF42Dahe3EUCoVBc6U-IREVq9m0ufeDlIq0nhj0YvbM2eiUb2UHISRxzlQSla4gft8vZnWFLfMuEqDS_ybEa_1fDXxC=w225-h51-no?authuser=0)\
of the rod into pieces of lengths <img src="https://render.githubusercontent.com/render/math?math=i_1, i_2, ..., i_k"> provides maximum corresponding revenue:


![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3drxr1dipwMEOGk4Auejm0Wvry3tjgmkfUy18iycurr1e5GfGsJuNj0spCRUKR2QSGSMLCQC1uF1gZCjEDkNLTeDYuzVR4CH1pVxHr-W1zsiAubnVJGZWU9lNymVLmEr9PLcNHIMu3vMVnUi6khHwTC=w268-h42-no?authuser=0)
- For our sample problem, we can determine the optimal revenue figure <img src="https://render.githubusercontent.com/render/math?math=r_1, r_2, ..., r_10"> by inspection, with the corresponding optimal decompositions.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dojkVc5aS3_oe02Yja5ZeaNCUhr0D5E0WgQvJaeije3Y7h9ff67U4KYpyqrMmhRFPd0roWFnvpCLstRhXFY3j0P8ZVxrvgaeTXG7zoHOLqDD0X6laDi3O0Xjs-PtbGqtqNgKWcvTVrrVZX6MLJGggA=w560-h274-no?authuser=0)