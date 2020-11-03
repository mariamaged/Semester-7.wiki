# Microprocessors - Pipelining: Basic and Intermediate Concepts
## What is Pipelining?
- ***Pipelining*** is an <u>implementation technique</u> whereby <u>multiple instructions</u> are `overlapped` in `execution`.
   - It takes advantage of ***parallelism*** that exists among the **`actions`** needed to execute an instruction.

> Today, pipelining is the key implementation technique used to make fast CPUs.

> A pipeline is like an assembly line.
> - In an **`automobile assembly line`**, there are many steps, each contributing something to the construction of the car.
> - Each step operates in parallel with the other steps, although on a different car.\
>&nbsp;
> -  In a computer pipeline, each step in the pipeline completes a part of an instruction.
> - In an assembly line, ***different steps*** are completing ***different parts*** of ***different instructions*** in ***parallel***.\
>&nbsp;
> - Each of these steps is called a **`pipe stage`** or a **`pipe segment`**.
> - The stages are `connected` one to the next to form a `pipe`.
>  - Instructions enter at one end, progress through the stages, and exit at the other end, just as cars would in a an assembly line.

- In an automobile assembly line, ***throughput*** is defined as the ***number of cars per hour*** and is determined by ***how often a completed car exists the assembly line***.
   - Likewise, the throughput of an instruction pipeline is determined by how ***often an instruction exists the pipeline***.\
&nbsp;
- Because the pipe stages are hooked together, all the stages <u>must be ready</u> to <u>proceed</u> at <u>the same time</u>, just as we we would require in an assembly line.
   - The time required between moving an instruction one step down the pipeline is a **`processor cycle`**.
   - Because all stages proceed at the same time, the **`length`** of the **`processor cycle`** is determined by the **`time required`** for the **`slowest pipe stage`**.
   - In a computer, this processor cycle is usually **`1 clock cycle (sometimes, it is 2, rarely more)`**.

> The pipeline designer's goal is to balance the length of each pipeline stage, just as the designer of the assembly line tries to balance the time for each step in the process.
- If the stages are **perfectly balanced**, then the time per instruction on the pipelined processor-assuming ideal conditions-is equal to:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fJOa3f1NqjXUKaGaQFIOsL1WvevfGSVipTiNdroW_KYBTCdfvYMxcUiAuyBnYCC9slMO8AoNOGYxqbAikQUesGQIAiioZRvaXDjiMa3a2UTE0WGXd37fKdkljVQyFNwh8Ou-uar3OrbCjR-CmC0e-x=w516-h81-no?authuser=0)
> Under these conditions, the speedup from pipelining equals the number of pipe stages, just as an assembly line with *n* stages can ideally produce cars *n* times as fast.
- **Problem 1:** the stages will not be perfectly balanced.
- **Problem 2:** Pipelining does involve some overhead.
- **Conclusion:** the time per instruction on the pipelined processor will not have its minimum possible value, `yet it can be close`.
***
	Reduction based on what you consider as the baseline.
1. Decreasing the number of clock cycles per instruction (CPI).
   - If the starting point is a processor that takes multiple clock cycles per instruction.
2. Decreasing the clock cycle time.
   - If the starting point is a processor that takes one (long) clock cycle per instruction.
3. A combination of both.

> **Pipelining** is an **implementation technique** that exploits **parallelism** among the instructions in a **sequential instruction stream**.
> > It has the substantial advantage that, unlike some speedup techniques, it is not visible to the programmer.

## The Basics of a RISC Instruction Set
- **RISC** architectures are characterized by a few key properties, which dramatically simplify their implementation:
   1. All `operations` on `data` apply to `data` in `registers` and typically change the entire register (32 or 64 bit per register).
   2. The only operations that affect memory are `load` and `store` that move data from memory to a register or to memory from a register, respectively.
      - Load and store operations that load or store less than a full register (e.g., a byte, 16 bits, or 32 bits) are often available.
    3. The instruction formats are <u>few in number</u>, with all instructions <u>typically one size</u>.

