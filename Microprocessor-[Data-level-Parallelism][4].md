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
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fmPHMOsV4HAgR7DiKtY1WmoGPvUqCkog1WIkjCqjtfMFK4ODipmHc-_UYR7VhPp3_1E8eKY_GaXbnbZflf39yMjeoJdxf0Q6J-tg3zQ_vf_NHnfMimSe-ZOv-8l53QroF9WZwVtzNBqk8ztSdbKuF2=w549-h526-no?authuser=0)
- We begin with a **vector processor** consisting of the **primary components** **Figure 4.2** shows.

> This processor, which is loosely based on ***Cray-1***, is the foundation for discussion throughout this section.
- We will call this instruction set architecture ***VMIPS***.
   - <u>Its scalar portion</u> is `MIPS`.
   - <u>Its vector portion</u> is `the logical vector extensions of MIPS`.
***
	The primary components of the instruction set architecture of VMIPS are the following:
1. ***Vector registers*** -->
   - Each <u>vector register</u> is a <u>fixed-length bank</u> holding a <u>single vector</u>.\
   &nbsp;
   - VMPIS has **`eight vector registers`**.
   - Each vector register holds **`64 elements`**, each **`64 bits wide`**.\
   &nbsp;
   - The vector register file needs to provide **`enough ports`** to feed all the vector **`functional units`**.
   - These ports will allow a high degree of overlap among vector operations to different vector registers.
   - The read and write ports, which total **`at least 16 read ports and 8 write ports`**, are connected to the functional unit inputs or outputs by a pair of ***crossbar switches***.\
&nbsp;
2. ***Vector functional units*** -->
   - Each unit is **`fully pipelined`**, and it can start a **`new operation`** on **`every clock cycle`**.
   - A ***control unit*** is needed to detect **hazards**:
      - Both structural hazards for functional units.
      - Data hazards on register accesses.
   - Figure 4.2 shows that VMIPS has **`five functional units`**.
   - For simplicity we focus exclusively on the **`floating-point functional units`**.\
&nbsp;
3. ***A set of scalar registers*** -->
   - Scalar registers can also provide data as input to the vector functional units.
   - Scalar registers can also compute addresses to pass to the vector load/store unit.
   - These are the normal **`32 general-purpose registers`** and **`32 floating-point registers`** of MIPS.
   - One input of the vector functional units latches scalar values as they are read out of the scalar register file.\
&nbsp;
4. ***Vector load/store unit*** -->
   - The vector memory unit loads or stores a vector to or from memory.
   - The VMIPS vector loads and stores are **`fully pipelined`**, so that words can be moved between between the vector registers and memory with a bandwidth of **`one word per clock cycle`**, after an **`initial latency`**.
   - This unit would also normally handle scalar loads and stores.

***

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f-oKuT9SrEVlYJKG7e_fzDlPPBm9sZR2Ufeg1AlmPEjvAtcGJ8q9WXoIJGJllm0z6-KlqcJsMA2S_IoXFh9O4NlIYSsvpccgT1wDkkKxyxjWLbEmSt9tsil_rBj1YdUDPOnuD64SM5xne-vZJwMwqy=w591-h509-no?authuser=0)
- **Figure 4.3** lists the VMIPS vector instructions.
***
	Vector Functional Units
- In VMIPS, vector operations use the same names as scalar MIPS instructions, but with the letters **"VV"** appended.
> Thus **ADDVV.D** is an `addition of two double-precision vectors`.
- The vector instructions take as their input either:
   - A pair of vector registers (ADDVV.D).
   - A vector register and a scalar register, designated by appending "VS" (ADDVS.D).
   - In the latter case, all operations use the same value in the scalar register as one input: `The operation ADDVS.D will add the contents of a scalar register to each element in a vector register`.
  > The vector functional unit gets a copy of the **scalar value** at **issue time**.

> Most vector operations have a **`vector destination register`**, although a few (such as population count) produce a scalar value, which is stored to a **`scalar register`**.
***
	Loads and Stores
- The names **LV** and **SV** denote vector load and vector store.
  - And they load or store an entire vector of double-precision data.
- One operand --> is the vector register to be loaded or stored.
- The other operand --> which is a MIPS general purpose register, is the starting address of the vector in memory.

