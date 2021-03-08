# Algorithms - Sorting in Linear Time
> We have now introduced several algorithms that can `sort` ***n numbers*** in <img src="https://render.githubusercontent.com/render/math?math=O(nlog(n))"> time.
> - **`Merge sort`** and **`heapsort`** achieve this `upper bound` in the `worst case`.
> - **`Quicksort`** achieves it on `average`.

> Moreover, for each of these algorithms, we can produce a sequence of ***n input numbers*** that causes the algorithm to run in <img src="https://render.githubusercontent.com/render/math?math=\Omega(nlog(n))"> time.
- These algorithms share an <u>interesting property</u>: *the sorted order they determine is based only on comparisons between the input elements*.
> We call such sorting algorithms ***comparison sorts***.
> - All the algorithms introduced thus far are comparison sorts.

## 8.1 Lower bounds for sorting
- In a comparison sort, we use only comparisons between elements to gain order information about an input sequence <img src="https://render.githubusercontent.com/render/math?math=<a_1, a_2, ..., a_n>">.
- That is, given two elements <img src="https://render.githubusercontent.com/render/math?math=a_i"> and <img src="https://render.githubusercontent.com/render/math?math=a_j">, we perform one of the tests <img src="https://render.githubusercontent.com/render/math?math=a_i < a_j, a_i <= a_j, a_i = a_j, a_i >= a_j, a_i > a_j"> to determine their **relative order**.

> We may not inspect the values of the elements or gain order information about them in any other way.
- **Assumption:** In this section, we assume without ***loss of generality*** that ***all*** input elements are ***`distinct.`***\
&nbsp;
- Given this assumption, comparisons of the form <img src="https://render.githubusercontent.com/render/math?math=a_i = a_j"> are useless, so we can assume that no comparisons of the form are made.
- We also note that the comparisons <img src="https://render.githubusercontent.com/render/math?math=a_i <= a_j, a_i >= a_j, a_i > a_j"> and <img src="https://render.githubusercontent.com/render/math?math=a_i < a_j"> are all <u>equivalent</u> in that they yield <u>identical information</u> about the **relative order** of <img src="https://render.githubusercontent.com/render/math?math=a_i"> and <img src="https://render.githubusercontent.com/render/math?math=a_j">.
> We therefore assume that all comparisons have the form <img src="https://render.githubusercontent.com/render/math?math=a_i <= a_j">.

### The decision-tree model
> We can view comparison sorts **`abstractly`** in terms of **`decision trees`**.
- A ***decision tree*** is a ***full binary tree*** that represents the comparisons between elements that are performed by a particular sorting algorithm on an input of a given size.

> **`Control`**, **`data movement`**, and **`all other aspects`** of the algorithm are ignored.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cGcFZof_HtM8E1_GpMFoDQBz2gZTl8HtgEyUv8VWhqIX8f06CFHLqqPsbDLL-uvZpXoq1qZJtHfgVsPALDWLfi40kF9UyIrT4SfpVcELcfw0ZSnpB10SloVT43RPU2kZ4c_FH1q0WQ-yFbtCmjTMhi=w934-h480-no?authuser=0)
- Figure 8.1 shows the decision tree corresponding to the **insertion sort algorithm** from Section 2.1 operating on an input sequence of three elements.\
&nbsp;
- In a decision tree, 
    - We annotate each <u>internal node</u> by ***i:j*** for some ***i*** and ***j*** in the range ***1 <= i, j <= n***, where ***n*** is <u>number of elements</u> in the input sequence.
    - We also annotate each <u>leaf</u> by a <u>permutation</u> <img src="https://render.githubusercontent.com/render/math?math=<\pi(1), \pi(2), ..., \pi(n)>">.

> **<u>The execution</u>** of the sorting algorithm corresponds to tracing a `simple path` from the root of the decision tree down to a leaf.
- Each internal node indicates a comparison <img src="https://render.githubusercontent.com/render/math?math=a_i <= a_j">.
   - **The left subtree** then dictates subsequent comparisons once we know that <img src="https://render.githubusercontent.com/render/math?math=a_i <= a_j">.
   - **The right subtree** dictates subsequent comparisons knowing that <img src="https://render.githubusercontent.com/render/math?math=a_i > a_j">.
