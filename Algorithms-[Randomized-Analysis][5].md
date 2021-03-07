# Algorithms - Probabilistic Analysis and Randomized Algorithms
## 5.1 The hiring problem
	Scenario
- Suppose you want to hire a new office assistant.
- Your previous attempts at hiring have been <u>unsuccessful</u>, and you decide to use an **`employment agency`**.
   - The employment agency sends you **`one candidate`** ***each day***.
   - You **`interview`** that person and then decide either to hire that person or not.
	> You must pay the employment agency a **`small fee`** to **`interview`** one applicant.
	>- To actually hire an applicant is more costly, however, since you must <u>fire</u> your <u>current office assistant</u> and pay a **`substantial hiring fee`** to the **employment agency**.

> You are committed to having, at all times, the best possible personfor the job.
> - Therefore, you decide that, after interviewing each applicant, if that applicant is ***better qualified*** than the ***current office assistant***, you will:
>     - Fire the current office assistant.
>     - Hire the new applicant.

> **Given:** You are willing to pay the resulting price of this strategy, but you wish to estimate what that price will be.
- The PROCEDURE HIRE-ASSISTANT, given below, expresses this strategy for hiring in pseudocode.
- **Assumption:** It assumes that the candidates for the office assistant job are `numbered through 1 to n`
- The procedure assumes that you are able to, after interviewing candidate ***i***, determine whether candidate ***i*** is the <u>best candidate</u> you have seen <u>so far</u>.
- **Initialization:** To initialize, the procedure creates a `dummy candidate`, numbered **0**, who is `less qualified` than each of the other candidates.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dfm2hKZsosdXyRyMG1BdVd0Hv3Qhok4gXylOUipWqvigNAVLdS0b7hNWISVYVuBDmVgdMYDpJwzFwNZm7xIte6-Fgv0Y-STf5gNvhWn2BJ2ZLxfS2DTGFfHFTRpu931yuK1JNusVLeNvepOHMjJxMK=w956-h274-no?authuser=0)
- The **cost model** ***differs*** from the **model** described in Chapter 2.

> We focus not on the <u>running time</u> of HIRE-ASSISTANT, but instead on the **costs** incurred by ***`interviewing`*** and ***`hiring`***

> On the surface, analyzing the **cost** of this algorithm may seem very different from analyzing the <u>running time</u> of, say, <u>merge sort</u>.
> - The analysis techniques used, ***however***, are ***identical*** whether we are analyzing **cost** or **running time**.
> - In <u>either case</u>, we are `counting` the `number of times` `certain basic operations` are **`executed`**.
***
	Analysis
- **Interviewing** has a **`low cost`**, say <img src="https://render.githubusercontent.com/render/math?math=c_i">.
- **Hiring** is **`expensive`**, costing <img src="https://render.githubusercontent.com/render/math?math=c_h">.
- Letting ***m*** be the total number of people `hired`.
- The ***total cost*** associated with this algorithm is <img src="https://render.githubusercontent.com/render/math?math=O(c_in %2B c_hm)">.

> No matter how many people we hire,we always interview ***n*** candidates  and thus always incur the cost <img src="https://render.githubusercontent.com/render/math?math=c_in"> associated with interviewing.
> > We therefore concentrate on analyzing <img src="https://render.githubusercontent.com/render/math?math=c_hm">, the ***hiring cost***.
> - This quantity varies with each run of the algorithm.

- This scenario serves as a ***model*** for a ***common computational paradigm***.
- We often need to find the **`maximum`** and **`minimum`** value in a `sequence` by (1) `examining each value in a sequence` and (2) `maintaining a current "winner"`.

> The hiring problem models how often we update our notion of which element is currently winning.

### Worst-case analysis
- In the worst case, we actually hire **`every candidate that we interview`**.
- This situation occurs if the candidates come in ***strictly increasing order of quality***, in which case we hire ***n*** times, for a total hiring cost of <img src="https://render.githubusercontent.com/render/math?math=O(c_hn)">.

> Of course, the candidates do not always come in increasing order of quality.
> > In fact, we have `no idea` about the `order` in which they arrive, nor do we have any control over this order.
> - Therefore, it is natural to ask what we expect to happen in a **typical** or **average** case.

#### Probabilistic analysis
- ***Probabilistic analysis*** is the use of **`probability`** in the <u>analysis of problems</u>.

> Most commonly, we use probabilistic analysis to analyze the <u>running time</u> of an algorithm.
> - Sometimes we use it to analyze <u>other quantities</u>, such as the <u>hiring cost</u> in procedure HIRE-ASSISTANT.
- In order to perform a probabilistic analysis, we:
   - Must **`use knowledge of`**, or **`make assumptions about`**, the ***distribution of the inputs***.
   - Then we analyse our algorithm, computing an **`average-case running time`**,  where we take average over the distribution of the possible inputs.
   - Thus, we are, in effect, averaging the running time **`over all possible inputs`**.

