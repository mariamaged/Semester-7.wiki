# Chapter 3 - Growth of Functions
- The `order` of `growth` of the `running time` of an algorithm:
   - Gives a **simple characterization** of the algorithm's **efficiency**.
   - And also allows us to `compare` the **relative performance** of **alternative algorithms**.
> Once the input size *n* becomes large enough, 
>   - <u>Merge sort</u>, with its <img src="https://render.githubusercontent.com/render/math?math=\Theta(nlog(n))"> **`worst case running time`** beats <u>insertion sort</u>, whose **`worst case running time`** is <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)">.

> Although we can sometimes determine the **`exact running time`** of an algorithm, as we did for <u>insertion sort</u>, 
>    - The ***extra precision*** is ***not usually worth*** the ***effort*** of ***computing*** it.
>    - For large enough inputs, the
>       -  (1) Multiplicative constants.
>       - (2) Lower-order terms of an exact running time.\
>       Are dominated by the effects of the input size itself.

> When we look at input sizes large enough to make only the order of growth of the running time relevant, 
>   - We are studying the ***asymptotic*** efficiency of algorithms.
>  - That is, we are concerned with how the running time of an algorithm increases with the size of the input ***`in the limit,`*** as the input size increases ***`without bound.`***
>  - Usually, an algorithm that is asymptotically more efficient will be the best choice <u>for all but very few inputs</u>.

## 3.1 Asymptotic Notation
- The notations we use to describe the asymptotic running time of an algorithm are defined in terms of **functions** whose **domains** are --> **`the set of natural numbers`** <img src="https://render.githubusercontent.com/render/math?math=\mathbb{N} = \{0, 1, 2,...\}">.
> Such notations are convenient for describing the `worst-case running time` function ***T(n)*** which usually is defined only on `integer input sizes`.
> > We sometimes find it convenient, however, to ***abuse*** asymptotic notation in a variety of ways.
>    - **Option 1:** For example, we might extend the notation to the **domain** of **real numbers**.
>    - **Option 2:** Or, alternatively, restrict it to a subset of the natural numbers.

> We should make sure, however, to understand the precise meaning of the notation so that when we abuse, we ***do not misuse it***.


#### Asymptotic notations, functions, and running times
> We will use the asymptotic notation primarily to describe the running times of algorithms, as when we wrote that insertion sort's worst case running time is <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)">.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3duzlEWlaGXAf1HOVk6h7iI3z_5oVxFk4YRz6VMrHPmIRiALl0NVooSInLZdbwW8-VqjrkbxB-QGRyCrYwlcpx9ZdFTCczdeSi_wZawAlqKksHx_U_Yjuug3oaK_ri0QJKmxcevnDq8nx1q1t4Jnrt-=w852-h484-no?authuser=0)

- Recall that we characterized insertion sort's **`worst-case running time`** as <img src="https://render.githubusercontent.com/render/math?math=an^2 %2B bn^2 %2B c">, for some constants ***a***, ***b***, and ***c***.
- By writing that insertion sort's running time is <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)">, we `abstracted away some details of this function`.
> Because **`asymptotic notation`** applies to **`functions`**, what we were writing as <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)"> was the function <img src="https://render.githubusercontent.com/render/math?math=an^2 %2B bn %2B c">, which in this case happened to characterize the worst case running time of insertion sort.
- **Note 1:**
   - The functions to which we apply asymptotic notation will usually characterize the `running times of algorithms`.
   - But asymptotic notation can apply to functions that characterize some other aspect of algorithms:
      - The amount of `space` they use, for example.
  - Or even to `functions` that have nothing `whatsoever` to do with algorithms.
- **Note 2:** 
   - Even when we use asymptotic notation to apply to the running time of an algorithm, we need to understand ***which running time*** we mean.
   > Sometimes we are interested in the ***worst case running time***.
   >  - Often, however, we wish to characterize the running time no matter what the input is.
   >  - In other words, we often wish to make a blanket statement that covers all inputs, not just the worst case.

### <img src="https://render.githubusercontent.com/render/math?math=\Theta"> notation
- For a given function g(n), we denote by <img src="https://render.githubusercontent.com/render/math?math=\Theta(g(n))"> the ***set of functions*** -->

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fneauvSLlnkhvaYhzOdOcUU7NK8wruc0SKottCnz0hziJt4ZNNmaEwOrxHuOK3_LJiLwcR4ZH0Kb7Oy7MjiNCk2X0fJNRUAayonYtIc9IHUANbI3vZJPYhElROL88GtyWw6qMLxtI7sJqPbSsXJtmj=w839-h114-no?authuser=0)
- A function ***f(n)*** belongs to the set <img src="https://render.githubusercontent.com/render/math?math=\Theta(g(n))"> if there exists positive constants <img src="https://render.githubusercontent.com/render/math?math=c_1"> and <img src="https://render.githubusercontent.com/render/math?math=c_2"> such that it can be "sandwiched" between <img src="https://render.githubusercontent.com/render/math?math=c_1g(n)"> and <img src="https://render.githubusercontent.com/render/math?math=c_2g(n)">, for **`sufficiently large n`**.
- Because <img src="https://render.githubusercontent.com/render/math?math=\Theta(g(n))"> is a set, we could write <img src="https://render.githubusercontent.com/render/math?math=f(n) \in \Theta(g(n))"> to indicate that <img src="https://render.githubusercontent.com/render/math?math=f(n)"> is a member of <img src="https://render.githubusercontent.com/render/math?math=\Theta(g(n))">.
   - Instead, we will usually write <img src="https://render.githubusercontent.com/render/math?math=f(n)= \Theta(g(n))">.
   - We shall see later in this section that doing so has its advantages.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3erzRynD0EZStGEOCX-MJtxZsLTWk7T9zplHdUpbAJxv8k6xgKCiYUqxw7f44mI50WdjK-EyCQ5K5v9Sjk11ElafF4s-5SHNin3KlH9Tg8hFooz7Ha2Mk3MvEcRuhGcmjhwWSKk6l1iUID8LYxwK0Of=w381-h426-no?authuser=0)
