# Algorithms - Divide and Conquer
> Recall that in divide-and-conquer, we solve a problem ***recursively***, applying three steps at ***each level*** of the recursion.
1. **Divide** --> the problem into a `number of subproblems` that are `smaller instances` of the <u>same problem</u>.
2. **Conquer** --> the subproblems by solving them **`recursively`**. 
    - If the subproblems sizes are **`small enough`**, however, just solve the subproblems in a **`straightforward manner`**.
3. **Combine** --> the solutions to the subproblems into the solution for the original problem.

> 1. When the subproblems are <u>large enough</u> to solve recursively, we call that the ***recursive case***.

> 2. Once the subproblems become <u>small enough</u> that we no longer recurse, we say that the **`recursion "bottoms out"`** and that we have gotten down to the ***base case***.

> **<u>Note:</u>** Sometimes, in addition to subproblems that are smaller instances of the same problem, we have to solve subproblems that are <u>not quite the same</u> as the original problem.
> > We consider solving such subpoblems as part of the **combine step**.

***
	4.1 The maximum-subarray problem
#### *Story*
- Suppose that you have been offered the opportunity to invest in the **Volatile Chemical Corporation**.
> Like the chemicals the company produces, the **`stock price`** of the Volatile Chemical Corporation is rather **`volatile`**.
- **Restriction:** You are allowed to buy `one unit of stock only one time` and then sell it at a later date, buying and selling `after the close of trading for the day`.
- **Permission:** to compensate for this restriction, you are allowed to learn what the `price of the stock` will be in the `future`.
- **Goal:** is to maximize your **`profit`**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dkvrqCVwTcjPx3afsMq8iSFw7Hp2B9-NuWA_YnJM3-y7EvSL-wywVVw3MLkNfkXuLDdm-XSyY3vzE7atLxHgETZgRSl6kbdHYiKyRNZpLnKcahi5oJi-uFvaoL7ghl_f25XIc3cPwxqFZ9OFEDLlPF=w634-h385-no?authuser=0)
- **Assumption:** Of course, you would want to "buy low, sell high":
   - Buy at the lowest possible price.
   - Later on, sell at the highest possible price.
   - To maximize your profit.
- **Problem:** you might not be able to buy at the lowest price and then sell at the highest <u>within a given period</u>.
    - In Figure 4.1, the `lowest price` occurs ***after day 7***.
    - Which occurs after the `highest price`, ***after day 1***.\
&nbsp;
- **Potential Solution:**
> You might think that you can ***`always`*** maximize profit by either:
> 1. Buying at the lowest price.
> 2. Selling at the highest price.

> If this strategy always worked, then it would be easy to determine how to maximize profit -->
> 1. Find the highest and lowest prices.
> 2. Work left from the highest price to find the `lowest prior price`.
> 3. Work right from the lowest price to find the `highest later price`.
> - Take the pair with the greater difference.
- **Counterexample:** Figure 4.2 shows a simple counterexample demonstrating that the maximum profit sometimes comes neither by buying at the lowest price nor by selling at the highest price.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c4zCztZmHF0e3s7MuCpXKkhuc9n56LN60RceGsAOVnP_rwyw3SyZSkVPA8FkHnvzE7BhWkx6ApTq_0CzgxregVDmVDu0dz02hISybK-4j2f0NQStefwNcZ-ISUfE1FJNTfVnEZ_hcHT3x9qPG8aLqP=w1005-h476-no?authuser=0)

#### 1. A brute-force solution
- Just try **`every possible pair of buy and sell dates`** in which the `buy date precedes the sell date`.
- A period of ***n*** days has  <img src="https://render.githubusercontent.com/render/math?math={n \choose 2}"> such pairs of dates.
- Since <img src="https://render.githubusercontent.com/render/math?math={n \choose 2}"> is <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)">, and the best we can hope for is to evaluate each pair of dates in `constant time`, this approach would take <img src="https://render.githubusercontent.com/render/math?math=\Omega(n^2)"> time.

#### 2. A transformation
> In order to design an algorithm with an <img src="https://render.githubusercontent.com/render/math?math=o(n^2)"> time, we'll look at the input at a slightly different way.

