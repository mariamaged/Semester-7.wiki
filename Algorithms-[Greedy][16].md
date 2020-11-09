# Algorithms - Greedy Algorithms
> Algorithm for **optimization problems** typically go through a `sequence of steps`, with a `set of choices` at each step.
- **Note 1:** For many optimization problems, using dynamic programming is an overkill; simpler, more efficient algorithms will do.
- **Note 2:** Greedy algorithms do not always yield optimal solutions, but for many problems they do.
> A ***greedy algorithm*** always makes the choice that looks best at the moment.
> > That is, it makes a ***locally optimal choice*** in the hope that this choice will lead to a ***globally optimal solution***.

## 16.1 An activity-selection problem
- Our first example is:
   - **The problem:** of `scheduling several competing activities` that `require exclusive use of a common resource`.
   - **The goal:** of selecting a **`maximum-size set`** of **`mutually compatible`** activities.
> Suppose we have a set <img src="https://render.githubusercontent.com/render/math?math=S = \{a_1, a_2,...,a_n\}"> of ***n*** proposed activities that wish to use a `resource`, such as a `lecture hall`, which can serve only one activity at a time.
> > Each activity <img src="https://render.githubusercontent.com/render/math?math=a_i"> has a ***start time*** <img src="https://render.githubusercontent.com/render/math?math=s_i"> and a ***finish time*** <img src="https://render.githubusercontent.com/render/math?math=f_i">, where <img src="https://render.githubusercontent.com/render/math?math=0<=s_i<f_i<\infty">.
> - If selected, activity <img src="https://render.githubusercontent.com/render/math?math=a_i"> takes place during the **`half open interval`** <img src="https://render.githubusercontent.com/render/math?math=[s_i,f_i)">.
> - Activities <img src="https://render.githubusercontent.com/render/math?math=a_i"> and <img src="https://render.githubusercontent.com/render/math?math=a_j"> are **`compatible`** if the intervals <img src="https://render.githubusercontent.com/render/math?math=[s_i,f_i)"> and <img src="https://render.githubusercontent.com/render/math?math=[s_j,f_j)"> do not overlap.
> - That is, <img src="https://render.githubusercontent.com/render/math?math=a_i"> and <img src="https://render.githubusercontent.com/render/math?math=a_j"> are **`compatible`** if <img src="https://render.githubusercontent.com/render/math?math=s_i>=f_j"> or <img src="https://render.githubusercontent.com/render/math?math=s_j>=f_i">.

> We assume that the activities are sorted in **monotonically increasing order** of finish time:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eZs-9nJ6nw2peMsWIkyMEnfxkHiOXnFPrksrLeK-f5n2Str1bijQSua9_xQCtII26LRPY-KFqJumjORxFBDIxeEGcaNXfknM5FaoIPq7kj_ktPXmC7QU59x702Wtrb8_4af14s44zfXNUK-HBeo4a5=w868-h49-no?authuser=0)

#### Example
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3feRyUyX2xmsJ4XXeBLiLZFhN-486lwnQpCCn_jk3VtD5xd-v4Gja596LKNPMjWR9_Pgi9WB1ZKQIda8fbyF06uYOZItOSV2UmHyDMHF9CrX0PgfvQHky-AR40EbNetyV2bN0PWWn8ovjPTURpVINfF=w517-h86-no?authuser=0)
- For this example, the subset <img src="https://render.githubusercontent.com/render/math?math=\{a_3,a_9,a_11\}"> consists of mutually compatible activities.
   - It is not a **maximum subset**, however.
   - Since the subset <img src="https://render.githubusercontent.com/render/math?math=\{a_1,a_4,a_8,a_11\}"> is one of the largest subsets of mutually compatible activities.
   - Another one of the largest subsets is <img src="https://render.githubusercontent.com/render/math?math=\{a_2,a_4,a_9,a_11\}">.
***
	How will we think about the solution?
