# Algorithms - Splay Trees
## 4.5 Splay Trees
> The splay tree does not use any ***explicit*** ***ranks*** or ***rules*** to enforce its ***balance***.

> Instead, it applies a certain ***move-to-root operation***, called ***splaying***, <u>after every access</u>.
>   > In order to keep the search tree <u>balanced</u> in an <u>amortized sense</u>.
- The splaying operation is performed at the **`bottomest node x`** reached during an:
   - Insertion.
   - Deletion.
   - Even a search.
> The surprising thing about splaying is that it allows us to guarantee **`amortized running times`** for insertions, deletions, and searches that **`logarithmic`**.

> The structure of a ***splay tree*** is simply a ***binary search tree T***.
> - In fact, there are ***no additional***:
>     - Height.
>     - Balance.
>     - Color labels.\
>     that we associate with the nodes of this tree.

### Splaying
- Given an internal node *x* of a binary search tree *T*, we ***splay*** *x* by moving *x* to the root of *T* `through a sequence of restructurings`.

> The particular restructuring we perform are important, for it is not sufficient to move ***x*** to the root of ***T*** by `just any sequence of restructurings`.
- The specific operation we perform to move ***x*** depends upon:
   - The **`relative positions`** of ***x***.
   - It parent ***y***.
   - (If it exists) ***x***'s grandparent ***z***.

> There are three cases that we have to consider.
1. ***zig-zig*** -->
   - The node ***x*** and its parent ***y*** are both `left` or `right` **children**.
   - We replace ***z*** by ***x***, making:
   - ***y*** a child of ***x*** and ***z*** a child of ***y***.
   - While maintaining the `inorder relationships` of the nodes in *T*.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fzhxDWFZBdvmdRtmqkzDaVx2awbYn0BZN3xnxaWC41qBOnxrGzFPTZQ1VMRNLKwr0185QSt6B_mqu00JpuHyVSQrFhUjr8G5aLBnykDYQdeEkpIfddJGoioc79GbAo-vNChQSIeX46IjmkSVGm_usB=w1006-h461-no?authuser=0)
2. ***Zig-zag*** -->
   - One of ***x*** and ***y*** is a `left child` and the other is a `right child`.
   - In this case, we replace ***z*** by ***x*** .
   - Make ***x*** have as its children the nodes ***y*** and ***z***.
   - While maintaining the `inorder relationships` of the nodes in *T*.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eo_dfp7yjyv0tTXlNoRllrH6uY3VW7IUp4H7_aBFB3CA0HIlzXYISQjaZu7hbur_uFO_3YXzVnML_GBbuJiAlX2QiECJhGybYCPFQzuAe9aiYNyH5mtH4eTcvSxzDiP4Isv1KOT6l-Dc4mHx0IBkNy=w1006-h324-no?authuser=0)

3. ***Zig*** -->
   - ***x*** does not have a grandparent.
   - <u>Or</u> we are not considering ***x***'s grandparent for some reason.
   - In this case, we rotate ***x*** over ***y***.
   - Making ***x***'s children be the node ***y*** and one of ***x***'s former children ***w***.
   - So as to maintain the `relative inorder relationships` of the nodes in *T*.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e-X46uvfP78lpVOMHCD_ttgH9RW3pyIVhJuwFWncRlgaFYKl6Kv1FOJG5e4872fLgNMvA09hHF4XrQEp7zZo7jZFhmUaff-y_Dpwymb-JDKK5pTS3RXxjs4fW2sXHsqxVXC0DAaJrGxmsEHit_AB-4=w1006-h369-no?authuser=0)
***
	Conclusion
- **Option 1:** We perform a **zig-zig** or a **zig-zag** when ***x*** has a `grandparent`.
- **Option 2:** We perform a **zig** when ***x*** has a `parent` but `not a grandparent`.