- When we come to a leaf, the sorting algorithm has established the ordering <img src="https://render.githubusercontent.com/render/math?math=a_{\pi(a)} <= a_{\pi(2)} <= ... <= a_{\pi(n)}">.
   - Because any `correct sorting algorithm` must be able to produce each permutation of its input, each of the **n!** permutations on **n** elements must appear as one of the leaves of the decision tree for a `comparison sort to be correct`.
   - Furthermore, each of these leaves must be reachable from the root by a downward path corresponding to `an actual execution of the comparison sort`.

> We shall refer to such leaves as **"reachable"**.
>   - Thus, we shall consider only decision trees in which each permutation appears as a **reachable tree**.

### A lower bound for the worst case
- The `length` of the `longest simple path` from the `root` of a decision tree to any of its `reachable leaves` represents -->
   - The **worst-case number of comparisons** that the corresponding sorting algorithm performs.
   - Consequently, the **worst-case number of comparisons** for a given comparison sort algorithm equals the **`height`** of its **`decision tree`**.

> A **`lower bound`** on the heights of all decision trees in which each permutation appears as reachable leaf is therefore a **`lower bound`** on the **`running time`** of any comparison sort algorithm.

### *Theorem 8.1*
- Any comparison sort algorithm requires  <img src="https://render.githubusercontent.com/render/math?math=\Omega(nlog(n))"> comparisons in the worst case.

### *Proof*
- From the preceding discussion, it suffices to determine the **`height`** of a **`decision tree`** in which each permutation appears as a reachable leaf.

> Consider a **decision tree** of height ***h*** with ***l*** reachable leaves corresponding to a comparison sort on ***n*** elements.
> - Because each of the **n!** permutation of the input appears as some leaf, we have **n! <= l**.
> - Since a binary tree of height ***h*** has no more than ***2^h*** leaves, we have:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e4hiM-EKEgucWaIk5bUQxZ1jw5I5w_N6bKMtn9hEiaSOBR0PFbTbIdvnrioIQfJwVF8XorQkFOXt54jLjGaJhuiur7xcNVEdFZ033DmKi5TlxY2596WjLbKk7djTUlCIZnGCFPF3EkEMpFMIt_wCiC=w171-h60-no?authuser=0)\
which, by taking logarithms, implies


![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3czm6JzSN090P8HWvKr64IyZJWkvNb6G4UJYT6qOOsLm3aqX3Ec8tfNygkjxffbgvjeTEyZoS3acBBJ4EmGGiW8J5_8pDWcpPU9qq32Be0aaGWr1httIk-D1vCcggl6WTuNy8DN28FKjz1Dz1ZgqYTS=w881-h113-no?authuser=0)

### *Corollary 8.2*
- **Heapsort** and **mergesort** are ***asymptotically optimal comparison sorts***.

### *Proof*
- The O(nlog(n)) **`upper bounds`** on the **`running times`** for **heapsort** and **mergsort** match the <img src="https://render.githubusercontent.com/render/math?math=\Omega(nlog(n))"> **`worst-case lower bound`** from Theorem 8.1.


## 8.4 Bucket Sort
- ***Bucket sort*** assumes that the `input` is `drawn` from a <u>uniform distribution</u> and has an `average-case running time` of ***O(n).***
- Like counting sort, bucket sort is fast because it <u>assumes</u> something about the <u>input</u>.

> - Whereas **`counting sort`** assumes that the input consists of `integers` in a `small range`,
> - **`Bucket sort`** assumes that the input is generated by a `random process` that <u>distributes</u> elements <u>uniformly</u> and <u>independently</u>. 
- Bucket sort divides the interval [0, 1) into ***n equal-sized subintervals***, or ***buckets***, and then distributes the ***n*** input numbers into the buckets.  
   - Since the inputs are uniformly and independently distributed over [0, 1), we do not expect many numbers to fall into each bucket.\