> These simple properties lead to **dramatic simplifications** in the **implementation of pipelining**, which is *why* these instruction sets were *designed this way*.

> For `consistency with the rest of the text`, we use **MIPS64**, the 64-bit version of the MIPS instruction set.
> - The extended 64-bit instructions are generally designed by having a **D** on the `start` or `end` of the **mnemonic**.
> - For example, **DADD** is the 64-bit version of an add instruction, while **LD** is the 64-bit version of a load instruction.

- Like other RISC architectures, the MIPS instruction set provides 32 registers, although register 0 always has the value 0.
- Most RISC architecture, like MIPS, have three classes of instructions:
1. ***ALU instructions***-->
   - These instructions take either (1) two registers or a (2) register and a `sign-extended immediate` (called ALU immediate instructions, they have a 16-bit offset in MIPS).
   - Operate on them.
   - Store the result into a third register.\
   &nbsp;
   - Typical operations include: (1) add (DADD), subtract (DSUB), and logical operations (such as AND or OR), which do not differentiate between 32-bit and 64-bit versions.\
   &nbsp;
    - Immediate versions of these instructions use the same mnemonics with a `suffix of I`.\
    &nbsp;
    - In MIPS, there are both **`signed`** and **`unsigned`** of the arithmetic functions.
    - The unsigned forms, which do not generate overflow exceptions-and thus are the same in 32-bit and 64-bit mode-have a **U** at the end (e.g., DADDU, DADDIU, DSUBU).
2. ***Load and store instructions*** -->
   - These instructions take a register source, called the ***`base register,`*** and an immediate field (16-bits in MIPS), called the ***`offset,`*** as operands.
   - The sum-called the ***effective address***-of the contents of the base register and the sign-extended offset is used as a memory address.\
   &nbsp;
   - In the case of a <u>load instruction</u>, a second register operand acts as the destination for the data loaded from memory.
   - In the case of a <u>store instruction</u>, the second register operand is the source of the data that is stored into memory.
   - The instructions load word (**LD**) and store word (**SD**) load or store the entire 64-bit register contents.
3. ***Branches and jumps*** -->
   - Branches are **`conditional transfers of control`**.
   - There are usually two ways of specifying the branch condition in RISC architectures:
       - A set of condition bits (*sometimes* called a *condition code*).
       - Limited set of comparisons between a pair of registers or between a register and zero.
       - `MIPS uses the latter`.
   - For this Appendix, we consider only comparisons for equality between two registers.\
    &nbsp;
    - In all RISC architectures, the branch destination is obtained by adding a sign-extended offset (16 bits in MIPS) to the current PC.
    - Unconditional jumps are provided in many RISC architectures, but we will not cover jump in this appendix.

## A Simple Implementation of a RISC Instruction Set
> To understand how a RISC instruction set can be implemented in a pipelined fashion, we need to understand how it is implemented *without pipelining*.

- **IMPORTANT 1:** this sections shows a simple implementation where every instruction takes `at most 5 clock cycles`.
   - We will extend this basic implementation to a pipelined version, resuling in a `much lower CPI`.
- **IMPORTANT 2:** Our unpipelined implementation is not the **`most economical`** or the **`highest-performance`** implementation without pipelining.
   - Instead, it is designed to lead naturally to a pipelined implementation.

> These clock cycles are as follows:
1. ***Instruction fetch cycle (IF):***
   - Send the program counter (PC) to memory and fetch the current instruction from memory.
   - Update the PC to the next sequential PC by adding 4 (since each instruction is 4 bytes) to the PC.
