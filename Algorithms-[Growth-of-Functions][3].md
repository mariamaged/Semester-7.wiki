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
>  - That is, we are concerned with how the running time of an algorithm increases with the size of the input ***`in the limit`***, as the input size increases without bound.
>  - Usually, an algorithm that is asymptotically more efficient will be the best choice <u>for all but very few inputs</u>.