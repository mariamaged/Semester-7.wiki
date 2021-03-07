# Algorithms - Splay Trees
## 4.5 Splay Trees
- The splay tree does not use any ***explicit*** ***ranks*** or ***rules*** to enforce its **`balance`**.

> Instead, it applies a certain `move-to-root operation`, called ***splaying***, <u>after every access</u>.
>    - In order to keep the search tree balanced in an <u>amortized sense</u>.
- The splaying operation is performed at the **`bottomest node x`** reached during an:
   - Insertion.
   - Deletion.
   - Even a search.
- The surprising thing about splaying is that it allows us to guarantee **`amortized running times`** for insertions, deletions, and searches that `logarithmic`.

> The structure of a ***splay tree*** is simply a ***binary search tree T***.
> - In fact, there are ***no additional***:
>     - Height.
>     - Balance.
>     - Color labels.\
>     that we associate with the nodes of this tree.