- We want to find a **`sequence of days`** over which the **`net change`** from the `first day` to the `last day` is **maximum**.
- Instead of looking at the <u>daily prices</u>, let use instead consider the <u>daily change in price</u>, where the change on day *i* is the difference between the prices after day *i* -1 and after day *i*.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d-8Cx8vmQZbb33IihdqPy19jppphO58Zy1Le8tnQmBv0asBp0IeWbginCsOuFRDTgerLgH3XW8QbudkwtzqePVWdOsEU1HTnvqfkJ-WsVHYU0EPARgdCUAS8fWec73zakJ2JCMP0HwqGQxALiN4H2Z=w1006-h245-no?authuser=0)
- We now want to find the **nonempty, contiguous subarray of A** whose values have the **largest sum**.
   - We call this contiguous subarray the ***maximum subarray***.

> For example, in the array of Figure 4.3, the maximum subarray of A[1..16] is A[8..11], with the sum 43.
> > Thus, you would want to:
>    -  Buy the stock just before day 8 (that is, after day 7) .
>    - Sell it after day 11.
>    - Earning a profit share of $43 per share.
- **Assumption about time:** this transformation does not help.
- We still need to check <img src="https://render.githubusercontent.com/render/math?math={{n - 1} \choose 2}"> = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)"> subarrays for a period of ***n*** days.

> Exercise 4.1-2 asks you to show that although ***computing*** the ***cost of one subarray*** might take time ***proportional*** to the ***length of the subarray***,
>   - We can organize the computation so that each subarray sum takes ***O(1) time***, given the values of previously computed subarray sums, so that the brute force solution takes <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)"> time.
- **<u>Note 1:</u>** we usually speak of a "a" maximum subarray rather than the maximum subarray, since there could be `more than one subarray that achieves the maximum sum`.
- **<u>Note 2:</u>** the maximum-subarray problem is interesting only when the array contains `some negative numbers`.
   - If `all` the array entries were `nonnegative`, then the maximum-subarray problem would present `no challenge`, since the `entire array` would give the `greatest sum`.

#### 3. A solution using divide-and-conquer
> Suppose we want to find a maximum subarray of the subarray A[low..high].
- Divide and conquer suggests that we ***divide the subarray*** into ***two subarrays*** of as `equal size as possible.`
   - That is, we find the **midpoint**, say **mid**, of the subarray.
   - Consider the subarrays A[low..mid] and A[mid+1..high].

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fOeTaES0Y8jG2NrF4dbwQc-plNPsdrbwPA5J_ZevngGKMDp9p42fzIhdA7jheN5nBtMwphXB2EF9q4ftMMLrpSJGZNtQupL2-PVxrzuNJkz4t8oHnmd3b8ts5ep7Nvz_lcvfgj_FNuEUmhfFjcdQow=w1004-h345-no?authuser=0)
- As figure 4.4(a) shows, any continuous subarray A[i..j] of A[low..high] must lie in exactly one of the following places:
   - Entirely in the subarray A[low..mid], so that low <= i <= j <= mid.
   - Entirely in the subarray A[mid+1..high], so that mid < i <= j <= high.
   - Crossing the midpoint, so that low <= i <= mid < j <= high.
- Therefore, a maximum subarray of A[low..high] must lie in exactly one of these places.
> In fact, a maximum subarray of A[low..high] must have the ***greatest sum*** over all subarrays:
>   - Entirely in A[low..mid].
>   - Entirely in A[mid+1..high].
>   - Crossing the midpoints.
- We can find maximum subarrays of A[low..mid] and A[mid+1..high] ***recursively***, because these two subproblems are smaller instances of the problem of finding a maximum subarray.
- Thus, all that is left to do is:
    1. Find a maximum subarray that crosses the midpoint.
    2. Take a subarray with the largest sum of the three.

> We can easily find a maximum subarray <u>crossing the midpoint</u> in **time linear** in the **size of the subarray** A[low..high].
> - This problem is ***not*** a smaller instance of our original problem, because it has the added restriction that the subarray it chooses must cross the midpoint.
> - As Figure 4.4(b) shows, any subarray crossing the midpoint is itself ***`made of two subarrays`*** --> A[i..mid] and A[mid+1..j], where low <= i <= mid and mid < j <= high.
> - Therefore, we just need to find the maximum subarrays of the form A[i..mid] and A[mid+1..j] and then combine them.