> A ***splaying*** steps consists of repeating these restructurings at ***x*** until ***x*** becomes the root of ***T***.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e06KyJ10Jwe1xlhCsd7DIPEygBnvPJu6ZvTw4Q05tE12p_ZLerYbQ4KUzKN1PJviScDC9hCW587zaXuZHccMiKcnMY0g08WAP7U6zRPvIEmsnXYWL-M5aV9_wC1KQsYKhTN8HTzlpHZao-quhJr_ox=w818-h351-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f9Qd7WOpveSKoLcI7qJueaNPWUHtaLoss7iJDGQMpGJGL-l3sxhs9Gj1pvjwWvPTxwhw5MG9h7u1T6mXfb6-XKWtQ25f-AOvQCfcvajig2VgTBbs-36H4q1kIjp8gNzKWpCHeEjzqbc9xIwXW5Sxn3=w924-h341-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dF7X0GEqmh99mMKyTbFrc7jpYXmReEQYOdl1Gu2PEcNbuw3Sb1Bn0kE-std5hcSNQeKvv3SmKuq0aBzWn4UtnLVNFQEXSCZTprd66c_nw6zce9RtC_bTSOXAHIuvnROeaeNQV5whJm199AKhrfQCy8=w891-h402-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fdrVmEeg5mwShk6JRC-zqlCFZu-cvbi0egKeHCRR35sBVwil_RMvcAThQCUpELC0LFIKt920xG4R7lcuC8kbgzR2ERTGbjLAusxWRELpechB0y_IN-rKasSXYMEQag_BiZF8-7Dd2qtM830m6IqxJl=w954-h298-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fRhwh1AUmPuiLESdNdmGEsAAijQurYhpx93O1w6Owv3ChRaihsY8ojFA-3wkjV0NAkQwrnl3Msfy6OAwH_pEQvtiW-IYyBe0j6vW4HCo7whM08GYkQjILGkmB1Ofbb4LwWEzENcH8sBDL57l6b_mKv=w1006-h277-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dCQLafZJTHUzDEhl5LxTy8ywmHJmVhFC3IcikXVGoW1jAGKC6Ef4uW9D-KkCL_VEd8aqKFE8qKluCw-CqpEBhrYvXR34pqzzuowoPFfK8_gghBzAHFdS1Qo4sqDVQBpnqOLdJWhqcKcjPCfhx2s1Im=w1006-h448-no?authuser=0)
***
- After a **zig-zig** or a **zig-zag**, the ***depth*** of ***x*** **`decreases`** by **`two`**.
- After a **zig**, the ***depth*** of ***x*** **`decreases`** by **`one`**.

> Thus, if ***x*** has depth ***d***, splaying ***x*** consists of a `sequence` of:
>    - <img src="https://render.githubusercontent.com/render/math?math=\lfloor{d/2}\rfloor"> zig-zigs and/or zig-zags.
>    - One final zig (<u>if d is odd</u>).

> Since a single ***zig-zig***, ***zig-zag***, or ***zig*** affects a <u>constant number of nodes</u>, it can be done in ***O(1) time***.
> - Thus, splaying a node ***x*** in a **`binary search tree T`** takes time <img src="https://render.githubusercontent.com/render/math?math=O(d)">, where ***d*** is the ***depth*** of ***x*** in ***T***.
> - In other words, the time for performing a splaying step for a node ***x*** is <u>asymptotically</u> the <u>same</u> as the <u>time needed</u> just to reach that node in a **`top-down search`** from the root of *T*.

#### When to Splay
> The rules that dictate when splaying is performed are as follows:
1. When ***searching*** for key ***k***.
    - If ***k*** is found at node ***x***, we splay ***x***.
    - Else we splay the ***parent*** of the ***external node*** at which the `search terminates unsuccessfully`.
    > For example, the splaying in Figures 4.22 and 4.23 would be performed after:
   >   - Searching successfully for key 14.
   >   - Searching unsuccessfully for key 14.5.
2. When ***inserting*** key ***k***.
    - We splay the newly created internal node where ***k*** gets inserted.
    > For example, the splaying in Figures 4.22 and 4.23 would be performed if 14 were the newly inserted key.
    > - We show a sequence of insertions in a splay tree in Figure 4.24.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dozuQb75hp-MoNb62_kpj3zzvQcXyEVe9WNG1mG5nBtdVHAjWVO-RNhgP1qvFbwV5BP3C55qqUk1I55EqX1mUXDs6Joofn7l0lemlGPu9Tgpv3xO2MqO6GfOgroHzWDBbQMGRuv2jv0KwJ65B9GJyB=w623-h516-no?authuser=0)
