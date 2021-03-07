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