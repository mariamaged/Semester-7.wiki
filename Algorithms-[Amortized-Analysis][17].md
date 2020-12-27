# Algorithms - Amortized Analysis
> In an **amortized analysis**, we `average` the `time` to perform a <u>sequence</u> of <u>data-structure operations</u> over all the operations performed.
- With amortized analysis, we can show that the **`average cost`** of an **`operation`** is `small`.
    - If we <u>average</u> over a <u>sequence</u> of <u>operations</u>.
    - Even though a single operation within the sequence might be <u>expensive</u>.

> Amortized analysis differs from **`average-cost analysis`** in that **probability** is **not involved**.
> > An amortized analysis guarantees the ***average performance of each operation in the worst case***.

## 17.1 Aggregate Analysis
