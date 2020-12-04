# Microprocessors - Review of Memory Hierarchy 
- The first section review the following 36 terms:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ee9CV2-V7qZj_GxgeiNw69UGBsGyJKTCJraqdxDpUEPTDdTJuaOtSbVRVuYwBeb47KFHipxW2TzcuHRHJbHs8EjyVJENy-GhXGcsZipqNx2uR-DFbLbjxjV6LTbkPVZ-VETAsQfSvKWmF9-UhFAsXw=w881-h525-no?authuser=0)
1. ***`Cache`*** is the name given to the highest or the first level of the memory hierarchy encountered once the `address leaves the processor`.
    - Since the principle of locality applies at many levels.
    -  And taking advantage of locality to improve performance is popular.
    - The term ***cache*** is now applied whenever `buffering` is employed to <u>reuse commonly occurring items</u>.\
    &nbsp;
    - **Examples:** 
       - File caches.
       - Name caches.
       - So on.\
 &nbsp;
2. ***`Cache hit`*** --> when the processor finds a <u>requested data item</u> in the cache.
3. ***`Cache miss`*** --> when the processor does not find a <u>data item it needs</u> in the cache.

> A fixed-size collection of data containing the requested word, called a ***block*** or ***line run***, is retrieved from the main memory and placed into the cache.
4. ***`Temporal locality`*** tells us we are <u>likely to need this word again</u> in the <u>near future</u>, so it is useful to place it in the cache where it can be accessed quickly.
5. ***`Spacial locality,`*** because of it, there is a <u>high probability</u> that the other data in the block will be needed soon.
***
	Time required for cache miss
- Depends on both the:
   - Latency.
   - Bandwidth.\
   of the memory.
- **Latency** determines the time to retrieve the `first word` of the block.
- **Bandwidth** determines the time to retrieve the `rest of this block`.
- A cache miss is handled by **`hardware`**.
   - And causes processors using `in-order execution` to:
     - Pause.
     - Stall.\
      until the data are available.
    - With `out-of-order execution`, an instruction using the result must still wait.
       - Other instructions may proceed during the miss.

#### Cache Performance Review
> One method to evaluate cache performance is to expand our processor execution time equation from **Chapter 1**.
- **Memory stall cycles:** We now account for the `number of cycles` during which the `processor is stalled` waiting for memory access.
- **Performance:** is then the <u>product</u> of the:
   - Clock cycle time.
   - Sum of the processor cycles and the memory stall cycles.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dOotPl4dtDZHC4j1tChnRdlhuzIqVBP6GO_GY9CgcBF3uxhhNdY9apW_q-y9H4G5nMtD2-Xv36gxi-bKiBIZEp6dpD5XEXSz8QeSNztOVqm7jpGvpAN4nft600oh8q0O1KFJeZ-Cwt5Zer6yD4ETMT=w862-h55-no?authuser=0)
- This equation assumes that the CPU clock cycles include the time to handle a cache hit and that the processor is stalled during a cache miss.
> Section B.2 reexamines this simplifying assumption.
- The number of memory stall cycles depends on both:
   1. The number of misses.
   2. The cost per miss, which is called the ***miss penalty***.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fq7O02MDo4S6yNhm2hDEoit0nKBZxddv0v03S8VyM2rXfwuDHIYQM6BPIuVL_f8wsRrRrxdq7zHi4wVztSRtJ1YJYoEgks9dGVIdFIp8xZvEJ7S_FcnJxRe5jC-IdBofE0x1uxyLPhFXHvsqxxbW5o=w878-h180-no?authuser=0)
> The advantages of the last form is that the components can be easily measured.
- **Note 1:**
   - We already know how to measure **`Instruction Count (IC)`**.
   - For speculative processors, we only count instructions that commit.\
   &nbsp;
   - Measuring the number of memory references per instruction can be done in the same fashion.
   - Every instruction requires an:
     - Instruction access.
     - It is easy to decide if it also requires a data access.
- **Note 2:**
   - We calculated miss penalty as an **`average`**, but we will use it below as a **`constant`**.
   1. The memory behind the cache may be ***busy*** at the time of the miss because of:
       - Prior memory requests.
       - Memory refresh.
   2. The number of clock cycles also varies at interfaces between different (1) clocks of the processor, bus, and memory.
   - Thus, please remember that using a single number for miss penalty is a <u>simplification</u>.