> When reporting such a running time, we will refer to it as the ***average-case running time***.
***
> We must be very careful in deciding on the distribution of inputs.
- **For some problems,** 
   - We may **`reasonably assume something about the set of all possible inputs`**.
   - And then we can use probabilistic analysis as a technique for designing an efficient algorithm.
   - And as a means for gaining insight into a problem.
- **For other problems,**
   - We cannot describe a reasonable input distribution.
   - In these cases, we cannot use probabilistic analysis.
***
- For the hiring problem, we can assume that --> `the applicants come in random order`.

> What does that mean for this problem?
- We assume that --> `we can compare any two candidates and decide which one is better qualified`.
   - That is, there is a ***total order*** on the candidates.
   - Thus, we can rank each candidate with a **unique number** from **1** through **n**, using ***rank(i)*** to denote the rank of ***applicant i***.
   - And adopt the convention that a higher rank corresponds to a better qualified applicant.

> The ordered list **<rank(1), rank(2), rank(3), ..., rank(n)>** is a permutation of the list **<1, 2, 3, ..., n>**.
> - Saying that the applicants come in a random order is equivalent to saying this **`list of ranks`** is equally likely to be any one of the **n!** permutations of the numbers **1** through **n**.

> Alternatively, we say that the ranks form a ***uniform random permutation***; that is:
>    - Each of the **n!** permutations appears with <u>equal probability</u>.

### Randomized algorithms
> In order to use ***probabilistic analysis***, we need to know something about the `distribution of the inputs`.
> - In many cases, we know very little about the input distribution.
> > Even if we do know something about the distribution, we may not be able to model this knowledge ***computationally***.
> - Yet we often can use probability and randomness as a tool for algorithm design and analysis, by making the **`behavior of part of the algorithm random`**.
- In the **hiring problem**, it may seem as if the candidates are being presented to us in a ***random order***.
   - But we have `no way of knowing whether or not they really are`.
- Thus, in order to develop a randomized algorithm for the hiring problem, we must have ***greater control*** over the ***order*** in which we `interview the candidates`.

> We will, therefore, <u>change</u> the model <u>slightly</u>.
> - We say that the **`employment agency`** has ***n*** candidates.
> - And they send us a list of the candidates in advance.
>> On each day, we choose, randomly, which candidate to interview.
>- Although we know nothing about the candidates (besides their names), we have made a ***significant change***.
>>Instead of relying on a `guess` that the candidates <u>come to us</u> in a `random order`, we have instead **`gained control of the process`** and <u>enforced</u> a `random order`.
***
	More generally
- We call an algorithm ***randomized*** if -->
   - Its behavior is determined not only by its **`input`** but also by the **`values`** produced by a ***random-number generator***.

> We shall assume that we have at our disposal a random-number generator **RANDOM**.

> A call to **RANDOM(a, b)** return an `integer` between ***a*** and ***b***, inclusive, with each such integer ***equally likely***.
> - For example, **RANDOM(0, 1)** produces:
>     - **`0`** with 1/2 probability.
>     - **`1`** with 1/2 probability.
> - A call to **RANDOM(3, 7)** return either 3, 4, 5, 6, 7:
>    - Each with probability **`1/5`**.
- Each integer returned by **RANDOM** is ***independent*** of the integers returned on **`previous calls`**.

> You may imagine **RANDOM** as rolling a (*b - a + 1*)-sided die to obtain its **`output`**.
> - In practice, most programming environments offer a ***pseudorandom-number generator***:
>    - A `deterministic algorithm` returning numbers that "look" statistically random.
***
- When analyzing the running time of a randomized algorithm, we take:
   - The expectation of the running time.
   - **Over** the distribution of values returned by the random number generator.

> We distinguish these algorithms from those in which the **input** is **random** by referring to the running time of a randomized algorithm as an ***expected running time***.
- In general,
   - We discuss the **`average case running time`** when: <u>the probability distribution is over the inputs to the algorithm</u>.
   - We discuss the **`expected running time`** when: <u>the algorithm itself makes random choices</u>.

## 5.2 Indicator random variables
> In order to analyze many algorithms, including the hiring problem, we use ***`indicator random variables.`***
- **Indicator random variables** provide a **<u>convenient method</u>** for `converting between probabilities and expectations`.

