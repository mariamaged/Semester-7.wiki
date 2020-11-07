# Algorithms - Divide and Conquer
> Recall that in divide-and-conquer, we solve a problem ***recursively***, applying three steps at ***each level*** of the recursion.
1. **Divide** --> the problem into a `number of subproblems` that are `smaller instances` of the <u>same problem</u>.
2. **Conquer** --> the subproblems by solving them **`recursively`**. 
    - If the subproblems sizes are **`small enough`**, however, just solve the subproblems in a **`straightforward manner`**.
3. **Combine** --> the solutions to the subproblems into the solution for the original problem.

> 1. When the subproblems are <u>large enough</u> to solve recursively, we call that the ***recursive case***.

> 2. Once the subproblems become <u>small enough</u> that we no longer recurse, we say that the **`recursion "bottoms out"`** and that we have gotten down to the ***base case***.

> **<u>Note:</u>** Sometimes, in addition to subproblems that are smaller instances of the same problem, we have to solve subproblems that are <u>not quite the same</u> as the original problem.
> > We consider solving such subpoblems as part of the **combine step**.

***
	4.1 The maximum-subarray problem
#### *Story*
- Suppose that you have been offered the opportunity to invest in the **Volatile Chemical Corporation**.
> Like the chemicals the company produces, the **`stock price`** of the Volatile Chemical Corporation is rather **`volatile`**.
- **Restriction:** You are allowed to buy `one unit of stock only one time` and then sell it at a later date, buying and selling `after the close of trading for the day`.
- **Permission:** to compensate for this restriction, you are allowed to learn what the `price of the stock` will be in the `future`.
- **Goal:** is to maximize your **`profit`**.