> As we shall see, in addition to the vector registers, we need:
>    - Two additional special-purpose registers:
>      - **The vector-length register**.
>          - Used when the natural vector length is not 64.
>      - The vector-mask register.
>        - Used when loops involve IF statements.
***
	Some notes
- The ***power wall*** leads architects to value architectures that `can deliver high performance without the energy and design complexity of highly out-of-order superscalar processors`.
- Vector instructions are a natural match to this trend, since architects can use them to increase performance of **`simple in-order scalar processors`**.
   - Without greatly increasing energy demands and design complexity.

> In practice, developers can express many of the programs that ran well on complex out-of-order designs more efficiently as data-level parallelism in the form of vector instructions.
- With a vector instruction, the system can perform the operations on the vector data elements in many ways, including:
   1. **Operating on many elements simultaneously**.\
&nbsp;
- This ***flexibility*** lets vector designs use `slow` but `wide` <u>execution units</u> to achieve `high performance` at `low power`.\
&nbsp;
- Further, the `independence of elements within a vector instruction set` allows ***scaling*** of functional units without performing additional costly dependency checks, as superscalar processors require.\
&nbsp;
- Vectors naturally accommodate ***varying data sizes***.
   - Hence, one view of a register size is **`64 64-bit data elements`**.
   - But **`128 32-bit elements`**, **`256 16-bit elements`**, and even **`512 8-bit elements`** are equally valid views.

> Such **hardware multiplicity** is why a vector architecture can be useful for:
>    1. Multimedia applications.
>    2. Scientific applications.


#### How Vector Processors Work: An Example
> We can best understand a vector processor by looking at a **vector loop** for **VMIPS**.

> Let's take a typical vector problem, which we use throughout this section.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e5WsXAMcTZzBd3WL7fK_LSVbNDaeKnZJ40OO_zizU2UzAoMPpqnG-CP-YOznYULeMbUTb7q3SS88jOcUALqDptQt60kcs6eUskauIEu8f4xew0RjycUX88os0LoM5Ah1ceVV_0XFp9v3PEpbWuIBHM=w867-h59-no?authuser=0)
- **X** and **Y** are **vectors**, `initially resident in memory`, and **a** is a **scalar**.

> This problem is the so-called ***SAXPY*** or ***DAXPY*** loop that forms the <u>inner loop</u> of the ***Linpack benchmark***.
> - **SAXPY** --> Single Precision A times X plus Y.
> - **DAXPY** --> Double Precision A times X plus Y.
> - **Linpack** is a collection of `linear algebra routines`, and the **Linpack benchmark** consists of routines for `performing Gaussian elimination`.

> For now let us assume that the number of elements, or length, of a vector register (64) **`matches`** the **`length of the vector operation`** we are interested in.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d5_r5vz0jY4f6MeXuUdtzjo7NAx88pBahLbfDlUmd6kDQQ7qHffhnWR5NOXzzi54siP76OGWNjec6I2Q1Xfzw-3c1-6OXaX38ULiDYCZ1MvJ9jRh0Bba0UjffBfoivo_eL5BnSimw_seMsOdP2fsXt=w1006-h148-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cYXF1x2Wryu2KGuIOQkRFo5c194enLYJHjQGzOLKq2LxPcF4ZwKmImQnEq5PHgoSP92CZ6aMMqfdcWUWRv1rSJiUOPBrdcTDlvhbcFFWoXNrLMTmRRzkucXeJ0KqU8ecNon_F5ZSPE3FNdEF_3BaV2=w732-h491-no?authuser=0)
> Another important difference between MIPS and VMIPS is the ***frequency*** of ***pipeline interlocks***.
- In the straightforward MIPS code, every **ADD.D** must wait for **MUL.D** and every **S.D** must wait for the **ADD.D**.
- On the vector processor, each vector instruction will only stall for the `first element` in `each vector`, and then subsequent elements will flow smoothly down the pipeline.

> Thus, ***pipeline stalls*** are required only once ***per vector instruction***, rather than once ***per vector element***.

> Vector architects call `forwarding` of `element-dependent operations` ***chaining***, in that the **`dependent operations`** are **`"chained"`** together.

