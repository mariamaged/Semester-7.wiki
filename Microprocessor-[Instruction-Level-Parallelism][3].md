# Microprocessors - Instruction Level Parallelism
## 3.1 Instruction-Level Parallelism: Concepts and Challenges
> All processors since about 1985 use ***pipelining*** to <u>overlap</u> the ***execution*** of ***instructions*** and ***improve performance***.
- This potential overlap among instructions is called ***instruction-level parallelism (ILP)*** --> since the instructions can be evaluated ***in parallel***.
***
> There are two largely separable approaches to exploiting ILP:
1. **An approach that relies on hardware** --> 
   - To help discover and exploit the parallelism dynamically.
2. **An approach that relies on software technology** -->
   - To find parallelism statically at compile time.

> Processors using the **`dynamic, hardware-based approach`**, including the **Intel Core Series**, dominate in the ***desktop, and server markets***.

> In the ***personal mobile device market***, where ***energy efficiency*** is often the key objective, designers exploit lower levels of instruction-level parallelism.
> - Thus, in 2011, most processors for the PMD market use static approaches, as we will see in the ARM Cortex-A8.
> - However, future processors (e.g., the new ARM Cortex-A9) are using dynamic approaches.
***
- The value of the **CPI** (cycles per instruction) for a pipelined processor is the **`sum`** of the **`base CPI`** and **`all contribution from stalls`**:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dRxl6zjv1vCj464jJ8_ZHC3uP2VKzRiekq2h0JHictWzxfYw2yKO0LuyN7Tku04BkPwCNcDsQdRS_81WozYU9ltDP3NYkZXq3tyvB_Zz6TRXA74GE3Z8vC5bk5DKJfXZ6bLlS3Kgkl8bO22Z2FsU7P=w794-h55-no?authuser=0)
- The **ideal pipeline CPI** is a `measure` of the `maximum performance` attainable by the `implementation`.
- By **`reducing`** each of the **`terms`** of the **`right-hand side`**, we **decrease** the **overall pipeline CPI** or, alternatively, **increase** the **IPC (instructions per clock)**.

#### What is Instruction-Level Parallelism
- The amount of parallelism available within a ***basic block*** ->
   - `A straight-line code sequence with no branches in except to the entry and no branches out except at the exit.`\
   is quite small.
- For typical MIPS programs, the average dynamic branch frequency is often between `15%` and `25%`, meaning that between `three` and `six` instructions execute between a pair of branches.

> Since these instructions are likely to **`depend upon one another`**, the ***amount*** of ***overlap*** we can ***exploit*** within a ***basic block*** is likely to be ***less than the average basic block size***.
> - To obtain substantial performance enhancements, we must exploit ILP across multiple basic blocks.
***
	Loops
- The simplest and most common way to increase the ILP is to exploit parallelism `among iterations of a loop`.
> This type of parallelism is often called ***loop-level parallelism***.

> Here is a simple example of a loop that adds two 1000-element arrays and is completely parallel:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c7r3aFE6ZwsztrE5Oge-iPa6xC1AG-NauVlOwGqf-_u7H4V0IgMgp2gOEkfyrtAboF4DO6v3ROSlial4hhmlOry9XU32qkdeYZKN_mSN8KnfF7RJkYnjHuL7zuowxXvbU2EWakYrOEaJHCha4Z1dMU=w647-h65-no?authuser=0)
- Every iteration of the loop can overlap with any other iteration, although within each loop iteration there is little or no opportunity for overlap.

> We will examine a number of techniques for converting such loop-level parallelism into instruction-level parallelism.
> - Basically, such techniques work by unrolling the loop either statically by the compiler.
> - Dynamically by the hardware.

### Data Dependences and Hazards
> Determining how one instruction depends on another is ***<u>critical</u>*** to --> 
>    - Determining how much parallelism exists in a program.
>    - How that parallelism can be exploited.

> In particular, to exploit instruction-level parallelism we must determine <u>which instructions</u> can be <u>executed</u> in <u>parallel</u>.
- If two instructions are ***parallel***, they can ***execute simultaneously*** in a ***pipeline*** of ***arbitrary depth*** `without causing any stalls`.
> Assumption: The pipeline has sufficient resources (and hence no structural hazards exist).
- If two instructions are ***dependent***, they are ***not parallel*** and must be ***executed in order***, although they may often be ***partially overlapped***.

> They key in both cases is to determine whether an instruction is dependent on another instruction.

### *Data Dependences*
- There are three different types of dependences:
1. **Data dependences** (also called **true data dependences**).
2. **Name dependences**.
3. **Control dependences**.\
&nbsp;
- An instruction ***j*** is ***data dependent*** on instruction ***i*** if either of the following holds:
   - Instruction ***i*** produces a result that may be used by instruction ***j***.
   - Instruction ***j*** is data dependent on instruction ***k***, and instruction ***k*** is data dependent on instruction ***i***.

