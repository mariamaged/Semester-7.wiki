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
