# Algorithms - Quick Sort
> The quick-sort algorithm sorts a sequence ***S*** using a <u>simple divide-and-conquer approach</u>.
>   - Whereby we divide ***S*** into **`subsequences`**.
>   - Recur to sort each subsequence.
>   - And then combine the sorted subsequences by a simple concatenation.
- In particular, the quick-sort algorithm consists of the following three steps:
1. ***Divide*** -->
   - If ***S*** has at least two elements (nothing needs to be done if ***S*** has `zero` or `one element`) --> <u>select a specific element x from S, which is called the pivot</u>.
   > As in common practice, choose the pivot ***x*** to be the **`last element`** in ***S***.
   - Remove all the elements from ***S*** and put them into three sequences:
      - ***L*** --> storing the elements in ***S*** less than ***x***.
      - ***E*** --> storing the elements in ***S*** equal to ***x***.
      - ***G*** --> storing the elements in ***S*** greater than ***x***.

> If the elements of *S* are all distinct, *E* holds just one element - the pivot.
2. ***Recur:*** Recursively sort sequence ***L*** and ***G***.
3. ***Conquer:*** Put the elements back into ***S*** in order by first inserting the elements of ***L***, then those of ***E***, and finally those of ***G***.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dSKxsjfbcnQRJfyWZq9eM-04b6ioAwRAcxBCYk5jRWuTfrAQUgQ2aSd2j78z26tfv48eFx7DHRS-fN0WnXk-fi13s9bvPicsjxe_LEs2rgjr-zJWqqOL8dkVhEPBgU2Mtpr6QjpSgreCMaD67UkbHj=w763-h504-no?authuser=0)
***
- Like **merge-sort**, we can visualize quick-sort using a **`binary recursion tree`**, called the ***quick-sort tree***.
- Figure 8.7 visualizes the quick-sort algorithm, showing <u>example input and output sequences</u> for each node of the quick-sort tree.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eyWL2ldqNxItS20YfodzBkU0uKQBFZnfgjj6jkk17aTnW_32BtIAhFcoug6ufwJPR4W0ZmbJf4efbSR4HdhjjgC8k-1l7S1TUz_s34OxRS9rlT84p1MVLAzObuSgB3hsQsYyTOqfAYJ7pYdSJzHQDz=w510-h439-no?authuser=0)
- Unlike ***merge-sort***, however, the ***height*** of the quick-sort associated with an  execution of quick-sort is ***linear*** in ***worst case***.

> This happens, for example, if the sequence consists of <u>n distinct elements</u> and <u>is already sorted</u>.
> > Indeed, in this case, the standard choice of the pivot as the ***largest element*** yields:
>    - A subsequence ***L*** of size ***n - 1***.
>    - While subsequence ***E*** has size ***1***.
>    - And subsequence ***G*** has size ***0***.
- Hence, the ***height*** of the quick-sort tree is ***n - 1*** in the ***worst case***.

## Running time of Quick-Sort
> We can analyze the running time of quick-sort with the same technique used for **merge-sort** in Section 8.1.1.
- Namely, we identify the **time spent at each node** of the **quick-sort tree T**.
- And we **`sum up`** the **`running times`** for all the nodes.

> The `divide step` and the `conquer step` of quick-sort are easy to implement in ***`linear time`***
- Thus, the time spent at a ***node v*** of ***T*** is ***proportional*** to the ***input size s(v) of v***.
   - Defined as the size of the sequence handled by the invocation of quick-sort associated with ***node v***.
   - Since subsequence ***E*** has at least one element (the pivot), the sum of the input size of the children of ***v*** is ***at most s(v) - 1***.
***
	Analysis
- Given a quick-sort tree ***T***, let <img src="https://render.githubusercontent.com/render/math?math=s_i"> denote the <u>sum</u> of the <u>input sizes</u> of the nodes at depth *i* in *T*.
- Clearly, <img src="https://render.githubusercontent.com/render/math?math=s_0 = n">, since the `root` *r* of *T* is associated with the `entire sequence`.
- Also, <img src="https://render.githubusercontent.com/render/math?math=s_1 <= n - 1">, since the pivot is not propagated to the children of ***r***.

> Consider next <img src="https://render.githubusercontent.com/render/math?math=s_2">.
- **Case 1:** If both children of ***r*** have `nonzero input size`, then <img src="https://render.githubusercontent.com/render/math?math=s_2 = n - 3">.
- **Case 2:** Otherwise (one child of the root has zero size, the other has size **n - 1**), <img src="https://render.githubusercontent.com/render/math?math=s_2 = n - 2">.
- Thus, <img src="https://render.githubusercontent.com/render/math?math=s_2 <= n - 2">.

> Continuing this line of reasoning, we obtain that <img src="https://render.githubusercontent.com/render/math?math=s_i <= n - i">.

