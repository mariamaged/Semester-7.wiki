# Microprocessors - Instruction Level Parallelism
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

> `WAW` and `WAR` dependencies, which arise form name dependences are eliminated by register renaming.
