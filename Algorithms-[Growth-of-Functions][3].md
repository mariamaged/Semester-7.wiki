# Chapter 3 - Growth of Functions
- The `order` of `growth` of the `running time` of an algorithm:
   - Gives a simple **characterization** of the algorithm's **efficiency**.
   - Ans also allows us to `compare` the **relative performance** of **alternative algorithms**.
> Once the input size *n* becomes large enough, 
>   - <u>Merge sort</u>, with its <img src="https://render.githubusercontent.com/render/math?math=\Theta(nlog(n))"> worst case running time beats <u>insertion sort</u>, whose worst case running time is <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)">.

> Although we can sometimes determine the **`exact running time`** of an algorithm, as we did for <u>insertion sort</u>, 
>    - The ***extra precision*** is ***not usually worth*** the ***effort*** of computing it.
>    - For large enough inputs, the
>       -  (1) Multiplicative constants and 
>       - (2) Lower-order terms of an exact running time are dominated by the effects of the input size itself.

> When we look at input sizes large enough to make only the order of growth of the running time relevant, 
>   - We are studying the ***asymptotic*** efficiency of algorithms.
>  - That is, we are concerned with how the running time of an algorithm increases with the size of the input ***`in the limit,`*** as the input size increases without bound.
>  - Usually, an algorithm that is asymptotically more efficient will be the best choice <u>for all but very few inputs</u>.

## 3.1 Asymptotic Notation
- The notations we use to describe the asymptotic running time of an algorithm are defined in terms of **functions** whose **domains** are --> **`the set of natural numbers`** <img src="https://render.githubusercontent.com/render/math?math=\mathbb{N} = \{0, 1, 2,...\}">.
> Such notations are convenient for describing the `worst-case running time` function ***T(n)*** which usually is defined only on `integer input sizes`.
> > We sometimes find it convenient, however, to ***abuse*** asymptotic notation in a variety of ways.
>    - For example, we might extend the notation to the **domain** of **real numbers**.
>    - Or, alternatively, restrict it to a subset of the natural numbers.


#### Asymptotic notations, functions, and running times
> We will use the asymptotic notation primarily to describe the running times of algorithms, as when we wrote that insertion sort's worst case running time is <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)">.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3duzlEWlaGXAf1HOVk6h7iI3z_5oVxFk4YRz6VMrHPmIRiALl0NVooSInLZdbwW8-VqjrkbxB-QGRyCrYwlcpx9ZdFTCczdeSi_wZawAlqKksHx_U_Yjuug3oaK_ri0QJKmxcevnDq8nx1q1t4Jnrt-=w852-h484-no?authuser=0)

- Recall that we characterized insertion sort's worst-case running time as <img src="https://render.githubusercontent.com/render/math?math=an^2 %2B bn^2 %2B c">, for some constants ***a***, ***b***, and ***c***.
- By writing that insertion sort's running time is <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2))=">, we `abstracted away some details of this function`.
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
   - Any value of **`n >=1`**.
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
- But then dividing by <img src="https://render.githubusercontent.com/render/math?math=n^2"> yields <img src="https://render.githubusercontent.com/render/math?math=n <= c_2/6">, which `cannot possibly hold` for arbitrarily large ***n***, since <img src="https://render.githubusercontent.com/render/math?math=c_2"> is constant.