- For all values of ***n*** at and to the right of <img src="https://render.githubusercontent.com/render/math?math=n_0">, the value of <img src="https://render.githubusercontent.com/render/math?math=f(n)"> lies:
   - At or above <img src="https://render.githubusercontent.com/render/math?math=c_1g(n)">.
   - At or below <img src="https://render.githubusercontent.com/render/math?math=c_2g(n)">.
- In other words, for all <img src="https://render.githubusercontent.com/render/math?math=n >= n_0">, the function ***f(n)*** is equal to ***g(n)*** to within a constant factor.
- We say that **g(n)** is an ***asymptotically tight bound*** for **f(n)**.\
&nbsp;
- The definition of <img src="https://render.githubusercontent.com/render/math?math=\Theta(g(n))"> requires that every member <img src="https://render.githubusercontent.com/render/math?math=f(n) \in \Theta(g(n))"> be ***asymptotically nonegative***.
   - That is, that **f(n)** be **`nonnegative`** whenever *n* is sufficiently large.
   - An ***asymptotically positive*** function is one that is positive for all sufficiently large n.
   - Consequently, the function <img src="https://render.githubusercontent.com/render/math?math=g(n)"> itself must be ***asymptotically nonnegative***, or else the set <img src="https://render.githubusercontent.com/render/math?math=\Theta(g(n))"> is <u>empty</u>.
> This assumption holds for the other asymptotic notations defined in this chapter as well.
***
> Informal notion of <img src="https://render.githubusercontent.com/render/math?math=\Theta"> notation.
1. Throwing away lower-order terms.
2. Ignoring the leading coefficient of the highest order term.
***
- **Example:** let us briefly justify this intuition by using the formal definition to show that:
   - <img src="https://render.githubusercontent.com/render/math?math=\frac{1}{2}n^2 - 3n = \Theta(n^2)">.
- To do so, we must determine positive constants <img src="https://render.githubusercontent.com/render/math?math=c_1, c_2, n_0">, such that:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d-k9Fuchdpyz0A8KB0FMC82pGgUqCf6uk2EpP57KZG6Wc3XA89sLrlPj_pN_KiTZgInk8kqn0eGDCUvBGP6iujwLshvR9nUsDqyrSlKwaGcSLGVSF8kut9Apu1r00Aj5BMMmFmcSIv5ubQRA5NfEpI=w318-h76-no?authuser=0)\
for all <img src="https://render.githubusercontent.com/render/math?math=n >= n_0">.
- Dividing by <img src="https://render.githubusercontent.com/render/math?math=n^2"> yields:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f1YkMJp_XM6BjguWsk3wbW4KyYWzukKZ2AcedVqdheQkOSWxZ_kvQNTA7GJ3wHZATrJN2RHxlsfhRzNjAAKjgbF6QK8iIq9NAi7nlImZaoVnDl2mX9wWy-dcKNK7c7q3xSUfK5AxI6gCd6bGSs8Nct=w333-h85-no?authuser=0)
1. We can make the **right-hand inequality** hold for:
   - Any value of **`n >= 1`**.
   - By choosing constants <img src="https://render.githubusercontent.com/render/math?math=c_2 >= 1/2">.
2. Likewise, we can make the **left-hand inequality** hold for:
   - Any value of **`n >= 7`**.
   - By choosing any constant <img src="https://render.githubusercontent.com/render/math?math=c_1 <= 1/14">.
- **Conclusion:** Thus, by choosing
  - <img src="https://render.githubusercontent.com/render/math?math=c_1 = 1/14">.
  - <img src="https://render.githubusercontent.com/render/math?math=c_2 = 1/2">.
  - <img src="https://render.githubusercontent.com/render/math?math=n_0 = 7">.\
  we can verify that <img src="https://render.githubusercontent.com/render/math?math=\frac{1}{2}n^2 - 3n = \Theta(n^2)">.
> Certainly, other choices for the constants exist, but the important thing is that ***some choice*** exists.

> **Note:** Note that these constants depend on the function <img src="https://render.githubusercontent.com/render/math?math=\frac{1}{2}n^2 - 3n">.
> - A different function belonging to <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)"> would usually require different constants.
***
	Counter Example