- **Note 3:** 
   - The component ***miss rate*** is simply the fraction of cache accesses that result in a miss (i.e., number of accesses that miss divided by number of accesses.\
   &nbsp;
   - Miss rate can be measured with **`cache simulators`** that:
        - Take an ***address trace*** of the instruction and data references.
        - Simulate the cache behavior to determine which references hit and which miss.
        - Then report the **`hit`** and **`miss`** **totals**.\
     &nbsp;
    - Many microprocessors today provide <u>hardware</u> to count the number of misses and memory references, which is a much easier and faster way to measure miss rate.

> The formula above is an approximation since (1) **the miss rates** and (2) **miss penalties** are often different for `reads` and `writes`.
> - Memory stall clock cycles could then be defined in terms of:
>    - The number of memory accesses per instruction.
>    - Miss penalty (in clock cycles) for reads and writes.
>    - Miss rate for reads and writes.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ec3JpTk0-Qp69C5Ci8t0YflEXU3coMowVpi_on9AEKS_moc4ntRXQ1IgAJvd6r8Tvdetqp76Y_1zLDUkCvdpxXciZPx0uVLgTL_qyCX3vxJdEcoCJtqCAA8AFE4lXJynQ7CF5rfHzhPULEjp-3Chzi=w985-h120-no?authuser=0)
> The miss rate is one of the most important measures of cache design, but, as we will see in later sections, not the only measure.

### Example
- Assume we have a computer where the cycles per instruction (CPI) is **1** when all memory accesses hit in the cache.
- The only data accesses are **loads** and **stores**, and these total ***50%*** of the instructions.
- If:
   1. `The miss penalty` --> 25 clock cycles.
   2. `The miss rate` --> 2%.
> How much faster would be the computer if all instructions were cache hits?
***
	Answer
- First compute the performance for the computer that always hits:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3ftRL1g12wRIf9EEIEZwRYTxXvd3PsOEW5t2XiKhZLUmpi_tgSMzZqWe22PoF78Lc5mMThzVvBySPfQhl4cWjyjf01CvplWvWpu4KDasJ7P0gzYJDsowaGwYQba7InRw9F-LrndgqK6EH9XcceCS3ku=w894-h121-no?authuser=0)
- Now for the computer with real cache, first we compute memory stall cycles:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eax30FlHBDYC5Y-xv7ZyUsM1KEJq6OkdWU0G9Trml--bUEfp-kS200tJeuAl--x9Ic4G21KrK8AF8D48Wa5S-x8Ultq226EbHQBZ-8guVgPeDR6zwPzp49KPTzN_uM2_cvqalhFDqF7uB6ul_rXHd-=w856-h149-no?authuser=0)
- Where the middle term (1+0.5) represents:
    - One instruction access.
    - 0.5 data accesses per instruction.
- The total performance is thus:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3e6TW9-M6qIGNNAKRE9FNOoj_6NRuT_AobSvQG10Xcq59Jd6qU5I7ZS3DA3flSJ9yDwXZ4KQwz2B4xABqmwAnEMRoquKHdB7Rr8eGLuc_yQVHLnwEqgxRWxMrOe3DPBjbFjp7vdfsbgQ7e1cuRP4Fgt=w937-h97-no?authuser=0)
- The performance ratio is the **inverse** of the **execution times:**

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eng4Pj_jLaXXyxWIlkeO5QjqYqUoPyxEV2Te3jTO_YA785Tx7F-c1khRxE8K9JtTY9wrf3cdSFaIMNyh9NunsLWoVar4C2TTOFBuzFdx-QVyAEEMkWrJ1cuYIqmskGgUIbLkIby_MdYV6e1lTTM6Oz=w878-h121-no?authuser=0)

> The computer with no cache misses is **1.75** times faster.
***
- Some designers prefer measuring miss rate as ***misses per instruction*** rather than `misses per memory reference`.
- These two are related:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d60q22_wGgF9oMctoP6kdanl5nxBSqXXP43PfI26M5nX-YK_nJHZXV8s7dMm8ISxUWNJfzllkwJ12mD50KaaIVsFOV9gkBTpU4ry_3blvzncuTSuqKLaubgffRGQFtmOXL7T6kQYktwMPEr6l1B2TR=w900-h100-no?authuser=0)
- The latter formula is useful when you know the average number of memory accesses per instruction because it allows you to convert <u>miss rate</u> into <u>misses per instruction<u>.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fb4D1qXZiIY8fTsZDmKbtTCnob2eVaCWFHxWd_pxl0fBbUeqOUXau47_PezCbtF4WruTWwE427dTe1CfnxtDgBr8aMabjFsSTuRJQG7fNWvkp_dG0TmJ1l_d7ZCfRzIKi8Uv95oWGYJkjFhYfu7k6F=w910-h97-no?authuser=0)