2. ***Instruction decode/register fetch cycle (ID):***
   - Decode the instruction.\
   &nbsp;
   - Read the registers corresponding to register source specifiers from the register file.\
   &nbsp;
   - Do the **`equality test`** on the registers as **`they are read`**, for a **`possible branch`**.\
   &nbsp;
   - Sign-extend the offset field of the instruction in case it is needed.\
   &nbsp;
   - Compute the possible branch target address by adding the sign-extended offset to the incremented PC.
   - In an aggressive implementation, which we explore later, the branch can be completed at the end of this stage by ***storing*** the ***branch-target address*** into the ***PC***, if the **`condition test yielded true`**.\
   &nbsp;
   - `Decoding` is done in `parallel` with `reading registers`, which is possible because the `register specifiers` are at a `fixed location` in a RISC architecture.
   - This technique is known as ***fixed-field decoding***.
   - **<u>Note:</u>** we may read a register we do not use, which `does not help` but also `does not hurt` performance.
      - It does waste energy to read an unneeded register, and power-sensitive designs might avoid this.
      - Because the immediate portion of an instruction is also located in an identical place, the sign-extended immediate is also calculated during this cycle in case it is needed.
3. ***Execution/effective address cycle (EX):***
   - The ALU operates on the operands prepared in the prior cycle, performing one of the three functions *depending* on the <u>instruction type</u>.
      - **`Memory referencing`**- The ALU adds the base register and the offset to form the effective address.
      - **`Register-Register ALU instruction`** - The ALU performs the `operation` specified by the `ALU opcode` on the values read from the register file.
      - **`Register-Immediate ALU instruction`** - The ALU performs the `operation` specified `ALU opcode` on the first value read from the register file and the sign-extended immediate.
4. ***Memory access (MEM):***
   - If the instruction is a `load`, the memory does a read using the effective address computed in the previous cycle.
   - If the instruction is a `store`, then the memory writes the data from the second register read from the register file using the effective address.
5. ***Write-back cycle (WB):***
   - Register-Register ALU instruction, or load instruction. Write the result into the register file, whether it comes from:
       1. The memory system (for a load).
       2. The ALU (for an ALU instruction).

> In this implementation, 
>    - Branch instructions require **2 cycles**.
>    - Store instructions require **4 cycles**.
>    - All other instructions require **5 cycles**.

> Assuming a branch frequency of **12%** and a store frequency of **10%**, a typical instruction distribution leads to an overall CPI of **4.54**.

> **Last note:** This implementation is `not optimal` either in achieving the (1)`best performance` or in using the (2) `minimal amount of hardware` given the performance level.

## The Classic Five-Stage Pipeline for a RISC Processor
> We can pipeline the execution described above with almost no changes by simply starting a new instruction on each clock cycle.
- Each of the clock cycles from the previous sections becomes a pipe stage- a cycle in the pipeline.
   - This results in the execution pattern shown in **Figure C.1**, which is a `typical way a pipeline structure is drawn`.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cRKcU_le0GmtObiPBCx1RWYdiJ4bSybpWUkB3A_x7gQxGvCZXv4MASJR2PV_Q_YSNyw6gkAcy8n_haMo3v3ph3Nm7Tdi5sBXkjXr6-6_RAfXO0Qn3HJWhCOoCeaSclziwwts3YMHjSRWnQzFMg5Yky=w1006-h432-no?authuser=0)
- Although each instruction takes `5 clock cycles to complete`, during each clock cycle the hardware will initiate a new instruction and will be executing some part of the five different instructions.
***
	Some discussion about potential problems
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eHIpb8anflK5xDEdsrKMH8b-MXhH_gTKKF6pCs4V14i32NxcdOk-LsKwZZy1kRybqG9szxv6p-ZhveyWj-3YNYqfuC_Teht3efxNBJpQGYiEA-0OaPGRnf7bA7cswhqAUbgUBdFxmQ0q5_P44kWJ5r=w722-h541-no?authuser=0)
- To start with, we have to determine what happens on every clock cycle of the processor and ***make sure*** we don't try to ***perform two different operations*** with the `same data path resource` on the `same clock cycle`.
> For example, a single ALU cannot be asked to compute an effective address and perform a subtract operation at the same time.