- We can also use the formal definition to verify that: <img src="https://render.githubusercontent.com/render/math?math=6n^3 \neq \Theta(n^2)">.
- Suppose for the purpose of **contradiction** that <img src="https://render.githubusercontent.com/render/math?math=c_2"> and <img src="https://render.githubusercontent.com/render/math?math=n_0"> exist such that <img src="https://render.githubusercontent.com/render/math?math=6n^3 <= c_2n^2"> for all <img src="https://render.githubusercontent.com/render/math?math=n>=n_0">.
- But then dividing by <img src="https://render.githubusercontent.com/render/math?math=n^2"> and 6yields <img src="https://render.githubusercontent.com/render/math?math=n <= c_2/6">, which `cannot possibly hold` for arbitrarily large ***n***, since <img src="https://render.githubusercontent.com/render/math?math=c_2"> is constant.\
&nbsp;
- Intuitively, the `lower-order terms` of an ***asymptotically positive*** function can be `ignored` in determining ***asymptotically tight bounds*** because they are insignificant for ***large n***.
> **Reasoning:** When n is large, even a tiny fraction of the highest-order term suffices to dominate the lower-order terms.
> > Thus, setting <img src="https://render.githubusercontent.com/render/math?math=c_1"> to a value that is `slightly smaller` than the <u>coefficient</u> of the `highest-order term`.\
> &nbsp;
> > And, setting <img src="https://render.githubusercontent.com/render/math?math=c_2"> to a value that is `slightly larger` than the <u>coefficient</u> of the `highest-order term`.
> - Permits the inequalities in the definition of <img src="https://render.githubusercontent.com/render/math?math=\Theta">-notation to be satisfied.

> The coefficient of the highest-order term can likewise be <u>ignored</u>, since it only changes <img src="https://render.githubusercontent.com/render/math?math=c_1"> and <img src="https://render.githubusercontent.com/render/math?math=c_2"> by a ***constant factor*** equal to the coefficient.
***
	Example
- As an example, consider any quadratic function <img src="https://render.githubusercontent.com/render/math?math=f(n) = an^2 %2B bn %2B c">, where:
   - ***a***, ***b***, ***c*** are constants.
   - ***a > 0***.

> **Informally:** Throwing away the lower-order terms and ignoring the constant yields <img src="https://render.githubusercontent.com/render/math?math=f(n) = \Theta(n^2)">.

> **Formally:** to show the same thing, we take the constants:
>    - <img src="https://render.githubusercontent.com/render/math?math=c_1 = a/4">.
>    - <img src="https://render.githubusercontent.com/render/math?math=c_2 = 7a/4">.
>    - <img src="https://render.githubusercontent.com/render/math?math=n_0 = 2.max(|b|/a, \sqrt{|c|/a})">.
- You may verify that <img src="https://render.githubusercontent.com/render/math?math=0 <= c_1n^2 <= an^2 %2B bn %2B c <= c_2n^2"> for all <img src="https://render.githubusercontent.com/render/math?math=n >= n_0">.
- **Rule:** In general, for any polynomial ***p(n)*** = <img src="https://render.githubusercontent.com/render/math?math=\sum_{i = 0}^d{a_in^i}">, where:
   - The <img src="https://render.githubusercontent.com/render/math?math=a_i"> are **`constants`**.
   - <img src="https://render.githubusercontent.com/render/math?math=a_d > 0">.\
   we have ***p(n)*** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^d)">.

> Since any constant is a degree-0 polynomial, we can express any **`constant function`** as <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^0) = \Theta(1)">.
> - This latter notation is a minor abuse, however, because the expression does not indicate what variable is tending to ***infinity***.
> - We shall often use the notation <img src="https://render.githubusercontent.com/render/math?math=\Theta(1)">  to mean either a **`constant`** or a **`constant function`** ***with respect to some variable***.


### *O*-notation
- The <img src="https://render.githubusercontent.com/render/math?math=\Theta">-notation asymptotically bounds a function from **`above`** and **`below`**.

> When we have only an ***asymptotic upper bound***, we use *O*-notation.
- For a given function *g(n)*, we denote *O(g(n))* the set of functions: <img src="https://render.githubusercontent.com/render/math?math=O(g(n)) = {f(n): \text{there exist positive constants c and n0 such that} 0 <= f(n) <= cg(n) for all n >= n0}">

> We use *O*-notation to give an upper bound on a function, to within a constant factor.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eT71xTHGjVWdjToPDUqKK5AAmQ-NaO5v9eT3Emhidr3sRrtwZU_ZTRJrO5SbB6ODmj1y5iaNMiyF5H22Dkzd39lcJihqdlkV2XIDuNZTF3q3HbtSt5gCvhF_oLaNr7iNNUTy-nE4kqGucf6HvfujP1=w409-h456-no?authuser=0)
- For all values **n** at and to the right of <img src="https://render.githubusercontent.com/render/math?math=n_0">, the value of the function ***f(n)*** is on or below ***cg(n).***
- We write ***f(n) = O(g(n))*** to indicate that a function ***f(n)*** is a member of the set ***O(g(n)).***

> Note that ***f(n)*** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(g(n))"> implies ***f(n)*** = <img src="https://render.githubusercontent.com/render/math?math=O(g(n))">, since <img src="https://render.githubusercontent.com/render/math?math=\Theta"> is a <u>stronger notation</u> than *O*-notation.
> - Written set-theoretically, we have <img src="https://render.githubusercontent.com/render/math?math=\Theta(g(n)) \subseteq O(g(n))">.
> - Thus, our proof that any quadratic function <img src="https://render.githubusercontent.com/render/math?math=an^2 %2B bn %2B c">, where **a > 0**, is in <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)"> also shows that such quadratic function is in <img src="https://render.githubusercontent.com/render/math?math=O(n^2)">.

> What may be more surprising is that when **a > 0**, any ***linear function an + b*** is in <img src="https://render.githubusercontent.com/render/math?math=O(n^2)">, which is easily verified by taking:
>    - <img src="https://render.githubusercontent.com/render/math?math=c = a %2B |b|">.
>    - <img src="https://render.githubusercontent.com/render/math?math=n_0 = max(1, -b/a)">.