> The second condition simply states that one instruction is dependent on another is there exists a `chain` of `dependences` of the `first type` between the two instructions.
> - The **dependence chain** can be as long as the **entire program**.
> - Note that a dependence within a single instruction (such as ADD R1, R1, R1) is not considered a dependence.
***
	Example
- For example, consider the following MIPS code sequence that increments a vector of values in memory.
   - Starting at **0(R1)**.
   - And with the last element at **8(R2)**.
   - By a scalar in register **F2**.

> For simplicity, throughout this chapter, our examples ignore the effects of delayed branches.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3daYpCtsLWXNZ7N-fdUqpjpjftGGYdEo_WxqzjEE1CZ0MgvKKaP4W9nsYdqrQz1ID9gNulBjnjZJncg47Xbt_h0Xj61L9VlMzk3PzO1gb_b8qTE9zOSICS2yQPmw0BIKCCfCVwrNJMseeLCdD3CLPM1=w778-h154-no?authuser=0)
- The data dependences in this code sequence involve both floating-point data:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cRR0aZU1bPGYzSvtyTRJ1OWfYPA9y5Te5OTC8njhBASi16hPnbJNgbFxoYBCzBMvs0lhP_mNk_vsdD_P56C2RitvPA3X2_v0SlmdB5tF84te-BGWsfEs8BLIlpYnFtsuOUKE40sjoki63diWkG6Mbx=w730-h124-no?authuser=0)\
and integer data


![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3caHg9UucXMTPmCCRaYu4zkFoVdwUEi5tPAC-gbQiLczNx5AlCM5J127-miNUR_yYTsJylQ4bex3HnlkMNLFKz7n4zohh9YYWDeO5nSDC4vmxZwQYa2vzivOsZhfhX2pKVL1POCTIxXmvbT9kyQTilM=w731-h147-no?authuser=0)
- In both the of the above dependent sequences, as shown by the arrows, each instruction depends on the previous one.

> The arrows here and in the following examples show the **`order`** that **`must be preserved`** for **`correct execution`**.
> - The arrow points from an instruction that must precede the instruction that the arrowhead points to.
- If two instructions are ***data dependent***, they must execute in order and cannot execute simultaneously or be completely overlapped.
> The dependence implies that there would be a **`chain of one or more data hazards`** between the two instructions.
> - Executing the instructions simultaneously will cause a processor:
>     - With pipeline interlocks.
>     - And a pipeline depth longer than the distance between the instructions in cycles.\
>    `to detect a hazard and stall`.\
>    `thereby reducing or eliminating the overlap`.
> - In a processor without interlocks that relies on **compiler scheduling**, the compiler cannot schedule dependent instructions in such a way that they completely overlap.
>   - Since the program <u>will not execute correctly</u>.
***
	Source of data dependences
- The presence of a data dependence in an instruction sequence reflects a data dependence in the source code from which the instruction sequence was generated.

> The ***effect*** of the ***original data dependence*** must be ***preserved***.
- Dependences are a property of **`programs`**.
- Whether a given dependence results in an actual hazard being detected and whether that hazard actually causes a stall are properties of the ***pipeline organization***.
> This difference is critical to understanding how instruction-level parallelism works.
***
- A data dependence conveys three things:
1. The possibility of a hazard.
2. The order in which results must be calculated.
3. An upper bound on how much parallelism can possibly be exploited.

> Since a data dependence can limit the amount of instruction-level parallelism we can exploit, a major focus of this chapter is overcoming these limitations.
- A dependence can be overcome in two different ways:
   1. Maintaining the dependence **but avoiding a hazard**.
      - Scheduling the code is the primary method used to avoid a hazard without altering a dependence.
      - Such scheduling can be done both by the compiler and by the hardware.
   2. Eliminating a dependence by **transforming the code**.

> A data value may flow between instructions either through:
>   - Registers.
>   - Memory locations.

> When the data flow occurs in a register, `detecting` the `dependence` is `straightforward` since the **`register names`** are **`fixed`** in the instructions.
> - Although it gets more complicated when **`branches intervene`** and ***correctness concerns*** force a **`compiler`** or **`hardware`** to be ***conservative***.

> Dependences that flow through memory locations are `more difficult` to `detect`.
>   - Since two addresses may refer to the same location but look different.
>   - For example, **100(R4)** and **20(R6)** may be identical memory addresses.

> In addition, the effective address of a load or store may change from one execution of the instruction to another, so that **20(R4)** and **20(R4)** may be different.
> - Further complicating the detection of a dependence.

#### Name Dependences
- The second type of dependence is a ***name dependence***.
- A name dependence occurs when two instructions use the `same register` or `memory location`, called a ***name***.
> `But there is no flow of data between the instructions involved with that name.`
- There are two types of name dependences between an instruction ***i*** that precedes instruction ***j*** in program order:
1. An ***antidependence*** between instruction ***i*** and instruction ***j*** occurs when  instruction ***j*** writes a register or memory location that instruction ***i*** reads.
   - The original order must be preserved to ensure that ***i*** reads the correct value.
   - In the example on page 151, there is an antidependence between **S.D** and **DADDIU** on register **R1**.