1. We start by thinking about a ***dynamic-programming*** solution, in which we consider `several choices` when determining `which subproblems` to use in an optimal solution.\
&nbsp;
2. We shall then observe that we need to consider `only one choice`-the ***greedy choice***-and that when we make the greedy choice, `only one subproblem remains`.
    - Based on these observations, we shall develop a ***recursive greedy algorithm*** to solve the activity-scheduling problem.
    - We shall complete the process of developing a greedy solution by converting the ***recursive algorithm*** to an ***iterative one***.

### 1. The optimal substructure of the activity-selection problem
> Let us denote by <img src="https://render.githubusercontent.com/render/math?math=S_{ij}"> the set of activities that:
>   1. `Start` after activity <img src="https://render.githubusercontent.com/render/math?math=a_i"> `finishes` .
>   2. `Finish` before activity <img src="https://render.githubusercontent.com/render/math?math=a_j"> `starts`.
- Suppose that we wish to find a **`maximum set of mutually compatible activities`** in <img src="https://render.githubusercontent.com/render/math?math=S_{ij}">.
   - Suppose further that such a maximum set is <img src="https://render.githubusercontent.com/render/math?math=A_{ij}"> which includes some activity <img src="https://render.githubusercontent.com/render/math?math=a_k">.

### 2. Making the greedy choice
> What if we could choose an activity to add to our optimal solution without having to first solve all the subproblems?
- **Advantage:** that could save us from having to consider all the choices inherent in **`recurrence`**.
> What do we mean by the greedy choice for the activity-selection problem?
- **Intuition** suggests that we should an activity that `leaves the resource available for as many other activities` as possible.
   - Now, of the activities we end up choosing, `one of them` must be `the first one to finish`.
   - Out intuition tell us, therefore, to choose the activity in *S* with the ***earliest finish time***, since that would leave the resource available for as many of the activities that follow it as possible.
   - If more than one activity in *S* has the earliest finish time, then we can choose ***any*** such activity.
> In other words, since the activities are sorted in monotonically <u>increasing order</u>, the greedy choice is activity <img src="https://render.githubusercontent.com/render/math?math=a_1">.

> If we make the greedy choice, we have only one remaining subproblem to solve: finding activities that start after <img src="https://render.githubusercontent.com/render/math?math=a_1"> finishes.
> > Why don't we have to consider activities that finish before <img src="https://render.githubusercontent.com/render/math?math=a_1}"> starts?
> - We have that <img src="https://render.githubusercontent.com/render/math?math=s_1 < f_1">, and <img src="https://render.githubusercontent.com/render/math?math=f_1"> is the earliest finish time of any activity, and therefore no activity can have a finish time less than or equal to <img src="https://render.githubusercontent.com/render/math?math=s_1">.
> - Thus, all activities that are compatible with activity <img src="https://render.githubusercontent.com/render/math?math=a_1"> must start after <img src="https://render.githubusercontent.com/render/math?math=a_1"> finishes.
- One big question remains: is our intuition correct?
   - Is the greedy choice-in which we choose the first activity to finish-always part of some optimal solution?

##### Theorem 16.1
- Consider any nonempty subproblem <img src="https://render.githubusercontent.com/render/math?math=S_k">, and let <img src="https://render.githubusercontent.com/render/math?math=a_m"> be an activity in <img src="https://render.githubusercontent.com/render/math?math=S_k"> with the earliest finish time.
   - Then <img src="https://render.githubusercontent.com/render/math?math=a_m"> is included in **`some maximum-size subset`** of mutually compatible activities of <img src="https://render.githubusercontent.com/render/math?math=S_k">.

##### Proof
- Let <img src="https://render.githubusercontent.com/render/math?math=A_k"> be a maximum-size subset of mutually compatible activities in <img src="https://render.githubusercontent.com/render/math?math=S_k">.
- Let <img src="https://render.githubusercontent.com/render/math?math=a_j"> be the activity in <img src="https://render.githubusercontent.com/render/math?math=A_k"> with the earliest finish time.\
&nbsp;
- **Case 1:** 
   - If <img src="https://render.githubusercontent.com/render/math?math=a_j=a_m">, we are done, since we have shown that 