> As observed in Section 8.2, the height of ***T*** is ***n - 1*** in the `worst case`.
- Thus, the worst-case running time of quick-sort is:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ek0YTYLR4yNscdF6_Cns5zb2Nq8JvAe84LyRwK5KXdE0WCRKjpm7siLYpbhqYDweRTgOOndDGwg0mBC1ar78aRO_bAH5_IWFaO-Jpy1qYfY8YdgzaB3h5aibRvMi6tJ6CQaaWLMPHlqR4OluyIhlpt=w991-h106-no?authuser=0)

> By Theorem 1.13, <img src="https://render.githubusercontent.com/render/math?math=\sum_{i = 1}^{n}i"> is <img src="https://render.githubusercontent.com/render/math?math=O(n^2)">.
- Thus, quick-sort runs in <img src="https://render.githubusercontent.com/render/math?math=O(n^2)"> worst-case time.

> Given its name, we would expect quick-sort to run quickly.
- However, the above quadratic bound indicates that quick-sort is <u>slow</u> in the <u>worst case</u>.
   - ***Paradoxically***, this worst-case behavior occurs for problem instances when sorting should be easy - if the sequence is already sorted.
***
	Best case
- Still, note that the **best case** for quick-sort on a sequence of **`distinct elements`** occurs when subsequences ***L*** and ***G*** happen to have roughly the same size.

> Indeed, in this case we (1) **`save one pivot at each internal node`** and make (2) **`two equal-sized calls for its children`**.
- Thus, we save 1 pivot at the root, 2 at level 1, <img src="https://render.githubusercontent.com/render/math?math=2^2"> at level 2, and so on.
- That is, in the best case, we have:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e1-VRfcQtDX7dBDUgqHNok9tvNSIW7AQUWaw1hRcc4R7rEa5WjgU02Hcej7UQwhQRLN4XTqiaQlitklV476ck-3hNqcdizqoaVX1_Z9iJul66cBHKwPEdzLz6xcsOnn5q8MA12-bue1ifwv8CVOvkD=w1006-h198-no?authuser=0)
- Thus, in the best case, ***T*** has height O(log(n)) and quick sort runs in O(nlog(n)) time.

### 8.2.1 Randomized Quick Sort
- One common method for analyzing quick-sort is to assume that the pivot will always divide the ***sequence almost equally***.

> We feel such an assumption would presuppose <u>knowledge</u> about the <u>input distribution</u> that is typically not available, however.
- For example, we would have to assume that we will **`rarely`** be given **`"almost" sorted sequences to sort`**, which are actually common in many applications.

> Since the <u>goal</u> of the <u>partition step</u> of the quick-sort method is to ***divide the sequence S*** almost equally: `let us pick a new rule to pick the pivot`.
> > Choose a ***random element*** of the input sequence.

- As we show next, the resulting algorithm, called ***randomized quick-sort***, has an expected running time of O(nlog(n)) given a sequence with *n* elements.

#### Theorem 8.4:
- *The expected running time of randomized quick-sort on a sequence of size n is O(nlog(n))*.

#### Proof
> We make use of the simple fact from probability theory:
- *The expected number of times that a fair coin must be flipped until it shows "heads" k times is 2k*.
> Consider now a `particular recursive invocation` of randomized quick-sort, and let ***m*** denote the ***size*** of the ***input sequence*** for this invocation.

> Say that this `invocation` is `"good"` if the pivot chosen creates subsequences ***L*** and ***G*** that have sizes <u>at least</u> **`m/4`** and <u>at most</u> **`3m/4`** each.
- Since the pivot is chosen ***uniformly*** at ***random*** and there are ***m/2 pivots*** for which this invocation is good, the probability than an invocation is good is ***1/2*** (the same as the probability a coin comes up heads).
***
- If a node *v* of a quick-sort tree *T*, as shown in Figure 8.8, is associated with **"good" recursive call"**, then the input sizes of the children of ***v*** are each <u>at most</u> ***3s(v)/4***.
- If we take any path in ***T*** from the root to an external node, 
   - Then the `length` of this `path` is <u>at most</u> the number of invocations that have to be made (at each node on this path) until achieving <img src="https://render.githubusercontent.com/render/math?math=log_{4/3}(n)"> good invocations.
> Applying the **`probabilistic fact reviewed above`**, the expected number of invocations we must make until this occurs is <img src="https://render.githubusercontent.com/render/math?math=2log_{4/3}(n)">.

> If a path terminates before this level, that is all the better.
- Thus, the **expected length** of **any path** from the <u>root</u> to an <u>external node</u> in ***T*** is O(log(n)).
   - Recalling that the time time spent at each level of *T* is O(n), the expected running time of randomized quick-sort is O(nlog(n)).

> We note that the expectation in the running time is taken over all the possible choices the algorithm takes.
> - And is ***independent*** of ***any assumptions*** about the ***distribution of input sequences*** the algorithm is likely to encounter.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cw6vcyYHkvE4jfyIQZ4mTcNUprZI09LfmmA5E9MWYznYUewl8_HYIBzkXmPbxDvL0grQPWs5T7v7wHM40qvjtIkidLHjj5Q3Mo_dprhaI_dS2RwnI5UekEXr8r5xTq5hY9fLiD6ks8KcipWP6zdFvF=w823-h397-no?authuser=0)