##### 3.1 Algorithm for computing maximum-crossing subarray
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cY0LnQmzOX7z0hI3bNLZTWfvtMz5eozNXY-0dC7OVtLBvUD5SlY_H7GOfjbojrQZNX23A4po7F2AVQCvMFpIUpANFC6yL5GeIg7ExpVvLf2K8zjth6i2Hm8mhrDSMwDxt5UPzcn3IR23NWhvT1Lyqb=w614-h454-no?authuser=0)
- **Input** -->
  - Array *A*.
  - Indices *low*, *mid*, *high*.
- **Returns** -->
   - A tuple containing the indices demarcating a maximum subarray that crosses the midpoint.
   - The sum of the values in a maximum subarray.

##### 3.2 How the maximum-crossing algorithm works
- **Lines 1-7** -->
   - Find a maximum subarray of the left half, A[low..mid].
   - Since this subarray must contain A[mid], the **`for`** loop of **lines 3-7** starts the index *i* at *mid* and works down to *low*, so that every subarray it considers is of the form A[i..mid].
   - **Lines 1-2** initialize the variables `left-sum`, which holds the `greatest sum found so far`, and `sum`, holding the `sum of the entries in A[i..mid]`.
   - Whenever we find, in **line 5**, a subarray A[i..mid] with a sum of values greater than left-sum, we:
      1. Update left-sum to this subarray's sum in **line 6**.
      2. Update the variable max-left to record this index *i* in **line 7**.\
 &nbsp;
 - **Lines 8-14** work analogously for the right half, A[mid+1..j].
   - The **`for loop`** of **lines 10-14** starts the index *j* at *mid+1* and works up to *high*, so that every subarray it considers is of the form A[mid+1..j].
- Finally, **line 15**:
    1. Returns the indices *max-left* and *max-right* that demarcate a maximum subarray crossing the midpoint.
    2. Along with the sum **`leftsum + rightsum`** of the values in the subarray A[maxleft..maxright].

##### 3.3 Time analysis of maximum-crossing algorithm
- If the subarray A[low..high] contains ***n*** entries.
   - So that n = high - low + 1.
   - We claim that the call FIND-MAX-CROSSING-SUBARRAY(A, low, mid, high) takes <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)"> time.
- Since each iteration of the two **`for`** loops takes <img src="https://render.githubusercontent.com/render/math?math=\Theta(1)"> time, we just need to count ***how many iterations there are altogether***.
   - The **`for`** loop of **lines 3-7** makes (mid-low+1) iterations.
   - The **`for`** loop of **lines 10-14** makes (high-mid) iterations.
   - So the total number of iterations is:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eS_WouJ49qGI1299zAKfJD7PUbw2dC9kn5hHnNxc768LCM9RtuceQL8-oIYGUVcfESDFCnRA0jvJj7ec2siAPSstKe0rzZe-RBpsKuEcVxml9ub6FIx7ZByEUwPx_8vhCbtnZBQDdn6p-HP43EqkeH=w1006-h90-no?authuser=0)

##### 3.4 Algorithm for computing maximum subarray
> With a linear-time FIND-MAX-CROSSING-SUBARRAY procedure in hand, we can write **pseudocode** for a divide-and-conquer algorithm to solve the maximum-subarray problem:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dCYRc-QqSVMgXnn8HBpU2cU9CGxXnaEb0D8R1Y8bMdnL8cvD7y08GY7mjHCq7HkaXCcuYkYR5UR6DyQ_8MQdNtHHjabBLTzMOEPX_IbTz9ccKKoqbfz_ZuF2vdo-51SEJly4N3lzSYQj37iNpA8nNx=w851-h487-no?authuser=0)

##### 3.5 How the maximum-subarray works
- Similar to **FIND-MAX-CROSSING-SUBARRAY**, the recursive procedure **FIND-MAXIMUM-SUBARRAY** returns:
   1. A tuple containing the indices that demarcate a maximum subarray.
   2. The sum of the values in a maximum subarray.
