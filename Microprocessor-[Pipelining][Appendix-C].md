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
3. 