2. An ***output dependence*** occurs when instruction ***i*** and instruction ***j*** write the same register or memory location.
   - The ordering between the instructions must be preserved to ensure that the value finally written corresponds to instruction ***j***.

> Both antidependences and output dependences are name dependences, as opposed to true data dependences, since `there is no value being transmitted between the instructions`.

> Because a name dependence is not a true dependence, instructions involved in a name dependence can ***execute simultaneously*** or be ***reordered***.
>  > If the name (register number or memory location) used in the instructions is ***changed*** so the instructions do not conflict.
- This renaming can be more easily done for register operands, where it is called **`register renaming`**.
- **Register renaming** can be done either:
    - Statically by a compiler.
    - Dynamically by the hardware.

#### Data Hazards
- A hazard exists whenever there is a name or data dependence between instructions.
 > And they are close enough that the overlap during execution would change the order of access to the operand involved in the dependence.
- Because of the dependence, we must preserve what is called ***program order***.
   - That is, the order that the instructions would execute in if it executed sequentially one at a time as determined by the original source program.

> The goal of both our software and hardware techniques is to **exploit parallelism** by **preserving program order** ***only where it affects the outcome of the program***.
- Detecting and avoiding hazards ensures that necessary program order is preserved.
***
	Data Hazards Classification
- Data hazards may be classified as one of three types, depending on the order of **read** and **write** accesses in the instructions.
> By convention, the hazards are named by the ordering in the program that must be preserved by the pipeline. 

> Consider two instructions ***i*** and ***j*** with ***i*** preceding ***j*** in the program order.
1. **RAW (Read after Write)** -->
   - ***j*** tries to read a source before ***i*** writes it, so ***j*** incorrectly gets the *old value*.
   - This hazard is the most common type and corresponds to a **`true data dependence`**.
   - Program order must be preserved to ensure that ***j*** receives the value from ***i***.
2. **WAW (Write after Write)** -->
   - ***j*** tries to write an operand before it is written by ***i***.
   - The writes end up being performed in the wrong order, leaving the value written by ***i*** rather than the value written by ***j*** in the destination.
   - This hazards corresponds to an **`output dependence`**.
   - WAW hazards are present only in pipelines that:
       - Write in more than one pipe stage.
       - Allow an instruction to proceed even when a previous instruction is stalled.
3. **Write after read (WAR)** -->
   - ***j*** tries to write a destination before it is read by ***i***, so ***i*** incorrectly gets the *new value*.
   - This hazard arises from an **`antidependence`** (or **`name dependence`**).
   - WAR hazards cannot occur in **`most static issue pipelines`**-even **`deeper pipeines`** or **`floating-point pipelines`**-because:
      - All reads are early (in the ID in the pipeline in Appendic C).
      - All writes are late (in the WB in the pipeline in Appendix C). 
   - A WAR hazard occurs either when:
      - There are some instructions that write results early in the instruction pipeline ***and*** other instructions that read a source late in the pipeline.
      - When instructions are reordered, as we will see in this chapter.

> Note that the RAR (*read after read*) case is not a hazard.

### *Control Dependences*
- The last type of dependence is a ***control dependence***.
- A control dependence determines the ordering of an instruction ***i*** with respect to a **`branch instruction`** so that instruction ***i*** is:
    - Executed in correct program order.
    - Only when it should be.

> Every instruction, except for those in the ***first basic block of the program***, is **`control dependent`** on **`some set of branches`**, and in general, these control dependences must be preserved to preserve program order.
- One of the simplest examples of a control dependence is the dependence of the statements in the **"then"** part of an **if statement** on the branch.
- For example in the code segment:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fPTEDX-BPogDfJdBsicSmNsmUDsBDZNoYsNYhdtkvgDXUoey2EuXKfNwILabDM6rAgdV4yZGcjobGlTEaZsLVSKMUvTDuFoFU-xS2WzkoTxyzwcl5ULwLQF2hhs_PxU83ZN-Gqb5OaBCFMlRrYLguO=w824-h200-no?authuser=0)

> **S1** is control dependent on **p1**.

> **S2** is control dependent on **p2** but not on **p1**.
- In general, two constraints are imposed by control dependences:
1. An instruction that is control dependent on a branch cannot be ***moved*** `before` the ***branch*** so that its execution ***`is no longer controlled`*** by the branch.
   - For example, we cannot take an instruction from the then portion of an if statement and move it before the if statement.
2. An instruction that is not control dependent on a branch cannot be ***moved*** `after` the ***branch*** so that its execution is ***`controlled by the branch`***.
3. For example, we cannot take a statement before the if statement and move it into the then portion.