***
	Dividing
- **Line 1** tests for the **`base case`**, where the `subarray` has just `one element`.
   - A subarray with just one element has only one subarray-itself-and so **line 2** returns a:
       - (1) Tuple with starting index and ending indices of just the one element.
       - (2) Along with its value.
- **Lines 3-11** handles the **`recursive case`**.
   - **Line 3** does the divide part, computing the index ***mid*** of the midpoint.

> Let's refer to the subarray A[low..mid] as the ***left subarray*** and to A[mid+1..high] as the ***right subarray***.

> Because we know that the subarray A[low..high] contains <u>at least two elements</u>, each of the left and right subarrays must have at least one element.
***
	Conquering
- **Lines 4** and **Line 5** conquers by recursively finding maximum subarrays within the left and right subarrays, respectively.
***
	Combining
- **Lines 6-11** form the combine part
- **Line 6** finds a maximum subarray that crosses the midpoint.
  - `Recall that because line 6 solves a subproblem that is not a smaller instance of the original problem, we consider it to be in the combine part`.\
&nbsp;
- **Line 7** tests whether the <u>left subarray</u> contains a subarray with the maximum sum.
   - **Line 8** returns that maximum subarray.
- **Line 9** tests whether the <u>right subarray</u> contains a subarray with the maximum sum.
   - **Line 10** returns that maximum subarray.
- If neither the left nor the right subarrays contain a subarray achieving the maximum sum, then a maximum subarray must cross the midpoint, and **line 11** returns it.

# Algorithms - Computational Geometry
## 33.4 Finding the closest pair of points
> We now consider the problem of finding the closest pair of points in a `set Q of n >= 2 points`.
- **Closest** refers to the usual **`euclidean distance`**:  
   - The distance between points <img src="https://render.githubusercontent.com/render/math?math=p_1 = (x_1, y_1)"> and <img src="https://render.githubusercontent.com/render/math?math=p_2 = (x_2, y_2)"> is <img src="https://render.githubusercontent.com/render/math?math=\sqrt{(x_1 - x_2)^2 \plus (y_1 - y_2)^2}">.
- **<u>Note 1:</u>** two points in set *Q* may be `coincident`, in which case the `distance between them` is ***zero***.
- **<u>Note 2:</u>** This problem has applications in, for example, `traffic control systems`.
   - A system for controlling air or sea traffic might need to identify the two closest vehicles in order to `detect potential collisions` between them. 
***
	A brute force closest-pair algorithm
- Such algorithm looks at all the <img src="https://render.githubusercontent.com/render/math?math={n \choose 2}"> = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)"> pairs of points.
***
	The divide-and-conquer algorithm
- Each recursive invocation of the algorithm takes as input a **subset** <img src="https://render.githubusercontent.com/render/math?math=P \subseteq Q"> and arrays ***X*** and ***Y***, each of which contains all the points of the input subset ***P***.
    1. The points in array *X* are sorted so that their ***`x-coordinates`*** are ***`monotonically increasing.`*** 
    2. The points in array *Y* are sorted so that their ***`y-coordinates`*** are ***`monotonically increasing.`***
***
- **Base case:**
   - A given recursive invocation with inputs ***P***, ***X***, ***Y*** first checks whether <img src="https://render.githubusercontent.com/render/math?math=|P| <=3">.
   - If so, the invocation, simply performs the brute-method described above: try all <img src="https://render.githubusercontent.com/render/math?math={{|P|} \choose 2}"> pairs of points and return the closest pair.
- **Recursive case:**
   - If |P| > 3, the recursive invocation carries out the divide-and-conquer paradigm as follows:
***
	Dividing