> In this example, the pipeline stall frequency on MIPS will be about **64x** higher than it is on VMIPS.
>    - ***Software pipelining*** or ***loop unrolling*** can reduce the pipeline stalls on MIPS.
>    - However, the large difference in instruction bandwidth cannot be reduced substantially.

#### Vector Execution Time
- The execution time of a **sequence** of **vector operations** primarily depends on three factors:
   - (1) The length of the operand vectors.
   - (2) Structural hazards among the operations.
   - (3) The data dependences.
- Given the ***vector length*** and the ***initiation rate***, which is the <u>rate at which a vector units consumes new operands and produces new results</u>, we can `compute the time for a single vector instruction`.

> All modern vector computers have vector functional units with multiple parallel pipelines (or ***lanes***) that can produce `two or more results per clock cycle`.

> But they may also have some functional units that are `not fully pipelined`.

> For simplicity, our VMIPS implementation has **one lane** with an **initiation rate** of **one element per clock cycle** for **individual operation**.
> - Thus, the **execution time in clock cycles for a single vector instruction** is approximately the **`vector length`**.
***
- To simplify the discussion of **`vector execution`** and **`vector performance`**, we use the <u>notion</u> of a <u>convoy</u>.
  - Which is the set of vector instructions that could potentially execute together.

> As we shall soon see, you can estimate performance of a section of code by **`counting the number of convoys`**.
- **Rule 1:** The instructions in a convoy ***must not contain*** any structural hazards.
  - If such hazards were present, the instructions would need to be serialized and initiated in different convoys.
- **Rule 2:** To keep the analysis simple, we assume that a convoy of instructions must complete execution before any other instructions (scalar or vector) can begin execution.

> It might seem that in addition to vector instruction sequences with structural hazards, sequences with **read-after write dependency hazards** should also be in separate convoys, but chaining allows them to be in the same convoy. 
***
	Chaining
> Chaining allows a vector operation to start as soon as the individual elements on its vector source become available.
> - The **results** from the **`first functional unit`** in the chain are ***"forwarded"*** to the **`second functional unit`**.
- In practice, we often implement chaining by allowing the processor to <u>read and write a particular vector register at the same time</u>, albeit to <u>different elements</u>. 

> `Early implementations of chaining` worked just like **`forwarding in scalar pipelining`**, but this restricted the timing of the source and destination instructions in the chain.

> `Recent implementation` use ***flexible chaining***, which allows a vector instruction to chain to essentially any other active vector instruction.

> All modern vector architectures support flexible chaining, which we assume in this chapter.
***
	Convoys
- To turn convoys into **execution time** we need a **`timing metric`** to estimate the **`time for a convoy`**.
   - It is called a ***chime***, which is simply the **`unit of time`** taken to execute one convoy.

> Thus, a vector sequence that consists of ***m*** convoys executes in ***m*** chimes.
> - For a vector length of ***n***, for VMIPS this is approximately ***m x n clock cycles***.

> The ***chime approximation*** ignores some processor-specific <u>overheads</u>, many of which are `dependent` on `vector length`.
> - Hence, measuring time in chimes is a `better approximation` for **`long vectors`** than for **`short ones`**.

> We will use the chime measurement, rather than **`clock cycles per result`**, to indicate explicitly that we are ignoring certain overheads.
***
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d5e6aqEd8fp12TuBD3T6untVNclQFCIA0JSNx2kCuDBpNo4Tpi29G770Qc7TH5dojJX7VhlmgKhvOEi7El9ZfqyqI_ldMGUEvSM9tPMs3UrMlTDJqw6kUK6ACll8d1Vc_P_Wzz0ylnM2Yy7O71YdxK=w984-h320-no?authuser=0)

#### *Answer*
- The first convoy starts with the **first LV instruction**.
- The **MULVS.D** is **`dependent`** on the **first LV**, but chaining allows us it to be in the same convoy.\
&nbsp;
- The **second LV instruction** must be in a **`separate convoy`** since there is a **`structural hazard`** on the **`load/store unit`** for the **`prior LV instruction`**.
- The **ADDVV.D** is dependent on the the **`second LV`**, but it can again be in the same convoy via chaining.\
&nbsp;
- Finally, the **SV** has a structural hazard on the LV in the second convoy, so it must go in the third convoy.