> If you have seen *O*-notation before, you might find it strange we should write, for example, <img src="https://render.githubusercontent.com/render/math?math=n=O(n^2)">.
> - In the literature, we sometimes find *O*-notation informally describing ***asymptotically tight bounds***, that is, what we have defined using <img src="https://render.githubusercontent.com/render/math?math=\Theta">-notation.
> - In this book, however, when we write ***f(n) = O(g(n)),*** we are merely claiming that some constant multiple of ***g(n)*** is an **`asymptotic upper bound on f(n)`**.
>    - <u>With no claim about how tight an upper bound it is</u>.

> Distinguishing **`asymptotic upper bounds`** from **`asymptotically tight bounds`** is standard in the algorithms literature.
- **Usage:**
    - Using *O*-notation, we can often describe the `running time` of an algorithm by inspecting the `algorithm's overall structure`.
- **Example:**
   - The doubly-nested loop structure of the insertion sort algorithm from Chapter 2 immediately yields an <img src="https://render.githubusercontent.com/render/math?math=O(n^2)"> upper bound on the **`worst-case running time`**:
      - The cost of each iteration of the inner loop is bounded from above by ***O(1)***
      - The indices *i* and *j* are at most *n*.
      - The inner loop is executed at most once for each of the <img src="https://render.githubusercontent.com/render/math?math=n^2"> pairs of values for *i* and *j*.
***
	Some notes about O(g(n))
- Since ***O***-notation describes an upper bound, when we use it to bound the **`worst-case running time`** of an algorithm, we have bound on the running time of the algorithm <u>on every input</u>.

> Thus, the <img src="https://render.githubusercontent.com/render/math?math=O(n^2)"> bound on **`worst-case running time`** of insertion sort also applies to its `running time on every input`.

> Difference
>  The <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)"> bound on the **`worst-case running time`** of insertion sort, however, does not imply a <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)"> bound on the running time of insertion sort <u>on every input</u>.
- For example, we saw in Chapter 2 that when the input is **`already sorted`**, insertion sort runs in <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)"> time.\
&nbsp;
- ***Finally:*** 
  - Technically, it is an abuse to say that the running time of insertion sort is <img src="https://render.githubusercontent.com/render/math?math=O(n^2)">, since for a given *n*, the actual running time ***varies***, depending on the particular input of size ***n***.
  - When we say "the running time is <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)">," we mean that there is a function ***f(n)*** that is <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)"> such that (1) for any value of ***n***, (2) no matter what particular input of size n is chosen, the running time on that input is bounded from above by the value ***f(n).***

> Equivalently, we mean that the worst-case running time is <img src="https://render.githubusercontent.com/render/math?math=O(n^2)">.

### <img src="https://render.githubusercontent.com/render/math?math=\Omega">-notation
- Just as ***O***-notation provides an asymptotic ***upper*** bound on a function, <img src="https://render.githubusercontent.com/render/math?math=\Omega">-notation provides an asymptotic ***lower*** bound.
- For a given function ***g(n),*** we denote <img src="https://render.githubusercontent.com/render/math?math=\Omega(g(n))"> the set of functions: <img src="https://render.githubusercontent.com/render/math?math=\Omega(g(n)) = {f(n): \text{there exists positive constants c and n0 such that} 0 <= cg(n) <= f(n) \text{for all} n >= n_0}">

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eOelZP53X6hMQLexzyOmxdbRtIIkQxdS6AU7s9YXQIrDe1lfjNnDTSOAhaLfUik4iTnTvDLn5iBfcj7Mv45J_NAqZhMu1FzuK4GnSbWOPyRRuM8-PxCJR-RB1lBPg4mmicMhUlHx2X7lB3Rpzwg7-p=w416-h443-no?authuser=0)
- For all values ***n*** at or to the right of <img src="https://render.githubusercontent.com/render/math?math=n_0">, the value of ***f(n)*** is on or above ***cg(n)***.

> From the definitions of the asymptotic notations we have seen thus far, it is easy to prove the following important theorem.

### Theorem 3.1
- For any two functions ***f(n)*** and ***g(n)*** we have:
  - <img src="https://render.githubusercontent.com/render/math?math=f(n) = \Theta(g(n))">.
  - If and only if <img src="https://render.githubusercontent.com/render/math?math=f(n) = O(g(n))"> and <img src="https://render.githubusercontent.com/render/math?math=f(n) = \Omega(g(n))">.
- As an example of the application of this theorem, our proof that <img src="https://render.githubusercontent.com/render/math?math=an^2 %2B bn %2B c = \Theta(n^2)"> for any constants ***a***, ***b***, and ***c***, where ***a > 0***, immediately implies that <img src="https://render.githubusercontent.com/render/math?math=an^2 %2B bn %2B c = \Omega(n^2)"> and <img src="https://render.githubusercontent.com/render/math?math=an^2 %2B bn %2B c = O(n^2)">.

> In practice, 
>   - Rather than using **Theorem 3.1** to obtain **`asymptotic upper and lower bounds`** from ***asymptotically tight bounds***, as we did in this example.
>   - We usually use it to prove ***asymptotically tight bounds*** from **`asymptotic upper and lower bounds`**.
- When we say that the running time (no modifier) of an algorithm is <img src="https://render.githubusercontent.com/render/math?math=\Omega(g(n))">, we mean that ***<u>no matter what particular input of size n is chosen for each value of n</u>,*** the running time on that input is at least a constant times g(n), for sufficiently large n.
- ***Equivalently***, we are giving a **`lower bound`** on the **`best case`** running time of an algorithm.

