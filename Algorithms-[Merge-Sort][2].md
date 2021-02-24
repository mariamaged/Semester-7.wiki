## 2.3 Designing Algorithms
> We can choose from a wide range of algorithm design techniques.
- For **insertion sort**, we used an ***incremental approach***.
   - Having sorted the subarray A[1..j-1] --> we inserted the single element A[j] into its proper place, yielding the sorted subarray A[1..j].

### 2.3.1 The divide-and-conquer Approach
- Many useful algorithms are ***recursive*** in nature:
  - To solve a given problem, they call themselves recursively one or more times to deal with closely related subproblems.
  - These algorithms typically follow a ***divide-and-conquer*** approach: 
     - They break the problem into several subproblems that are `similar` to the `original problem` but `smaller in size`.
     - Solve the subproblems recursively.
     - Then combine these solutions to create a solution to the original problem.
***
	The divide-and-conquer paradigm involves three steps at each level of the recursion.
1. **Divide:** the problem into a number of subproblems that are smaller instances of the same problem.
2. **Conquer:** the subproblems by solving them recursively.
   - If the subproblem sizes are small enough, however, just solve the subproblems in a straightforward manner.
3. **Combine:** the solutions to the subproblems into the `solution` for the `original problem`.
***
> The ***merge sort*** algorithm closely follows the divide-and-conquer paradigm.
> - Intuitively, it operates as follows.
- **Divide:** Divide the ***n***-element sequence into **`two subsequences`** of ***n/2 elements*** each.
- **Conquer:** Sort the two subsequences recursively using merge sort.
- **Combine:** Merge the two sorted subsequences to produce the sorted answer.

> `Note:` The recursion "bottoms out" when the sequence to be sorted has `length 1`, in which case <u>there is no work to be done</u>, since every sequence of length 1 is ***already in sorted order***.

> The key operation of the merge sort algorithm is the merging of two sorted sequences in the **"combine"** step.
> - We merge by calling an `auxiliary procedure MERGE(A, p, q, r)`, where ***A*** is an array and ***p***, ***q***, and ***r*** are `indices` into the `array` such that <u>p <= q < r</u>.
> - The procedure assumes that the subarrays **A[p..q]** and **A[q+1..r]** are in sorted order.
> - It ***merges them*** to form a `single sorted subarray` that replaces the current subarray **A[p..q]**.
***
		Running Time
- Our MERGE sort procedure takes time <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)">, where `n = r - p + 1` is the **total number of elements being merged**, and it works as follows.
***
	Card Analogy
- Returning to our cardplaying motif, suppose we have two piles of cards face up on a table.
   - Each pile is sorted, with the `smallest cards on top`.
   - We wish to merge the two piles into a single sorted output pile, which is to be face down on the table.\
   &nbsp;
   - Our basic step consists of:
      1. Choosing the smaller of the two cards on top of the face-up piles.
      2. Removing it from the pile (which exposes a new top card).
      3. Placing this card face down onto the output pile.\
   &nbsp;
   - We repeat this step until one input pile is empty, at which time we just take the remaining input pile and place it face down onto the output pile.\
   &nbsp;
   - ***Computationally***, each basic step takes <u>constant time</u>, since we are comparing just the two top cards.
   - Since we perform at most ***n*** basic steps, merging takes <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)"> time.
***
- The following pseudocode implements the above idea, but with an **`additional twist`** that avoids having to check whether <u>either pile is empty</u> in each basic step.
   - We place on the bottom of each pile a ***sentinel card***, which contains a ***special value*** that we use to simplify our code.
   - Here, we use <img src="https://render.githubusercontent.com/render/math?math=\infty"> as the ***sentinel value***, so that whenever a card with <img src="https://render.githubusercontent.com/render/math?math=\infty"> is exposed, it cannot be the smaller card `unless both piles have their sentinel cards exposed`.
   - But once that happens, all the ***nonsentinel cards*** have already been placed onto the output pile.\
   &nbsp;
   - Since we know in advance that exactly **`r - p + 1`** cards will be placed onto the output pile, we can stop once we have performed that many basic steps.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cy-9aLX_KuokKF33bwy46bBoTxX7PjNEgRSXKtO64NOzZ02Le4-6nIQlk_lHjWOkDWaXZITAy1ZMXXG4HTmFbZt5wYT5JAmazeh-tbvxKC78lZA-tYsq1TcvcgPiFNctSKAraHL2tbQ2Kng3EmhoMG=w557-h498-no?authuser=0)