- Find a **`vertical line l`** that bisects the point set *P* into **`two sets`**: <img src="https://render.githubusercontent.com/render/math?math=P_L"> and <img src="https://render.githubusercontent.com/render/math?math=P_R">, such that:
   1. <img src="https://render.githubusercontent.com/render/math?math=|P_L|=\lceil{|P|/2}\rceil">.
   2. <img src="https://render.githubusercontent.com/render/math?math=|P_R|=\lfloor{|P|/2}\rfloor">.
   3. All points in <img src="https://render.githubusercontent.com/render/math?math=P_L"> are on or to the left of line *l*.
   4. All points in <img src="https://render.githubusercontent.com/render/math?math=P_R"> are on or to the right of line *l*.\
   &nbsp;
   5. Divide the array *X* into arrays <img src="https://render.githubusercontent.com/render/math?math=X_L"> and <img src="https://render.githubusercontent.com/render/math?math=X_R">, which contain the points of <img src="https://render.githubusercontent.com/render/math?math=P_L"> and <img src="https://render.githubusercontent.com/render/math?math=P_R"> respectively sorted by monotonically increasing *x*-coordinate.
   6. Similarly, divide the array *Y* into arrays <img src="https://render.githubusercontent.com/render/math?math=Y_L"> and <img src="https://render.githubusercontent.com/render/math?math=Y_R">, which contain the points of <img src="https://render.githubusercontent.com/render/math?math=P_L"> and <img src="https://render.githubusercontent.com/render/math?math=P_R"> sorted by monotonically increasing *y*-coordinate.
***
	Conquering
- Having divided *P* into <img src="https://render.githubusercontent.com/render/math?math=P_L"> and <img src="https://render.githubusercontent.com/render/math?math=P_R">, make <u>two recursive calls</u> .
   - One to find the closest pair of points in <img src="https://render.githubusercontent.com/render/math?math=P_L">.
   - The other to find the closest pair of points in <img src="https://render.githubusercontent.com/render/math?math=P_R">.\
   &nbsp;
   - **The inputs** to the `first call` are the subset <img src="https://render.githubusercontent.com/render/math?math=P_L"> and arrays <img src="https://render.githubusercontent.com/render/math?math=X_L"> and <img src="https://render.githubusercontent.com/render/math?math=Y-L">.
   - **The inputs** to the `second call` are the subset <img src="https://render.githubusercontent.com/render/math?math=P_R"> and the arrays <img src="https://render.githubusercontent.com/render/math?math=X_R"> and <img src="https://render.githubusercontent.com/render/math?math=Y_R">.\
   &nbsp;
   - Let the closest-pair distances returned for <img src="https://render.githubusercontent.com/render/math?math=P_L"> and <img src="https://render.githubusercontent.com/render/math?math=P_R"> be <img src="https://render.githubusercontent.com/render/math?math=\delta_L"> and <img src="https://render.githubusercontent.com/render/math?math=\delta_R">, respectively.
   - And let <img src="https://render.githubusercontent.com/render/math?math=\delta=min(\delta_L, \delta_R)">.
***
	Combining
- The closest pair is either:
    - The pair with distance <img src="https://render.githubusercontent.com/render/math?math=\delta"> found by one of the recursive calls.
    - A pair of points with one point in <img src="https://render.githubusercontent.com/render/math?math=P_L"> and the other point in <img src="https://render.githubusercontent.com/render/math?math=P_R">, and whose distance is less than <img src="https://render.githubusercontent.com/render/math?math=\delta">.\
    &nbsp;
    - Observe that if a pair of points has distance less than <img src="https://render.githubusercontent.com/render/math?math=\delta">, both points of the pair must be within <img src="https://render.githubusercontent.com/render/math?math=\delta"> units of line *l*.
      - Thus, as **Figure 33.11(a)** show, they both must reside in the 2<img src="https://render.githubusercontent.com/render/math?math=\delta">-wide vertical strip centered at line *l*.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dp1G4vKjB4114TEI1SuF9FX11HJTy1POBOwx8UAc7nkK9oH89AqbmWQgSDz1lqeenTK7cCuKT4v-6_FRAPMVoA0dtg5rRQwGNgbz7Ix-euIxk4WlPdcr2s1fcI1IMpI_64UR7QmO7yxp2VaTKINEVM=w812-h471-no?authuser=0)