> For example, the **`best-case running time`** of insertion sort is <img src="https://render.githubusercontent.com/render/math?math=\Omega(n)">.

> The running time of insertion sort therefore belongs to both <img src="https://render.githubusercontent.com/render/math?math=an^2 %2B bn %2B c = \Omega(n^2)"> and <img src="https://render.githubusercontent.com/render/math?math=an^2 %2B bn %2B c = O(n^2)">, since it falls anywhere between a <u>linear function</u> of ***n*** and a <u>quadratic function</u> of ***n***.

### Asymptotic notation in equations and inequalities
> We have already seen how asymptotic notation can be used within mathematical formulas.
- For example, in introducing *O*-notation, we wrote "<img src="https://render.githubusercontent.com/render/math?math=n = O(n^2)">".
- We might also write <img src="https://render.githubusercontent.com/render/math?math=2n^2 %2B 3n %2B 1 = 2n^2 %2B \Theta(n)">.

> How do we interpret such formulas?
- **Case 1:** When the asymptotic notation `stands alone` (that is, not within a larger formula) on the ***right-hand side of an equation (or inequality),*** as in <img src="https://render.githubusercontent.com/render/math?math=n = O(n^2)">.
    - We have already defined the equal sign to mean **`set membership`**: <img src="https://render.githubusercontent.com/render/math?math=n \in O(n^2)">. \
&nbsp;
- **Case 2:** In general, however, when asymptotic notation appears in a formula, we interpret as standing for **`some anonymous function`** that we **`do not care to name`**.
   - For example, the formula <img src="https://render.githubusercontent.com/render/math?math=2n^2 %2B 3n %2B 1 = 2n^2 %2B \Theta(n)"> means that <img src="https://render.githubusercontent.com/render/math?math=2n^2 %2B 3n %2B 1 = 2n^2 %2B f(n)">, where ***f(n)*** is some function in the set <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)">.
   - In this case, we let ***f(n)*** = 3n + 1, which indeed is in <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)">.

> Using asymptotic notation in this manner can help eliminate <u>inessential detail</u> and <u>clutter</u> in an equation.
- If we are interested only in the asymptotic behavior of ***T(n)*** there is `no point` in `specifying` all the **`lower-order terms exactly`**.
   - They are all understood to be included in the anonymous function denoted by the term <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)">.

> The number of anonymous functions in an expression is understood to be ***equal*** to the number of times the asymptotic notation appears.
- For example, in the expression:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cQNX-OHQBrJ_ZZx7NTAa5D_kE-dLRKfJHNr-9_ZsfytOpsIwFnskAvuwAnK7yOMbfeCt14FFhcWoB3o0JxNMJUBXNmwyQC1Go3j1XA3pupfd058qm19w2K7S0HhmLDTRPBRBP-HJc_nlGM27f-PlIh=w264-h115-no?authuser=0)\
there is only a `single anonymous function` (a function of *i*).
- This expression is thus ***not*** the same as ***O(1) + O(2) + ... + O(n)*** --> which doesn't really have a clean interpretation.\
&nbsp;
- **Case 3:** In some cases, asymptotic notation appears on the left-hand side of an equation, as in:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3coXElRSUXie5buG0NIRGDxoKXwYGHKmhpRmbYlLRv7YuFCaOWS5Zkf6yUkXS3qd1bcjacR7Is1hOSjhtNIuAnDIbeQrLXZXIRw6JU8FiMlxHN041bWTx82A-vYwXv-SoMyd9T6oDCaZWpORQIqTrPA=w320-h60-no?authuser=0)
- We interpret such equations using the following rule:
  - ***No matter how the anonymous function are chosen on the left of the equal sign, there is a way to choose the anonymous functions on the right of the equal sign to make the equation valid.***

> Thus, our example means that for ***`any`*** function <img src="https://render.githubusercontent.com/render/math?math=f(n) \in \Theta(n)">, there is ***`some`*** function <img src="https://render.githubusercontent.com/render/math?math=g(n) \in \Theta(n^2)">, such that <img src="https://render.githubusercontent.com/render/math?math=2n^2 %2B f(n) = g(n)"> for all ***n***.
> > In other words, the right-hand side of an equation provides a <u>coarser level of detail</u> than the left-hand side.


### *o*-notation
- The ***asymptotic upper bound*** provided by *O*-notation may or may not be ***asymptotically tight***.
- The bound <img src="https://render.githubusercontent.com/render/math?math=2n = O(n^2)"> is ***asymptotically tight***.
   - But the bound <img src="https://render.githubusercontent.com/render/math?math=2n = O(n^2)"> is not.

> We use *o*-notation to denote an `upper bound` that is `not asymptotically tight`.
- We formally define o(g(n)) as the set: <img src="https://render.githubusercontent.com/render/math?math=o(g(n)) = {f(n): \text{for any positive constant c>0, there exists a constant} n_0>0 \text{such that} 0 <= f(n) < cg(n) \text{for all} n >= n_0}">
- **Example:** 
   - <img src="https://render.githubusercontent.com/render/math?math=2n = o(n^2)">.
   - <img src="https://render.githubusercontent.com/render/math?math=2n^2 \neq o(n^2)">.