3. When ***deleting*** key ***k***, 
   - We splay the parent of the node ***w*** that gets removed.
   - That, ***w*** is either the node storing ***k*** or one of its ***descendants***.
   > An example of splaying following a deletion is shown in Figure. 4.25.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dYocba3YQyy4iqlpHydKHoBIWmwLg4wGrmLadVccgChsL5R80I7ZizhDoptw2NvoT_63mjJawbcT-JhzXCIf0V8Cuhuwa9PkO_FdbEN71m_f6I9s2maNTMltBzsl2tKKIfaAx595KIhdHj0lQtQ_Hd=w557-h534-no?authuser=0)
- In the **`worst case`**, the ***overall running time*** of a:
   - Search.
   - Insertion.
   - Deletion.\
   in a splay tree of ***height h*** is *O(h)*, since the node we splay might be the <u>deepest node in the tree</u>.
> Moreover, it is possible for ***h*** to be <img src="https://render.githubusercontent.com/render/math?math=\Omega(n)">, as shown in Figure 4.24.

> Thus, from a **`worst point of view`**, a splay tree is not an **`attractive data structure`**.

#### Amortized Analysis of Splaying
> In spite of its <u>poor worst-case performance</u>, a splay tree performs well in an **amortized sense**.
- That is, in a **`sequence of intermixed searches, insertions, and deletions`**, each operation taken **`on average logarithmic time`**.

> We note that the time for performing a search, insertion, or deletion is ***proportional*** to the time for the associated splaying.
 - Hence, in our analysis, we consider only the **`splaying time`**.
***
- Let ***T*** be a splay tree with ***n*** keys.
- Let ***v*** be a node of ***T***.
- We define the ***size n(v)*** of ***v*** as the `number of nodes` in the `subtree` rooted at ***v***.
  - Note that the size of an `internal node` is **`one more than`** the **`sum`** of the **`sizes`** of its **`two children`**.
- We define the ***rank r(v)*** of a node ***v*** as the <u>logarithm in base 2</u> of the size in ***v***.
   - That is, r(v) = log(n(v)).
> Clearly, the <u>root</u> of *T* has the maximum size --> **2n + 1** and the maximum rank --> **log(2n + 1)**.

> While <u>each external node</u> has size --> **1** and rank --> **0**.
***
- We use <u>cyber-dollars</u> to pay for the work we perform in splaying a node ***x*** in ***T***.

> And we assume that <u>one cyber-dollar</u> pays for a **zig**.

> While <u>two cyber-dollars</u> pay for a **zig-zig** and **zig-zag**.

> Hence, the cost of ***splaying a node*** at ***depth d*** is <u>d cyber-dollars</u>.
- We keep a `virtual account`, storing <u>cyber-dollars</u>, at each internal node of ***T***.
> **Note:** that this account exists only for the purpose of our amortized analysis, and does not need to be included in a data structure implementing the splay tree *T*.

> When we perform splaying, we pay a **`certain number of cyber-dollars`** (the exact value will be determined later).
- We distinguish three cases:
1. **If the payment is equal to the splaying work** -->
   - Then we use it all to pay for the splaying.
2. **If the payment is greater than the splaying work** -->
   - We deposit the excess in the accounts of several nodes.
3. **If the payment is less than the splaying work** -->
   - We make withdrawals from the accounts of several nodes to cover the deficiency.

> We show that a payment of ***O(log(n))*** cyber-dollars ***per operation*** is sufficient to keep the <u>system working</u>.
>    > That is, to ensure that <u>each node</u> keeps a <u>nonnegative account balance</u>.

> We use a scheme in which ***transfers*** are made between the ***accounts*** of the nodes to ensure that there will always be <u>enough cyber-dollars to withdraw</u> for paying for splaying work when needed.
***
	Invariant
- We also maintain the following invariant:
   - ***Before and after a splaying, each node v of T has r(v) cyber-dollars***.
