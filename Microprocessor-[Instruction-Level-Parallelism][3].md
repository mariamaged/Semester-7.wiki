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