> The definitions of *O*-notation and *o*-notation are similar.
> - The <u>main difference</u> is that in ***f(n) = O(g(n))*** --> the bound ***0 <= f(n) <= cg(n)*** holds for `some constants c > 0`.
> - But in ***f(n) = o(g(n))*** --> the bound ***0 <= f(n) < cg(n)*** holds for `all constants c > 0`.
- Intuitively, in *o*-notation, the function ***f(n)*** becomes insignificant relative to ***g(n)*** as ***n*** approaches `infinity`.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fwaPYEVFiwMYA6eoh0yzfKv7ELTBQ0htVUgFTC7_enKKcjf6m5-inlv9kdkmqyGQDGsVwyRSpZT9an1mxpsm-9RIUKyAzjOEgmrF_VZ1bDW6x7dAYOjGD6R_SaR3fDrsg-S98l8utATpK8c4PW6kqQ=w990-h95-no?authuser=0)

> Some authors use this limit as a **definition** of the *o*-notation.
> - The definition in this book also restricts the **anonymous functions** to be **asymptotically nonnegative**.

### <img src="https://render.githubusercontent.com/render/math?math=\omega">-notation
- By analogy, <img src="https://render.githubusercontent.com/render/math?math=\omega">-notation is to <img src="https://render.githubusercontent.com/render/math?math=\Omega">-notation as *o*-notation is to *O*-notation.
> We use <img src="https://render.githubusercontent.com/render/math?math=\omega">-notation to denote a **lower bound** that is **not asymptotically tight**.
- One way to define it is by:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3faxf5MNBUo8_xs18DK-McSD-CRcrmhemmm4CeOldGth1kc2T-8nDtrORDMe_7TNNbwnxkW-sYJ0m0ocPsv3aESN-qTHe8fWePXRM_Yaf2whcJAhRhfv9YgsQiED_1eN3LlfJ5Ug5dxO8jlPXw6dK6W=w606-h50-no?authuser=0)
- Formally, however, we define <img src="https://render.githubusercontent.com/render/math?math=\omega(g(n))"> as the set:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d0VvaDdIHfEWR224U4EHRxHvQME3g4rlyg5ulnhXO1v87CqCg1g6Izj8w0JrHJcA0X_gjWpkX5etzYdR3tQmOXgMc5dpxTuyW7UwJcRKXl0IhSTSOutO7-0J1Jum9zM5DbbjiXoP66Xa8T_6ZjXmq1=w982-h90-no?authuser=0)

- For example, <img src="https://render.githubusercontent.com/render/math?math=n^2/2 = \omega(n)">.
- But <img src="https://render.githubusercontent.com/render/math?math=n^2/2 \neq \omega(n^2)">.
- The relation <img src="https://render.githubusercontent.com/render/math?math=f(n) = \omega(g(n))"> implies that:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dWv1PO3tQ4wiBS2GYoxL9ZPMOFcj4h5C1r7oU6-mfXj64fjTGoX6FEXZl5DvITBCbe-5X-vUUNR1D82_jXD2euPjptuvO1ylIuvxrIMRnT5QYmgGvLzzBgElSc0xnKA8MLSMjnAS1kPNcYIOiC5xfQ=w281-h90-no?authuser=0)\
if the limit exists.
- That is, ***f(n)*** becomes ***arbitrarily large*** relative to ***g(n)*** as ***n*** approaches ***infinity***.

### Comparing Functions
> Many of the <u>relational properties</u> of **`real numbers`** apply to ***asymptotic comparisons*** as well.
- For the following, assume that ***f(n)*** and ***g(n)*** are **`asymptotically positive`**.

#### Transitivity
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fa3UeD5dEQxLdmj6mZYGMGY382pUEB0Wnlgkkor7zPb3GcZD4L4QiljRyTmPCgQeJ76W_ctRbQwTMigU96ij4_wgj_d87adYn40Eo3KzIbzoe1yTyWpwVbJxT7117Yb_-tNdIw3s3KS9T7REAr05mP=w904-h246-no?authuser=0)

#### Reflexivity
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dpih9sjx1Bmj-HdGKMK9uaG53Tk680YISfVb4SXK0woLOpchrQyfK_WoBr-9oN1e1-umZmWgMAR2A1Os47XLm2419VELxW4jtsnrqA_LN-vJShb3PSPAbqgeOnwLrQohexgRd46T1uYqEfNfoxLATw=w354-h173-no?authuser=0)

#### Symmetry
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c3Q0SwOF2KbiwhfepWf-m1OFQsImOmEGMWuqTo9eADNSBBBdSFa3Nsk99Csu1QRquKApj_53ucR_2uNPMFBGGJrRPtFBCbFhYl_MGv_gQ_IhK2ovSpCDlimF7Wb-ob3DhxLGwN6vStCWSnauZjQJGg=w687-h67-no?authuser=0)

#### Transpose Symmetry
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dGZtYQ0zi_vOUtxQVD1bDlZOB7xkHXkC1ggTWYlvj9C0rvdSRzTLaCTS9p4UCWLMjnR-gF48FTCDWWcP-qOJKKK3s0xtYwieQW8JNAPAvkcjx9QdAp0zN4eTiBScZw38EIUms8hmWKVFmfPj3bOWt-=w958-h119-no?authuser=0)
- Because these properties hold for asymptotic notations, we can draw an analogy between:
   - The asymptotic comparison of `two functions` ***f*** and ***g***.
   - The comparison of two `real numbers` ***a*** and ***b***.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dMOJujrMYgPqOx2rquNb29FcV9L0FMy_6WddS6mcS-yVWaa3OBKBBWMQdG1XABM2DvBh3ZDuzX_jYSxG0d1Ujpg9_Q9AuAAlUg7o1braoUF7E3iRPTjkbPAzsWXWTcJBpmwTpbe7EgCco13LTKe-Yf=w694-h230-no?authuser=0)

