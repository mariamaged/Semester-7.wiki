## Microprocessors - Trends in Power and Energy in Integrated Circuits
> Today, power is the **biggest challenge** facing the computer designer for nearly **every class of computer**.
- First, power must be <u>brought in</u> and <u>distributed around</u> the chip.
  - Modern microprocessors use **`hundred of pins`** and **`multiple interconnect layers`** just for <u>power</u> and <u>ground</u>.
- Second, power is <u>dissipated as heat</u> and <u>must be removed</u>.

### Power and Energy: A System's Perspective
> How should a system architect or a user think about performance, power, and energy?
- From the viewpoint of a system designer, there are **three primary concerns**.
1. What is the maximum power a processor even requires?
   - Meeting this demand can be important to ensuring `correct operation`.\
   &nbsp;
   - For example, if a processor attempts to draw more power than a power supply system can provide 
      - (By drawing more current than the system can supply).
      - The result is typically a **`voltage drop`**.
      - Which can cause the device to **`malfunction`**.\
   &nbsp;
   - Modern processors can vary widely in power consumption with high peak currents.
   - Hence, they provide **voltage indexing methods** that allow the processor to <u>slow down</u> and <u>regulate voltage within a wider margin</u>.
   - Obviously, doing so `decreases performance`.\
&nbsp;
2. What is the sustained power consumption?
   - This metric is widely called the ***thermal design power (TDP).***
   - Since it determines the cooling requirement.\
   &nbsp;
   - TDP is neither <u>peak power</u>, which is often 1.5 times higher.
   - Nor is it the <u>actual average power</u> that will be consumed during a given computation, which is likely to be lower still.\
   &nbsp;
   - A typical ***power supply for a system*** is usually sized to ***exceed the TDP***.
   - And a ***cooling system*** is usually designed to ***match or exceed TDP***.\
   &nbsp;
   - Failure to provide adequate cooling will allow the ***junction temperature*** in the processor to `exceed` its `maximum value`.
   - Resulting in device failure, and possibly permanent damage.\
   &nbsp;
   - Modern processors provide two features to assist in managing heat, since the maximum power (and hence heat and temperature rise) can exceed the long-term average specified by the TDP.
     1. As the **`thermal temperature`** approaches the **`junction temperature limit`**, ***circuitry*** reduces the <u>clock rate</u>, thereby reducing <u>power</u>.
     2. Should this technique not be successful, a **second thermal overload trip** is ***activated*** to **power down the chip**.\
&nbsp;
3. The third factor that designers and users need to consider is **energy** and **energy efficiency**.
   - Recall that power is simply `energy per unit time: 1 watt = 1 joule per second`.\
   &nbsp;
   - Which metric is the right one for comparing processors: energy or power?
   - In general, <u>energy</u> is always a <u>better metric</u> because it is tied to a `specific task` and the `time required for that task`.
   - In particular, the `energy` to `execute` a `workload` is <u>equal</u> to the **average power** <u>times</u> the **execution time** for the workload.\
   &nbsp;
   - **<u>For example</u>**,
      - Processor A may have a 20% higher average power consumption than processor B, 
      - But if A executes the task in only 70% of the time needed by B.
      - Its energy consumption will be `1.2x0.7 = 0.84`, which is clearly better.\
      &nbsp;
      - One might argue that in a large server or cloud, it is sufficient to consider ***average power***, since the ***workload*** is often assumed to be ***infinite***, but this is <u>misleading</u>.
      - If our cloud was populated with processor Bs rather than As, then the cloud would do less work for the `same amount of of energy expanded`.

> **Last question:** When is power consumption a useful measure?
> - The primary legitimate use is a **`constraint`**:
>    - For example, a chip might be limited to `100 watts`.
> - It can be used as a metric if the workload is fixed, but then it's a variation of the true metric energy per task.

### Energy and Power within a Microprocessor
- For **CMOS** chips, the `traditional primary energy consumption` has been in `switching transistors`, also called ***dynamic energy***.
- The energy required per transistor is <u>proportional</u> to the <u>product</u> of the <u>capacitive load</u> driven by the transistor and the <u>square of the voltage</u>.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dIvtGqLsCoMZ8CGmgPK826LEtFxx_lTPUEbcwFQeAvbiCRdhYZ018R3zPlPh5tKVd9noGlXAkCAIxzi3hIJXBFS8M840sgvh-IwQsCsTEVI7XApn1JyhpL4YLtJalROaeW2_gXhwEOh9nUCMAkrc9D=w771-h65-no?authuser=0)
- This equation is the **energy** of **pulse** of the **logic transition** of:
   - 0 -> 1 -> 0.
   - 1 -> 0 -> 1.
