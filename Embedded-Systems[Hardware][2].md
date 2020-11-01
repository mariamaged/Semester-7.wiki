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

### 2.1.2 Microcontrollers
> Compared to a <u>general-purpose microprocessor</u>, a ***microcontroller*** is a <u>self-contained system</u> with:
>    - Peripherals.
>    - Memory.
>    - Processor that is designed to perform specific tasks.
- **Usage:**--> `in systems where the relationship between the input and the output is usually clearly defined`.
- **Examples of systems:** -->
   - `A computer mouse`.
   -  `Cell phone`.
   - `Car`.
   - `Washing machine`.
   - `Microwave`.
   - `Digital camera`.
   - `Digital watch`.\
&nbsp;
- Since the **`applications`** are **`very specific,`** they have ***`little demand`*** on ***`resources`*** such as:
   - **RAM**.
   - **ROM**.
   - **IO ports**.\
   And hence, they can be embedded on a single chip with the processor.
- This in turn `reduces` the (1) `size` and (2) `cost`.
  - A microcontroller is `cheap to replace`, while microprocessors are **`10 times more expensive`**.
- Moreover, microcontrollers are generally built using a technology known as ***complementary metal-oxide-semiconductor (CMOS).***
   - This technology is a <u>competent fabrication system</u> that
       1. Uses less power.
       2. Is more immune to power strikes compared to other techniques.\
&nbsp;
- **Examples of 16-bit microcontrollers for medium-scale embedded systems:**-->
   - `PIC24 series`.
   - `Z16F series`.
   - `IA188 series`.
- **Most common sizes for RAM:** -->
    - 1.5 kB.
    - 2 kBB.
    - 4 kB.
    - 8 kB.
    - 16 kB.
    - 32 kB.

### 2.1.3 Application-Specific Integrated Circuits (ASICs)
> An ***ASIC*** is a <u>highly specialized device</u> and constructed for <u>one specific-purpose application only</u>.
> - It is used as a <u>replacement</u> to <u>general-purpose logic circuitry</u>.
> - It integrates **`several functions`** into a **`single chip`** and thus `reduces` the `number` of `overall circuitry needed`.
- ASICs are **very expensive** to **manufacture**.
    - And once it is made, there is no way to modify or improve it.
    - As the (1) `metal interconnect mask set` and its (2) `development` are the `most expensive` and of `fixed cost`.
    - If you want to alter the instruction set, or do something similar, you have to modify the actual silicon IC layout.

> The <u>lack of programmability</u> and <u>high cost</u> makes ASICs not suitable for use in the ***prototyping stage*** of ***system design cycle***.
- **Usages:** -->
   - Communication.
   - Medical.
   - Network.
   - Multimedia.\
   systems.\
   &nbsp;
   - Cellular phones.
   - Network routers.
   - Game consoles.\
&nbsp;
- Most **SoC (Systems-on-a-Chip)** chips are also ASICs.
   - A microcontroller can be viewed as a type of ASIC that `executes a program` and can do generic things a result.
   - For a given application, ASIC solutions are normally more effective than the solutions based on the software running on microprocessors.

### 2.1.4 Field-programmable Gate Arrays (FPGA)
> An FPGA is a ***programmable*** ASIC.
>   - It  contains a <u>regular grid of logic cells</u> that can be **`rapidly reconfigured`**, which facilitates fast prototyping of embedded systems.
>> FPGAs are commonly used during ***system design***.
>- They are usually replaced in the `final product` with `custom circuitry`, such as ASIC chips, due to `higher performance` and `lower cost`.
>- When reconfigurability is an essential part of the functionality of a real-time embedded system, FPGAs do appear in the final product.
- The first commercial FPGA was developed by **Xilinx** in **1985**.
- Modern FPGAs are fabricated using the `most advanced technology` and enable implementation of `very high performance systems`.
  - For example, the latest **Xilinx Virtex Ultra-Scale** is built on a **20-nm technology**, introduced in **May, 2014**.
  - The UltraScale uses a 3D or stacked architecture that contains up to 4.4 million logic cells.\
&nbsp;
- An FPGA can be used to solve any problem that is `computable`.
- **Specific applications of FPGAs:** -->
  - Digital Signal Processing.
  - Software-defined radio.
  - ASIC prototyping.
  - Medical imaging.
  - Computer vision.
  - Speech recognition.
  - Cryptography.
  - Bioinformatics.
  - Computer hardware emulation.
  - Radio astronomy.
  - Metal detection.
  and a growing range of other areas.
- In **2013**, the market of FPGAs was **$5.4 billion** and is estimated to reach **$9.8 billion** by **2020**.