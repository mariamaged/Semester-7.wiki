### The Master theorem 
> The master method depends on the following theorem.

#### *Theorem 4.1 (Master theorem)*
- Let **a >= 1** and **b > 1** be `constants`.
- Let **f(n)** be a `function`.
- Let **T(n)** be defined on the `nonnegative integers by the recurrence`.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eaPrmRzO9-S3MW7OUFvake2h6_d8YXaliSw-_IILr7hqQxrVsN0gHNivLf5uJlZhn39RSBzGAVLe664egXkxQ7YsKQkA0k4kS-1UVmLgzRURH0W4KVV3GRilvTb99KlO-Y66FgNsaZnnyE06s6TGwy=w997-h61-no?authuser=0)\
where we interpret n/b to mean either <img src="https://render.githubusercontent.com/render/math?math=\lfloor{n/b}\rfloor"> or <img src="https://render.githubusercontent.com/render/math?math=\lceil{n/b}\rceil">. Then T(n) has the following **asymptotic bounds**.
1. If **f(n)** = <img src="https://render.githubusercontent.com/render/math?math=O(n^{log_b(a-\epsilon)})"> for some constant <img src="https://render.githubusercontent.com/render/math?math=\varepsilon > 0">, then **T(n)** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^{log_b(a)})">.
2. If **f(n)** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^{log_b(a)})">, then **T(n)** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^{log_b(a)}log(n))">.
3. If **f(n)** = <img src="https://render.githubusercontent.com/render/math?math=\Omega(n^{log_b(a %2B \epsilon)})"> for some constant <img src="https://render.githubusercontent.com/render/math?math=\epsilon > 0">, and if <img src="https://render.githubusercontent.com/render/math?math=af(n/b) <= cf(n)"> for some constant `c < 1` and all sufficiently ***large n***, then **T(n)**  = <img src="https://render.githubusercontent.com/render/math?math=\Theta(f(n))">.

> Before applying the master theorem to some examples, let's spend a moment trying to understand what it says.
> - In each of the three cases, we compare the function f(n) with the function <img src="https://render.githubusercontent.com/render/math?math=n^{log_b(a)}">.
> - Intuitively, the **`larger`** of the **`two functions`** determines the solution to the recurrence.
>     - If, as in <u>case 1</u>, the function <img src="https://render.githubusercontent.com/render/math?math=n^{log_b(a)}"> is the ***larger***, then the solution is **T(n)** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^{log_b(a)})">.
>     - If, as in <u>case 2</u>, the two functions are the same size, we multiply by a logarithmic factor, and the solution is **T(n)** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^{log_b(a)}log(n)) = \Theta(f(n)log(n))">.
>     - If, as in <u>case 3</u>, the function f(n) is the larger, then the solution **T(n)** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(f(n))">.

> Beyond this intuition, you need to be aware of some technicalities.
- In the <u>first case</u>, not only must ***f(n)*** be smaller than <img src="https://render.githubusercontent.com/render/math?math=n^{log_b(a)}">, it also must be ***polynomially smaller***. 
  - That is, ***f(n)*** must be ***asymptotically smaller*** than <img src="https://render.githubusercontent.com/render/math?math=n^{log_b(a)}"> by a factor of <img src="https://render.githubusercontent.com/render/math?math=n^{\epsilon}"> for some constant <img src="https://render.githubusercontent.com/render/math?math=\epsilon > 0">.
- In the <u>third case</u>, not only must ***f(n)*** be larger than <img src="https://render.githubusercontent.com/render/math?math=n^{log_b(a)}">, it also must be ***polynomially larger***.
   - In addition satisfy the **"regularity"** condition that <img src="https://render.githubusercontent.com/render/math?math=af(n/b) <= cf(n)">.
   - This condition is satisfied by most of the polynomially bounded functions that we shall encounter.

> Note that the three cases do not cover all the possibilities for ***f(n)***.
> - `First exception:` There is a gap between `case (1)` and `case (2)` when ***f(n)*** is smaller than <img src="https://render.githubusercontent.com/render/math?math=n^{log_b(a)}"> but not polynomially smaller.
> - `Second exception:` Similarly, there is a gap between `case (2)` and `case (3)` when ***f(n)*** is larger then <img src="https://render.githubusercontent.com/render/math?math=n^{log_b(a)}"> but not polynomially larger.