> Thus, we must ensure that the overlap of instructions in the pipeline cannot cause such conflict.
> - Fortunately, the simplicity of a RISC instruction set makes `resource evaluation relatively easy`. 
> - **Figure C.2** shows a simplified version of a RISC data path drawn in pipeline fashion.
>  - As you can see, the **`major functional units`** are used in different cycles, and hence overlapping the execution of multiple instructions `introduces few conflicts`.
>  - There are `three observations` on which this fact rests. 

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ej9e2xHjIA9fZ6g6OWQ6WbTKrH9WEBuRkhQpKbqDoH6goiYLiq9bFmI7KHFZlIrgUM_1TEeOvBkdySJPobH1hpJxFNIEvcGFOtlQasLSTvSBgV2V0ryHiVsl37cYfwa0xeasfebC6BJiGSjmBN6SYQ=w768-h537-no?authuser=0)
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eJWtmcloG2WZDf2Rw3_VcfxCifvitcRYCfVZjhHIOlKj312vK6obKQAApW7imPz5C9yEmvRCuOiDcyGk1pFWqIqZeld_QrCwMbGI1dWTvN6XMkQzD2uB3i6IPr-thrPVmEIkNXTxCpalImjkqQbfhq=w594-h536-no?authuser=0)
***
	First Observation
- We separate **instruction and data memories**, which we would typically implement with **`separate`** **instruction and data cache**.
 -  The use of separate caches `eliminates` a `conflict` for a **`single memory`** that would arise between `instruction fetch` and `data memory access`.

> **Notice:** if out pipelined processor has a clock cycle that is equal to that of the unpipelined version, the `memory system` must deliver `five times the bandwidth`.
> - This increased demand is one cost of higher performance.
***
	Second observation
- The register file is used in two stages:
   - One for reading in ID.
   - One for writing in WB.

> These uses are ***distinct***.
> - So we simply show the register file in two places.
> - Hence, we need to perform two reads and one write every clock cycle.
- To handle **reads** and a **write** to the same register, 
   - We perform the register write in the first half of the clock cycle.
   - We perform the register read in the second half.
***
	Third Observation
- **Figure C.2** does not deal with the **PC**.
- To start a new instruction every clock, we must increment and store the PC every clock, and this ***must be done during the IF stage*** in preparation for the next instruction.
- Furthermore, we need an **`adder`** to compute the **`potential branch address`** ***during the ID stage***.
- One further problem is that a branch does not change the PC ***until the ID stage***.

> This causes a problem, which we ignore for now, but will handle shortly.
***
> Although it it critical to ensure that instructions in the pipeline ***do not attempt to use the hardware resources at the same time***, we must also ensure that instructions in different stages of the pipeline ***do not interfere with one other***.
- This separation is done by introducing **`pipeline registers`** between successive stages of the pipeline, so that at the end of a clock cycle **`all the results`** from a <u>given stage</u> are stored into a register that is used as the **`input`** to the next stage on the next clock cycle.

> **Figure C.3** shows the pipeline drawn with these pipeline registers.
***
> Although many figures will omit such registers for `simplicity`, they are required to make the `pipeline operate properly` and `must be present`.
- **Even in a multicycle data path that had no pipelining** --> similar registers would be needed since `only values in registers are preserved` *across clock boundaries*.
- **In the case of a pipelined processor** --> the pipeline registers also play the key role of carrying intermediate results from one stage to another where the source and destination may not be directly adjacent.

> **<u>Example 1:</u>** the register value to be stored during a store instruction is read during ID, but not actually used until MEM.
> - It is passed through `two pipeline registers` to reach the data memory during the MEM stage.

> **<u>Example 2:</u>** the result of an ALU instruction is computed during EX, but actually stored until WB.
> - It arrives there by passing through two pipeline registers.

- It is sometimes useful to name the pipeline registers, and we follow the convention of naming them by the **pipeline stages they connect**.
- So that the registers are called:
   - **IF/ID**.
   - **ID/EX**.
   - **EX/MEM**.
   - **MEM/WB**.
