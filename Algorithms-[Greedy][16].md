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
> - Activities <img src="https://render.githubusercontent.com/render/math?math=a_i"> and <img src="https://render.githubusercontent.com/render/math?math=a_j"> are **`compatible`** if the regions <img src="https://render.githubusercontent.com/render/math?math=[s_i,f_i)"> and # Algorithms - Greedy Algorithms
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
> - Activities <img src="https://render.githubusercontent.com/render/math?math=a_i"> and <img src="https://render.githubusercontent.com/render/math?math=a_j"> are **`compatible`** if the intervals <img src="https://render.githubusercontent.com/render/math?math=[s_i,f_i)"> and # Algorithms - Greedy Algorithms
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