- To find such a pair, if one exists, we do the following:
   1. Create an array <img src="https://render.githubusercontent.com/render/math?math=Y'">, which is the array <img src="https://render.githubusercontent.com/render/math?math=Y"> with all points not in the 2<img src="https://render.githubusercontent.com/render/math?math=\delta">-wide vertical strip removed.
      - The array Y' is sorted by y-coordinate, just as *Y* is.
   2. For each point *p* in the array <img src="https://render.githubusercontent.com/render/math?math=Y'">, try to find points in <img src="https://render.githubusercontent.com/render/math?math=Y'"> that are within <img src="https://render.githubusercontent.com/render/math?math=\delta"> units of *p*.
       - As we shall see shortly, only the **7 points** in  <img src="https://render.githubusercontent.com/render/math?math=Y'"> that **follow** *p* **need be considered**.
       - **Compute** the **distance** from *p* to each of these points and keep track of the closest-pair distance <img src="https://render.githubusercontent.com/render/math?math=\delta'"> found over all pairs of points in <img src="https://render.githubusercontent.com/render/math?math=Y'">.
  3. If <img src="https://render.githubusercontent.com/render/math?math=\delta'"> < <img src="https://render.githubusercontent.com/render/math?math=\delta">, then the vertical strip does indeed contain a closer pair than the recursive call found.
     - Return this pair and its distance <img src="https://render.githubusercontent.com/render/math?math=\delta'">.
     - Otherwise, return the closest pair and its distance <img src="https://render.githubusercontent.com/render/math?math=\delta"> found by the recursive calls.

> **Note:** the above description `omits` some **`implementation details`** that are necessary to achieve the O(nlogn) running time.
> - After proving the correctness of the algorithm, we shall show how to implement the algorithm to achieve the **desired time bound**.

# Algorithms - Quick Sort
> The quicksort algorithm has a worst case running time of <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)"> on an input array of *n* numbers.
- **Advantage 1:** Despite this `slow worst-case running time`, quicksort often the <u>best practical choice</u> for sorting because it is `remarkably efficient on the average`. 
   - Its expected running time is <img src="https://render.githubusercontent.com/render/math?math=\Theta(nlgn)">.
   - And the constant factors hidden in the <img src="https://render.githubusercontent.com/render/math?math=\Theta(nlgn)"> notation are quite small.
- **Advantage 2:** Sorting in place.
- **Advantage 3:** Works well even in virtual-memory environments.

## 7.1 Description of quicksort
> Quicksort, like merge sort, applies the divide-and-conquer paradigm introduced.
- Here is the three-step divide-and-conquer process for sorting a typical subarray A[p..r].
***
	Dividing
- Partition (rearrange) the array A[p..r] into two (possibly empty) subarrays:
   - A[p..q-1] and A[q+1..r].
   - Such that each element of A[p..q-1] is **`less than or equal to`** **A[q]**.
   - Which is, in turn, **`less than or equal to`** each element of A[q+1..r].
   - Compute the index *q* as part of this partitioning procedure.
***
	Conquering
- Sort the two subarrays A[p..q-1] and A[q+1..r] by recursive calls to quicksort.
***
	Combining
- Because the subarrays are already sorted, no work is needed to combine them: the entire array A[p..r] is now sorted.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f8Cxk8yQ4Dv4wcXkXQRYayMjAsA7dyuPUzn_Imuc2UKUX-1SBcChqWfE0_Vz9Twr7ZlBjXybz15gSiZhBlcun3QEcO7cypXdlyflD-A6Hk-SBahbp4_i5z2lsebA-Bvi6SElyKnENo414OPkCKrfQe=w938-h296-no?authuser=0)
- To sort an entire array *A*, the initial call is **QUICKSORT(A, 1, A.length)**.

#### 1. Partitioning the array
- The key to the algorithm is the PARTITION procedure, which rearranges the subarray *A[p..r]* in place.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3chP3MHm-VpNvB-poAuGdBjv1g2k5QW8Dq00LiERMSRzpkdRbv7w1jifuFwmjgaBFVGWnbx2SgqjCVCDieYMEgMeWusKLJ_Gxxxrh1qHJ3HNCBksEPrHAhzSGbX0UYNXL0oIQohM1XCTvWea0g7KZvm=w933-h362-no?authuser=0)