- In detail,
   - **Line 1** computes the length <img src="https://render.githubusercontent.com/render/math?math=n_1"> of the subarray **A[p..q]** .
   - **Line 2** computes the length <img src="https://render.githubusercontent.com/render/math?math=n_2"> of the subarray **A[q+1..r]** .
   - We create arrays ***L*** and ***R*** ("left" and "right"), of lengths <img src="https://render.githubusercontent.com/render/math?math=n_1 %2B 1"> and <img src="https://render.githubusercontent.com/render/math?math=n_2 %2B 1">, respectively, in **line 3**.
      - The extra position in each array will hold the sentinel.
   - The **for** loop of `lines 4-5` copies the subarray **A[p..q]** into **L[1..n1]**.
   - The **for loop** of lines `6-7` copy the subarray **A[q + 1..r]** into **R[1..n2]**.
   - **Lines 8-9** put the sentinels at the ends of the arrays ***L*** and ***R***.
   - **Lines 10-17**, illustrated in Figure 2.3, perform the **r - p + 1** basic steps by maintaining the following <u>loop invariant</u>:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eCa-UYVGkWVWmLVjmGuihrN76nS_fZlIxk5NRJH9ZUWJ-54N06AAyv3A70T9U1snCkREJqZwyEwl9zOnnYOCf_RolGRqG6Hmz43wKG6x3mDKUdVGpFHCjYW7_PgPwVQoKC7nBtHySMmRIaL13yDs-d=w942-h153-no?authuser=0)

> We must show that this loop invariant holds:
>    - Prior to the first iteration of the **for loop** of `line 12-17`.
>    - That each iteration of the loop maintains the invariant.
>    - That the invariant provides a useful property to show correctness when the loop terminates.

- **Initialization:** 
   - Prior to the first iteration of the loop, we have **k = p**, so that the subarray **A[p..k - 1]** is `empty`.
   - This `empty subarray` contains the **k - p = 0** smallest elements of ***L*** and ***R***, and since **`i = j = 1`**, both ***L[i]*** and ***R[j]*** are the smallest elements of their arrays that have not been copied back into ***A***.\
&nbsp;
- **Maintenance:** 
   - To see that each iteration maintains the loop invariant, let us first suppose that **L[i] <= R[j]**.
   - Then **L[i]** is the smallest element not yet copied back into *A*.
   - Because **A[p..k - 1]** contains the **k - p** smallest elements, after **line 14** copies **L[i]** into **A[k]**, the subarray **A[p..k]** will contain the **k - p + 1**smallest elements.
   - Incrementing ***k*** (in the for loop update) and i (in line 15) reestablishes the loop invariant for the next iteration.
   - If instead **L[i] > R[j]**, then **lines 16-17** perform the appropriate action to maintain the loop invariant.\
&nbsp;
- **Termination:** 
  - At termination, k = r + 1.
  - By the loop invariant, the subarray **A[p..k - 1]**, which is **A[p..r]**, contains the `k - p = r - p + 1` smallest elements of **L[1..n1 + 1]** and **R[1..n2 + 1]**, in sorted order.
  - The arrays ***L*** and ***R*** contain n1 + n2 + 2 = r - p + 3 elements.
  - All but the two largest have been copied back into ***A**, and these two largest elements are the two sentinels.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fR0FaYZ0Tfd4kaQCLKbxtguusBmDEZT738jWy6NBrC9uN23jZqbjuFurfuQ2gJP-LpE6bIiY3-Lz1ZG0x-iF4nT0xsgjDokG6RtnohA9mMpZJ4yI-DfYVxX4iZ_MEt4icV-qf6_5w5gghX-X9PNdhI=w621-h476-no?authuser=0)
***
	Running Time
- To see that **Merge** procedure runs in <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)"> time, where n = r - p + 1, observe that 
   - Each of the **lines 1-3** and **8-11** takes `constant time`.
   - The **for** loops of `lines 4-7` take  <img src="https://render.githubusercontent.com/render/math?math=n_1 %2B n_2 = \Theta(n)"> time, and there are *n* iterations of the **for loops** of `lines 12-17`, each of which takes `constant time.`
