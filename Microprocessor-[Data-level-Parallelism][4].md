# Microprocessor - Data-Level Parallelism in Vector, SIMD, and GPU Architectures
## 4.1 Introduction
> A question for the **single instruction, multiple data (SIMD) architecture**, has always been just `how wide` a `set` of `applications` has **`significant data-level parallelism (DLP)`**.
 - Fifty years later, the answer is:
    - Not only the **matrix-oriented computations of scientific computing**.
    - But also the **media-oriented image and sound processing**.
- Moreover, since a single instruction can launch many data operations
   - ***SIMD*** is potentially more **`energy efficient`** than ***MIMD (multiple instruction multiple data)***
   >Which needs to fetch and execute one instruction per data operation.

> These two answers make SIMD attractive for **Personal Mobile Devices**.
- Finally, perhaps the biggest advantage of SIMD versus MIMD is that the programmer `continues to think sequentially` yet `achieves parallel speedup` by having ***parallel data operations***.
***
	Variations
- This chapter covers three variations of SIMD:
   - **Vector architectures**.
   - **Multimedia SIMD instruction set extensions**.
   - **Graphics processing units (GPUs)**.\
&nbsp;
- The first variation which predates the other two by <u>more than 30 years</u>: means essentially
   - Pipelined execution of many data operations.
> **Advantage of first variation:** These ***`vector architectures`*** are <u>easier to understand</u> and to <u>compile to</u> than other SIMD variations.

> **Disadvantage of first variation:** They were considered <u>too expensive for microprocessors</u> until recently.
>   - Part of that expense was in <u>transistors</u>.
>   - And part was in the <u>cost of sufficient DRAM bandwidth</u>.\
>   given the widespread reliance on caches to meet memory performance demands on conventional microprocessors.
- The second SIMD variation borrows the SIMD name to mean basically:
    - Simultaneous parallel data operations.
    - And is found in **most instruction set architectures** today that support multimedia operations.
- For **x86 architectures**, the SIMD instruction extension started with:
    - The MMX (Multimedia extensions) in 1996.
    - Which were followed by several SSE (Streaming SIMD extensions) versions in the next decade.
    - They continue to this day with AVX (Advanced Vector Extensions).

> To get the highest computation rate from an x86 computer, you often need to use these SIMD instructions, especially for **`floating point instructions`**.
- The third variation on SIMD comes from the GPU community:
   - Offering **`higher potential performance`** than is found in **`traditional multicore computers today`**.
- While GPUs share features with vector architectures, they have their own distinguishing characteristics, in part due to the ecosystem in which they evolved.

> This environment has a:
>    - **System processor**.
>    - **System memory**.\
>    in addition to the **GPU** and **its graphics memory**.

> In fact, 
>   - To recognize those distinctions, the GPU community refers to this type of               architecture as ***heterogeneous***.    

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ciYs3SibVz7MKhBYZsKkaeK21WPn7vi7j6OEyTlxDKdtzJD9X8CV1PXb7UFoKHLwj0IIMxgdkY7n6bHR_cjeNqTHn1p8CkLpuFz8kAz1CGf9fzybd21R-xfPSFhgjl1r4TjHKHpTy5CkwD12mT3jzr=w589-h497-no?authuser=0)
- **Figure 4.1** plots the number of cores for MIMD versus the number of 32-bit and 64-bit operations per clock cycle in SIMD mode for x86 computers over time.


## 4.2 Vector Architectures
> The most efficient way to execute a vectorizable application is a vector processor.
- Vector architectures:
    1. Grab **sets of data elements** scattered about **memory**.
    2. Place them into large, sequential register files.
    3. Operate on data in those register files.
    4. And then disperse the results back into memory.\
&nbsp;
- A **single instruction** operates on **vectors of data**, which results in **`dozens`** of **`register-register operations`** on **`independent data elements`**.

> These larger register files acts as <u>compiler-controlled buffers</u>, both to:
>   1. Hide memory latency.
>   2. Leverage memory bandwidth.
- Since vector loads and stores are ***deeply pipelined***, the program pays the ***long memory latency*** only once per <u>vector load or store</u> versus once per element.
   - Thus, amortizing the latency over, say, 64 elements.

> Indeed, vector programs strive to keep memory busy.

#### VIMPS