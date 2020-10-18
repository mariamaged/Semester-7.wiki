# Embedded Systems - Optimization, Synthesis and Networking - Introduction to Real-time Embedded Systems
## 1.1 Embedded Systems Overview
> Embedded systems are driving an information revolution with their pervasion in our daily lives.

>  These tiny, quick and smart systems can be found everywhere, ranging from:
>    1. **Commercial electronics** such as `cell phones`.
>    2. **Cameras**.
>    3. **Automobile controllers**/ **Cars**.
>    4.  **Portable health monitoring systems**. 
>    5. **Robots**.
>    6. **Smart security devices**.
>    7. **Critical infrastructure** such as `telecommunication networks`.
>    8. **Electrical power grids**.
>    9. **Financial institutions**.
>    10. **Nuclear plants**.
>    11. **Personal Digital Assistants**.
>    12. **Watches**.
>    13. **Televisions**.
>    14. **Air traffic control systems**.
>    15. **Industrial process control systems**.
>    16. **Networked multimedia systems**.
>    17. **Real-time database applications**.

>  Embedded systems include:
>   1. **`Consumer electronics`** (digital cameras, calculators, smartphones).
>   2. **`Home appliances`** (microwaves, blu-ray players, and home security systems).
>   3. **`Office and business equipment`** (printers, scanners, cash registers).
>   4. **`Automobiles`** (ABS, cruise control).

>  The increasingly complicated embedded systems require `extensive` `design automation and optimization` `tools`.
>    - **`Architectural-level synthesis`** with **`code generation`** is an essential stage towards generating an embedded system satisfying stringent requirements such as:
>         1. Time.
>         2. Area.
>         3. Reliability.
>         4. Power Consumption.
>         5. Low cost.
>         6. Short development cycle.

- **Fun fact 1:**
    - It is reported that in the <u>Lexus LS-460</u> released in <u>September 2006</u>, there are more than <u>100 microprocessors</u> embedded when all optional features are installed.
    - It is also estimated that ***98% of all microprocessors*** are manufactured as components of embedded systems.
- **Fun fact 2:**
    - In <u>2004</u>, a family may have *two or three computers*, while *more than 300 embedded systems* exist in a normal family home.
#### *General Purpose Computers*
> Millions of computing systems are everywhere.
- From:
    - **High performance supercomputers**.
    - **Personal desktop computers**.
    - **Mobile laptops**.
	have general purposes.
#### *Special Purpose Computers*
- More computing systems, about billions, are built for different specific purposes.
   - They ***perform*** `certain routines of functions` ***repeatedly***.
   - **`The embedded airbag control system`** is only responsible for detecting collision and inflating the airbag when necessary.
   - **`The embedded controller in an air conditioner`** is only responsible for monitoring and regulating the temperature of a room.\
&nbsp;
- These computing systems are embedded in a larger system and designed for one or two dedicated services.
    - They are embedded as part of a complete device that often has hardware and mechanical parts.\
&nbsp;
- Another noteworthy difference between a general-purpose computing system and an embedded system is that a general-purpose system has **`full-scale operating system support`**, while embedded system **`may or may not have operating system support at all`**.
    - Many small-sized embedded systems are designed to perform simple tasks and thus do not need operating system support.\
&nbsp;
- Embedded systems can be classified based on their `complexity` and `performance` into:
   - Small scale.
   - Medium scale.
   - Large scale.
- **Small scale systems:** 
    - Perform simple functions.
    - Are usually built around low-end 8- or 16-bit microprocessors or microcontrollers.
    - For developing embedded software for small-scale embedded systems, the main programming tools are:
        - **`An editor`**.
        - **`Assembler`**.
        - **`Cross-assembler`**.
        - **`Integrated development environment (IDE)`**.
    - They typically operate on battery.
    - Normally no operating system is found in such systems.
    - Examples are **`mouse`** and **`TV remote control`**.
- **Medium scale systems:**
    - Have both hardware and software complexities.
    - They use 16- or 32-bit microprocessors or microcontrollers.
    - For developing embedded systems for medium-scale embedded systems, the main programming tools are:
        - C.
        - C++.
        - Java.
        - Visual C++.
        - Debugger.
        - Source-code engineering tools.
        - Simulator.
        - IDE.
  - They typically have operating system support.
  - Examples are **`vending machines`** and **`washing machines`**.
- **Large scale or sophisticated operating systems:**
    - Have enormous hardware and software complexities.
    - They are built around 32- or 64-bit microprocessors or microcontrollers, along with a range of other high-speed integrated circuits.
    - They are used for cutting-edge applications that need hardware and software codesign techniques.
    - Examples are **`flight-landing gear systems`** and  **`car braking systems`**.
> Even though the embedded systems <u>may not have the same computational power</u> as the general purpose computers, they contribute a <u>huge part in the modern world</u>.
***
	Common characteristics of embedded systems that distinguish them from other computing systems
- ***Single-functioned:***
    - An embedded system usually executes a specific program *repeatedly*.
    - For example, a `pager` is *always* a `pager`.
- ***Tightly constrained:***
    - All computing systems have **`constraints`** on `design metrics`, but those on embedded systems can be `especially tight`.
    - <u>A design metric:</u> is a `measure` of an `implementation's` `features`, such as **`cost`** , **`size`**, **`performance`**, **`power`**.
    - Embedded systems often must:
        - Cost just a few dollars.
        - Be sized to fit on a single chip.
        - Perform fast enough to process data in real-time.
        - Consume minimum power to extend battery life or prevent the necessity of a cooling fan.
