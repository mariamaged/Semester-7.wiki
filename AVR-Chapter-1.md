# AVR - AVR Programming
## 1. Microcomputer Architecture
### Section 1.1 Microcontrollers and Embedded Processors
> In this section we discuss the need for microntrollers and contrast them with `general-purpose microprocessors` such as the:
>    - **Pentium**.
>     - **The other x86 microprocessors (8086, 80286, 80386, 80486)**.
>     - **Motorola's Power PC**.

![enter image description here](https://lh3.googleusercontent.com/ad-02CPiWmLcGtMTdnw6yX8yslXm3nGAVmZ2oarwvVfeRX72dWXKgMZ5Timsq6b8kgfPhAc27i3ZTUF7kq6q5pcqtmW0cv-9FlNDmRuMi-C7cb6l18s1NYkcyjPaEOTYEpv5b-1LRj_xLQncNvZ0osgxlLzVxlFIdfLE7Ig8oxGTQQbkigCtn0xqZJoBavjk_p2G3c9QDvEorDAh7vxDb-IDEd7HDaB8cxoQgdEZo67omfumYUGTMuTPorSEQcmJqfDdqdS31DNsG9sxXY5f5G9CCqk75emXDBWf3JwB-jwTFd9nzy7Ft2GYEfJ8w11U-UxqOaLajV8Q74KPvcw7yA53NTBezMzfxEv4XcvyJQ8Tc8MdB5Dh7f07jp-oXKwiqIfkQCkWiQU5JkQZ01b_InGeg8mriNykxxmN20VBSaJecj6cRrtYTLL0SBucTIjXgA2EUSUK9SAXKdNdy0_1hP1l7Bx07uLGM6vSTZ9Gd5-_uE_iY7rL2qAJHD0FtDzfAz3KDipb5QfAogBE1MQh_lTNG2PxAdha87GLP8Ru06grO8bH-HzAucdQJFNqLc4_quAKfeOHpTS7_1tvZXPOzK8AGTHu2iqM2U2uBzsiUn8K-p9EdtsSCWFrm8Qk0WaWIj4IcQs-1oMwGANVZNg7nc0NWyyQVXP8J1AaDGNIW9Ers953JqCYyd7smUY2=w628-h244-no?authuser=0)
> What is the difference between a microprocessor and a controller?
***
	General purpose microprocessors
1. A system designer using a general-purpose microprocessor such as the Pentium or the PowerPC must add:
   - RAM.
   - ROM.
   - I/O ports.
   - Timers.\
   to make them `functional`.\
   &nbsp;
   - Although the addition of external RAM, ROM, and I/O ports makes these systems **<u>bulkier</u>** and **<u>much more expensive</u>**.
   - They have the advantage of **<u>versatility</u>**, enabling the designer to decide on the amount of RAM , ROM, and I/O ports needed to fit the task at hand.
***
	Microcontrollers
- A microcontoller has a **CPU** (a  microprocessor) in addition to:
   - A ***fixed amount*** of:
      - RAM.
      - ROM.
      - Timer.
      - I/O ports.\
    all on a single chip.
- In other words, the processor, RAM, ROM, I/O ports, and timer are all ***embedded together*** on ***one single chip***.
  - Therefore, the designer `cannot add` any **external** memory, I/O, or timer to it.
- The ***fixed amount*** of on-chip ROM, RAM, and any number of I/O ports in microcontrollers makes them ideal for many applications in which **`cost`** and **`space`** are critical.

> In many applications, for example, a `TV remote control`, there is no need for the `computing power` of a **486** or even an **8086** microprocessor.

> In many applications, the:
>    - Space used.
>    - Power consumed.
>    - Price per unit.\
>     are much more critical considerations than the computing power.

> It is interesting to note that many microcontrollers manufacturers have gone as far as integrating an:
>    - **`ADC (analog-to-digital converter)`**.
>    - **`Other peripherals`**.\
>    into the microcontroller.

### Choosing a Microcontoller
- There are five `8-bit microcontrollers`.
- They are:
    1. Freescale Semiconductor (Motorola) 68HC08/68HC08.
    2. Intel's 8051.
    3. Atmel's AVR.
    4. Zilog's Z8.
    5. PIC from Microship Technology.
> Each of the above microcontollers has a:
>    - Unique inctruction set.
>    - Unique register set.
>> Therefore, they are not compatible with each other.
>- Program written for one will not run on the other.
- There are `16-bit` and `32-bit` microcontrollers made by various chip makers.

#### *Criteria for choosing a microcontroller*
1. Meeting the `computing needs` of the `task` at hand `efficiently` and `cost effectively`.
   - We must first see whether an <u>8-bit</u>, <u>16-bit</u>, or <u>32-bit</u> microcontroller can best handle the computing needs of the task most effectively.\
   &nbsp;
   - Among other considerations in this category:
      - **(a) Speed:** What is the highest speed that the microcontroller supports?
      - **(b) Packaging:** Does it come in a 
          - DIP (dual inline package) .
          - QFP (quad flat package).
          - Some other packaging format.\
          &nbsp;
          - This is important in terms of:
             - Space.
             - Assembling and prototyping the end product.
     - **\(c\) Power Consumption:**
        - This is especially critical for battery-powered products.
     - **(d)**
         - The amount of RAM and ROM on the chip.
      - **(e)**
         - The number of I/O pins and the timer on the chip.
      - **(f)** 
          -  Ease of upgrade to `higher-performance` or `lower-performance-consumption` versions.
     - **(g) Cost per unit**.
         - This is important in terms of the final cost of the product in which a micrcontroller is used.
         - For example, some microcontrollers cost 50 cents per unit when purchased 100,000 units at a time.
2. The second criterion in choosing a microcontroller is `how easy it is to develop products around it`.
    - Key considerations include the availability of:
        - An assembler.
        - A debugger.
        - A code-efficient C compiler.
        - An emulator.
        - Technical support.
        - Both in-house and outside experts.
3. The third criterion in choosing a microcontroller is its `ready availability in needed quantities both now and in the future`.

## Section 1.2 Overview of the AVR Family
> The basic architecture of AVR was designed by two students of **Norwegian Institute of Technology (NTH)**, and then was bought and developed by Atmel in 1996.

> You may ask what AVR stands for?
> 1. Atmel says that it is nothing more than a product name.
> 2. It may stand for Advanced Virtual RISC.
> 3. Alf and Vegard RISC (the names of the AVR designers).

> There are many kinds of AVR microcontroller with different properties.
- Except for **AVR32**, which is a `32 bit` microcontroller, AVRs are all `8-bit` microcontroller.
   - Meaning that the CPU can work on only 8 bits of data at a time.
   - Data larger than 8 bits has to be broken into 8-bit pieces to be processed by the CPU.
- One of the problems with the AVR microcontrollers is that they are **`not all 100% compatible`** in terms of software when going from one family to another family.
    - To run programs written for the ***ATtiny25*** on a ***ATmega64***, we must 
        - `Recompile the program`.
        - And possibly `change some register locations`.

### AVR Features
- The AVR is an:
   - 8-bit.
   - RISC.
   - Single-chip, advanced microcontroller.
   - With Harvard architecture.
   - That comes with some standard features such as:
      - On-chip program (code) ROM.
      - Data RAM.
      - Data EEPROM.
      - Timers.
      - I/O ports.
- Most AVRs have some additional features like:
   - **`ADC`**.
   - **`PWM`**.
   - Different kinds of interfaces such as:
      - **`USART`**.
      - **`SPI`**.
      - **`I2C (TWI)`**.
      - **`CAN`**.
      - **`USB`**.

![enter image description here](https://lh3.googleusercontent.com/eXIpuF7cA4CdwmRHgjNu-inukSvKNHV1ymOiC3j555STbCbgJWgb2qBWkvdJO1Hhm3z4g5FyhUcH)
#### *AVR microcontroller program ROM*
- In microcontrollers, the ROM is used to store **`programs`** and for that reason is called ***program*** or ***code*** ROM.
- Although the AVR has **`8M (megabytes)`** of program (code) ROM space, not all family members come with that much ROM installed.
- The program ROM size can vary: 
   - From 1K.
   - To 256K.\
   depending on the family member.\
&nbsp;
- The AVR was one of the first microcontrollers to use **`on-chip Flash memory`** for program storage.
- The flash memory is ideal for `fast development` because Flash memory `can be erased` in <u>seconds</u> compared to the <u>20-minutes</u> or more needed for the <u>UV-EPROM</U>.

#### *AVR microcontroller data RAM and data EEPROM*
- The RAM is space is for **data storage**.
- All of the data RAM stores `8 bits`.
- The AVR has a maximum of `64K bytes` of data RAM space.
> Not all of the family members come with that much RAM.
- The data RAM has three components:
    1. 32 General-purpose registers.
    2. I/O memory.
    3. Internal SRAM.
- The SRAM's size and the I/O memory's size varies from chip to chip.
   - On the Atmel website, whenever the size of RAM is mentioned the **<u>internal SRAM size</u>** is meant.
- The internal SRAM is used for a **`read/write scratch pad`**.
- Each SRAM memory location is **`8 bits`**.
   - Thus, the smallest number is **zero**.
   - The largest is **0xff** or **255** or **0b11111111**.