&nbsp;
- <u>To produce the output</u>, we simply:
      1. Sort the numbers in each bucket.
      2. Go through the buckets in order, listing the elements in each.

> Our code for bucket sort assumes that the input is an **n-element array A** and that each element ***A[i]*** in the array satisfies ***0 <= A[i] < 1***.
> - The code requires an auxiliary array ***B[0..n - 1]*** of **`linked lists (buckets)`** and assumes that there is a mechanism for maintaining such lists.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dNPkQTnR6cl61V3LctgYoKOqpNUwd12w224B7WPxjeafNRGCb7F651zHsiLeJzizvaKFH1n3xRTXEU02915LOjiAJe4I9qKwydgpdv2rW5H_c_Y41xZZpuGYof8izAMdWXjQVin0Tgpt685Ngo3188=w640-h361-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e-Ik8gKs-YcvmevMpLQQX-f65RNv1MvVkFiPT7SDNJUJi_VsY6GlTWDlA36zbZLj0RNxDhMl3lC3JEyjSKJ8TASb_mq1GsGDfV0mPCsEvzv5eQesmnIaIqkT6YeUX-ZVonbX_GM4FxkIUy9MJSsYEF=w539-h214-no?authuser=0)
- Figure 8.4 shows the operation of Bucket Sort on an input array of **`10 numbers`**.
   - To see that this algorithm works, consider two elements ***A[i]*** and ***A[j].***
   - Assume without loss of generality that ***A[i] <= A[j].***
   - Since <img src="https://render.githubusercontent.com/render/math?math=\lfloor{nA[i]}\rfloor <= \lfloor{nA[j]}\rfloor">, either:
      - Element ***A[i]*** goes into the same bucket as ***A[j].***
      - Or it goes into a bucket with a lower index.
- If ***A[i]*** and ***A[j]*** go into the same bucket, then the **`for loop`** of lines 7-8 puts them into the proper order.

> Therefore, bucket sort works correctly.
- To analyze the running time, observe that all lines except line 8 take ***O(n)*** time in the <u>worst case</u>.
> We need to analyze the total time taken by the ***n*** calls to insertion sort in line 8.
- To analyze the cost of the calls to insertion sort, let <img src="https://render.githubusercontent.com/render/math?math=n_i"> be the random variable denoting the number of elements placed in bucket ***B[i].***
- Since insertion sort run in **`quadratic time`**, the running time of bucket sort is:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eN7Der-kyYKwlBlNSxG6QtENzWmrBW8qJ5MwVO6IvvduFhl-aXRFs0UpJxhgeBfaVoVXXSYI8fgZ6GrGB6z0jtnHCBfxjOdsh3i_YH1P_foTA1oO1petLv7hEiVwqLpqKyCfFSasgJmnNnNVaDZ2OD=w518-h92-no?authuser=0)
- We now analyze the **`average-case running time`** of bucket sort, by `computing the expected value of the running time`, where we take the `expectation` over the `input distribution`.
***
	Calculations
- Taking expectations of both sides and using linearity of expectation, we have:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eS3Z0yWweLwyq5kXpSyjFRKJxWdMO0oGJGUN3DcbT2dJXHwK8HEOR434I8Vv8m4rccnLw8BL22cCPnzBcMpzny1M7QjqDo4VOpzCKjsX95SdrUTgryvs1i8OoZxQz3PusD8xHzyAUE78ZO0ucL9dEM=w972-h258-no?authuser=0)