***
> We can now use the MERGE procedure as a subroutine in the merge sort algorithm.
> - The procedure **MERGE-SORT(A, p, r)** sorts the elements in the subarray **A[p..r]**.
> - If `p >= r`, the subarray has at most one element and is therefore already sorted.
> - Otherwise, the divide step simply computes an index ***q*** that partitions A[p..r] into two subarrays:
>     - A[p..q], containing <img src="https://render.githubusercontent.com/render/math?math=\lceil{n/2}\rceil"> elements.
>    - A[q+1..r]. containing <img src="https://render.githubusercontent.com/render/math?math=\lfloor{n/2}\rfloor"> elements.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dDt-vewOB6LJc5sRFASs0ZkdhiqLzD70UAMH88fXgmOOgiN-C6ee01AcId_EjH_ixEQST_cWTFIMAV4qKPlBW6plYmeQwtr7hZImEQgJd-N7njefhoNLleBttT3RwLFcjZDwdrEmfDAIHqGM12tw1u=w863-h246-no?authuser=0)
- To sort the entire sequence A = <A[1], A[2], ..., A[n]>, we make the initial call **MERGE-SORT(A, 1, A.length)**, where once again **`A.length = n`**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fRIoOuYWqkmla-mrjWMFv7mKrfk10gh5pL65O282LElC0FKmzDD3xrrQ-r14rjiFgv5ws75C5Uvg31kiv0oYoKCYiFJqXSDWb9ETfAw8wpzzLey-XixPu0Wy5_0PGi-KR7myvTWf-GZr_WOtOnI_Z7=w677-h443-no?authuser=0)
- Figure 2.4 illustrates the operation of the procedure **`bottom-up`** when ***n*** is a power of ***2***.
- The algorithm consists of merging pairs of 1-item sequence to form sorted sequences of length 2 --> merging pairs of sequences of length 2 to form sorted sequences of length 4, and so on --> until two sequences of length n/2 are merged to form the <u>final sorted sequence</u> of length **n**.

### 2.3.2 Analyzing divide-and-conquer algorithms
- When an algorithm contains a recursive call to itself, we can often describe its running time by a ***recurrence equation*** or ***recurrence***, which describes the <u>overall running time</u> on a problem of **`size n`** in terms of the <u>running time</u> on **`smaller inputs`**.

> We can then use `mathematical tools` to solve the recurrence and provide `bounds` on the **`performance`** of the **`algorithm`**.
- A recurrence for the running time of a divide-and-conquer algorithm falls out from the three steps of the basic paradigm.
- As before, we let ***T(n)*** be the running time on a problem of ***size n***.
  - If the problem size is `small enough`, say **`n <= c`** for some **`constant c`**, the straightforward solution takes constant time, which we write as <img src="https://render.githubusercontent.com/render/math?math=\Theta(1)">.\
  &nbsp;
  - Suppose that our division of the problem yields ***a subproblems***, each of which is ***1/b*** the size of the original.
  > For merge sort, both ***a*** and ***b*** are ***2***, but we shall see many divide-and-conquer algorithms in which <img src="https://render.githubusercontent.com/render/math?math=a \neq b">.
  - It takes time ***T(n/b)*** to solve one subproblem of size ***n/b***, and so it takes time ***aT(n/b)*** to solve `a` of them.
  - If we take:
     - ***D(n)*** time to divide the problem into subproblems.
     - ***C(n)*** time to combine the solutions to the subproblems into the solution to the original problem, we get the recurrence:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fAa99ugsu03OSS5AFOVRlUtMYplpPKb5bWD_mbklT628lfb_VpllhQvZCJhEY8QzBIKtvyyWu5BmQVCCKnhzz3H47BRig69kkIFSY_4oA3tWXCy_w0C47Ksk0bKZd4zrDa8ksoTdI-NzYLfbzTelW4=w801-h102-no?authuser=0)

### Analysis of Merge Sort
	Assumption
- Although the pseudocode for **MERGE-SORT** works ***correctly*** when the number of elements `is not even`, our <u>recurrence-based analysis</u> is <u>simplified</u> if we assume that the original problem size is a ***power of 2***.
- Each divide step then yields `two subsequences` of size exactly ***n/2***.
***
	Analysis
> We reason as follows to set up the recurrence for ***T(n),*** the **`worst-case running time`** of merge sort on ***n*** numbers.
>   - Merge sort on just one element takes constant time.
>   - When we have **n > 1** elements, we break down the running time as follows.
- **Divide**: the divide step just computes the `middle` of the `subarray`, which takes `constant time`.
   - Thus, <img src="https://render.githubusercontent.com/render/math?math=D(n) = \Theta(1)">.
