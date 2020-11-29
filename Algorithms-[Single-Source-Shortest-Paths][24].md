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
   - 
## 24.1 The Bellman-Ford algorithm 
> This algorithm solves the **`single-source shortest paths`** problem in the general case in which:
>   - **Edge weights** may be **`negative`**.
- Given a weighted, directed graph *G = (V, E)*.
   - With source *s*.
   - And weight function  <img src="https://render.githubusercontent.com/render/math?math=w : E --> \mathbb{R}">.\
   &nbsp;
   - The **bellman ford algorithm** returns a **`boolean value`** indicating whether or not there is a `negative-weight cycle` that is reachable from the source.