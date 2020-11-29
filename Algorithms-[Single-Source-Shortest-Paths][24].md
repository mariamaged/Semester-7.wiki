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

