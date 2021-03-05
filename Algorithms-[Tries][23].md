# Algorithms - String Algorithms
## 23.5 Tries
- A ***trie*** is a **`tree-based data structure`** for `storing strings` in order to support **`fast pattern matching`**.

> The main application for tries is in <u>information retrieval</u>.
>- Indeed, the name ***"trie"*** comes from the word ***"retrieval".***

- In an information retrieval application, such as `search for a certain DNA sequence in a genomic database`, we are given a collection ***S*** of ***strings***, all defined using the ***same alphabet***.
- The primary query operation that tries support are:
   - Pattern matching.
   - Prefix matching.

> The latter operation involves being given a string *X*, and looking for all strings in *S* that contain *X* as a prefix.

### 23.5.1 Standard Tries
- Let *S* be a set of *s* strings from alphabet <img src="https://render.githubusercontent.com/render/math?math=\sum">, such that **`no`** string in *S* is a **`prefix`** of **`another string`**.
- A ***standard trie*** for *S* is an *ordered tree T* with the following properties:
   - Each node of *T*, except the root, is labelled with a character of <img src="https://render.githubusercontent.com/render/math?math=\sum">.
   - The ordering of the children of an internal node of *T* is determined by a canonical ordering of the alphabet <img src="https://render.githubusercontent.com/render/math?math=\sum">.
   - *T* has *s* external nodes, each associated with a string of *S*, such that the **`concatenation`** of the **`labels`** of the **`nodes`** on the **`path`** from the **`root`** to an **`external node`** *v* of *T* yields the string of *S* associated with *v*.

> Thus, a trie *T* represents the strings of *S* with paths from the root to the external nodes of *T*.
> > Note the <u>importance</u> of assuming that no string in *S* is a prefix of another string.
> - This ensures that each string of *S* is uniquely associated with an **`external node`** of *T*.
> - We can always satisfy this assumption by adding a special character that is ***not in the original alphabet*** <img src="https://render.githubusercontent.com/render/math?math=\sum"> at the end of each string.
- An internal node in a standard trie *T* can have anywhere between 1 and *d* children, where *d* is the size of the alphabet.
   - There is an <u>edge</u> going from the root `r` to one of its children for each character that is first in some strings in the collection `S`.\
   &nbsp;
   - In addition, a path from the root of ***T*** to an internal node ***v*** at depth ***i*** corresponds to an ***i***-character prefix *X[0..i-1]* of a string *X* of *S*.
   - In fact, for each character ***c*** that can follow the prefix ***X[0..i-1]*** in a string of the set ***S***, there is a child of ***v*** labelled with character ***c***.
    > In this way, a trie concisely stores the common prefixes that exist among a set of strings.

> **Note:** If there are only two characters in the alphabet, then the trie is essentially a **binary tree**, although some internal nodes may have `only one child`.
>  - That is, it may be an **improper binary tree**.
- In general, if there are *d* characters in the alphabet, then the trie will be a **multi-way** tree where each internal node has between 1 and d children.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dfGH9bRUyeTt27nT0bXCIwSIm0su-nBAX-iDaYG4DNLFNlY9fHb6nvRgAc4uEmt5ImdMjfUvsjAWGRqeznPJCf-i19jGaxNsXLh0wu6gmzoPr-FDb25Qi9h9NjwfVfk_yYbDYQLk3tcup1SPPG0gAn=w880-h489-no?authuser=0)
- In addition, there are likely to be several internal nodes in a standard trie that have fewer than *d* children.
   - For example, the trie shown in Figure. 23.14 has several **`internal nodes`** with <u>only one child</u>.

> We can implement a trie with a tree storing characters at its nodes.

### Theorem 23.4 
- *A standard trie storing a collection S of s strings of total length n from an alphabet size of d has the following properties:*
   - Every internal node of *T* has at most *d* children.
   - *T* has *s* external nodes.
   - The height of *T* is equal to the length of the longest string in *S*.
   - The number of nodes of *T* is O(n).

> The **worst case for the number of nodes** of a trie occurs when no two strings share a ***common nonempty prefix***-that is, except for the root, all internal nodes have `one child`.
- A trie *T* for a set *S* of strings can be used to implement a **`dictionary`** whose **`keys`** are the strings of *S*.
   - Namely, we perform a search in *T* for a string *X* by tracing down from the root the path indicated by the characters in *X*.
   - If this path can be (1) **`traced`** and (2) **`terminates`** at an external node, then we know ***X*** is in the ***dictionary***.
	> For example, in the trie in Figure 23.14, tracing the path for "bull" ends up at an external node.
	- If this path (2) **`cannot be traced`** or (2) the path **`can be traced but terminates at an internal node`**, then ***X*** is ***not in the dictionary***.
	> In the example in Figure 23.14, the path for "bet" cannot be traced and the path for "be" ends at an internal node.
	>> Neither such word is in the dictionary.
- Note that in this implementation of a dictionary, **`single characters`** are compared instead of the **`entire string (key)`**.

#### Analysis
> It is easy to see that the **`running time`** of the <u>search</u> for a string of size ***m*** is ***O(dm),*** where d is the size of the alphabet.
- Indeed, we visit `at most m + 1 nodes`of *T* and we spend ***O(d)*** time at each node.

> For some alphabets, we may be able to improve the time spent at a node to be ***O(1)*** or ***O(log(d))*** by using a dictionary of characters implemented in a <u>hashtable</u> or <u>lookup table</u>.
> - However, since ***d*** is constant in most applications, we can stick with the simple approach that takes ***O(d)*** time per node visited.

#### Application to Word Matching
- From the above discussion, it follows that we can use a trie to perform a **`special type`** of ***pattern matching***, called ***word matching***, where we want to determine whether a given pattern matches one of the words of the text exactly.