- We say that ***f(n)*** is ***asymptotically smaller*** than ***g(n)*** if:
   - <img src="https://render.githubusercontent.com/render/math?math=f(n) = o(g(n))">.
- We say that ***f(n)*** is ***asymptotically larger*** than ***g(n)*** if:
   - <img src="https://render.githubusercontent.com/render/math?math=f(n) = \omega(g(n))">.

## 3.2 Standard notations and common functions
### Monotonicity
- `Case 1:` A function ***f(n)*** is ***monotonically increasing*** if:
   - m <= n implies f(m) <= f(n).
- `Case 2:` Similarly, it is ***monotonically decreasing*** if:
   - m <= n implies f(m) >= f(n).
- `Case 3:` A function is ***strictly increasing*** if:
   - m < n implies f(m) < f(n).
- `Case 4:` A function is ***strictly decreasing*** if:
   - m < n implies f(m) > f(n).

### Floors and Ceils
- For any real number ***x***, we denote the `greatest integer less than or equal to x` by <img src="https://render.githubusercontent.com/render/math?math=\lfloor{x}\rfloor"> (read **`"the floor of x"`**).
- For any real number ***x***, we denote the **`least integer greater than or equal to`** x by <img src="https://render.githubusercontent.com/render/math?math=\lceil{x}\rceil"> (read **`"the ceil of x"`**).\
&nbsp;
- `Rule 1:` For all real *x*, 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ccYL09N-3NngAQD4-S2PUUnPSu61k9tb_Z2Wejdiomu1la8VfgmfWfgkwN7BA-wrWny1ASRFUuNMbcdV8y2IBcqnRBNywuydz7GKSd-zYaaXdHmWMuG_5267vFLY-GxS5wQW08ppa0NCea7zcxw5s_=w997-h66-no?authuser=0)
- `Rule 2:` For any integer ***n***,

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cn42T8C0LBmUEI1BJLt_VAbFsaLUZR8Itd9M2qKQT63VnUoprqxXEcipmhVEGCcezE_HKYspJBGuZI6RNJiM0in85DzpdMkyxE4e29A2YDBHVIuapV9kXIVVYHCWozx9jcrxDMM5zYtKDEkS-vFpXc=w1006-h65-no?authuser=0)
- `Rule 3:` For any real number **x >= 0** and integers **a, b > 0**,

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cz0mVy2UgFnl9x_UsUJHNJm040hcn9UbTn2RYGrkzabL3_uW4VQIRaLHl4HtoIFtEkgP3F9jVn5UZeF4521WSEvwX_MXCehwfOLRFulcM8G88Yzfu0i3SUmQar2deUokmCu0JwOIsO6fqbBUfSVdJf=w1006-h315-no?authuser=0)
- `Rule 4:` The **floor function** is ***monotonically increasing***, as is the ***ceil function***.

#### Modular arithmetic
- For any integer *a* and any positive integer *n*, the value *a mod n* is the **`remainder`** (or **`residue`**) of the quotient ***a/n***:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eEPtCouD2uXqYOOm1OcKZd_yLfdL4MQMxKIk3t4MQdVQvfbZyK7ph-IimS7x5dzxRf-mvCFAnrzHe0eoO2709xQdQssBnQ4Kzrj5g71c5dP2iw_Ym7Xs4pvgLSBYeGsniUoIHl8mDFh3A0X0TjE3aS=w1006-h62-no?authuser=0)
- It follows that:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e40mzh7j97HQj4Wtb3XDRnP3-w718AtwyQQG9UlAdurSTjgw0QVEhePZWmAYN3tHUS0y3CoD1l9F2ln8y-3192-3lWKBV4Eq36aQc4TMjIUI94P-HS0bzFGgI6Hu3OVC3-_6xtvGwRVRlbm5kxGciB=w1006-h60-no?authuser=0)
- Given a well-defined notion of the remainder of one integer when divided by another, it is convenient to provide **`special notation`** to indicate ***equality of remainders***.\
&nbsp;
- `Rule 1:` If (a mod n) = (b mod n), we write <img src="https://render.githubusercontent.com/render/math?math=a \equiv b (mod n)"> and say that a is ***equivalent*** to b, modulo n.
   - In other words, <img src="https://render.githubusercontent.com/render/math?math=a \equiv b (mod n)"> if ***a*** and ***b*** have the `same remainder` when divided by ***n***.
   - Equivalently, <img src="https://render.githubusercontent.com/render/math?math=a \equiv b (mod n)"> if and only if ***`n`*** is a ***`divisor`*** of ***`b - a.`***

> We write <img src="https://render.githubusercontent.com/render/math?math=a \nequiv b (mod n)"> if ***a*** is not ***not equivalent*** to ***b***, modulo ***n***.

#### Polynomials
- Given a **nonnegative integer d**, a ***polynomial in n of degree d*** is a function ***p(n)*** of the form:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e13AJ6LHrhTWoaIIo2il9p-yvSRLwwt8-c74Z-Swaze52ESp_uv9PFa4qcgzJkqJPTKEft3XJEp_PbQ0zkbdI4SjbtohFyn8jAjPmNkVLMbrgFEWOyMOwck68aDWQcSLRwiGF4pHishW85klagIFe-=w429-h104-no?authuser=0)\
where the constants <img src="https://render.githubusercontent.com/render/math?math=a_0, a_1, ..., a_d"> are the ***coefficients*** of the polynomial and <img src="https://render.githubusercontent.com/render/math?math=a_d \neq 0">.