- **<u>Conclusion</u>:** If the function ***f(n)*** falls into one of these gaps, or if the regularity condition in case 3 fails to hold, you cannot use the master method to solve the recurrence.

### Using the master method
- To use the master method, we simply determine which case (if any) of the master theorem applies and write down the answer.
***
	As a first example (case 1)

- Consider:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cvVoPu_K0JszGYmS-z-0CCVQkkZfKWLSLoNYaAPh0hQnk8j4vLMuWF8fpXBfavEUQIXveSPa0QK0os35PqlY2zLjpAoY6MLUsNyTUgar2LQzEmJpX5Qx7I-ihF9GfunSfo2Z-MO5HLfXuAbtYpaS7z=w260-h53-no?authuser=0)
- For this recurrence, we have:
   - **a = 9**.
   - **b = 3**.
   - **f(n) = n**.
   - And thus we have that <img src="https://render.githubusercontent.com/render/math?math=n^{log_b(a)} = n^{log_3(9)} = \Theta(n^2)">.
   - Since ***f(n)*** = <img src="https://render.githubusercontent.com/render/math?math=O(n^{log_3(9) - \epsilon})">, where <img src="https://render.githubusercontent.com/render/math?math=\epsilon"> = 1, we can apply case 1 to the master theorem and conclude that the solution is ***T(n)*** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)">.
***
	Second example (case 2)
- Now consider:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eX736dD1ToINcnnybf9pDork2oxJmc2M90ipOx1Q6zpm0E53z9qTpZNyqbnZlEHvBkpaXzDYeWcWvWRwePsyzne-GgP6iUhxpjM9qGboa8El4w7Zf4ddhD4YlWmWRD7SiDxNWxv_j_v6c9j8vQ9oDf=w253-h43-no?authuser=0)
- In this recurrence we have:
   - **a = 1**.
   - **b = 3/2**.
   - **f(n) = 1**.
   - And thus we have that <img src="https://render.githubusercontent.com/render/math?math=n^{log_b(a)} = n^{log_{3/2}(1)} = n^0 = 1">.
   - Case 2 applies, since ***f(n)***  = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^{log_b(a)} = \Theta(1)">, and thus the solution to the recurrence is ***T(n)*** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(log(n))">.
***
	Third example (case 3)
- Now consider:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dpuQsLjXC5nMbiyRBgZ2Hg6K9A-Obeb1PJtc2plrJ5-7wnS0rOe1hGsPwOcuXS1dIjkvgSBC5yJRSkhv6laeajyG1tK3oFPCt4bc0uoe4TKPQu7Tx7SZzqRDLm-PAihdQA0LT5RJnYCvhcJCFf7c6o=w339-h54-no?authuser=0)
- In this recurrence we have:
  - **a = 3**.
  - **b = 4**.
  - **f(n) = nlog(n)**.
  - And <img src="https://render.githubusercontent.com/render/math?math=n^{log_b(a)} = n^{log_4(3)} = O(n^0.793)">.
  - Since ***f(n)*** = <img src="https://render.githubusercontent.com/render/math?math=\Omega(n^{log_4(3) %2B \epsilon})">, where <img src="https://render.githubusercontent.com/render/math?math=\epsilon \approx 0.2">, case 3 applies if we can show that the regularity condition holds for ***f(n).***
  - For sufficiently large *n*, we have that <img src="https://render.githubusercontent.com/render/math?math=af(n/b) = 3(n/4)log(n/4) <= (3/4)nlog(n) = cf(n)"> for **c = 3/4**.
  - Consequently, by case 3, the solution to the recurrence is ***T(n)*** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(nlog(n))">.
***
	Example 4 (no case)