- The **energy** of a **single transition (0 -> 1 or 1 -> 0)** is then:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eE2TnWZ7aCcT41tHApAzIwmcC_IeXGXe8zMNzo37IYdFbCS-5Dxy05sLJN3BYz85O4HA0KZQBvhkuHPDerX4bLH2b8DdqkUSfHAl4TpR-AH3PZE13ilbiK_wgLOEwrqhaS76HJCvuz4gbMHuZ7XQsQ=w751-h68-no?authuser=0)
- The **power** required per transistor is just the `product` of the `energy`  of a `transition` multiplied by the `frequency of transitions`.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c_SyOkfNEQcSqa3DnGfDO19PofgxPq1SvQKVjDwu2fEo60H0xKpZKpX7AEicTA2MB2ATL53hTFvq5jdKFrJ4XC810rL4vpa_dIy4EtacPbVATyyp2iQLSBBIaaduIz_Aitex5T1rwVjwk6HVYzB_pB=w773-h59-no?authuser=0)

> **Note:** For a fixed task, ***slowing*** `clock rate` reduces `power`, but `not energy`.

> **Note:** dynamic power and energy are greatly reduced by lowering the voltage, so voltages have dropped from 5V to just under 1V in 20 years.

> **Note:** The capacitive load is a function of:
>    - The number of transistors connected to an output.
>    - And the technology.
>    - Which determines the capacitance of the wires and the transistors.

### Example 
> Some microprocessors today are designed to have **`adjustable voltage`**, so a **15%** reduction in voltage may result in a **15%** reduction in frequency.
- What would be the impact on dynamic energy and on dynamic power?
***
	Answer
- Since the capacitance is unchanged, the answer for energy is the ratio of the voltages since the capacitance is unchanged:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3epAoQyw4Q0ECBGKUMU1VHCot2pvHzMUl4sERiQhw-DgMAQsjy8y3GZM6XIcm85rj4iaQtDUGBv28DpdwG9ZO7NtqG95Rhdc-BNWkPpuOubO129f_jTEPWbj9tzF3EpQvonvwubbWIP8LvZw4NBrhDR=w793-h97-no?authuser=0)\
thereby reducing energy to about 72% of the original.

- For power, we add the ration of the frequencies:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f91EIyrRaS21Gdi_sZAiZiirR4pI-pF4zOLnMCBKUrvFvtrPyS4YIF1EyWOAxRE2JzWdJjgLGJNjcVGdJ0VXSdL8nUylFsEQ0GD8ryCNZVKuXYHBtgJBEzYLbZun9Y_iQC0EJb3L9AJhYBrvucGvjF=w788-h93-no?authuser=0)\
shrinking power to about 61% of the original.
***
> As we switch from one process to the next, 
>    - The increase in the number of transistors switching.
>    - And the frequency with which they switch.
>    - Dominate the decrease in load capacitance and voltage, 
>    - Leading to an overall growth in power consumption and energy. 
- The <u>first microprocessors</u> consumed <u>less than a watt</u>.
- The <u>first 32-bit microprocessors (like the Intel 80376)</u> used about <u>2 watts</u>.
- While a <u>3.3 GHz Intel Core i7</u> consumes <u>130 watts</u>.
> Given that this heat must be dissipated from a chip that is about 1.5cm on one side, we have reached the limit which can be cooled by air.

> Given the equation above, you would expect ***clock frequency growth*** to **`slow down`** if we can't reduce voltage or increase power per chip.
- **Figure 1.11** shows that this has been indeed the case since **2003**, even for the microprocessors in **Figure 1.1** that were the highest performers each year.
- Note that this period of flat clock rates corresponds to the period of slow improvement range in **Figure 1.1**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d573nXvMk-OioZrHIUsijz2ade0jS9ZloO7OILn28gIFmqqUCG8J-TfVuNdvtzVbJk6PLBFSARZlgrVCGk_17MKyLW2cNaBUhgvcsR9vpb8vV4piXJKUJ_R1ytbx4n4P2TmUB7ZeZQWSOLIkLU6VY1=w663-h487-no?authuser=0)
- Distributing the power,
- Removing the heat.
- Preventing hot spots.\
have become increasingly difficult challenges.
> Power is now the **major constraint** to using `transistors`.
> - In the past, it was **raw silicon area**.
- Hence, modern microprocessors offer many techniques to try to improve **`energy efficiency`** despite `flat clock rates` and `constant supply voltages`.
1. ***Do nothing well*** -->
   - Most microprocessors today turn off the clock of inactive modules to save energy and dynamic power.
   - For example, if no floating point instructions are executing, the **clock** of the **floating point unit** is **disabled**.
   - If some cores are `idle`, their `clocks` are `stopped`.