> A polynomial is ***asymptotically positive*** if and only if and only if <img src="https://render.githubusercontent.com/render/math?math=a_d > 0">.
- `Rule 1:` For an asymptotically positive polynomial ***p(n)*** of degree ***d***, we have <img src="https://render.githubusercontent.com/render/math?math=p(n) = \Theta(n^d)">.
- `Rule 2:` For any real constant **a >= 0**, the function <img src="https://render.githubusercontent.com/render/math?math=n^a"> is ***monotonically increasing***.
- `Rule 3:` For any real constant **a <= 0**, the function <img src="https://render.githubusercontent.com/render/math?math=n^a"> is ***monotonically decreasing***.

> We say that a function ***f(n)*** is ***polynomially bounded*** if <img src="https://render.githubusercontent.com/render/math?math=f(n) = O(n^k)">.

#### Exponentials
- `Rule 1:` For all real a > 0, m, and n, we have the following <u>identities</u>:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ePSeBwnzohFP4geoOO2pcpDfiE7QfEyuy-wePFHZ3xEmS5WIGW1EBKwhDIMBsy31yexkWRCTzlyIrvW9OQBlR5xlquWhkahcwwLVEZNR5ELgbw1X-I6XVh2XZV_9AiEyCl9yBhVZplBcD6pQUF2cmt=w446-h261-no?authuser=0)
- `Rule 2:` For all n and a >= 1, the function <img src="https://render.githubusercontent.com/render/math?math=a^n"> is ***monotonically increasing*** in ***n***.
- `Rule 3:` When convenient, we shall assume <img src="https://render.githubusercontent.com/render/math?math=0^0 = 1">.
- `Rule 4:` 
    - We can relate the rates of growth of **`polynomials`** and **`exponentials`** by the following fact.
    - For all real constants ***a*** and ***b*** such that ***a > 1***:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cPdeIg-FgiqyTp_IBVa-wrxL0sPFJ3y7A96poW3jB89c-oR4ztLGHPoVcht8YWnBbRNlvvfvS87kXhPeoKLsYsgeD6Cf-rhZ3unIiPyAOi6CRmRR65CAd2KQFoRrk0-PkTRQs4KF-r3WbOas-aiqa6=w1006-h87-no?authuser=0)\
from which we can conclude that:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fJrbIN3pQ6frfaMkfq7HtgUfgO-rleUPEzQnKW2P88iMbGYodSlzAZzeKuSp8dL-pPjbHOb04layOvM5ROilkfmN0wP9dcq6gA6dfilTzYUqewgBWYmMANdHUXHmJdduBbnca2X9H0nSVOW9AZ9fxt=w831-h64-no?authuser=0)
- **Conclusion:** Thus, any exponential function with a base strictly greater than 1 grows faster than any polynomial function.
- Using *e* to denote 2.71828..., the **`base`** of the **`natural logarithm`**, we have for all real x,

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dFk8t2GQ8mHR7bdrrho21DiOKNGxBwyfvGy6v5JwI4KYY-ELXw1utWnjKiD_cuObqwWP8p01nvZACUqbFNQvB-UPHgdxzOZbdPXjt2yKTrAMyWDioAcaflVsjXtieaBy8V8kVuZ9ErXkDzBV5xctzu=w1006-h124-no?authuser=0)

#### Logarithms
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dpnm4B9REm9VQfjBTUnO5j6KqArcEuURjpzC3Q-F8yXToGJWqyvdYdRyB11vsnHneIsUCBuic-yoIpQQ0jRqPbZYqD3DLfLuaJ6I1sZzAZgjRPobMhKRZs72sbhUCi2tlJ71SrrcaKtOGhvbv2wywD=w739-h173-no?authuser=0)
> An important notational convention we shall adopt is that ***logarithm functions will apply only to the next term in the formula***.
> - So that <img src="https://render.githubusercontent.com/render/math?math=log n %2B k"> will mean <img src="https://render.githubusercontent.com/render/math?math=log(n) %2B k"> and ***`not`*** <img src="https://render.githubusercontent.com/render/math?math=log(n %2B k)">.
- `Rule 1:` If we hold ***b > 1*** constant, then for ***n > 0***, the function <img src="https://render.githubusercontent.com/render/math?math=log_b(n)"> is ***strictly increasing*** -->

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fCKm-XXFLtOy9rxj-AJtMbaom5n7tOJWAbu_G-WO6KZsA4KiqpJKOCW1SyKhXJ9WBtXiLIerOzPVGUWXsZ2j9sbMCLQaxt4MSMwJjMhQguYLK9XKrIWfI_FZ2zIBv7w7wpUORX5DSHEUOM60xgEbMs=w723-h408-no?authuser=0)\
where, in each equation above, logarithm bases are **not 1**.
- `Rule 2:` 
    - By equation (3.15), changing the <u>base</u> of the logarithm from `one constant` to `another` changes the value of the logarithm by ***`only a constant factor`***
    - We shall often use the notation **"log(n)"** when we don't care about **`constant factors`**, such as in the *O*-notation.
    - Computer scientists find **2** to be the most **`natural base`** for logarithms because so many algorithms and data structures involve splitting a problem into two parts.