> This analysis leads to the following layout of vector instructions into convoys.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dsdtDmXmut0occPBH4TwSTJ33ooRLpdVd1Es7hBXWjQlVk1SAwe7uP9Kl92ctAgyQ4izOaAJr210Zaf3JRLacXEV5UAlWYaWDgQQKodbbJkSwgpOry21uTNLm0VTocrp3kIr4vNyHsv1rDczafQVy_=w768-h118-no?authuser=0)

> This sequence requires three convoys.
> - Since the sequences takes **three chimes** and there are **two floating-point operations per result**, the number of cycles per FLOP is **`1.5`** (ignoring any vector instruction issue overhead).

> Note that, although we allow the **LV** and **MULVS.D** both to execute in the first convoy, most vector machines will take `two clock cycles` to `initiate the instructions`.
- This example shows that the chime approximation is reasonably accurate for <u>long vectors</u>.
- For example, for **`64-element vectors`** --> the time in chimes is **3**, so the sequence would take about **64 x 3 or 192 clock cycles**.
- The overhead of issuing in two separate clock cycles would be <u>small</u>.
***
	Another source of overhead.
> Another source of overhead is far more significant than the issue limitation.
- The most important source of overhead ignored by the chime model is vector ***start-up time***.

> The start-up time is principally determined by the `pipelining latency` of the `vector functional unit`.
- For **VMIPS**, we will use the **`same pipeline depth`** as the **Cray-1**, although latencies in more modern processors have tended to increase, especially for vector loads.

> All `functional units` are `fully pipelined`.
- The pipeline depths are:
   - **6** clock cycles for floating-point add.
   - **7** clock cycles for floating-point multiply.
   - **20** clock cycles for floating-point divide.
   - **12** clock cycles for vector load.

> Given these vector basics, the next several subsections will give optimizations that either:
>    1. Improve the performance.
>     2. Increase the types of programs that can run well on vector architectures.
- In particular, they will answer these questions.

### Multiple Lanes: Beyond One Element Per Clock Cycle
- A critical advantage of a vector instruction set is that it allows **`software`** to pass a **`large amount of parallel work`** to **`hardware`** using <u>only a single short instruction</u>.

> A **`single vector instruction`** can include scores of independent operations yet be ***encoded*** in the ***same number of bits*** as a **`conventional scalar instruction`**.
- The ***parallel semantics*** of a vector instruction allow an implementation to execute these elemental operations using a deeply pipelined functional unit, as in the VMIPS implementation we have studied so far:
   - An array of parallel functional units.
   - A combination of parallel and pipelined functional units.\
&nbsp;
- **Figure 4.4** illustrates how to improve vector performance by using parallel pipelines to execute a vector add operation.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f2S2MTv_K6hgEECroOXtAORA1gPZK9PBdUwASg7hA0DQc_pboRe1MAYHfYCMmx5kGoVRzKOmegRf7V2BygxSZcWrcjt7KfzWXXBoNHfaAhbLx3LeHExX9zng3c2mXkR97-VFfhuwr1niNdnSadlhcb=w494-h445-no?authuser=0)
- The VMIPS instruction set has the property that all **`vector arithmetic instructions`** only allow element ***N*** of one vector register to take part in operations with element ***N*** from other vector registers.

> This dramatically simplifies the construction of a highly parallel vector unit, which can be structured as multiple parallel lanes.
***
	Lanes
- **Figure 4.5** shows the structure of a **`four-lane vector unit`**.


![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cVNvfrY6CE9DVLLoyH5ZL5Hj9HIGmjfvooBt94kI0E67wEf8YqzTBkUB_L7TURhfwE9fkacSTdiXrmyG0Hoza5jPe8Wyn1xHeI6V11fWfCVAfpbakmRGgeve3Ij9TJ3dRVcu6Cbr5yLVNjAA8hryZx=w437-h429-no?authuser=0)
- Thus, going to `four lanes` from `one lane` reduces the number of clocks for a chime from **64** to **16**.
- For multiple lanes to be ***advantageous***, both the applications and the architecture must support `long vectors`.
  - Otherwise, they will execute so quickly that you'll run out of instruction bandwidth, requiring **ILP techniques** to supply enough vector instructions.

