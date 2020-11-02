# Microprocessors - Defining Computer Architecture
> The task the computer designer faces is a complex one:
>   - Determine what <u>attributes</u> are <u>important</u> for a new computer.
>   - Design a computer to ***maximize*** `performance` and `energy efficiency`.
>   - While ***staying within*** `cost`, `power`, and `availability constraints`.

> This task has many aspects, including:
> 1. Instruction set design.
> 2. Functional organization.
> 3. Logic design.
> 4. Implementation.
>    - The implementation may encompass:
>       -  **Integrated circuit design**.
>       - **Packaging**.
>       - **Power**.
>       - **Cooling**.\
>       optimizing the design requires familiarity with a very wide range of technologies, from `compilers` and `operating systems` to `logic design` and `packaging`.

## Instruction Set Architecture: The Myopic View of Computer Architecture
- We use the term **Instruction Set Architecture (ISA)** to refer to the `actual programmer-visible instruction set`.

> The ISA serves as the <u>boundary</u> between the `software` and `hardware`.
1. ***Class of ISA***. 
    - Nearly all ISAs today are classified as **`general-purpose register architectures`**.
        - Where the operands are either **`registers`** or **`memory locations`**.\
        &nbsp;
        - The **80x86** has **16 general-purpose registers** and **16 that can hold floating-point data**.
        - The **MIPS** has **32 32-bit general-purpose registers** and **32 that can hold floating-point data**.
        - The **MIPS64** has **32 64-bit general-purpose registers** and and **32 that can hold floating-point data**.\
        &nbsp;
        - **register-memory class ISAs** --> such as the **80x86** --> can access memory as part of many instructions.
        - **load-store class ISAs** --> such as the **ARM** and **MIPS** --> can access memory only with with load or store instructions.
        - All recent ISAs are load-store.\

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cVbPXaayQ2W5SwQnkzLFDOQ7erK0vk0gZaWqw32YSfy8yPAYyE5BSmle585zGuudGrkD9fTxE2jssi8kSGOMTiCw5ZdFwKgjZ5y9_OMFdmj66jgdIaEgmbNeMfH7F6Rk0enxhB3mRc5w24LmnGJbRT=w736-h499-no?authuser=0)
2. ***Memory addressing***.
   - Virtually all desktop and server computers, including the **80x86**, **ARM**, **MIPS**, use byte addressing to access memory operands.\
   &nbsp;
   - Some architectures, like **ARM** and **MIPS**, require that objects must be *aligned*.
   - An `access` to to an `object` of size *s* bytes at byte address *A* is `aligned` if **`A mod s = 0`**.\
   &nbsp;
   - The **80x86** does not require alignment, but accesses are generally faster if operands are aligned.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dtPBKZfFQ1oBfB1l6jJbH3tRSlXfalro9mBad-PDyXOr3x2M6CGVK_Vr38oqRfnpPGlHR-l4oPqUgrM4EUgMZwxbhX36v4b7g3sFScohVSjfokVa9BpkRlOguGPA4q_u-KVjmCMjfjzWvv8dmGPKBh=w803-h545-no?authuser=0)

3. ***Addressing modes***.
    - In addition to specifying `registers` and `constant operands`, addressing modes specify the address of a `memory object`.\
    &nbsp;
    - **MIPS addressing modes** are `Register`, `Immediate (for constants)`, and `Displacement`.
    - Where a constant offset is added to a register to form the memory address.\
    &nbsp;
    - The **80x86** supports these three plus three variations of displacement:
        - No register (absolute).
        - Two registers (based indexed with displacement).
        - Two registers where one register is multiplied by the size of the operand in bytes (based with scaled index and displacement).\
&nbsp;
4. ***Types and sizes of operands***.
   - Like most ISAs, **80x86**, **ARM**, and **MIPS** support operand sizes of:
       - 8-bit (ASCII character).
       - 16-bit (Unicode character or half word).
       - 32-bit (integer or word).
       - 64-bit (long integer or double word).
       - IEEE 754 floating point number in 32-bit (single precision).
       - IEEE 754 floating point number in 64-bit (double precision).\
      &nbsp;
    - Bytes, half words, and words are loaded into the general purpose registers with:
       1. Either zeroes.
       2. Or the sign bit replicated to fill the 64-bits of the general purpose registers.
5. ***Operations***.
   - The general categories of operations are:
      - Data transfer.
      - Arithmetic logical.
      - Control.
      - Floating point.\
      &nbsp;
    - **MIPS** is a `simple` and `easy-to-pipeline` instruction set architecture, and it is representative of the **`RISC architectures`** being used in **`2011`**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dJsnBAKsSDhIelLMWjXEVHwTf-iJIkiSqrq70k6RSdK1WlXvUvOS9TPOvR91JpB6t3bIBw8tDQLLCRehzaw-8c_Mw5FmHvnBxsLEGb5PjBHCu9E9WnnnnkGMk1gmHH6CWt5ZixxouQw3tac6_GVLVL=w465-h564-no?authuser=0)

6. ***Control Flow Instructions***.
   - Virtually all ISAs, including these three, support:
       - `Conditional branches`.
       - `Unconditional jumps`.
       - `Procedure calls`.
       - `Returns`.
   - All three use **`PC-relative addressing`**, where the `branch address` is specified by an `address field` that is **`added`** to the `PC`.\
   &nbsp;
   - **MIPS** conditional branches (BE, BNE, etc.) test the **`contents of registers`**.
   - While the **80x86** and **ARM** branches test **`condition code bits`** set as `side effects` of `arithmetic/logic operations`.\
   &nbsp;
   - The **ARM** and **MIPS** `procedure call` places the `return address` in a `register`.
   - The **80x86** call (CALLF) places the `return address` on a `stack in memory`.\
&nbsp;
7. ***Encoding an ISA***.
   - There are two basic choices on encoding:
      - Fixed length.
      - Variable length.\
    &nbsp;
    - All **ARM** and **MIPS** instructions are `32 bit long`, which simplifies `instruction decoding`.
    - The **80x86** encoding is `variable length`, ranging from `1 to 18 bytes`.
       - Variable length instructions can take **`less space`** than fixed-length instructions.
       - So a program compiled for the 80x86 is usually smaller than the same program compiled to MIPS.\
		&nbsp;
       - Note that the choices mentioned above will affect how the instructions are encoded into a **`binary representation`**.
       - For example, the number of registers and the number of addressing modes both have a significant impact on the size of instructions, as the register field and addressing mode field can appear many times in a single instruction.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fwE4EBmeHjrV626OBrHj_ke0YW-ChXknozGOprJdtQx6eLDBoN6c6Cfvd8WQ8vsueRGkPhbsxMgVXmcV44jdTpZVLFfVOmGXj0guNXHHQpOy3XbmOHmMsK6o2dkdKaz8iLLh9B-MRmFdesqlZGPB2c=w626-h453-no?authuser=0)
   