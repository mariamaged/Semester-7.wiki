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
        - Non real time embedded systems may have time constraints as well.
        - Imagining if it takes more than 5 seconds for your TV remote control to send a control signal to your TV and then the embedded device inside the TV takes another 5 seconds to change the channel for you, you will certainly complain.
        - It is `reasonable` that consumers expect a TV to respond to remote control event within `1 second`.
        - However, this kind of constraints is only a `measure` of `system performance`.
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
       - However, with the continuing rapid advance in information and communication technology and the emergence of **<u>Internet of Things</u>** and **<u>pervasive computing</u>**, real-time embedded applications will be found in any objects that can be made smart.\
       &nbsp;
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

## 1.2 Example: Automobile Antilock Braking System
> Automative embedded systems are designed and developed to control:
> - Engine.
> - Automatic transmission.
> - Steering.
> - Brake.
> - Suspension.
> - Exhaustion.

> They are also used in **`body electronics`**, such as:
> - Instrument panel.
> - Key.
> - Door.
> - Window.
> - Lighting.
> - Air bag.
> - Seat bag.

- An ABS is an automobile **safety system**.
   - It is designed to <u>prevent</u> the `wheels` of a vehicle from `locking` when **`brake pedal pressure is applied`** --> which may occur all of a sudden in case of emergency or short stopping distance.
   - A **sudden lock of wheels** will cause moving vehicles to **lose tractive contact** with the **road surface** and skid uncontrollably.
   - For this reason, ABS also stands for ***antiskid braking system***.
   
> The main benefit from ABS operation is `retaining the directional control` of the vehicle during `heavy braking` in `rare circumstances`.

### 1.2.1 Slip Rate and Brake Force
- When the brake pedal is depressed during driving, the **`wheel velocity`** (the tangential speed of the tire surface) <u>decreases</u>, and so does the **`vehicle velocity`**.

> The <u>decrease</u> in the **`vehicle velocity`**, however, is not always <u>synchronized</u> with the **`wheel velocity`**.

- When the **`maximum friction`** between a <u>tire and the road surface</u> is reached, ***further increase in brake pressure*** will not increase the ***braking force***, which is the `product` of the (1) `weight of the vehicle` and (2) `the friction coefficient`.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dheHOLwkofIQBWFw4L2yDUFhIXeRzt6otXHm2y7ZJtcmVn_88-Sx9a2DZXLwDqdWziVt4tymHoZANfclzUZBrFfXC6VINlllwgJJWyETr0H_JmCbVjJpBymlDjJGJuQM12_dYP8CGD-0MWrvPZkRUE=w814-h278-no?authuser=0)

> As a consequence, the vehicle velocity is greater than the wheel speed, and the wheel starts to skid.

- The wheel slip rate, *s*, is defined as:\
&nbsp; <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;s&space;=&space;\frac{V-\omega.R}{V}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;s&space;=&space;\frac{V-\omega.R}{V}" title="\large s = \frac{V-\omega.R}{V}" /></a>\
&nbsp; Where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;V,&space;\omega,&space;$&space;and&space;$&space;R" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;V,&space;\omega,&space;$&space;and&space;$&space;R" title="\large V, \omega, $ and $ R" /></a> denote the vehicle speed, wheel angular velocity, and wheel rolling radius, respectively.\
&nbsp;
- **Under normal driving conditions**, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;V&space;=&space;\omega.R" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;V&space;=&space;\omega.R" title="\large V = \omega.R" /></a> and thus, s = 0.
- **During severe braking**, it is common to have <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\omega&space;=&space;0" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\omega&space;=&space;0" title="\large \omega = 0" /></a> and V > 0, which translates to s = 1, a case of wheel lockup.

### 1.2.2 ABS Components 
- **Valves** and **pumps** are often housed in ***hydraulic control units (HCUs)**.

#### 1.2.2.1 Sensors
> There are multiple types of sensors used in the ABS.
1. ***A wheel speed sensor*** is a <u>sender device</u> used for reading a vehicle's <u>wheel rotation rate</u>.
   - It is an `electromagnet`.
   - As the sensor rotor rotates, it induces `AC voltage` in the `coil` of the `electromagnet`.
   - When the rotation of the sensor rotor increases, the magnitude and frequency of induced voltage increase as well.\
 &nbsp;
 
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eaQ6j_lRLYDOOK_-1y424qPaztCYDEv_qibPsyHqqhEuQ6Ri7aYRyPG0bug3D9A3-g2y7ktDDd3yVOloymXl3dTES0gOp2h9PIy3218NW8zTASdAM58fXaITEzknJIJ-jWOCVPb5BYmRZ3VUpeV-rk=w780-h206-no?authuser=0)

2. ***A deceleration sensor*** measure the vehicle's <u>rate of deceleration</u>.
   - It is a switch type of sensor.
   - It uses `phototransistors` that can be `activated by light`.
   - Two `Light-Emitting Diode (LEDs)` aim at `two phototransistors` that are `separated` by a `slit plate`.\
   &nbsp;
   - When the vehicle's **`rate of deceleration changes`**, the slit plate swings in the vehicle's **`rear-to-front direction`**.
   - The slits in the slit plate act to expose the light from the LEDs to the phototransistors.
   - The movement of the slit plate switches switches the phototransistors **ON** and **OFF**.
   - The combinations formed by the two phototransistors switching ON and OFF distinguish the rate of deceleration into <u>four levels</u>, which are sent as signals to the ABS ECS.\