> When processors preserve **strict program order**, they ensure that control dependences are also preserved.
- We may be willing to execute instructions that <u>should not have been executed</u>, however, thereby violating the control dependences.
    - ***If*** we can do so ***without*** affecting the **`correctness of the program`**.
    - Thus, control dependences is not the critical property that must be preserved.
    - Instead, the two properties critical to ***program correctness***-and normally preserved by maintaining both ***data*** and ***control*** dependences- are the ***exception behavior*** and the ***data flow***.

> Preserving the exception behavior means that **`any changes`** in the **`ordering of instruction execution`** `must not change` how exceptions `are raised in the program`.
- Often this is relaxed to mean that the reordering of instruction execution must not cause any new exception in the program.
***
	Example
- A simple example shows how maintaining the control and data dependences can prevent such situations.
- Consider this code sequence:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cbYAeXWWAdUJ9d-ZMZXrQFWJdbDYlioBGjxBak8SrDzO2XvRlGoStQF5UlibyMQsT95w91u8BL2vGK_2vwG7cVZE-hMqeFk8Skqswvc5p9A6lcDFbCHrDZNGnKtEaofmVfwLVGaz9x0R4TyeGjpL79=w794-h129-no?authuser=0)
- In this case, it is easy to see that if we do not maintain the data dependence involving **R2**, we can change the result of the program.
***
	Exceptions
- Less obvious is the fact that if we ignore the control dependence and move the load instruction before the branch -->  
   - The load instruction may cause a **`memory protection exception`**.

> Notice that ***no data dependence*** prevents us from interchanging the **BEQZ** and **LW**.
>    - It is only the **control dependence**.
- To allow us to reorder these instructions (and still preserve the data dependence), we would like to just `ignore the exception` when the `branch is taken`.
***
	Data Flow
- The ***data flow*** is the actual flow of data values among instructions that `produce results` and those that `consume them`.
- Branches make the data flow ***dynamic***, since they allow the source of data for a given instruction to come from **`many points`**.

> Put another way, it is insufficient to just maintain data dependences because:
> - An instruction may be ***data dependent*** on more than one ***predecessor***.

> Program order is what determines which predecessor will actually deliver a data value to an instruction.
> - Program order is ensured by maintaining the control dependences.

> For example, consider the following code fragment:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c3DVVSoN4vr1vvYCBSTZQ-PTDmwzM90wthx8BlS05EKfst4KbFULOPvEObhdykd7ZIlVn1qmvcxLu95iFpC1DrTdsZfRQ1zctWb-eF8umnobDdX1nksecHVmK-bOhbsOiDDdKDWKk2IqAjPJnDKkVS=w805-h170-no?authuser=0)
- In this example, the value of **R1** used by the **OR** instruction depends on whether the branch is taken or not.
> Data dependence alone is not sufficient to preserve correctness.
- The **OR** instruction is data dependent on both the **DADDU** and **DSUBU** instructions, but preserving that order alone is insufficient for correct execution.

> Instead, when the instructions execute, the data flow must be preserved:
> - **Case 1:** If the branch is not taken, then the value of **R1** computed by the **DSUBU** should be used by the **OR**.
> - **Case 2:** If the branch is taken, the value of **R1** computed by the **DADDU** should be used by the **OR**.

> By preserving the control dependence of the **OR** on the branch, we prevent an illegal change to the data flow.
> - For similar reasons, the **DSUBU** instruction cannot be moved above the branch.
- ***Speculation***, which helps with the exception problem, will also allow us:
    -  To lessen the impact of the control dependence.
    - While still maintaining the data flow.
***
	No exceptions or different data flow
> Sometimes we can determine that violating the control dependence cannot affect either:
>    - The exception behavior.
>    - The data flow.

> Consider the following code sequence:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ftyeW_-C_JRIM6WrsL3Tw66Z_Sw4TIS-M8sTueAXBZiF5-YYkzI4N10opCZXZ6hNMAqIdDkCY_QBL3x2sJkf6Sm5vKkZll2_tmPG0XStOAKOc9jGCyhOIDZewhqk_QWFaoz3Ditk8vFINypkoXr6nH=w764-h173-no?authuser=0)

- Suppose we know that the register destination of the **DSUBU** instruction **(R4)** was unused after the instruction labelled ***skip***.
   - The property of whether a value will be used by an upcoming instruction is called ***liveliness***.

> If **R4** were unused, then changing the value of **R4** just before the branch would not affect the data flow since **R4** would be ***dead*** in the code region after skip.
- Thus, if **R4** were dead and the existing **DSUBU** instruction could not generate an exception -->
   - We could move the **DSUBU** instruction `before the branch`, since the data flow cannot be affected by this change.

> If the branch is taken, the **DSUBU** instruction will execute and will be useless, but it will not affect the program results.
> - This type of code scheduling is also a form of speculation, often called **software speculation**, since the compiler is **`betting`** on the **`branch outcome`**.
> - In this case, the bet is that the branch is usually not taken.

## 3.2 Basic Compiler Techniques for Exposing ILP
> This section examines the use of a simple compiler technology to enhance a processor's ability to exploit ILP.
- These techniques are crucial for processors that use **static issue** or **static scheduling**.