> **Note:** the invariant does not require us to endow an empty tree with any cyber-dollars.
- Let ***r(T)*** be the **`sum`** of **`the ranks`** of all the nodes of ***T***.
- To preserve the invariant after a splaying, we must make a **`payment`** equal to --> **`the splaying work plus the total change in r(T)`**.

> **Note:** We refer to a single zig, zig-zig, zig-zag operation in a splaying as a ***splaying substep***.

> **Note:** Also, we denote the rank of a node ***v*** of ***T*** before and after a splaying step with ***r(v)*** and ***r'(v)*** respectively.
- The following lemma gives an <u>upper bound</u> on the change of ***r(T)*** caused by a single splaying substep.

#### Lemma 4.10
- Let <img src="https://render.githubusercontent.com/render/math?math=\delta"> be the variation of ***r(T)*** caused by a single splaying substep (a zig, zig-zig, zig-zag) for a node ***x*** in a splay tree ***T***.

> We have the following:
- <img src="https://render.githubusercontent.com/render/math?math=\delta <= 3(r'(x) - r(x)) - 2"> if the **substep** is a **zig-zig** or **zig-zag**.
- <img src="https://render.githubusercontent.com/render/math?math=\delta <= 3(r'(x) - r(x)) - 2"> if the **substep** is a **zig**.

#### Proof
> We shall make use of the following mathematical fact (see Appendix A):
- If **a > 0, b > 0, and c > a + b**, then:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fQD1hiBc_XZeNWQLoZMTq_wdRv3xSl6CAg3nQiHGjeIM3Vjgmab103jjZ33p0wfemSfTkxo4CKys3E5nk93JknyU5XclphMPYpMxBxBkYMOiCLJUYuLmHj_fVx0qVj0bDbrMRNe5mm761unHcBcT4w=w979-h56-no?authuser=0)

> Let us consider the change in ***r(T)*** caused by each type of splaying substep.
***
	zig-zig
- Since the size of each node is **`one more than the size of its children`**, note that only the ranks of ***x***, ***y***, and ***z*** change in a zig-zig operation.
   - Where ***y*** is the parent of ***x***.
   - Where ***z*** is the parent of ***y***.
- Also, 
   - ***r'(x) = r(z)***
   - ***r'(y) <= r'(x)***
   - ***r(y) >= r(x)***
- Thus,

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eNBtBnwjQJWeuP8nDmeinFPe0OffKLWLUxjT8YB2fOyrAqO8SpzCYY1V1hWHVtrItWNPHuDny9VN8R8Cmy8kVLnxud1MFCFHiHUOyKFJAcsSUSI1lW0cKSNFg5G0kPb83R7dJTmfLGrRF7Yox27NX2=w906-h135-no?authuser=0)
- Also, ***n(x) + n'(z) <= n'(x)***
- Thus, by 4.3, ***r(x) + r'(z) <= 2r'(x) - 2*** --> ***r'(z) <= 2r'(x) - r(x) -2***
- This inequality and 4.4. imply:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ec-vM-oSHhgaerVp6hb97Mgp0UIm7ZgpUhHcmYzBLOUta8boQd3afkrmJlxy58rHpe330zXdwGHQuHn8orASTmd_eckV4QVCTks6Rmdr1eaI1CpqLUEPLGAntzvQ9NIF4ZhC2a3SK0qBCZ7LX4pPFN=w604-h91-no?authuser=0)
***
	zig-zag
- Again, by the definition of size and rank, only the ranks of ***x***, ***y***, and ***z*** change.
   - Where ***y*** denotes the parent of ***x***.
   - Where ***z*** denotes the parent of ***y***.
- Also,
   - ***r'(x) = r(z)***
   - ***r(y) >= r(x)***
- Thus, 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3da560XFw9Ne1nCiJa3_md2E7KPWSB0l37gliXSpxJrlmx6OWO87h8IK8uV-UxYRnmi5gOZvOGiLLI-WgfQe5e4NWJwX5JQlCYl0sOigIzl1uVJbDvgoLViQdQUlU9_AZ07rZwzqTPO7jMr-8SjH71j=w945-h128-no?authuser=0)
- Also,
   - ***n'(y) + n'(z) <= n'(x)***