> By this way, misses per instruction are often reported as `misses per 100 instructions`to show **integer** instead of **fractions**.
> - Thus, the answer above could also be expressed as `30 misses per 1000 instructions`.
- **Advantage:** the advantage of misses per instruction is that it is <u>independent</u> of the <u>hardware implementation</u>.
   - For example, <u>speculative processors</u> fetch about twice as many instructions as are actually committed.
   - Which can ***`artificially reduce`*** the miss rate if measured as misses per memory reference rather than per instruction.
- **Drawback:** misses per instruction is ***`architecture dependent.`***
   - For example, the average number of memory accesses per instruction may very different for an **80x86** versus **MIPS**.

### Example
> To show equivalency between the two miss rate equations, let's redo the example above, this time assuming a miss rate per 1000 instructions of 30.
> - What is memory stall time in terms of instruction count?
***
	Answer
- Recomputing the memory stall cycles:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c3nQ81A3LyAqYMWWjiYaea8D4jTaqMw767K46XM45k0VqVy23JfpNrEAZ58xSp3x7_clb8HlhAuE9liX7GHKoqjjOyR8xCHioE5XT3XCbgtlRbPI6UeDczier2lPm73GAe4WKxlx7Gal3OTM9T36aN=w973-h288-no?authuser=0)
> We get the same answer as on page B-5, showing `equivalence` of the two equations.

## Four Memory Hierarchy Questions
- We continue our introduction to caches by answering the four common questions for the first level of the memory hierarchy:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cFlyh87qnyvUyM20nU6iioTbzYvJM02F1S4Zn9Au_AAWPlJpkSppT332EUg45jK3KA2DmXTDumeoOf69BXhWNIrXx6jjKx43KdPIpOBqrfwKV5KeW2xBWzhYqFpmqMviiTkg7q4uX47CkVjj3w-qz4=w913-h219-no?authuser=0)

### *Q1: Where can a Block Be Placed in a Cache*
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3caCY9pykaVkus-USaw-5PaVu-MMgea71GYuMLLsYkuJqtpgwFaAbyfNAcgFpCcfMMKBxlSMoAA2Oj6fNOIwMdDWenX8vEMtwASZ-rVJ7Wk42DTE-kC0uOf4DfSu6xO2aHeAtTxvaAxZgaZdVJd1kLC=w556-h527-no?authuser=0)
> **Figure B.2** shows that the restrictions on where a block is placed creates **`three categories`** of **`cache organization`**:
1. ***Direct-mapped cache*** --> If each block has `only one place` it can appear in the cache.
     - The mapping is usually:
   
    ![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fqcf-VE0-V6-4IUbrpGw2nIF2uyZl9qCuAWW_dqckU_Njn-KIqiySoSPUJ94C01JR8Ws1N-jFjJUDZmkF_UZUsjianmbqqRmGRm_xNaqFqPxAfubnhTVRUSYA1C3d5J2LOrBADnQFqiLi30BC1f2Yu=w587-h53-no?authuser=0)
2. ***Fully associative cache*** --> If a block can be placed anywhere in the cache.
3. ***Set associative cache*** --> If a block can be placed in a restricted set of places in the cache.
   - A `set` is a `group of blocks` in the cache.
   - A block is first mapped into a set.
   - And then the block can be placed anywhere within that set.
   - The set is usually chosen by ***bit selection***; that is, \
   &nbsp;\
   ![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3feCGIiOZsbQStGUIpJgv2A2Ix3LFROs-qWkHoSN6LADNzkGU4ZqinCxbiCPxUw9W1z79budUpYT1EM3ztunmgZCLlRxQgNneM1J55WhEdmQXZBWiy4CnSI7doslYKG2oxVEgkkBXdJ4ilJLqM26ovJ=w657-h51-no?authuser=0)
   - If there are ***n*** blocks in a set, the cache placement is called <u>n-way set associative</u>.\
   &nbsp;
   - The range of caches from direct-mapped to fully associative is really a continuum of levels of set associativity.
   - **Direct mapped** --> is simply:
       - One-way set associative.
       - Having m sets.
    - **Fully associative** --> is simply:
       - m-way set associative.
       - Having one set.

> **Note:** the vast majority of processor caches today are:
>     1. Direct-mapped.
>     2. Two-way set associative.
>     3. Four-way set associative.\
>     for reasons we will see shortly.

### *Q2: How is a Block Found If It is in the Cache?*
- Caches have an **address tag** on each **`block frame`** that gives the block address.
    - The tag of every cache block that might contain the desired information is <u>checked</u> to see if it matches the block address from the processor.
    - `As a rule`, all possible tags are searched in <u>parallel</u> because **`speed`** is **`critical`**.
