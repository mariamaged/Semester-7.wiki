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

![enter image description here](https://lh3.googleusercontent.com/rGSEG1kkFwPHda1SBgP5fY9FBOPC0xHMIwjgPu9-xG-4U8hd6AY8JnmN8QCTFcK6Ucfk_Nrg5pF7)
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