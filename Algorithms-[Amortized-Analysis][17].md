# Algorithms - Amortized Analysis
> In an **amortized analysis**, we `average` the `time` to perform a <u>sequence</u> of <u>data-structure operations</u> over all the operations performed.
- With amortized analysis, we can show that the **`average cost`** of an **`operation`** is `small`.
    - If we <u>average</u> over a <u>sequence</u> of <u>operations</u>.
    - Even though a single operation within the sequence might be <u>expensive</u>.

> Amortized analysis differs from **`average-cost analysis`** in that **probability** is **not involved**.
> > An amortized analysis guarantees the ***average performance of each operation in the worst case***.

## 17.1 Aggregate Analysis
> We show that for all ***n***, a sequence of ***n*** operations takes worst-case time ***T(n)*** in total.
- In the worst case, the ***average cost***, or ***amortized cost***, per operation is therefore ***T(n)/n***.
> Note that this amortized cost applies to each operation, even when there are `several types of operations` in the sequence.

### Stack Operations
> In our first example of aggregate analysis, we analyze `stacks` that have been *augmented* with a `new operation`.
- **Section 10.1** presented the two fundamental stack operations, each of which takes ***O(1) time***.

```
PUSH(S, x) pushes object x into stack S.
```

```
POP(S) pops the top of the stack S and returns the popped object. Calling POP on an empty stack generates an error.
```
- Since each of these operations runs in ***O(1)*** time, let us consider the <u>cost</u> of each to be ***1***.
- The total cost of a sequence of ***n*** PUSH and POP operations is therefore ***n***, and the actual running time for ***n*** operations is therefore <img src="https://render.githubusercontent.com/render/math?math=\Theta(n)">.
***
	Now we add the stack operation MULTIPOP(S, k).
- This operation removes the ***k*** top objects of stack ***S***.
   - Popping the entire stack if the stack contains fewer than ***k*** objects.
- Of course, we assume that ***k*** is `positive`.
   - Otherwise, the MULTIPOP operation leaves the stack unchanged.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ekIeevKUNdIBBkp7IRC307ntsg5LD0z1y5UvweNSt8SX8Jv-dpcv6Yc5fg3SVidZcNktPeVVYtEAE0Hz1c94lwQxdVyLGsnZ0xSgm1hZ8llCRudOW4awMDgTI-aPv0kegQD1H10YcZbO2V21E0IYbb=w1006-h405-no?authuser=0)

> In the following pseudocode, the operation **STACK-EMPTY**
>    1. Returns **TRUE** if there are no objects currently on the stack.
>    2. Returns **FALSE** otherwise.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cbwTklPLhTNha6k_NpQNZu-gWisyRIskd0Qxf7bH9rsqquguv1rkcaUJPQX5Pzw8yDBbKj_QnXcLsrIneEcpYx4lmc-kKQpeXqTdC7jp2xJ2Q0RM7Yem8qI0oPSBMMmyfjLQm6nwDfulnC6JowI5is=w845-h190-no?authuser=0)

> What is the running time of **MULTIPOP(S, k)** on a stack of ***s*** objects?
- The actual running time is <u>linear</u> in the <u>number of POP operations</u> actually executed, and thus we can analyze MULTIPOP in terms of the abstract costs of 1 each for PUSH and POP.\
&nbsp;
- The number of iterations of the **while loop** is the number **min(s, k)** of objects popped off the stack.
- Each iteration of the loop makes one call to POP in line 2.
- Thus, the `total cost` of MULTIPOP is **min(s, k)**, and the `actual running time` is a **linear function** of this cost.\
&nbsp;
> Let us analyze a sequence of ***n*** PUSH, POP, and MULTIPOP operations on an <u>initially empty stack</u>.
- The <u>worst-case cost</u> of a MULTIPOP operation in the sequence is ***O(n),*** since the stack size is at most ***n***.
- The <u>worst-case time</u> of any stack operation is therefore ***O(n),*** and hence a sequence of ***n*** operations costs ***O(n^2),*** since we may have ***O(n)*** MULTIPOP operations costing ***O(n)*** each.

> Although this analysis is correct, the ***O(n^2)*** result, which we obtained by considering the worst-case cost of each operation individually is `not tight`.
> - Using aggregate analysis, we can obtain a better upper bound that considers the entire sequence of ***n*** operations.
> > In fact, although a single multipop operation can be expensive, any sequence of ***n*** PUSH, POP, and MULTIPOP operations on an <u>initially empty stack</u> can cost ***at most O(n).***
> - Why?
- We can pop each object from the stack at most once for each time we have pushed it onto the stack.
- Therefore, the number of times that POP can be called on a nonempty stack, including calls within MULTIPOP, is at most the number of PUSH operations, which is at most n.
- **Conclusion:**
   - For any value of n, any sequence of n PUSH, POP, and MULTIPOP operations takes a total of **O(n)** time.
   - `The average cost of an operation:` is **O(n)/n = O(1)**.
   - In aggregate analysis, we assign the **`amortized cost of each operation`** to be the **`average cost`**.