> Each lane contains one portion of the vector register file.

> Each lane contains one execution pipeline from each vector functional unit.

> Each vector functional unit executes vector instructions at the rate of ***one element group per cycle*** using ***multiple pipelines, one per lane***.
> - The first lane holds the first lane (element 0) for all vector registers.
>- And so the ***first element*** in any vector instruction will have its **`source`** and **`destination operands`** located in the ***first lane***.\
>&nbsp;
> - This allocation allows the ***arithmetic pipeline*** local to the lane to complete the operation without communicating with other lanes.
> - Accessing main memory also requires only ***interlane wiring***.
> - Avoiding ***interlane communication*** reduces the <u>wiring cost</u> and <u>register file ports</u> required to build a highly parallel execution unit, and helps explain why vector computers can complete <u>up to 64 operations per clock cycle</u>:
>     - 2 Arithmetic units.
>     - 2 Load/store units.
>     - Across 16 lanes.

> Adding multiple lanes is a popular technique to improve vector performance as it:
>    1. Requires **`little increase in control complexity`**.
>    2. **`Does not require changes to existing machine code`**.
>    3. It also **`allows designers to trade off die area, clock rate, voltage, and energy`** without sacrificing ***peak performance***.
>    - If the clock rate of a vector processor is ***halved***, ***doubling*** the number of lanes will retain the same potential performance.


### Vector-length Registers: Handling Loops Not Equal to 64
> A vector register processor has a `natural vector length` determined by the `number of elements` in each `vector register`.
> - This length, which is **64** for **VMIPS**, is unlikely to match the real vector length in a program.
- Moreover, in a real program the length of a particular vector operation is often ***unknown*** at ***compile time***.
- In fact, a single piece of code may require different vector lengths.
***
	Example

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eAv1XgJQrTgw3HO6f0tPfvs0rCq-5ORLsa0gWVV2H516vnHF31uvjdAf-QCfmN4RbRnwpAI6ckE5pK-DpF5qe5tqB6Qg9vcSfwEB8hzwG2CajSM5j8w7JPkZiSF2KbGMILjykQ0gFxiwUt_9ECLTI-=w780-h74-no?authuser=0)

> The size of all the vector operations depends on n, which may not be known until <u>run time</u>.
- The value of ***n*** might also be a ***parameter*** to a ***procedure*** containing the above loop and therefore subject to change during execution.
***
	Solution
- The solution to these problems is to create a ***vector-length register (VLR).***
- The ***VLR*** controls the length of any vector operation, including a `vector load` or `store`.\
&nbsp;
- The value in the ***VLR***, however, `cannot be greater than the length of the vector registers`.
- This solves our problem as long as the real length is less than or equal to the ***maximum vector length (MVL).***
- The MVL determines the number of data elements in a vector of an architecture.
- This parameter means the length of the vector registers can grow in later computer generations <u>without changing the instruction set</u>.
   - Multimedia SIMD extensions have no equivalent of MVL, so they change the instruction set every time they increase their vector length.
***
> What if the value of ***n*** is not known at compile time and thus may be greater than the MVL?
- To tackle the second problem where the vector is longer than the maximum length, a technique called ***strip mining*** is used.
- **Strip mining** is the <u>generation of code</u> such that each vector operation is done for a size less than or equal to the MVL.

> **Step 1:** We create **`one loop`** that handles any number of iterations that is a multiple of the MVL.

> **Step 2:** We create **`another loop`** that handles any remaining iterations and must be less than the MVL.
- In practice, compilers usually create a single strip-mined loop that is ***parameterized*** to handle both portions by changing the length.

> We show the strip-mined version of the DAXPY loop in C:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cNgI-mIxqiUkYhr4O22Y29ENqgYySiut8GKnnzfJmJ7n6dApt3G0aV0zB3G3D0jp5R-9_shczYDhAiivaSxWCMut3U2LjtLyvVPT2i-cTyG7insu-gOiaQ1163wjYS7yBLUmz25pjfwp1oD3vCRJ8V=w536-h149-no?authuser=0)
- The term ***n/MVL*** represents truncating integer division.
- The effect of this loop is to block the vector into ***segments*** that are then processed by the inner loop.
   - The `length` of the `first segment` is **(n % MVL)**.
   - The `length` of the `subsequent segments` is **(MVL)**.