- **Conquer:** we recursively solve two subproblems, each of size n/2, which contributes 2T(n/2) to the running time.
- **Combine:** we have already noted that the **MERGE** procedure on an *n*-element subarray takes time <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)">.
  - And so, <img src="https://render.githubusercontent.com/render/math?math=C(n) = \Theta(n)">.

> When we add the functions ***D(n)*** and ***C(n)*** for the merge sort analysis, we are adding a function that is <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)"> and a function that is <img src="https://render.githubusercontent.com/render/math?math=\Theta(1)">.
>   - This sum is a **linear** function of ***n***, that is, <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)">.
>   > Adding it to the 2T(n/2) term from the "conquer" step gives the recurrence for the worst-case running time ***T(n)*** of merge sort:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3etgxJorNO0Yd_SyjCBn7dY2VFFntVwFvZLG9HZwZeMHe7RFLxrXEEcdY1TMQX3OJj9Clkoo9Dk1GDCxS_xG-e2kfXqJMsBHlILNZSH7AZjkLciooRV0JQRixQLq6pMLND0JR2pIPA4B3TNIXev9hEE=w867-h96-no?authuser=0)
- In Chapter 4, we shall see the "master theorem", which we can use to show that ***T(n)*** is <img src="https://render.githubusercontent.com/render/math?math=\Theta(nlog(n))">.
- Because the logarithm function ***grows more slowly*** than any `linear function`, <u>for large enough inputs</u>, merge sort, with its <img src="https://render.githubusercontent.com/render/math?math=\Theta(nlog(n))"> running time, ***outperforms insertion sort***, whose running time is <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)">, in the worse case.

> We do not need the master theorem to intuitively understand why the solution to the recurrence (2.1) is ***T(n)*** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(nlog(n))">.
- Let us rewrite recurrence (2.1) as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fshzB4GCCcYxwonsS0kiniprzMS69si8LYespcty189XcAO_0K7B1PHqYXQRvLPTTsk3_a9fPaxPZQSJo3n6z9GxBzNv31OU4nDLWj79o7IFgwzXAFESOAx_MBSisJg0yttIBle7wAaZFSgbPasPii=w873-h95-no?authuser=0)\
where the constant **c** represents:
1. The time required to solve problems of size 1.
2. As well as the time per array element of the divide and combine steps.

> Note:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cI6e48cn8pXnTU3t3FjZFVB1YZ30i7gLQktaFnCDN1Db8KtHiB_vXoF5ySup1dyFAY0QPRWxrmSXJ9UU0OnoLZojGrDvfglc7gXw9PYmV1M1EdTx3j2BJTEj5nURqyAwHkC_pd4MKubH6U2j0Y3RnT=w884-h184-no?authuser=0)
- **Figure 2.5** shows how we can solve recurrence (2.2).
- For convenience, we assume that ***n*** is an `exact power of 2`.
- **`Part (a)`** of the figure shows ***T(n),*** which we expand in part (b) into an equivalent tree representing the recurrence.
- The ***cn*** term is the `root` (the cost incurred at the top level of recursion), and the two subtrees of the root are the two smaller recurrences ***T(n/2).***

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fgHLItXmnSQdbJU5S86X9KKx_0EIqENXqgCruSGuZV4zeSnyWXSIhw9KobnVzUk6lP8pG1JYe92ItpPsGPHDLyFARWHytgfAa6OABy8ociGbFchWGMFLn_xwgrHB1LSHlFRYXTaBE1HY9_WyWJ4Q1c=w420-h499-no?authuser=0)
- In general, the level ***i*** below the top has <img src="https://render.githubusercontent.com/render/math?math=2^i">, each contributing a cost of <img src="https://render.githubusercontent.com/render/math?math=c(n/2^i)">, so that the level ***i*** below the top has total cost <img src="https://render.githubusercontent.com/render/math?math=2^ic(n/2^i) = cn">.
- The bottom level has ***n*** nodes, each contributing a cost of ***c***, for a total cost of ***cn***.
***
	Conclusions
- **<u>The total number of levels:</u>** of the recursion tree in Figure 2.5 is log(n) + 1, where *n* is the `number of leaves`, corresponding to the `input size`.
- To compute the **`total cost represented by the recurrence`**, we simply add up the costs of all the levels.
   - The recursion tree has log(n) + 1 levels, each costing cn --> for a total cost of cn(log(n) + 1) = cnlog(n) + cn .
   - **Ignoring** the **`lower order term`** and the **`constant c`** gives the desired result of <img src="https://render.githubusercontent.com/render/math?math=\Theta(nlog(n))">.

