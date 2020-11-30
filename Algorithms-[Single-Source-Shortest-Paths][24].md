# 24 Single-Source Shortest Paths
- **Scenario:** 
   - Professor Patrick wishes to find the <u>shortest possible route</u> from `Phoenix` to `Indianapolis`.
  - Given a **`road map`** of the `United States` on which the <u>distance between each pair of adjacent intersections</u> is marked, how can she determine this shortest route?
- **One possible way:** 
   - Enumerate all the routes from Phoenix to Indianapolis.
   - Add up the distances on each route.
   - Select the shortest.
- It is easy to see, however, that even `disallowing routes` that `contain cycles`,
   -  Professor Patrick would have to examine an enormous number of possibilities, most of which are simply not worth considering.
   - For example, a route from <u>Phoenix</u> to <u>Indianapolis</u> that passes through <u>Seattle</u> is obviously a ***poor choice***, because Seattle is a **`several hundred miles out of the way`**.\
&nbsp;
- **The shortest-paths problem:**
   - We are given a weighted, directed graph G = (V, E).
   - With weight function <img src="https://render.githubusercontent.com/render/math?math=w : E --> \mathbb{R}"> mapping edges to real-valued weights.
   - The ***weight*** w[p] of path <img src="https://render.githubusercontent.com/render/math?math=p = <v_0, v_1, ..., v_k>"> is the sum of the weights of its constituent edges: <img src="https://render.githubusercontent.com/render/math?math=w(p) = \sum_{i = 1}^k w(v_{i - 1}, v_i)">.
- We define the ***shortest-path weight*** <img src="https://render.githubusercontent.com/render/math?math=\delta(u, v)"> from *u* to *v* by: 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eHDVxmtz51cB1zStP-vVWxzeM9cJFTJvoXGfnyF31bcS5NpHnh3SYqkqYiHrPiAnONqgloI7IykzuwC3uS8OrT5pEf4bJmwDB0Uiuxmb-_5woisk1eEY-M7Hey5X3Jd9BD5v-Ohdejhb8_siuwN0U6=w641-h87-no?authuser=0)
- A ***shortest path*** from vertex *u* to vertex *u* is then defined as `any path` *p* with weight <img src="https://render.githubusercontent.com/render/math?math=w(p) = \delta(u, v)">.\
&nbsp;
- In the Phoenix-to-Indianapolis example, we can ***model*** the road map as a graph:
   - **Vertices** --> represent **`intersections`**.
   - **Edges** --> represent **`road segments between intersections`**.
   - **Edge Weights** --> represent **`road distances`**.

> Our goal is to find a shortest path from a given intersection in Phoenix to a given intersection in Indianapolis.
- **Edge weights** can represent metrics other than distances, such as:
   - Time.
   - Cost.
   - Penalties.
   - Loss.
   - Any other quantity that accumulates linearly along a path and that we want to minimize.

### Variants
- In this chapter we will focus on the ***single source shortest paths problem***:
   - Given a graph G = (V, E).
   - We want to find a shortest path from:
      - A given source vertex <img src="https://render.githubusercontent.com/render/math?math=s \in V">.
      - To each vertex <img src="https://render.githubusercontent.com/render/math?math=v \in V">.
- The algorithm for the single-source problem can solve many other problems, including the following variants:\
&nbsp;
- **Single-destination shortest-path problem:**
   - Find a shortest path to a ***given destination*** vertex *t* from each vertex *v*.
   - By reversing the direction of each edge in the graph, we can `reduce` this problem to a single-source problem.
- **Single-pair shortest-path problem:** 
   - Find a shortest path from *u* to *v* for given vertices *u* and *v*.
   - If we solve the single-source problem with source vertex *u*, we solve this problem also.
   - Moreover, all known algorithms for this problem have the **`same worst-case asymptotic running time`** as the **best single-source algorithms**.
- **All-pairs shortest-paths problem:**
   - Find a shortest path from *u* to *v* for every pair of vertices *u* and *v*.
   - Although we can solve this problem by running a single-source algorithm ***`once for each vertex,`*** we usually can solve it faster.
   - Additionally, its structure is interesting in its own right.

### Optimal Substructure of a Shortest Path
> **Intuitively**, shortest-paths algorithms typically rely on the property that a shortest path between two vertices contains other shortest paths within it.

- Recall that **optimal substructure** is one of the key indicators that (1) dynamic programming and the (2) greedy method might apply.

#### *Lemma 24.1 (Subpaths of short paths are shortest paths)*
- Given a weighted, directed graph G = (V, E) with weight function <img src="https://render.githubusercontent.com/render/math?math=w : E --> \mathbb{R}">.
   - Let <img src="https://render.githubusercontent.com/render/math?math=p = <v_0, v_1, ..., v_k>"> be a shortest path from vertex <img src="https://render.githubusercontent.com/render/math?math=v_0"> to vertex <img src="https://render.githubusercontent.com/render/math?math=v_k">.
   - For any ***i*** and ***j*** such that 0 <= i <= j <= k, 
      - Let <img src="https://render.githubusercontent.com/render/math?math=p_{ij}= <v_i, v_{i+1}, ..., v_j>">.
      - Be the subpath of p from vertex <img src="https://render.githubusercontent.com/render/math?math=v_i"> to vertex <img src="https://render.githubusercontent.com/render/math?math=v_j">.
      - Then <img src="https://render.githubusercontent.com/render/math?math=p_{ij}"> is a shortest path from <img src="https://render.githubusercontent.com/render/math?math=v_i"> to <img src="https://render.githubusercontent.com/render/math?math=v_j">.