- There must be a way to know that a cache block **`does not have valid information`**.
   - The most common procedure is to include a ***valid bit*** to the tag to say whether or not this entry contains a valid address.
   - If the bit is `not set` --> there `cannot be a match on this address`.

> Let's explore the relationship of a processor address to the cache.

> **Figure B.3** shows how an address is divided.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cfCj2i-U6e3bTCytOd1Sa8Urp000weAm3dev6_U6dyEm5v98JvrkVzUQfhR7g2X1IA_UsXTDenLDghJrOTEMlXVqcnO9eYAK6OVi3zSqNxK39qehVuEGZZF7tmFI_srs7tqNlbW_mWJDBbPC4lavd0=w841-h252-no?authuser=0)
- The first division is between the ***block address*** and the ***block offset***.
   - The block frame address can be further divided into the ***tag field*** and the ***index field***.
1. `The block offsetf field` --> selects the desired data from the block.
2. `The index field` --> selects the set.
3. `The tag field` --> is compared against it for a hit.
> Although the comparison could be made on more of the address than the tag, there is no need because of the following:
- The offset should not be used in the comparison,
    -  Since the entire block is present or not.
    - And hence all block offsets result in match by definition.
-  Checking the **`index`** is <u>redundant</u>, 
    - Since it was used to select the set to be checked.\
    &nbsp;
    - An address stored in set 0, for example, must have 0 in the index field or it couldn't be stored in set 0.
    - Set 1 must have an index value of 1, and so on.\
    &nbsp;
    - This **<u>optimization</u>** saves **hardware** and **power** by reducing the width of memory size for the cache tag.

> If the total cache size is kept the same,
> - Increasing **associativity**.
> - Increases the number of blocks per set.
> - Thereby decreasing the size of the index.
> - And increasing the size of the tag.
> > That is, the tag-index boundary in **Figure B.3** moves to the `right` with `increasing associativity`, with the end point of fully associative caches having no index field.

### *Q3: Which Block Should be Replaced on a Cache Miss?*
> When a miss occurs, the **`cache controller`** must select a block to be replaced with the desired data.
- A benefit of **direct-mapped placement** is that `hardware decisions` are `simplified`.
  > In fact, so simple that there is no choice.
  > - Only one block frame is checked for a hit, and only that block can be replaced.

- With **fully associative** or **set associative placement**, there are many blocks to choose from on a miss.
- There are three primary strategies employed for selecting which block to replace:
1. ***`Random`*** -->
   - To spread allocation uniformly, candidate blocks are randomly selected.
   - Some systems <u>pseudorandom block numbers</u> to get `reproducible behavior`, which is particularly useful when `debugging hardware`.
2. ***`Least Recently Used (LRU)`*** -->
     - To reduce the chance of throwing out information that will be needed soon, <u>accesses to blocks are recorded</u>.
     - Relying on the past to predict the future, the block replaced is the one that has been **unused** for the **longest time**.
     - LRU replies on a `corollary` of `locality`:
          > If recently used blocks are likely to be used again, then a good candidate for disposal is the least recently used block. 

3. ***`First in, first out (FIFO)`*** -->
   - Because LRU can be <u>complicated to calculate</u>, this `approximates` LRU by determining the ***oldest*** block rather than LRU.
***
	Differences between the three replacement techniques
> A virtue of random replacement is that it is `simple` to `build` in `hardware`.
- As the number of blocks to keep track of increases, LRU becomes **`increasingly expensive`** and is usually **`only approximated`**.
- **A common approximation (often called pseudo-LRU):**
   - Has a `set` of `bits` for each set in the cache.
   - With each bit corresponding to a `single way` in the cache.
   - <u>A way</u> --> is bank in set associative cache. There are four ways in four-way set associative cache.\
   &nbsp;
   - When a set is accessed, the `bit` corresponding to the way containing the desired block is `turned on`.
   - If **all the bits** associated with a set are **turned on**, they are **`reset`** with the ***exception*** of the **`most recently turned on bit`**.
   - When a block must be replaced, the processor chooses a block from the way whose bit is turned off.
   - This approximates LRU, since the block that is replaced will not have been accessed since the last time that all blocks in the set were accessed. 

> **Figure B.4** shows the difference in miss rates between:
>    - LRU.
>    - Random.
>    - FIFO replacement.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dvDGhN__njXKWwv9tq80J5jDtt_Xe_F_C9pBDinayo6SdQDSiJ5fN9DwFzi45GQLg0kYTeNBdyTK7BdXzBqGOI782yyF71fR9-ZJCn0nhf61Z5tgRALOuXAo3fF0cTlgJ3FazhTCZ6wHIK_Y_eUY0m=w1006-h397-no?authuser=0)