> Suppose we are given a `sample space` *S* and an `event` *A*.
- Then the ***indicator random variable I{A}*** associated with event *A* is defined as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f5Vn0419zsEWJymItcx62I-UmGjqrqAVWKOWB1kLTnHt615jARGBAFi_2xF6RBoACa6TpRu1mwT8WidTHnHWu0DseJ1bqUdPJBJkPpqYdgwUK1IHzRxtgp9i2rf-5qpGspO0Kwgm5VveEz06JrlQiN=w1006-h95-no?authuser=0)
***
	Example
- As a simple example, let us determine the **expected number of heads** that we obtain when `flipping a fair coin`.
- Our sample space is *S = {H, T}*.
   - With *Pr{H}* = *Pr{T}* = *1/2*.
- We can then define an indicator random variable <img src="https://render.githubusercontent.com/render/math?math=X_H">, associated with the coin coming up heads, which is the event ***H***.
  - This variable counts the number of heads obtained in the flip.
  - It is `1` if the coin comes up head.
  - It is `0` otherwise.
- We write:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dz9iaRAlBOEUYfFKJxa1ZLUKhZXPQTziJGHqSRGgECbKSymzWSVIyYz_KRCg_ZgxOVPG1jjDjj06hPNAretb5M_Ti4HR0RuqWQlZx02sngJvKOalG6FbNBLswt_lhbIj2nR9pZBFM6__3GuZRMqP_l=w1006-h144-no?authuser=0)
- The expected number of heads obtained in one flip of the coin is simply the **expected values of our indicator variable** <img src="https://render.githubusercontent.com/render/math?math=X_H">:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3elYl-3alkHe3kBKGGcR5z3svxbcOPz4f9u_ee6M7xQ_UdaazIN_0n4PHwvT0OSIi-oMGggodkPSK5hraMEKTjpH3x1INFKqQt2MjzIhaJKZu0wmyuDpUSUTo4_7zpHLr0IJ4zT6PrN28b6BL3Look-=w733-h193-no?authuser=0)

> Thus the expected number of values obtained by one flip of a fair coin in ***1/2***.
> - As the following lemma shows, the **expected value of an indicator random variable** associated with an event *A* is **`equal`** to the ***probability that A occurs***.

#### *Lemma 5.1*
> Given a sample space *S* and an event *A* in the sample space *S*,
>   - Let <img src="https://render.githubusercontent.com/render/math?math=X_A = I\{A\}">.
>   - Then <img src="https://render.githubusercontent.com/render/math?math=E[x_A] = Pr\{A\}">.

#### *Proof*
- By the definition of an **indicator random variable** from equation (5.1) and the definition of expected value, we have:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cXEqcSHD1pjzfH1pV976TiljOM0lFvbGxYtPIQCk7I0KVDOhv2McB5KW4kYgpcnqaxROA1_Kn6oTAWOdF17D9TvvE8uU4VYD4sKKle5jBl4yVObDh8_H6jL1BgOXarpkU6AqgLkuWbHbQz0xr7amYR=w1006-h134-no?authuser=0)\
where <img src="https://render.githubusercontent.com/render/math?math=\overline{A}"> denotes ***S - A***, the complement of ***A***.
***
	Usage
- Although indicator random variables may seem cumbersome for an application such as `counting the expected number of heads on a flip of a single coin`, 
    - They are useful for analyzing situations in which we perform **repeated random trials**.

> For example, indicator random variables give us a simple way to arrive at the result of equation (C.37).
> - In this equation, we compute the **number** of **heads** in ***n coin flips*** by considering separately the probability of getting 0 heads, 1 head, 2 heads, n heads, etc.

> This simpler method proposed in equation (C.38) instead uses **indicator random variables implicitly**.
- Making this argument more **`explicit`**, we let <img src="https://render.githubusercontent.com/render/math?math=X_i"> be the indicator random variable associated with the event in which the *i*th flip comes up heads.
    - <img src="https://render.githubusercontent.com/render/math?math=X_i = I\{\text{the ith flip results in the event H}\}">.

> Let *X* be the ***indicator random variable*** denoting the total number of heads in the *n* coin flips, so that:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fLwAuJtY6eWQE9DcrEa4HAbI-9SVtRCi2fmJqcrYIfmnRH7S178NEA__dQPjT68bkJ88-CU4Yrb4MKwNUNlRw-a8HgH_ODC6gRfba_MWKBG_7PI6zIMaO0vhX_b94VnhFxroHpFjCKnQjHKDanjQf3=w461-h114-no?authuser=0)