### Basic Pipeline Scheduling and Loop Unrolling
> To keep a <u>pipeline full</u>, parallelism among instructions must be exploited by finding **`sequences`** of **`unrelated instructions`** that can be **`overlapped in the pipeline`**.
- To avoid a **pipeline stall**, the execution of a dependent instruction must be separated from the source instruction by a **distance** in **clock cycles** equal to the **pipeline latency** of **that source instruction**.

> A compiler's ability to perform this scheduling depends on both:
>    1. The amount ILP available in the program.
>     2. The latencies of the functional units in the pipeline.
- **Figure 3.2** shows the **FP unit latencies** we assume in this chapter.
    > Unless different latencies are explicitly stated.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ffFiibMxdTFEcIUjzNYsJcUOr2GkzID6Urujth0T8nQlNGi5yTDVmsyAdSJLaj6whm_atLJ-Y2c18DPjqF9CwTQ0OCRyBVXmPPZ-Nxzz3Fjt5YRv_s1bdNreoYzGdaTcuW8FBlsOR5vtFj4ltTIVuq=w928-h444-no?authuser=0)
- **Assumptions:**
    1. We assume the standard **five-stage integer pipeline**.
        - So that `branches` have a `delay` of `one clock cycle`.
    3. We assume that the functional units are **`fully pipelined or replicated`** (as many times as the pipeline depth), 
        - So that an an operation of any type can be issued on every clock cycle.
        - There are no structural hazards.
***
	In this subsection, we look at how a compiler can increase the amount of available ILP by transforming loops.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fFwvDoksz8UHptfAcndCiI4bhrrcOfBn3CVtGFD_DVkfZVP8wAElpcJMhLMY5EJ4QrKXPiCXp45mGozuEKkZx8HMiHglIQF7K-2WEgjLlAB2fm7DNiV4NoLVg2g-LPS85VGpT85MTpMuNZBq-d1TRa=w546-h92-no?authuser=0)
- We can see that this loop is parallel by noticing that the **body** of **each iteration** is **independent**.
> The first step is to translate the above segment to MIPS assembly language.
- In the following code segment, 
   - **R1** is initially the **`address`** of the element in the array with the highest address.
  - **F2** contains the **`scalar value`** ***s***.
  - **Register R2** is precomputed, so that **8(R2)** is the address of the last element to operate on.

> The straightforward MIPS code, not scheduled for the pipeline, looks like this:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dl5m5x6RLMeSgnxdbtqilzWwRiSOQxS0LVDujp9IpQsGuEBWgW6NXq69elHU2NqTjYn1xuzvPKV-KlRSdJ6smT9w3xfssQ4uoaB-IdotIGcC1AhCkexFyvXkapn2vBRVb0f5d0UhPy_Hv0LjLisqn_=w913-h212-no?authuser=0)

> Let's start by seeing how well this loop will run when it is scheduled on a simple pipeline for MIPS with the latencies from **Figure 3.2**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dEjunKW3bo1IMC-5DOZt97w527L9h41MHo4Jfiw2Q949WkgCRWEI7o_5cCd3m2iWVkUv25-clxgePKq5CYuXoSFfRDVw7jPyS81YgQEJ6E2oiMUZ0sFHZ2gudZc8GVXpyE1Neke73IDO-ekqQkCM10=w635-h532-no?authuser=0)
- In the previous example, we:
   - Complete one loop iteration.
   - Store back one array element **`every seven clock cycles`**.
> But the actual work of operating on the array element just takes **`three (the load, add, and store)`** of those seven clock cycles.
> -  The **`remaining four clock cycles`** consist of  **loop overhead** **`(the DADDUI and BNE)`** and **`two stalls`**.
- To eliminate these four clock cycles we need to get more operations relative to the number of overhead instructions.
***
	Loop Unrolling
- A simple scheme for increasing the number of instructions relative to the branch and overhead instructions is ***loop unrolling***.

> Unrolling simply replicates the loop body multiple times, <u>adjusting the loop termination code</u>.

> Loop unrolling can also be used to improve <u>scheduling</u>.
- Because it eliminates the branch, it allows instructions from different iterations to be scheduled together.
- In this case, we can eliminate the data use stalls by **creating additional independent instructions** within the loop body.
- If we simply replicated the instructions when we unrolled the loop, the **`resulting use of the same registers`** could ***prevent us*** from ***effectively scheduling the loop***.
> Thus, we will want to use different registers for each iteration, increasing the required number of registers.

***
	Example

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fxm5aFfVC5OSIIGqnXeNFmcZt77QIgVYtXDJxU-v2652REPk3hDbq08O1yNnGc1sAMFdLVHdiaeGcuPeeOhBtIKBEZUtG_A0lu9wjh_PXc61eU38OkK2YSTCBdVSNfiRWiFR9ODrxFw3lJ7rrrfDcQ=w689-h487-no?authuser=0)
- We have eliminated **`three branches`** and **`three decrements`** of **R1**.
 