- ***Reactive***
   - Embedded systems are reactive systems in nature.
   - They are basically designed to `regulate` a `physical variable` in `response` to the `input signal`provided by the end users or sensors, which are connected to the input ports.
    - Many embedded systems must `continually react to changes` in the `system's environment`.\
    &nbsp;
    - For example, a **`car's cruise controller`** continually monitors and reacts to `speed` and `brake` `sensors`.
    - It must compute *acceleration* and *deceleration* amounts repeatedly within a <u>limited time.
    - `A delayed computation could result in a failure to maintain control of the car`.\
    &nbsp;
    - Another example is a **`grain-roasting embedded system`** that regulates the <u>temperature of a furnace</u> by adjusting the amount of fuel being injected into the furnace.
    - The regulation or control is performed based on the difference between the <u>desired temperature</u> and the <u>real temperature</u> detected by <u>temperature sensors</u>.
- ***Real-time:***
    - Embedded systems can be **`non-real time`** or **`real time`**.
    - **For a non-real time system**
         - We say it is `correctly` `designed` and `developed` if it delivers <u>the desired functions</u> upon receiving <u>external stimuli</u> or <u>internal triggers</u>, with a <u>satisfied degree of QoS (Quality of Service)</u>.
        - Examples are **`TV remote controls`** and **`calculators`**.\
        &nbsp;
   - **Real time systems, however**
       - `Are required to compute and deliver correct results within a specified period of time`.
       - In other words, a job of a real-time system has a ***deadline***, being it hard or soft.\
       &nbsp;
       - Consider the airbag control system in automobiles.
       - Airbags are generally designed to inflate in the cases of frontal impacts in automobiles.
       - Because vehicles change speed so quickly in a crash, airbags must inflate rapidly to reduce the risk of the occupant hitting the vehicle's interior.
       - Normally, from the onset of the crash, the entire deployment and inflation process is about 0.04 seconds, while the limit is 0.1 seconds.\
       &nbsp;
       - Traditional application domains of real-time embedded systems include:
           - Automative.
           - Avionics.
           - Industrial process control.
           - Digital signal processing.
           - Multimedia.
           - Real-time databases.
       - However, with the continuing rapid advance in information and communication technology and the emergence of **<u>Internet of Things</u>** and **<u>pervasive computing</u>**, real-time embedded applications will be found in any objects that can be made smart.
    - Basically, there are two kinds of real-time:
        1. **`Hard real-time`** --> there is an absolute deadline, beyond which the answer will be useless.
        2. **`Soft real-time`** --> the deadline missing is not catastrophic. The utility of answer will degrade with time difference from deadline.
***
	Advances of the technology
- Embedded systems with (1) **`multiple cores`** or (2) **`VLIW-like architectures`**, such as:
   - Multicore network processors.
   - TI's TMS320C6x.
   - Philips' TriMedia.
   - IBM cell processor.
   - IA64.
	become necessary to achieve the <u>required high performance</u> for the <u>applications</u> with <u>growing complexity</u>.\
&nbsp;
> However, the **computer-aided design capability of embedded systems** has become a `severe bottleneck` for `productivity`.
***
### 1.1.1 Processor Technology
> Compared to processors in general-purpose computing systems, the processors in embedded systems are designed for a <u>particular function</u>, such as <u>signal processing</u>.
> > To implement the specific function, there are various approaches.

#### *General-purpose processors - software*
- To **`maximize`** the **`sales`** of the **`processor chips`**, the designer usually makes the processor chip **`programmable`**.
     - So that more applications are suitable running on it.
- There are two key designs in this kind of processor:
1. `General enough datapath` --> suitable for most of the applications.
    - Large number of **`registers`**.
    - Multiple **`Arithmetic Logic Units (ALU)`**.\
 &nbsp;
 2. `Program memory should be implemented in the memory ` --> because in the design period, the designer does not know which kind of applications would run in the processor.

> However, in embedded system design, designers are more aware of how to <u>program a specific function</u> on general-purpose processors.

#### *Single-purpose processors - hardware*
> Since designing general-purpose processors requires **`enormous time and effort`**, a single-purpose processor is more suitable for embedded systems design.
- Instead of designing <u>an entire new single-purpose processor</u> from a <u>custom digital circuit</u>, designers prefer:
    1. Purchasing a `pre-design single-purpose processor`.
    2. Adapting requiring components, such as **coprocessor**, **accelerator**, and **peripheral**.

#### *Application-specific processors*
- **Application-specific Instruction Set Processor (ASIP)** is a more suitable approach in the embedded systems design.
   - The `circuit` and the `components` in the ASIP are designed *specially* for the `target application`.
   - Therefore, both the **`performance`** and the **`efficiency`** are **`optimal`**.
   - The designer can optimize the processor for <u>characteristics</u> of the target application, such as:
       - Embedded controlling.
       - Image processing.
       - Wireless communications.

### 1.1.2 Design Technology
> Design technology lets us convert concepts of the design into a real-world application.

#### *Compilation and Synthesis*
- Describing an embedded system at a `high level` is more productive than doing so at a `low level`.
> And compilation and synthesis can help designers in `automatically generating lower level implementation details` from the **`abstract functionality`** specified by the designer. 
- There are several different kinds of synthesis tools.
  - **The logic synthesis tool** can translate the `Boolean expressions` into a `netlist`.
  - **The register-transfer (RT) synthesis tool** converts finite-state machines and register transfers to an RT datapath and a controller of Boolean equations.
   - **Another behavioral synthesis tool** can transform a sequential program into a register.
   - **The system synthesis tool** can convert a system specification into a chip design implementation.