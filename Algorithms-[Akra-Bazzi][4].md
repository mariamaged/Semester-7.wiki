## Chapter Notes
> Divide-and-conquer as a technique for designing algorithms dates back to at least 1962 in an article by **Karatsuba and Ofman [194]**.
> - It might have been used well before then, however; according to **Heideman**, **Johnson**, and **Burrus** [163].
>     - **C.F. Gauss** devised the first fast Fourier theorem in 1805.
>     - **Gauss' formulation** breaks the problem into smaller subproblems whose solutions are combined.\
>     &nbsp;
>  - The maximum-subarray problem in Section 4.1 is a minor variation on a problem studied by **Bentley** [43].
>  - **Strassen's algorithm** [325] caused much excitement when it was published in 1969.
>      - Before then, few imagined the possibility of an algorithm **`asymptotically faster than`** the basic **SQUARE-MATRIX-MULTIPLY** procedure.
>      - The asymptotic upper bound for matrix multiplication has been improved since then. 
>      - The **`most asymptotically efficient algorithm`** for multiplying `n x n matrices` to date, due to Coppersmith and Winograd, has a running time of <img src="https://render.githubusercontent.com/render/math?math=O(n^{2.376})">.
>      - The **`best lower bound known is just the obvious`** <img src="https://render.githubusercontent.com/render/math?math=\Omega(n^2)"> bound (obvious because we must full in <img src="https://render.githubusercontent.com/render/math?math=n^2"> elements of the product matrix.
***
	Disadvantages of Strassen's algorithm
> From a practical point of view, Strassen's algorithm is often not the method of choice for matrix multiplication, for <u>four reasons</u>:

1. **`The constant factor`** hidden in the <img src="https://render.githubusercontent.com/render/math?math=O(n^{log(7)})"> running time of Strassen's algorithm is <u>larger</u> than the constant factor in the <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^3)">-time **SQUARE-MATRIX-MULTIPLY** procedure.
2. When the matrices are sparse, methods are tailored for sparse matrices are faster.
3. Strassen's algorithm is not quite as `numerically stable` as **SQUARE-MATRIX-MULTIPLY**.
   - In other words, because of the `limited precision` of computer arithmetic on `noninteger values`, larger errors accumulate in Strassen's algorithm than in **SQUARE-MATRIX-MULTIPLY**.
4. The submatrices formed at the levels of recursion consume space.

> The latter two reasons were mitigated around 1990.
- `First problem argument:` Higham [167] demonstrated that the difference in numerical stability has been <u>overemphasized</u>.
   - Although Strassen's algorithm is too numerically unstable for some applications, it is within acceptable limits for others.\
&nbsp;
- `Second problem argument:` Bailey, Lee, and Simon [32] discuss techniques for `reducing` the **`memory requirements`** for Strassen's algorithm.