> The addresses on the loads and stores have been compensated to allow the **DADDUI** instructions on **R1** to be merged.

> This optimization may seem trivial, but it is not; it requires symbolic substitution and simplification.
> - **Symbolic substitution and simplification** --> will rearrange expressions so as to allow constants to be collapsed, allowing an expression such as *((i + 1) + 1)* to be rewritten as *(i + ( 1 + 1))* and then simplified to *(i + 2)*.
- Without scheduling, every operation in the unrolled loop is followed by a dependent operation and thus will cause a **stall**.
> This loop will run in **`27 clock cycles`**:
>    1. 14 instructions cycles.
>    2. The **DADDUI** 1 stall.
>    3. Each **L.D** has 1 stalls.
>    4. Each **ADD.D** has 2 stalls.
>    > Or **6.75 clock cycles** for each of the four elements.
- Loop unrolling is normally done `early in the compilation process`.
  - So that **redundant computations** can be **`exposed`** and **`eliminated`** by the **optimizer**.
***
	Different loop body sizes
- In real programs we do not usually know the upper bound on the loop.
- Suppose it is ***n***, and we would like to unroll the loop to make ***k*** copies of the body.
- Instead of a single unrolled loop, we generate a **`pair`** of **`consecutive loops`**.
   - **The first** executes (n mod k) times 
     - And has a body that is the original loop.
   - **The second** is surrounded by an outer loop that iterates (n/k) times.
      - And has unrolled body.
> For large values of ***n***, most of the execution time will be spent in the unrolled loop body.
***
	Performance
- In the previous example, unrolling improves the performance of this loop by ***eliminating overhead instructions***, although it ***increases code size substantially***.

> <U>Question:</u> How will the unrolled loop perform when it is scheduled for the pipeline described earlier?

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fywbobN81nl6YyzJZx5E5dvY0jv3uHJl-Lt4xkrMaz7jHpPzi7nu5TQ58edKwGgWHhDdBigZzNkAnH76ocIxLz9mKmCCheVOu_9aOJ9zJPjwaIOjkzAam2WHkeoib0T9os-Xxd3UKzQfltbSjJX0cs=w839-h450-no?authuser=0)
- The execution time of the **unrolled loop** has ***dropped*** to a `total of 14 clock cycles` or `3.5 clock cycles per element`.
   - Compared with 9 cycles per element before any unrolling or scheduling.
   - Compared with 7 when scheduled but not unrolled.

> The gain from scheduling on the unrolled loop is even larger than on the original loop.
> - This **increase** arises because unrolling the loop **exposes more computation** that can be scheduled to **`minimize the stalls`**.
> - The code above has no stalls.

> Scheduling the loop in this fashion necessitates realizing that the **loads** and **stores** are **independent** and **can be interchanged**.

#### Summary of Loop Unrolling and Scheduling
> The key to many of these techniques is to know when and how the ordering  among instructions can be changed.
> - In our example, we made many such changes, which to us, as human beings, were obviously allowable.
> - **<u>In practice</u>**, this process must be performed in a methodical fashion either by **a compiler** or by **hardware**.
- To obtain the `final unrolled code`, we had to make the following decisions and transformations:


![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dw6k4fiDB3w20yqG2nM3KIaTzdkVia4eeDKB7gHr38WF7_gY4vJdS03yJBivlLJTQ4gHQm_yO24-Jqq12YygMp5qN2p3U5SS-DPNBXJtVasUYP3tWsOTEjCO-fAhLjNAu8J-W9QPogbbMLMEjL74x1=w932-h445-no?authuser=0)
- The key requirement underlying all of these transformations is an understanding of how one instruction depends on another and how the instructions can be changed or reordered given the dependences.
***
	Limitations
- Three different effects limit the gains from loop unrolling:
 1. **A decrease** in the amount of **overhead** amortized with **each unroll**.
 2. **Code size limitations**.
 3. **Compiler limitations**.

> Let's consider the question of loop overhead first.
- When we unrolled the loop `four times`, it generated sufficient parallelism among the instructions that the loop could be scheduled with no stalls.
- In fact, 
   - In **14 clock cycles**, only **2 clock cycles** were **loop overhead**:
   - **The DADDUI** which maintains the index value.
   - **The BNE** which terminates the loop.
    - If the loop is unrolled `eight times`, the overhead is reduced from `1/2 cycle per original iteration` to `1/4`.

> A second limit to unrolling is the **growth in code size** that results.
- For larger loops, the code size growth may be a concern particularly if it causes an increase in the ***instruction cache miss rate***.

> Another factor more important than code size is the ***potential shortfall in registers*** that is created by ***aggressive unrolling and scheduling***.
- This secondary effect that results from instruction scheduling in large code segments is called ***register pressure***.
  - It arises because scheduling code to increase ILP causes the number of `live value to increase`.
  - After aggressive instruction scheduling, it may not be possible to `allocate all the live values to registers`.
  - The transformed code, while theoretically faster, may lose some or all of its advantage because it `generates a shortage of registers`.