### *Q4: What Happens on a Write?*
> Some statistics:
- Reads dominate processor cache accesses.
- All instruction accesses are reads.
- And most instructions don't write to memory.\
&nbsp;
- **Figure A.32** and **Figure A.33** in **`Appendix A`** suggest a mix of:
   - 10% stores.
   - 26% loads.\
   for MIPS programs.
   - Making writes 10%(100% + 26% + 10%) or about 7% of the overall memory traffic.
   - Of the ***data cache traffic***, writes are 10%/(26% + 10%) or about 28%.\
&nbsp;
- Making the common case fast means `optimizing caches for reads`.
   - Especially since processors traditionally wait for reads to complete but not wait for writes.
   - ***Amdahl's law*** reminds us, however, that high-performance designs cannot neglect the speed of writes.

> Fortunately, the common case is also the easy case to make fast.
> - The **block** can be **`read`** from the cache <u>at the same time</u> that the **tag** is **`read`** and **`compared`**.
> - So the block read begins as soon as the block address is available.\
> &nbsp;
> - <u>If the read is a hit</u>, the requested part of the block is passed on to the processor immediately. 
> - <u>If it is a miss</u>, there is no benefit.
>    - But also no harm.
>    - Except more power in desktop and server computers.
>    - Just ignore the value read.

> Such optimism is not allowed for writes.
> - Modifying a block cannot begin until the **tag** is **`checked`** to see if the **address** is a **`hit`**.
> - Because tag checking cannot occur in parallel, writes normally take longer than reads.\
> &nbsp;
> - Another complexity is that the processor also specifies the <u>size of the write</u>, 
>     - Usually between **`1 and 8 bytes`**.
>     - Only that `portion` of a `block` can be `changed`.
> - In contrast, reads can access more bytes than necessary without fear.
***
	Write Policies
- The write policies often distinguish cache designs.
- The are two basic options when writing to the cache:
1. ***`Write-though`*** -->
   - The information is written to both the block in the cache.
   - *And* to the block in the lower level memory.
2. ***`Write-back`*** -->
   - The information is written only to the block in the cache.
   - The modified cache block is written to main memory only when it is replaced.\
&nbsp;
- To `reduce` the `frequency` of `writing back blocks` on `replacement`, a ***feature*** called the ***dirty bit*** is commonly used.
   - This ***status bit*** indicates whether the block is:
       - Dirty --> modified while in the cache.
       - Clean --> not modified while in the cache.
    - If it is clean, --> the block is not written back on a miss.
    - Since identical information to the cache is found in lower levels.
***
	Write back vs Write through
> Both write back and write through have their advantages.
- With **write back** -->
   - Writes occur at the speed of the cache memory.
   - **`Multiple writes`** writes **`within a block`** require **`only one write`** to the lower-level memory.\
   &nbsp;
   - Since some writes don't go to memory, write-back uses <u>less memory bandwidth</u>, making write-back attractive in <u>multiprocessors</u>.
   - Since write-back uses the **`rest`** of the **`memory hierarchy`** and **`memory interconnect`** less than write through, it also `saves power`, making it attractive for `embedded applications`.\
&nbsp;
- With **write-through** -->
    - Implementation is easier.
    - The cache is always clean, so unlike write-back read misses never result in writes to the lower level.\
    &nbsp;
    - Write-through also has the advantage that the next lower level has the **`most current copy of the data`**, which simplifies ***data coherency***.
    - Data coherency is important for **`multiprocessors`** and for **`I/O`**, which we examine in **Chapter 4** and **Appendix B**.\
    &nbsp;
    - <u>Multi-level caches</u> make write-though more viable for the **`upper-level caches`**, as the writes need only propagate to the next lower level rather than all the way to the main memory.

> As we will see, I/O and multiprocessors are fickle:
>    - They want write-back for processor cache to reduce the memory traffic.
>    - They want write-through to keep the cache consistent with lower levels of memory hierarchy.

> When the processor must wait for writes to complete during **write-through**, the processor is said to ***write stall***.
> - A common optimization technique to `reduce write stalls` is a ***write buffer***,
>     - Which allows the processor to continue as soon as the data are written to the buffer.
>     - Thereby ***overlapping*** <u>processor execution</u> with <u>memory updating</u>.\
> &nbsp;
> - As we will see shortly, write stalls can occur even with write buffers.
- Since the data are not needed on a write, there are two options on a <u>write miss</u>:
   1. ***`Write allocate:`*** --> 
        - The block is allocated on a write miss 