2. ***Dynamic Voltage-Frequency Scaling (DVFS)*** -->
   - The second technique comes directly from the formulas above.\
   &nbsp;
   - Personal mobile devices, laptops, and even servers have `periods` of `low activity` where there is no need to operate at the `highest clock frequency` and `voltages`.
   - Modern microprocessors typically offer **`a few clock frequencies`** and **`voltages`** in which to operate that use less power and energy.\
   &nbsp;
   - **Figure 1.12** plots the potential power savings via DVFS for a server as the workload shrinks for three different clock rates:
       1. 2.4 GHz.
       2. 1.8GHz.
       3. 1 GHz.
   - The overall power savings is about **10%** to **15%** for each of the two steps.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cZ2rqHdy6gm3IXoKF6sDMtvWYGLrSAGwSMYX5vjTuF6eiJyaAg0OZYa-zZtleyCLGQrdfDaaDDEY8ucxN3Jz3J7T__AJP1v3Cqynrtp_IzDYunJsRZ-ngf2DsgD967FgPG5CClhzeggYuJjNc2P5YW=w686-h319-no?authuser=0)

3. ***Design for a typical case*** -->
   - Given that PMDs and laptops are often idle, <u>memory</u> and <u>storage</u> offer ***low power modes*** to save energy.
   - For example, **DRAMs** have a series of increasingly lower power modes to `extend battery life` in PMDs and laptops.\
   &nbsp;
   - There have been proposals for disks that have a mode that spins at lower rates when idle to save power.
   - Alas, you ***cannot access*** DRAMs or disks in these modes, so you must return to ***fully active mode*** to ***read*** or ***write***, no matter ***how low the access rate***.\
   &nbsp;
   - As mentioned above, microprocessors for PCs have been designed instead for a more typical case of ***heavy use*** at ***high operating temperatures***.
   - Relying on on-chip temperature sensors to detect when activity should be reduced automatically to avoid overheating.
   - The **`"emergency slowdown"`** allows manufactures to design for a more typical case and then rely on this safety mechanism if someone really does run programs that consume much more power than typical.
4. ***Overclocking*** -->
    - Intel started offering **`turbo mode`** in **2008**, where the chip decides that it is safe to run at a `higher clock rate` for a `short time` possibly on just a few cores **`until temperature starts to rise`**.\
    &nbsp;
    - For example, the 3.3 GHz core i7 can run in short bursts for 3.6 GHz.\
    &nbsp;
    - Indeed, the highest-performing microprocessors each year since **2008** in **Figure 1.1** have all offered temporary overclocking of about **10%** over the nominal clock rate.\
    &nbsp;
    - For single threaded code, these microprocessors can turn off all cores but one and run it at an even higher clock rate.
    - Note that while the operating system can turn off Turbo mode there is **`no notification`** once it is **`enabled`**, so the programmers may be surprised to see their programs vary in performance due to room temperature!
***
	Static energy
> Although dynamic power is traditionally thought of as the primary source of power dissipation in **CMOS**, static power is becoming an important issue.
> > Because **`leakage current flows`** even when a transistor is off.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cZlfkplyn1vIaDyS36BfUOd4pSp9D5QMtDF6eswmCLIQwuefzsVuR8P5VPUc88nXoB9YQhXZV5glyQGcDuVjjMpQu11wzrpLC8_PCcCYYy2QqKDCrSChdhK2GG_y5G1foOWCgD0FyxRITgaXQ-vvjS=w829-h64-no?authuser=0)
- That is, static power is ***proportional*** to the ***number of devices***.
- Thus, increasing the number of transistors increases power even if they are idle.
- And current leakage increases in processors with `small transistor sizes`.