## Dynamic Scheduling: The Idea
> A major limitation of simple pipelining techniques is that they use **in-order instruction issue and execution**:
>    - Instructions are issued in `program order`.
>    - If an **`instruction`** is **`stalled`** in the **`pipeline`** no later instructions **`can proceed`**.
>> Thus, if there is a <u>dependence</u> between <u>two closely spaced instructions</u> in  the pipeline, this will lead to a hazard and a stall will result.
>- If instruction ***j*** depends on a long-running instruction ***i***, currently in execution in the pipeline, then all instructions after ***j*** must be stalled until ***i*** is finished and ***j*** can execute.
- For example, consider the following code:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3euvUzotkBOdh2R00-0_k1it3jRaT380xafLpETdtLfNnKCTlzDz53IBJqJhBkxtOL_jl3O_w4AXwQ7HX6oKsRsTRedY9vezo9HnDwtNFq8vUSlpCC7aQkhEFZlLXzOky8vqzu7Tfcd40WhMdbJcNut=w856-h118-no?authuser=0)
- The SUB.D instruction cannot execute because the dependence of ADD.D on DIV.D causes the pipeline to stall.
- Yet, SUB.D is **`not data dependent on anything`** in the pipeline.
> This hazard creates a <u>performance limitation</u> that can be eliminated by `not requiring instructions` to execute in `program order`. 
***
- In the <u>classic five-stage pipeline</u>, both (1) `structural` and (2) `data hazards` could be checked during **instruction decode (ID)**.
    - When an instruction could execute without hazards, it was issued from ID knowing that all data hazards have been resolved.\
&nbsp;
> To allow us to begin executing the SUB.D in the above example, we must separate the **`issue process`** into two parts:
>    1. Checking for structural hazards.
>    2. Waiting for the absence of a data hazard.
- Thus, we still use **in-order instruction issue** (i.e., instructions issued in program order), but we want an instruction to begin execution as soon as its <u>data operands are available</u>.
> Such a pipeline does ***out-of-order execution***, which implies ***out-of-order completion***.
***
	Problem 1
- Out-of-order execution introduces the possibility of `WAR` and `WAW` hazards, which <u>do not exist in the five-stage integer pipeline</u> and its logical extension to an in-order floating point pipeline.

> Consider the following MIPS floating-point sequence:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eSoS8rKiQXsPFVpcQFAVsL3FO8op6igP_Qt13Xv1jPYCXoTHWGGeMF8pdzuciJg9U_x8-fRLFECJox6ArsYEX1XYlVcqOoDLxeGRwgemUmk-0s7pjA5Fq4W9rWbxys0uenQ55Rgx728uJfuaQEMWjv=w819-h148-no?authuser=0)

- There is an **`antidependence`** between the ADD.D and the SUB.D and if the pipeline executes the SUB.D before the ADD.D (which is waiting for the DIV.D), it will violate the antidependence, yielding a `WAR` hazard.\
&nbsp;
- Likewise, to avoid violating **output dependences**, such as the write of F6 by MUL.D, `WAW` hazards must be handled.

> As we will see, both these hazards are avoided by the use of <u>register renaming</u>.
***
	Problem 2
> Out-of-order completion also creates major complications in handling exceptions.
- Dynamic scheduling with out-of-order execution must **preserve exception behavior** in the sense that ***exactly*** those exceptions that would arise if the program were executed in `strict program order` ***actually*** do arise.
- Dynamically scheduled processors preserve exception behavior by `delaying the notification` of an associated exception until the `processor knows` that the instruction should be the next one completed.
***
- To allow out-of-order exception, we essentially split the ID pipe stage of our simple five-stage pipeline into two stages:
1. ***Issue:*** Decode instructions, check for structural hazards.
2. ***Read operands:*** Wait until no data hazards, then read operands.

> An instruction fetch stage precedes this issue stage and may fetch either into:
>     1. An instruction register.
>     2. A queue of pending instructions.
- Instructions are then ***issued*** from the register or queue.
- The execution stage follows the read operands stage, just as in the five-stage pipeline.
   - Execution may take `multiple cycles`, depending on the operation.\
&nbsp;
- We distinguish when:
   1. An instruction ***begins execution***.
   2. When it ***completes execution***.
- Between the two times, the instruction is ***in execution***.
> Our pipeline allows multiple instructions to be in execution at the same time.
>   - Without this capability, a major advantage of dynamic scheduling is lost.
>  > Having multiple instructions in execution at once requires:
>     1. Multiple functional units.
>     2. Pipelined functional units.
>     3. Or both.
> - Since these two capabilities -  pipelined functional units and multiple functional units - are essentially equivalent for the purposes of pipeline control, we will assume the processor has multiple functional units.
- In a dynamically scheduled pipeline, all instructions pass through the issue stage ***in order (in-order issue).***
- However, they can be ***stalled*** or ***bypass each other*** in the second stage (read operands) and thus enter ***execution out of order***.
***
1. **Scoreboard** is a technique for allowing instructions to execute out of order when (1) `there are sufficient resources` and (2) `no data dependences`.
    - It is named after the **`CDC 600 scoreboard`**, which developed this capability.

