# Embedded Systems - Optimization, Synthesis and Networking - Hardware Components
> Because real-time embedded systems range from:
> - **Small ones:** such as those in `coffee makers` and `digital watches`.
> - **Big and sophisticated ones:** such as `railroad control systems` and `mobile communication switches`.
> > There is a big difference in the set of hardware components used.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ftrXsTs-0DXDdZjfjuizWBLMy7dSRtn-kjSxyMcMuKyUIl3bXg5U4KxPg0A_VNHuCr5kdjIeCmfDah3F1gg_VvWofyFsvC2QsJvKB89z6ZOno8UW3UjizRzyE9zbZUEda_U7k6wkDAdI7MmFw98DKM=w450-h242-no?authuser=0)

## 2.1 Processors
> The processors used in embedded systems vary with the <u>need of computation power</u> of individual embedded application.
- They fall into **two** categories:
   1. **General purpose microprocessors**.
   2. **Special purpose processors**.
       - Microcontrollers.
       - Application-specific integerated circuits (ASIC).

### 2.1.1 Microprocessors
- Many real time embedded systems use general purpose micrprocessors.
- **A microprocessor** --> is a **`computer microprocessor`** on an **`integrated circuit`**.
    -  It contains all, or most of, the **`Central Processing Unit (CPU) functions`**.\
&nbsp;
1. It is designed to perform `arithmetic` and `logic` `operations` that make use of `small storage` called `registers`.
2. It has:
      -  ***Control Unit:*** that is responsible for directing the processor to carry out stored program instructions.
          - It communicates with both the <u>arithmetic logic unit (ALU)</u> and <u>memory</u>.
         - All the instructions that are fetched from memory are stored in the <u>instruction register</u> as binary values.
         - The <u>instruction decoder</u> reads that value and tells the <u>ALU</u> which **`computational circuits`** to **`energize`** in order to perform the calculation.
      - ***The ALU:*** performs **`integer arithmetic`** and **`bitwise logic`** operations.
      - ***Program Counter:*** stores the address of the next instruction to be executed.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fLSIkwOsCeE4btSyCACpqimmeX8SOmNmZnqKT6lZO6tpbLxaoVbdRM4_FAa6Hi0c9hRl96gnGaj6Z9DQvSvVfdEtEjaPHTUaKIlQF1emJU51VARArNMY_S6zCT21uWQOcw4hXqO8uhm22hWS2Kg4qF=w554-h278-no?authuser=0)
- The first commercial microprocessor **Intel 4004** was invented by `Federico Faggin` and his coworkers in the early 1970s.
   - Intel 4004 is a `4-bit CPU` released by **`Intel Corporation`**.

> Before that, small computers had been built using ***racks*** of ***circuits boards*** with many ***medium- and small- scale integrated circuits (IC).***
> - Microprocessors combined into ***one or a few large- scale ICs***.
> - This approach of <u>CPU implementation</u> overtook all other central processing unit implementation methods quickly.
-  Most modern microprocessors are either:
     - **32 bit**.
     - **64 bit**.
     - Although **128-bit** microprocessors are also available.
***
	Examples and Uses
- Examples of general-purpose microprocessors include:
    - **Intel 80x86**.
    - **SPARC**.
    - **Motorola 68HCxxx**.\
&nbsp;
- Microprocessors find `applications` where `tasks` are `unspecific`.
   - Developing software.
   - Games.
   - Websites.
   - Editing photos.
   - Creating documents.
- In such cases, the **`relationship`** between the `input` and `output` is `undefined`. 
- They need a large number of resources, such as ***RAM***, ***ROM***, and ***IO Ports***.
- The <u>embedded software</u> can be *tailored for specific tasks* that are designed for an embedded system.