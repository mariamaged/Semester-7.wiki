# Algorithms - Quick Sort
> The quick-sort algorithm sorts a sequence ***S*** using a <u>simple divide-and-conquer approach</u>.
>   - Whereby we divide ***S*** into **`subsequences`**.
>   - Recur to sort each subsequence.
>   - And then combine the sorted subsequences by a simple concatenation.
- In particular, the quick-sort algorithm consists of the following three steps:
1. ***Divide*** -->
   - If ***S*** has at least two elements (nothing needs to be done if ***S*** has `zero` or `one element`) --> <u>select a specific element x from S, which is called the pivot</u>.
   > As in common practice, choose the pivot ***x*** to be the **`last element`** in ***S***.
   - Remove all the elements from ***S*** and put them into three sequences:
      - ***L*** --> storing the elements in ***S*** less than ***x***.
      - ***E*** --> storing the elements in ***S*** equal to ***x***.
      - ***G*** --> storing the elements in ***S*** greater than ***x***.

> If the elements of *S* are all distinct, *E* holds just one element - the pivot.
2. ***Recur:*** Recursively sort sequence ***L*** and ***G***.
3. ***Conquer:*** Put the elements back into ***S*** in order by first inserting the elements of ***L***, then those of ***E***, and finally those of ***G***.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dSKxsjfbcnQRJfyWZq9eM-04b6ioAwRAcxBCYk5jRWuTfrAQUgQ2aSd2j78z26tfv48eFx7DHRS-fN0WnXk-fi13s9bvPicsjxe_LEs2rgjr-zJWqqOL8dkVhEPBgU2Mtpr6QjpSgreCMaD67UkbHj=w763-h504-no?authuser=0)
***
- Like **merge-sort**, we can visualize quick-sort using a **`binary recursion tree`**, called the ***quick-sort tree***.
- Figure 8.7 visualizes the quick-sort algorithm, showing <u>example input and output sequences</u> for each node of the quick-sort tree.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eyWL2ldqNxItS20YfodzBkU0uKQBFZnfgjj6jkk17aTnW_32BtIAhFcoug6ufwJPR4W0ZmbJf4efbSR4HdhjjgC8k-1l7S1TUz_s34OxRS9rlT84p1MVLAzObuSgB3hsQsYyTOqfAYJ7pYdSJzHQDz=w510-h439-no?authuser=0)
- Unlike ***merge-sort***, however, the ***height*** of the quick-sort associated with an  execution of quick-sort is ***linear*** in ***worst case***.

> This happens, for example, if the sequence consists of <u>n distinct elements</u> and <u>is already sorted</u>.
> > Indeed, in this case, the standard choice of the pivot as the ***largest element*** yields:
>    - A subsequence ***L*** of size ***n - 1***.
>    - While subsequence ***E*** has size ***1***.
>    - And subsequence ***G*** has size ***0***.
- Hence, the ***height*** of the quick-sort tree is ***n - 1*** in the ***worst case***.