&nbsp;
3. ***A steering angle sensor (SAS)*** measures the <u>steering wheel position angle</u> and <u>rate of turn</u>.
    - The SAS is located in a `sensor cluster` in the `steering column`.
    - The `cluster` always has `more than one steering position sensor` for **`redundancy`** and to **`confirm results`**.
    - The ECU module <u>must receive two signals</u> to confirm the steering wheel position.
    - These signals are <u>often out of phase</u> with each other.
    - The SAS tells the ABS control module where the driver is steering the vehicle while the body motion sensors tell it how the body is responding.\
&nbsp;
4. ***A yaw-rate sensor*** is a <u>gyroscopic device</u> that measures a vehicle's <u>angular velocity around its vertical axis</u>.
   - The angle between the vehicle's heading and vehicle actual movement direction is called `slip angle`, which is related to the yaw rate.\
&nbsp;
5. ***A brake pressure sensor*** captures the <u>dynamic pressure distribution</u> between a <u>brake pad</u> and the <u>rotor surfaces</u> during actual braking.

## 1.3 Real-time Embedded System Characteristics
> The ABS example should have given us some idea about what a real-time embedded system looks like and how it interacts with the larger system it resides in to fulfill the specified function.

### 1.3.1 System Structure
> A real time embedded system ***interacts with its environment***:
> - Continuously.
>  - Timely.
#### *Detecting*
- `To retrieve data from its environment` - the target that it controls or monitors - `the system must have sensors in place`.
- For example, the ABS has several types of sensors, including:
    - Wheel speed sensors.
    - Deceleration sensors.
    - Brake pressure senors.
- <u>In the real world</u>, most of the data is characterized by **`analog signals`**.
   - In order to manipulate the data using a **`microprocessor`**, the analog data needs to be `converted` to **`digital signals`**.
   - So that the microprocessor will be able to:
      - Read.
      - Understand.
      - Manipulate the data.
- Therefore, an **analog-to-digital converter (ADC)** is needed in between a sensor and a microprocessor.

#### *Computing*
> The brain of an embedded system is a **`controller`**, which is an **`embedded computer`** composed of:
>    - `One of one or more microprocessors`.
>    - `Memory`.
>    - `Some peripherals`.
>    - `A real time software application`.
- The software is usually composed of a **set of real-time tasks** that:
    1. Run concurrently.
    2. May or may not be with the support of a real-time operating system, depending on the complexity of the embedded system.

#### *Action*
> The controller acts upon the target system through **`actuators`**. An actuator can be:
>  - Hydraulic.
>  - Electric.
>  - Thermal.
>  - Magnetic.
>  - Mechanic.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dSPlcImU0C7S5qXmNU_z1iSzzX0tqa6US2VF2STkzltUP0VlBvaX4kcfbcmoq0YJrbeNZqDaD8YJaBVvXtzkh8o2OCc9pdTS3UeP86YxTwPC65dG2ebR0s_eO9v8JSUeR2rXzh_M8TRpy8uJr2vIKT=w586-h341-no?authuser=0)
> In the case of ABS, the actuator is the **HCU** that contains **`valves`** and **`pumps`**.
- The output that the microprocessor delivers is a **`digital signal`**, while the actuator is a <u>physical device</u> and can only act on **`analog input`**.
   - Therefore, a **digital-to-analog conversion (DAC)** needs to be performed in order to apply the microprocessor output to the actuator.

### 1.3.2 Real-Time Response
> A real time system or application has to finish certain tasks within specified time boundaries.
>    > This is the `character` that distinguishes a real-time system from a non real time system.
>    - The ABS is a typical real time system.
>    - When the sensors detect a dramatic deceleration of wheels, the system must act quickly to prevent the wheels from being locked up; `otherwise, a disaster may occur`.
>   

- Moreover, the control law computing is also real-time.
   - `A cycle of sensor data processing and control value computing` `must be finished` ***before*** the `next cycle starts`; otherwise, the data to be processed will pile up.
    - **Example 1:** if a missile guidance system fails to make timely corrections to its attitude, it can hit the wrong target.
    - **Example 2:** if a GPS satellite doesn't keep a highly precise measure of time, position calculations based on its signal will simply be wrong.\
&nbsp;
- Deadlines of real-time tasks are typically derived from:
    - The required responsiveness of the `sensors`, `actuators`, and the `dynamics of the target that the embedded system controls`.
    - Real time systems are expected to execute all tasks by their deadlines.\
&nbsp;
> However, real time does not mean "real fast" or "the faster, the better".
- Take a **cardiac pacemaker** as an example.
- Obviously, if it fails to induce current through the heart muscle at the right time, the patient's heart can got into fribrillation.
- However, if it induces current <u>faster</u> than <u>normal heart rhythm</u>, it will cause problem as well.