- The **`inner loop`** of the preceding code is vectorizable with length **VL**, which is equal to either:
   - **(n % MVL)**.
   - **(MVL)**.
- The VLR register must be set `twice in the code`, once at each place where the variable VL in the code is assigned.
- **Figure 4.6** shows how to split the long vector into segments.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eHiro96-ALe7QGTy_N25dLOhhMaWOMpAw_LWZ7MwlfsEGhUsvhGsEoK6fStgB7rvlIwOnpeIcPAsoNytkpIbsTXZqvM2YN9w1oU6e4FCyhRM6fLNopgUSjDJHEozJ9vakufnwiXFDObj7KL9OF0bCD=w530-h207-no?authuser=0)

#### Vector Mask Registers: Handling IF statements in Vector Loops
> From **Amdahl's law**, we know that the speedup on programs with `low` to `moderate` levels of vectorization will be <u>very limited</u>.
- (1) **`The presence of conditionals (IF statements) inside loops`** and (2) **`the use of sparse matrices`** are two main reasons for lower levels of vectorization.\
&nbsp;
- Programs that contain **IF** statements in loops cannot be run in `vector mode` using the techniques we have discussed so far.
   - Because the **IF** statements introduce ***control dependences*** into a loop.
   - Likewise, we cannot implement **sparse matrices** efficiently using any of the capabilities we have so far.
***
	Example
> Consider the following loop written in C:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ezxUi360GswSJjCc_bpdgiWYU-LAxpfzXFI68D-cKKze4fXxgLhLmPVmSrycIJzoGKxJTxmknrU-VYbu9QD5XwdhKH7M1UHOYpiBEnngnKNxcwdSy6u4qIEy7lhtzTUTSmigJDZWO63KLXcCrr36r1=w767-h97-no?authuser=0)
- This loop cannot normally be vectorized because of the conditional execution of the body.
  - However, if the inner loop could be run for the iterations for which <img src="https://render.githubusercontent.com/render/math?math=X[i] \neq 0">, then the subtraction could be vectorized.
***
	Solution
> The common extension for this capability is ***vector-mask control***.
- Mask registers essentially provide conditional execution of each element operation in a vector instruction.
- The **`vector-mask control`** uses a **Boolean vector** to control the execution of a <u>vector instruction</u>, just as conditionally executed instructions use a **Boolean condition** to determine whether to execute a <u>scalar instruction</u>.

> When the **`vector-mask register`** is `enabled`, any vector instructions executed operate ***only*** on the ***vector elements*** whose ***corresponding entries*** in the vector-mask register are ***one***.
> > The **`entries`** in the **`destination vector register`** that correspond to a `zero` in the `mask register` are `unaffected` by the `vector operation`.

- Clearing --> the vector-mask register sets it to all ones, making subsequent vector instructions operate on all vector elements.

> We can now use the following code for the previous loop, assuming that the starting address of **X** and **Y** are in **Rx** and **Ry** respectively:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cMy0r82amEf644JTs8sQ3aiLXOaR6S1BA0EzzQWr23rqcvRunWex-FUVfq9uviLL0-GxxOQ6RaiWIB2kw-jLzqeLp-pjl3OWcDz2EetlgmzffDNjCWCbYO_ETyPHUyCNvQ5mBrUDh0QVs7AfLoiK8A=w802-h189-no?authuser=0)

> ***Compiler*** writers call the transformation to change an **IF** statement  to a straight-line code sequence using conditional execution ***if conversion***.

## 4.5 Detecting and Enhancing Loop-Level Parallelism
> Loops in programs are the foundationhead of many of the types of parallelism we have discussed above.
- We define precisely when:
   - A loop is parallel (or vectorizable).
   - How dependence can prevent a loop from being parallel.
   - Techniques for eliminating some types of dependences.
