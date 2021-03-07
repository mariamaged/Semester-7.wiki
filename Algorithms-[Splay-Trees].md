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