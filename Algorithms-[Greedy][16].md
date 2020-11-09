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
> - Activities <img src="https://render.githubusercontent.com/render/math?math=a_i"> and <img src="https://render.githubusercontent.com/render/math?math=a_j"> are **compatible** if <img src="https://render.githubusercontent.com/render/math?math=s_i >= f_j">