#### *Proof*
- If we decompose path ***p*** into 
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dFSmQQc7wdl6tuGer_1sAz9Pz0T3TKWsPeX0ydttzmoH998XsDmVwucWtHZw6DF1n4l7DFQPtzMTfK2FmdFfi3U1KqOk00bb5Cmln35Vy8ft9qrWdPUTXKxO1_dzHd4Z1GaFuGnZefcV0wvOvz3AAA=w246-h39-no?authuser=0)\
then we have that <img src="https://render.githubusercontent.com/render/math?math=w(p) = w(p_{0i}) + w(p_{ij}) + w(p_{jk})">.
- Now, assume that that there is a path <img src="https://render.githubusercontent.com/render/math?math=p_{ij}^'"> from <img src="https://render.githubusercontent.com/render/math?math=v_i"> to <img src="https://render.githubusercontent.com/render/math?math=v_j">  with weight <img src="https://render.githubusercontent.com/render/math?math=w(p_{ij}^') < w(p_{ij})">.
- Then 
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c9mH_BWY5NTtEbQW9JdBhTYo48iO60v6TEoik7kyYooCGPZsYG4Z1qjryLyWM5i7RvZMAvx-nuV2VO_iYHirYCnuWcKmeHA0YE8ncIM-Zd3r31bi1d06LfFpwxMInTASBtiMT048b6ESUUFPbxWvdf=w223-h50-no?authuser=0)\
is a path from <img src="https://render.githubusercontent.com/render/math?math=v_0"> to <img src="https://render.githubusercontent.com/render/math?math=v_k"> whose weight <img src="https://render.githubusercontent.com/render/math?math=w(p_{0i} + w(p_{ij}^') + w(p_{jk})"> is less than w\(p\).\
Which **<u>contradicts</u>** the assumption that ***p*** is the shortest path from <img src="https://render.githubusercontent.com/render/math?math=v_0"> to <img src="https://render.githubusercontent.com/render/math?math=v_k">.


#### Negative-weight edges
> Some instances of the single-source shortest paths may include edges whose **`weights are negative`**.
- **Case 1:** If the graph G = (V, E) contains **`no negative-weight cycles`** reachable from the source ***s***, then for all <img src="https://render.githubusercontent.com/render/math?math=v \in V">, the shortest-path weight <img src="https://render.githubusercontent.com/render/math?math=\delta(s, v)"> remains <u>well-defined</u>.  
   - Even if it has a negative value. 
- **Case 2:** If the graph contains **`a negative-weight cycle`** reachable from *s*, however, shortest-path weights are <u>not well defined</u>.
   - No path from ***s*** to a vertex on the cycle can be a shortest path.
   - We can always find a path with `lower weight` by following the proposed "shortest" path.
   - And then traversing the negative-weight cycle.
   - If there is a negative-weight cycle on some path from *s* to *v, we define <img src="https://render.githubusercontent.com/render/math?math=\delta(s, v) = -\infty">.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3egfUKMIs5LXXZfQHNkSa4bqUOaQhK9sg7-iOkLxqoU5PjAsrYDClnuIdA-nqpSNirJY9ScuS_lq6DdjGqYsGVM7yYfdynlyRzU0DPmL7tYKtJCQXnFVR5UezxpNU4Mzn2FRKmEEMLcTcKPhevz48B9=w972-h514-no?authuser=0)
- Because there is **`only one path`** from ***s*** to ***a*** (the path <s, a>), 
   - We have <img src="https://render.githubusercontent.com/render/math?math=\delta(s, a) = 3">.
- Similarly, there is **`only one path`** from ***s*** to ***b*** (the path <s, a, b>).
  - And so <img src="https://render.githubusercontent.com/render/math?math=\delta(s, b) = 3 %2B (-4) = -1">.
- There are **`infinitely many paths`** from ***s*** to ***c*** (the paths <s, c>, <s, c, d, c>, <s, c, d, c, d, c>, and so on).
   - Because the cycle <c, d, c> has weight 6 + (-3) 3 >0.
   - The shortest path ***s*** to ***c*** is <img src="https://render.githubusercontent.com/render/math?math=<s, c>">.
   - With weight <img src="https://render.githubusercontent.com/render/math?math=\delta(s, c) = weight(s, c) = 5">.
- Similarly, the shortest path from ***s*** to ***d*** is <s, d, c>, with weight <img src="https://render.githubusercontent.com/render/math?math=\delta(s, d) = weight(s, c) %2B weight(c, d) = 11">.
- Analogously, there are **`infinitely many paths`** from ***s*** to ***e***: (the paths <s, e>, <s, e, f, e>, <s, e, f, e, f, e>, and so on.
  - Because the cycle <e, f, e> has weight 3 + (-6) = - 3 < 0, however, there are `no shortest path from s to e`.
  - By traversing the negative-weight cycle <e, f, e> arbitrarily many times, we can find paths from ***s*** to ***e*** with **`arbitrarily large negative weights`**, and so <img src="https://render.githubusercontent.com/render/math?math=\delta(s, e) = -\infty">.
- Similarly, <img src="https://render.githubusercontent.com/render/math?math=\delta(s, g) = -\infty">.
***
	Which algorithms allow negative weights
- Some short-path algorithms, such as **Dijkstra' algorithm**, assume that all edge weights in the input graph are **`nonnegative`**, as in the road map example. 
- Others, such as the **Bellman-Ford algorithm**, allow negative-weight edges in the input graph.
   - The produce a `correct answer` as long as no negative-weight cycles are reachable from the source.
   - Typically, if there is such a negative-weight cycle, the algorithm can detect and report its existence.