> Here, we focus on a more sophisticated technique, called the **Tamasulo's algorithm**.
- The primary difference is that Tamasulo's algorithm handles antidependences and output dependences by `effectively renaming the registers dynamically`.
- Additionally, Tamasulo's algorithm can be extended to handle ***speculation***, a technique to reduce the effect of **`control dependences`** by:
    - Predicting the outcome of a branch.
    - Executing instructions at the predicted destination address.
    - Taking corrective actions when the prediction was wrong.

## Dynamic Scheduling Using Tamasulo's Approach
- The **IBM 360/91** floating-point unit used a sophisticated scheme to allow out-of-order execution.
- This scheme, invented by **`Robert Tamasulo`**:
    1.  Tracks when operands for instructions are available to minimize RAW hazards.
    2. And introduces register renaming in hardware to minimize WAW and WAR hazards.
> There many variations on this scheme in modern processors, although the key concepts of tracking instruction dependences to allow execution as soon as operands are available and renaming registers to avoid WAR and WAW hazards are common characteristics.
***
	Motivation
- IBM's goal was to achieve <u>high floating-point performance</u> from an **instruction set** and from **compilers** designed for the **`entire 360 computer family`**, rather than from **specialized compilers** for the high-end processors.\
- The 360 architecture has only `four double-precision floating-point registers`, which limits the effectiveness of compiler scheduling.\
&nbsp;
- The IBM 360/91 had `long memory accesses` and `long floating-point delays`, which Tomasulo's algorithm was designed to overcome.
***
> As we will see, `RAW` hazards are avoided by executing an instruction only when its operands are available.

> `WAW` and `WAR` dependencies, which arise from **name dependences** are eliminated by register renaming.
- **Register renaming** eliminates these hazards by renaming all `destination registers`, 
   - Including those with a `pending read or write` for an earlier instruction.
   - So that the out-of-order write does not affect any instructions that depend on an earlier value of the operand.

> To better understand how register renaming eliminates WAR and WAW hazards, consider the following example code sequence that includes potential WAR and WAW hazards:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fZS1WHk4m6UsjX7ljomUqCQQvQkQH5pU2plNIiu_y7yVMkmArBhZXtgYhc9rZgDAeY3KzTiHQj6Wbm8UmCDLEGF2VeICH1zo8TMxae0DRnEWK9NaJ_KwdJ_Tkvi318Y3ihDW5jJbWrAUPzPwUGmIfR=w888-h176-no?authuser=0)
1. ***Antidependences:***
   - Between the ADD.D and the SUB.D.
   - Between the S.D and the MUL.D.
2. ***Output dependence:***
   - Between the ADD.D and MUL.D.

> Leading to three possible hazards.
1. ***WAR hazards:***
   - On the use of F8 by ADD.D.
   - One the use of F6 by S.D.
4. ***WAW hazard:***
   - Since the ADD.D may finish later than the MUL.D.


> There are also three true data dependences:
- Between the two DIV.D and the ADD.D.
- Between the SUB.D and the MUL.D.
- Between the ADD.D and the S.D.\
&nbsp;
> These three name dependences can all be eliminated by register renaming.
- For simplicity, assume the existence of two temporary registers, **S** and **T**.
- Using **S** and **T**, the sequence can be rewritten without any dependences as:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fV5thedPa-uifv919k2leltGY6Z4D5-fj2_3C0EAzN95LUx7cte3lucSHC35I5XVUsu8W4wvK_1SMpku-IfxEQ0xOuMiD_5UVEiS7ow8vLOQ2RStaoSW9uzh3i1tltASxG6ty_M_7zTOZa4qn88Q_k=w404-h177-no?authuser=0)
- In addition, any subsequent uses of **F8** must be replaced by the register **T**.
- In this code segment, the renaming process can be done <u>statically</u> by the <u>compiler</u>.
- Finding any uses of **F8** that are later in the code requires either:
    1. Sophisticated compiler analysis.
    2. Or hardware support.\
    Since there may be intervening branches the above code segment and a later use of **F8**.

> As we will see, Tomasulo's algorithm can handle renaming across branches.
- In Tomasulo's scheme, register renaming is provided by ***reservation stations***, which `buffer` the `operands` of `instructions` waiting to `issue`.
- The basic idea is that a reservation station fetches and buffers an operand <u>as soon as it is available</u>, eliminating the need to get the operand from a register.\
&nbsp;
- In addition, pending instructions designate the reservation station that will provide their input.\
&nbsp;
- Finally, when **successive writes** to a register overlap in execution, only the `last one` is actually used to `update the register`.
- As instructions are issued, the register specifiers for pending operands are renamed to the names of the reservation station, which provides register renaming.