- Consider:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dHJ2AuuCQEKr7TfBPPsiQPNBORzClXhNJOLYbHfnBdn5N23PyRHTLGZULHBQuAFkxpoZOmWGclk-2tZ1_YoUPSyJVnCMdmHSDXUbwvhp9GRj3ckLwkFtEUlWlSIvfxmGLGUe1tGwi1oYYlw5mtfRaF=w323-h54-no?authuser=0)
- In this recurrence we have:
   - **a = 2**.
   - **b = 2**.
   - **f(n) = nlog(n)**.
   - And <img src="https://render.githubusercontent.com/render/math?math=n^{log_b(a)} = n^{log_2(2)} = n">.\
   &nbsp;
   - You might mistakenly think that case 3 should apply, since ***f(n)*** = nlog(n) is asymptotically larger than n.
   - **`The problem`** is that it is not ***polynomially larger***.
   - The ratio <img src="https://render.githubusercontent.com/render/math?math=f(n)/n^{log_b(a)} = (nlog(n))/n = log(n)">.
   - Log(n) is asymptotically less than <img src="https://render.githubusercontent.com/render/math?math=n^\epsilon"> for any positive constant <img src="https://render.githubusercontent.com/render/math?math=\epsilon">.

> Consequently, the recurrence falls into the gap between `case (2)` and `case (3)`.
***
	Example 4 (Recurrence 4.7)
- Consider:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eXpmErlFBgEwgl0XDITwVwh1U036-k19495-_qMu1MYq1mfSgghcZ24zeiVy7I1EOCjRDjhWJoKZ0M5_2liPoi8lYUeB4vzOqgTLU-bnYvYsDf5O72AcmDuuuaa-vh5ek-GWEUF4iZ8WdmssTkkYiK=w287-h56-no?authuser=0)
- This recurrence characterizes the running times of the **divide-and-conquer algorithm** for both the **`maximum-subarray problem`** and **`merge sort`**.
- In this recurrence we have:
   - **a = 2**.
   - **b = 2**.
   - **f(n)** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)">.
   - And thus we have that <img src="https://render.githubusercontent.com/render/math?math=n^{log_b(a)} = n^{log_2(2)} = n">.
   - Case (2) applies, since ***f(n)*** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)">, and so we have the solution ***T(n)*** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(nlog(n))">.
***
	Example 6
- Consider:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cjjpbRoJqfvxLx6tvIoU52xqlKu-ZFUDyna2Oc-3lkTjV4xDKVoFjjoQ3dzXEzyotJKZS7YDnDNRpJXIbp6_clbgoqgv8tEBHAE6byjf67Dkfu2JwqroLChIHHQSHBYHtcAQrN_EWW7wljqRN7zICY=w304-h55-no?authuser=0)
- This recurrence describes the running time of the **first divide-and-conquer algorithm** that we saw for **`matrix multiplication`**.
- In this recurrence we have:
   - **a = 8**.
   - **b = 2**.
   - **f(n)** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)">.
   - And so <img src="https://render.githubusercontent.com/render/math?math=n^{log_b(a)} = n^{log_2(8)} = n^{3}">.
   - Since <img src="https://render.githubusercontent.com/render/math?math=n^3"> is polynomially larger than ***f(n)*** (that is ***f(n)*** = <img src="https://render.githubusercontent.com/render/math?math=O(n^{3-\epsilon})"> for <img src="https://render.githubusercontent.com/render/math?math=\epsilon = 1">), case 1 applies.
   - And ***T(n)*** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^3)">.
***
	Example 6 
- Consider:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cHzjBMSFNCoRZfqifRmI3cee6TM9a3yQBD4OZwBswYnoZTxU1GS6dZLTC5S40AGVYFQROL1uDJtQdtDhUDe1XHjVpFdibyouOfq00s069X8cpTV9CCJPPWxpYUH-rqrmm8OIV6CwUnnra0UaeRMky-=w300-h37-no?authuser=0)
- This recurrence describes the running time of **`Strassen's algorithm`**.
- In this recurrence we have:
   - **a = 7**.
   - **b = 2**.
   - **f(n)** =  <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^2)">.
   - And thus <img src="https://render.githubusercontent.com/render/math?math=n^{log_b(a)} = n^{log_2(7)}">.
   - Rewriting <img src="https://render.githubusercontent.com/render/math?math=log_2(7)"> as log(7) and recalling that 2.80 < log(7) < 2.81, we see that ***f(n)*** = <img src="https://render.githubusercontent.com/render/math?math=O(n^{log(7 - \epsilon)})"> for <img src="https://render.githubusercontent.com/render/math?math=\epsilon = 0.8">.
   - Again, case 1 applies, and we have the solution ***T(n)*** = <img src="https://render.githubusercontent.com/render/math?math=\Theta(n^{log_2(7)})">.