> We wish to compute the **expected number of heads**, and so we take the **expectation of both sides** of the above equation to obtain:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dql6sTdkmWiGQ_pIi6Vy0EOu77nBHfZaPI5jTK0464E5p8ap5l5eYFzSEBEMgwfOz1Q4fl9qutgtvJnxWODN7OjIuHLY1aWBrgOGUZq19GprhCpijllD9z-aqxirWuJkC2GHZWkFU5V5qT1tu5JZdp=w418-h112-no?authuser=0)
- By equation (C.21)-**`linearity of expectation`**-it is easy to compute **`expectation of the sum`**:
   - It equals the sum of the expectations of the ***n random variables***.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fnlLCQxznjqWvCoQ1zyEfR96XxmSTYX3Qt4-HKSMvWTZbXefNpgwKn18hIIhVp3R0qAXXJVqZNImPJPTwwmIJBENbFpqGNf32wO8ON4ggJvcX4jkFzEXo19W2cBtBVDwH9c87jmEk9_mllYkvNS9he=w513-h351-no?authuser=0)


#### Analysis of the hiring problem using indicator random variables
- **Goal:** Returning to the hiring problem, we now wish to compute the **expected number of times** that we hire a new office assistant.
- In order to use a probabilistic analysis, we assume that the candidates arrive in a `random order`, as discussed in the previous section.

> Let ***X*** be the ***random variable*** whose `value` equals the `number of times` we hire a new office assistant.

> We shall instead use indicator variables to greatly simplify the calculation.
- To use **indicator random variables**, instead of computing E[X] by defining <u>one variable</u> associated with the number of times we hire a new office assistant,
    - We define ***n variables*** related to whether or not each particular candidate is hired.
    - In particular, we let <img src="https://render.githubusercontent.com/render/math?math=X_i"> be the **`indicator random variable`** associated with the event in which the *i*th candidate is hired.

> Thus,
> 
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ehESKGVnvjZrgD_DMcvd0Bu6i4mIk3dooJliHVsEcMvXzYU2kR8rLNd-gNc0c9wz_R5kymCRWK0M8i3uZfqMuahA9ODM3X-J3Oh8ED5BcGZ7bwdx3k15Bim1XY7SIprf7Qg51JXBmM82FyyNemUrZ_=w1006-h313-no?authuser=0)
- By **Lemma 5.1**, we have that:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cQGRR4TqG8MH2L9Er7Gnk-1DLOvTDqJTexp6Eeje3skjqbzfQFytyCdsHViuAL2PtOSpqVauwhZejg5w5iPx-cING4QqmMEldn-5AHrPVObaRDJHb0DS-4S4GJRDBqPBgdURdMoe8NzRs9xwrPxLnW=w968-h69-no?authuser=0)
> And we must therefore compute the probability that **lines 5-6** of HIRE-ASSISTANT are executed.
- Candidate *i* is hired, in **line 6**, exactly when candidate ***i*** is better than each of ***candidates 1 through i -1***.
- Because we have assumed that the candidates arrive in a random order, the ***first i candidates*** have arrived a **`random order`**.

> Any one of these first *i* candidates is *equally likely* to be the best qualified so far.
> - Candidate *i* has the probability of *1/i* of being better qualified than candidates 1 through *i - 1* and thus a probability of *1/i* of <u>being hired</u>.
- By **Lemma 5.1**, we conclude that:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fj-iM_lTfUbYHbUrIlByyyEUHgouFiM8NG4H0AH37eT687W3i5X8jddESiOk_RiNSIn5msidA8zRPjBDPhkRGGer7uuUzBW3cHx4FP-3xLrvdMzb64f1AHYMG4nMFtWkc-qZ5V-meKNfdtBI8yDwv5=w1006-h70-no?authuser=0)

> Now we can compute E[X]:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dEervGszaeds43lKgrjzz3hJFGya1nhqfr8Uy71A-cRp-CFZ8y06F11K1MlXYS8duAXn2JP3xbqvbFX70t7nd9Qs71tUS9jENhKlx6aROaq5wZ8bdZ6_PdgA-MIA1BZglefM5aKPQ-gtXXy7FoaBqp=w1006-h337-no?authuser=0)
- Even though we interview ***n*** people, we actually hire only approximately ln(n) of them, on average.

> We summarize this result in the following lemma.

#### *Lemma 5.2*
- Assuming that the candidates are presented in a random order, algorithm HIRE-ASSISTANT has an **`average case`** total hiring cost of <img src="https://render.githubusercontent.com/render/math?math=O(c_hln(n)">.

#### *Proof*
- The bound follows immediately from our definition of the hiring cost and equation (5.5), which shows that the expected number of hires is approximately ***ln(n)***

> The **`average-case`** hiring cost is a significant improvement over the worst-case hiring cost of <img src="https://render.githubusercontent.com/render/math?math=O(c_hn)">.