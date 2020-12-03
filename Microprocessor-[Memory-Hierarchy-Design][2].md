# Microprocessors - Memory Hierarchy Design
## 2.1 Introduction
> **Problem:** Computer pioneers correctly predicted that programmers would want `unlimited amount` of **fast memory**.

> **Solution:** An economical solution to that desire is a ***memory hierarchy***, which takes advantages of:
>   1. Locality.
>   2. Trade offs.\
>   in the <u>cost-performance</u> of <u>memory technologies</u>.
- The **`principle of locality`** --> 
   - Says that most programs do not access all code or data uniformly.
   - Locality occurs in:
      - Time (temporal locality).
      - Space (spatial locality).

> This principle, plus the `guideline` that:
>    - For a given (1) implementation technology and (2) power budget smaller hardware can be made faster.
>    > Led to hierarchies based on memories of different speeds and sizes.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f5uY1iOJtymUhHUV_VBu3TPcdPtHGlH-KZedP7qotDcmVKPwSDCMixg0fjz9cu2p-nrSHz9yd2YSzf-h4YItxV1wSHanftw2_8pvWE7OHPfZg4GkiiQ7BGoOEEC6-bC-jwkJrlXa8XlTWl1cRPQ_A2=w540-h486-no?authuser=0)
- Since **`fast memory`** is **`expensive`**, a memory hierarchy is organized into several levels, each:
   - Smaller.
   - Faster.
   - More expensive per byte.\
   than the **`next lower level`**,\
   which is **`farther from the processor`**.
> **Goal:** Is to provide a memory system with:
>    - Cost per byte almost as low as the cheapest level of memory.
>    - Speed almost as fast as the fastest level of memory.

> **Inclusion property:**
>    - In most cases (but not all), the data contained in a `lower level` are a ***superset*** of the `next higher level`.
>    - This property is always required for the <u>lowest level of the hierarchy</u>, which consists of :
>       - Main memory --> in the case of caches.
>       - Disk memory --> in the case of virtual memory.
***
	Importance of memory hierarchy
- The importance of memory hierarchy has increased with **advances** in **performance of processors**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dCeTzo1srLXsMG0WUL44UaNqtiaUhv02oIdUxf_VZOZoHdSt_mdVD34SK2z_4cEXkr9Uq-UUrYDTAKhHwQliHX1U5SpGMyuVZJGY7A0AflW3vmu7GlszHjIIzPdQycRAdBOIfNF9mhVIsc9tawi12Z=w602-h490-no?authuser=0)
- **Figure 2.2** plots:
   - Single processor performance projections against.
   - The historical performance improvement in time to access main memory.\
   &nbsp;
   - `The performance line` shows the <u>increase</u> in **`memory requests per second average`**.
      - The inverse of the latency between memory references.
   - `The memory line` shows the <u>increase</u> in **`DRAM accesses per second`**.
      - The inverse of the DRAM access latency.

> The situation in a uniprocessor is actually somewhat worse, since the peak memory access rate is faster than the average rate, which is what is plotted.

> More recently, **`high-end processors`** have moved to **multiple cores**, further increasing the `bandwidth requirements` versus **single cores**.
> - In fact, the aggregate peak bandwidth essentially grows as the number of cores grows.
- **Example:**
   - A high end processor such as ***Intel Core i7*** can generate **`two`** data memory references <u>per core</u> each <u>clock cycle</u>.
   - It has:
      - Four cores.
      - 3.2 GHz clock rate.
      - And thus can generate a peak of 25.6 billion 64-bit data memory references per second.
      - In addition to a peak instruction demand of about about 12.8 billion 128-bit instruction references per second.
      - This is a `total` of **peak bandwidth** of **409.6 GB/sec**!
- This incredible bandwidth is achieved by:
   - Multiporting and pipelining the caches.
   - The use of multiple levels of caches.
   - Using separate first- and sometimes second-level caches per core.
   - Using separate instruction and data cache at the first level.
- In contrast, the peak bandwidth to DRAM main memory is only ***6%*** of this (**25 GB/sec**).
***
	Finally
- Traditionally, designers of memory hierarchies focused on optimizing average memory access time, which is determined by:
    1. The cache access time.
    2. Miss rate.
    3. Miss penalty.
> More recently, however, power has become a major consideration.
> - In high end processors, there maybe **10 MB** or more of on-chip cache.
> - A large second- or third- level cache will consume significant power both:
>    - As `leakage` --> when not operating (called ***static power***).
>    - As `active power` --> as when performing a read or write (called ***dynamic power***).

> The problem is even more acute in processors in **PMDs** where 
>    - The CPU is less aggressive.
>    - The power budget may be 20 to 50 times smaller.\
>   &nbsp;
>   - In such cases, the caches can account for **25%** to **50%** of the total power consumption.

### Basics of Memory Hierarchies: A Quick Review