- Finding and manipulating loop-level parallelism is critical to **exploiting** both **DLP** and **TLP**, as well as the more aggressive **static ILP approaches**.
> **`Most analysis of ILP`** is done once instructions have been generated by the compiler.
>    - Loop level analysis involves determining what dependences exist among the operands in a loop across the iterations of that loop.
>    - For now, we will consider only ***data dependences***, which arise when an operand is written at some point and read at a later point.
>    - Name dependences also exist and may be removed by the **`renaming techniques`**.

> **`Loop-level parallelism`** is ***normally analyzed*** at the ***source level*** or close to it.
> - The analysis of loop-level parallelism focuses on determining whether data accesses in **`later iterations`** are ***dependent*** on ***data values produced*** in **`earlier iterations`**.
> - Such dependence is called ***loop-carried dependence***.
> > Most of the examples we considered had no loop-carried dependences, and, thus, are loop-level parallel.
***
	Loop-level parallel

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e2xtnODi59pW5orucBliwEzR2_V8uN_GCP-aCnevMb0Chx06bWNJnXwskRszXUoFZ45DsyxVilmZbY6ZkF15q6R3g9M3t-jrEBgdqFsud1_1DXSyMt7TgEX2xzBPFxMf8Yex6NuleAjdPolbK9T_hC=w620-h102-no?authuser=0)
- In this loop, the two uses of **x[i]** are **dependent**, but this dependence is `within a single iteration` and is `not loop carried`.

> Because finding loop-level parallelism involves recognizing structures such as:
>    - **Loops**.
>    - **Array references**.
>    - **Induction variable computations**.\
>     the compiler can do this analysis more easily at or near the source level, as opposed to the <u>machine code level</u>.

***
	Loop-carried depedence

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ca48uvFDmOWFcywp8UISWwDls_I8y8stw6YziIcUk3mPg0NmjE2B698SPkjhKwraFlNd35ihvseOdSZPMVUwnkh1UDMdyW9uzu3CP99yXuZ9YlIta7Zr7sJDtlPgE-GxwwL-87_D5Yv3r8XmpP9EkO=w894-h486-no?authuser=0)
- These two dependences are different and have different effects.

> To see how they differ, let's assume that only one of these dependences exists at a time.
- Because the dependence of **statement S1** is on an **`earlier iteration`** of **S1**, this dependence is **<u>loop carried</u>**.
   - This dependence forces `successive iterations` of this loop to `execute in series`.
- The second dependence **S2** on **S1** is within an iteration and is **<u>not loop carried</u>**.
   - Thus, if this were the only dependence, `multiple iterations` of the loop could `execute in parallel`, as long as each pair of statements in an iteration were kept in order.

> These intra-loop dependences are common.
> - A sequence of vector instructions that uses ***chaining*** exhibits exactly this sort of dependence.

> **Note:** It is also possible to have a loop-carried dependence that does not prevent parallelism, as the next example shows.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cpfF60KNeOwlN3hmprt9PrvBkl4C4WEJCpODsKFs1c4z1AXsTQ6iU_zf4RwzbeBz-Krmu6xcixW34f3T6cXfjeLTFsgDenRafrWtC9tJnrq01-qRhOxj7ienToAQyosPDvfj_-D6XL0wCc_J1WMRiS=w681-h338-no?authuser=0)
- Although there are no **circular dependences** in the above loop, it ***must be transformed*** to conform to the `partial ordering` and expose the `parallelism`.
- Two observations are critical to this transformation:

1. There is no dependence from **S1** to **S2**.
   - If there were, then there would be a `cycle` in the `dependences` and the loop would not be parallel.
   - Since this other dependence is absent, interchanging the two statements will not affect the execution of **S2**.
2. On the first iteration of the loop, statement **S2** depends on the value of **B[0]** computed ***prior*** to ***initiating the loop***.

> These two observations allows us to replace the loop above with the following code sequence:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dzbRILN5-ZWUpynPlpOMh0L0uJdjdlplU3ikXAmP_ywQpM4FE9ryaKxiIvLUY7Ha_UQH2zJ3C4aVNuypXfqGQRdNy_5FAHSlTIaJp_hF9J8pqtt9QwzYQDNlHrf0uGcfT0bjnhze9FGQNVEpcnHtdy=w904-h204-no?authuser=0)
- The dependence between the two statements is no longer **loop carried**, so that iterations of the loop may be overlapped, provided the statements in each iteration are `kept in order`.