> We claim that:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3deSNc6GKfR94xLN9o4mCiw9Zi5ug5fivoIBazwkjVFBAHbluO4m6JUm3ZRRcuvJfJ0iweKaBRgIBt4tN0Y4063BmEtEnRyvD6u_U6w6FXgfQJID0jB2CUstjLqtLQFKtLhaMM5htphq3mNyKm6ODtq=w922-h60-no?authuser=0)\
for i = 0, 1, ..., n - 1.
- It is no surprise that each bucket *i* has the value of <img src="https://render.githubusercontent.com/render/math?math=E[n_i^2]"> since each value in the input array ***A*** is ***equally likely*** to fall in any bucket.
- To prove equation (8.2), we define **`indicator random variables`**:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eS1BsQvhTfOol6WdQuTZil8Bc96xJcDZE-9x6lWyKpzycacCnBQiZWHFK_T2dKJ77FTUPjcxw59Q13CCZrD8APbrtsJlRf_eYgel2MnJpvHbFknL5IbwFrgrF0bp-rpclYDu00rIv3zLVkMdzfgEgK=w382-h53-no?authuser=0)\
for i = 0, 1, ..., n - 1 and j = 1, 2, ..., n.  
- Thus, 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ch0oSvgOSYy60eTveTR5axg5tQbl8XG5M5Si2qhbno45pWZUIhCvT0yYHfPlcI0j7ruIr9yF1hp-xBqD6VNoE6Rd0EEfin8kGRMhMJcNS-XXwrZcgH09s5d_jUKcvMXj2EO4VoiwgiAIz-LCY8DpyR=w229-h102-no?authuser=0)
- To compute <img src="https://render.githubusercontent.com/render/math?math=E[n_i^2]">, we expand the square and regroup terms:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cIDjrsR1gEm7yyhjpnJ14or1JEJ8AJYPseLDkFGkAVCU04dfOBtiTEDoE4uuJ7QBR02tNCXux5dFMisH8xNe6z0jhRpfb9G2SymqAUJbX1ZO_Pnx84-j8YrMrCKJLWN9f5SuDX-vUKgn2zpoxIRjsQ=w957-h408-no?authuser=0)\
where the last line follows by linearity of expectation.

> We evaluate the two summations ***separately***.
- Indicator random variable <img src="https://render.githubusercontent.com/render/math?math=X_{ij}"> is:
  - **1** with probability **1/n**.
  - **0** otherwise.
- And therefore:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f8bvRPMq8XFtY7eOBOZUN61HeHKhZRRT2AVxBgQ4-t0T_i5Nt2hlmoOYq4oL0EDw8I-b5WtWmiGNR5Zv4l570FePoFmvQlqQztKKRAD9NbYl_RaDV2swLP2Ix4eeBsrUUg8wBJDtZ5aDZKtW3BfOXJ=w732-h146-no?authuser=0)
- When <img src="https://render.githubusercontent.com/render/math?math=k \neq j">, the variables <img src="https://render.githubusercontent.com/render/math?math=X_{ij}"> and <img src="https://render.githubusercontent.com/render/math?math=X_{ik}"> are ***independent***, and hence:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dSXZGfgawsVPfPuO8kIDc5AnsxqCjd7S-lMtt5dbVuL_H9jq1ED2XhVLG1lpn6cPch3dpF0Wkn3tjw5QtTnfd-q40ibECsQjP9FkTJ5Jus7fRsTl3YU8bfPuOgJBxpLjpYJnkV4Y8PmUor-CEPoUrn=w809-h177-no?authuser=0)
- Substituting these two expected values in equation (8.3), we obtain:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cQTYfkVxOrQtmZusKsSxEirbQlZHazRqSZxtxI7Mhw80H5jj9XjSRM4O67PhFmp6aOY2I_kCSTMzpY0oIBLeQCs44wB3WVnbn8KvWeMvMvx7KkCmvn9Rz52GfdKVqJHgeMHClj4qwu7Jw-XV8Sewqd=w945-h375-no?authuser=0)
***
	Conclusion
- Using this expected value in equation (8.1), we **conclude** that the average-case running time for bucket sort is:
    - <img src="https://render.githubusercontent.com/render/math?math=\Theta(n) + nO(2 - 1/n) = \Theta(n)">.

> Even if the input is not drawn from a **`uniform distribution`**, bucket sort may still run in **`linear time`**.

> As long as the input has the property that the `sum` of the `squares` of the `bucket sizes` is `linear` in the **`total number of elements`**.
> - Equation (8.1) tells us that bucket sort will run in **linear time**.