#### 2. Understanding the partition algorithm
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c7OpPIph3WFxWvOO_XXyQX_emtPhtB61ttgESjegUWHuqJz-X-ZJ3zxLkrKOVYJk4plpaoJn85NciXTBz2pwaHXJIB2T2KjDK5VnKG0XcM71LjomE697YpkPowd9rdwuK20UVICg4ffJNPbrWB3Zez=w465-h540-no?authuser=0)
- **PARTITION** always selects an element *x* = A[r] as a **povit element** around which to partition the subarray A[p..r].
> As the procedure runs, it partitions the array into `four (possibly empty) regions`.
- At the start of each iteration of the **`for loop`** in **lines 3-6**, the regions `satisfy certain properties`.
   - We state these properties as a **loop invariant**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e7nxRht00BW82jCtTztXbyXL7rGoChIQnUO_xyNHGxyUQeb7V4M-z1Tfjkc4xtVfjRqzqmAb7c0NWBlEhFBDMQ80VYxF98SUd_No10CscZNIAu2l6pqAnbsgwvAmYgUAk6leXjOPBRif3AK9-i2_cc=w810-h229-no?authuser=0)
- At the beginning of each iteration of the loop of lines 3-6, for any array index *k*:
   1. If p <= k <= i, then A[k]<= x.
   2. If i + 1 <= k <= j - 1, then A[k] > x.
   3. If k = r, then A[k] = x.
- The indices between ***j*** and ***r-1*** are not `covered by any of the three cases`, and the values in these entries have `no particular relationship` to the pivot *x*.\
&nbsp;
- We need to show that:
   - This loop invariant is true prior to the <u>first iteration</u>.
   - Each iteration of the loop maintains the invariant.
   - The invariant provides a useful property to show ***correctness*** when the loop terminates.\
&nbsp;
- **Initialization:** 
   - Prior to the first iteration of the loop, *i = p - 1* and *j = p*.
   - Because no values lie between *p* and *i*.
   - And no values lie between *i+1* and *j-1*.
   - `The first two conditions of the loop invariant are trivially satisfied`.
   - **The assignment in line 1 satisfies the third condition**.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eZv5Q804M512SEUyGYjGLdOjXdJ6VyiQop4k4Lw2Hilbi2ixQHfYgSHk4d_XqOBHlB4ggEzXNM_sIUOqF57Yq76cXHQm6gbDTAw2Mmxep6N0WgOiT8OUrAPZ_nfq5UC-kxbYTq1g8V3YYHq5wqirXn=w639-h476-no?authuser=0)
- **Maintenance:**
   - As Figure 7.3 shows, we consider `two cases`, depending on the outcome of the test in line 4.\
   &nbsp;
   1. Figure 7.3(a) shows what happens when **A[j] > x**.
      - The only action in the loop is to **increment j**.
      - After *j* is incremented, condition 2 holds for A[j-1] and all other entries remain unchanged.\
    &nbsp;
    1. Figure 7.3(b) shows what happens when **A[j]<=x**.
       - The loop **increments i**.
       - Swaps A[i] and A[j].
       - And then **increments j**.
       - Because of the swap, we now have that **A[i] <= x**, and condition 1 is satisfied.
       - Similarly, we also have that **A[j-1]>x**, since the item that was swapped into A[j-1] is, by the loop invariant, greater than x.\
&nbsp;
  - **Termination:**
     - At termination, **j = r**.
     - Therefore, every entry in the array is in one of the three sets described by the invariant, and we have partitioned the values in the array into three sets:
         1. Those less than or equal to x.
         2. Those greater than x.
         3. And a singleton set containing x.

> The final two lines of PARTITION finish up by swapping the pivot element with the `leftmost element greater than x`, thereby:
>    - Moving the pivot into its correct place in the partitioned array.
>    - Then returning, the pivot's new index.
- The output of **PARTITION** now satisfies the specifications given for the divide step.
   - In fact, it satisfies a **`slightly stronger condition`**: after line 2 of QUICKSORT, A[q] is **`strictly less than every element of A[q+1..r].

> The running time of PARTITION on the subarray A[p..r] is <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)">, where `n = r - p + 1`.