- Thus, by 4.3, 
   - ***r'(y) + r'(z) <= 2r'(x) -2***
- This inequality and 4.5 imply:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ck65_Fz0dvv-6R_c7Ktvgvuc5J_wGPZRL6k37SOYA4TQPYtVk_pynsFtP9xfSBpnnBQBS8EwLc6u-ovHYcjpiXTHr7YL_0aXTeyzKsRrJISyXX4OtFpmIfQWLKKXigBvDZ70EyShi0fCJ5piUs1i52=w923-h98-no?authuser=0)
***
	Zig
- In this case, only the ranks of ***x*** and ***y*** change.
   - Where ***y*** denotes the parent of ***x***.
- Also,
   - **r'(y) <= r(y)**.
   - **r'(x) >= r(x)**.
- Thus,

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fThwfsD-v0iPUevhLLJfw0IdkFJbv2hZz-3cUlcADFmGol8U1CfMeH1ICHOQKGySKkvEfRjTLJ_MJSwC2rCVVWRHPTtCJu92U7Lim2gcqv9Bx8WXrySjTVCnLFM2VXZ8eX00SMilpTeQwifI_4Tq3x=w962-h185-no?authuser=0)

> We can now bound the total variation of ***r(T)*** caused by splaying a node ***x***.

#### Theorem 4.11:
- Let *T* be a splay tree with root *t*.
- Let <img src="https://render.githubusercontent.com/render/math?math=\triangle"> be the total variation of ***r(T)*** caused by splaying a node ***x*** at depth ***d***.
- We have:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fakaTJ-nMgHdjUSMKHZTheYAiO63mZyPronOm4SPfEGMqlRBGGnqH7wCw61jf4J5FZcsttvfehJSMSMGQB4wxbTPwtz_7JVh6jEzwrqSayChKewuqSmFhfoPeIoGPMafFhhnDwtFJkbrOZ2myvalRy=w993-h56-no?authuser=0)

#### Proof:
- Splaying node ***x*** consists of <img src="https://render.githubusercontent.com/render/math?math=p=\lfloor{d/2}\rfloor"> splaying substeps:
   - Each of which is a **zig-zig** or a **zig-zag**, except possibly the last one, which is **zig** if ***d is odd***.
- Let <img src="https://render.githubusercontent.com/render/math?math=r_0(x) = r(x)"> be the <u>initial rank</u> of ***x***.
- And for ***i = 1, ..., p*** --> 
   - Let <img src="https://render.githubusercontent.com/render/math?math=r_i(x)"> be the rank of ***x*** after the *i*th substep.  
   - Let <img src="https://render.githubusercontent.com/render/math?math=\delta_i"> be the variation of ***r(T)*** caused by the *i*th substep.

> By **Lemma 4.10**, the total variation <img src="https://render.githubusercontent.com/render/math?math=\triangle"> of ***r(T)*** caused by splaying node ***x*** is given by:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fTOdfURfso7xAZ9TN_7HfYYCUFav4ZKCTDXQQ8s71ma3iFhVEdj0BtEyXf4QHC--7Y5lyfHFn3e22wmjGKurlir0VEwzThQ5HKX9-3v2GVvT5vlrTq6nfeWWrogJmzGzxUwsWGHH0UtUmir4xs2daq=w926-h297-no?authuser=0)
- By Theorem 4.11, if we make a payment of **3(r(t) - r(x)) + 2** cyber-dollars toward the splaying of node ***x*** --> 
   - We have enough cyber-dollars to maintain the invariant.
   - Keeping ***r(v)*** cyber-dollars at each node ***v*** in ***T***.
   - And pay for the entire splaying work, which costs ***d*** dollars.

> Since the size of the root ***t*** is ***2n + 1***, its rank ***r(t) = log(2n + 1)***
>  - In addition, we have ***r(x) < r(t)***
>  - Thus, the `payment` to be made for `splaying` is ***O(log(n))*** cyber-dollars.
