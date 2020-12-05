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
   - Making writes 10%/(100% + 26% + 10%) or about 7% of the overall memory traffic.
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
   1. ***`Write allocate`*** --> 
        - The block is allocated on a write miss, followed by the write hit actions above.
        - In this natural option, write misses act like read misses.
   2. ***`Non-write allocate`*** -->
      - This apparently unusual alternative is write misses ***do not*** affect the cache.
      - Instead, the block is modified only in the <u>lower-level memory</u>.\
      &nbsp;
      - Thus, blocks stay out of the cache in no-write allocate until the program tries to read the blocks.\
      &nbsp;
      - But even blocks that are only written will still be in the cache with write allocate.

#### Example
> Assume a **fully associative write-back cache** with many cache entries that starts empty.
> - Below is a sequence of five memory operations (the address is in square brackets):

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dJqGeGITOSMjSEFXcSaZS0N4vVtSv4ClrqA2Y46P-4K2AguZkOOXWvZJKPePfy20ralXUJ4LApwowiBlk9aMxa2rkJ_-h3ml8jMvU_hgMV5esV6O5LkPkOrNGOu_sTMGoD_K-KD-B8QKKtuUZ5TQ91=w908-h171-no?authuser=0)

> What are the number of hits and misses when using `no-write allocate` vs `write allocate`?
***
	Answer
1. ***For no write allocate*** -->
   - The address 100 is not in the cache.
   - There is no allocation on write.
   - So the first two writes will result in a miss.\
   &nbsp;
   - Address 200 is also not in the cache, so the read is also a miss.
   - The subsequent write to address 200 is a hit.\
   &nbsp;
   - The last write to 100 is still a miss.\
   &nbsp;
   - **`Conclusion:`** the result for no-write allocate is <u>four misses</u> and <u>one hit</u>.
2. ***For write allocate*** -->
   - The first accesses to 100 and 200 are misses.
   - The rest are hits since 100 and 200 are both found in the cache.
   - **`Conclusion:`** the result for write allocate is <u>two misses</u> and <u>three hits</u>.\
&nbsp;
- ***Finally*** -->
   - Either **`write miss policy`** could be used with `write-through` or `write-back`.
   - Normally, `write-back caches` use **write allocate**, hoping that subsequent writes to that block will be captured by the cache.
   - Often, `write-through caches` use **no write allocate**.
      - The reasoning is that even if there are subsequent writes to that block, the writes must still go the `lower level memory`, so what's to be gained?

## B.2 Cache Performance
> Because **instruction count** is <u>independent</u> of the <u>hardware</u>, it is tempting to evaluate processor performance using that number.
> - Such **indirect** performance measures have waylaid many a computer designer.
> > The corresponding temptation for evaluating memory hierarchy performance is to concentrate on **miss rate** because, it, too, is <u>independent</u> of the <u>speed</u> of the <u>hardware</u>.
> - As we will see, miss rate can be just as misleading as instruction count.
- A better measure of memory hierarchy performance is the average ***average memory access time***.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fN2PSPsb22_MJD1Met-BiLCeODRrPeQD6Ia6jylhSfi4N5o5vGIJ-6wP6b93AFTLy5diWpE-9sQTb3oNu0-4OOAslUalqw9JCsQnyVdmQMSvH6NvK1UehlF1IyWJ7oxW9OM0L0NY2o6vI9n0NEQI4j=w763-h65-no?authuser=0)\
where ***hit time*** is the time to hit in the cache.\
we have seen the other two terms before.
- The components of average access time can measured either in:
    1. `Absolute time` --> say, 0.25 to 1.0 nanoseconds on a hit.
    2. `Number of clock cycles that the processor waits for the memory` --> such as, a miss penalty of 150 to 200 clock cycles.

> Remember that average memory access time is still an `indirect measure of performance`.
> - Although it is a much better measure than miss rate, it is not a substitute for **execution time**.

> This formula can help us decide between split caches and a unified cache.

#### Example
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cGa1yquuBeUoevCR9WYoG6sHqOcJdsDZ9UeyY9GRZH0lVTi9c9y-c58GxAQEAYjhDacI0EWTe3lDKifgD3S1-pL6klvg_ZZAFnQkk83ThEf4w1-r4_bBr7PlZ8YtCQwHcg9d6GzcWgz9M_ga__BCfp=w826-h419-no?authuser=0)
- Which has a lower miss rate:
   - A 16 KB instruction cache with a 16 KB data cache.
   - Or a 32KB unified cache.
> Use the miss rate in **Figure B.6** to help calculate the correct answer, assuming **`36%`** of the instructions are **`data transfer instructions`**.
- Assume a <u>hit</u> takes <u>1 clock cycle</u>.
- The <u>miss penalty</u> is <u>100 clock cycles</u>.

> A <u>load or store hit</u> takes <u>1 extra clock cycle</u> on a unified cache if there is only one cache port to satisfy **two simultaneous requests**.
> - Using the pipelining terminology of **Chapter 3**, the `unified cache` leads to a <u>structural hazard</u>.

> What is the average memory access time in each case?
> - Assume **write-through caches** with a **write buffer** and **ignore stalls** due to the write buffer.
***
	Answer
- First, let's convert misses per 1000 instructions into **`miss rates`**.
- Solving the general formula from above, the miss rate:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fiLTwRK-L3jnuGkYbPUqfktLUKptlojlpoHdVr9W9F662U4pqt4xAkVS3Znc6aDDmfUyEHgNxzUvokVj_nLL4Y7uq_0G9gvkLelJz1EfVv9Rq6tKbD3e-EaY-WMC0Ux2ZwttV72eyLmpsWaRTAVrEd=w829-h109-no?authuser=0)
- Since every instruction access has exactly one memory access to fetch the instruction, the **`instruction miss rate`**:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fHJlJTzShOswO7Bh7cvAzkWNvJJ6OwlrqCmh075ErGkYcFqL6fCmNntqz7Lgq1ooh0W9l227Py98ANJRvooVkNjV-Q1XvrEcCAus57n38__3VxjtAEhT0yCkRsBugtPvGu0bKnT5MXxx_nXZXgywWk=w886-h96-no?authuser=0)
- Since **36%** of the instructions are **data instructions**, the **`data miss rate`**,

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3d0dEqAGUhcADvlaTN8NFNZctA_xhaIVjr6SiWK8-i2ll0PpwVd3ep9ZvcEWWqOdLNSQlA3Xjv6zo3yd98id5yUYG4BDYwq6E5WgHB0BudpKzdSTRFbfYoT1FbnLiCqRQILA5gMRXlo-pU5lNLGtmgr=w774-h101-no?authuser=0)
- The **`unified miss rate`** needs to account for instruction and data accesses:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cuKiZyLPp9kj0w0QN8JpdNIPuAPw_m5FJoPjoz9E-nCV8K3hPR_GKv9JfLv2_h62w9dKSZMnqx5eewFQUmHISjqYPSJWHVFhyouuXwitqFszsEb0mBUfK4QC5qqk2Lc68M6gwCSMCBwMdZ7aSJAeSV=w769-h92-no?authuser=0)
- As stated above, about **74%** of the memory accesses are instruction references.
- Thus, the **`overall miss rate`** for the <u>split caches</u> is:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cuSZFLXY4jgTSqXQnhhBY34l5xN-T_zrdg39HzIsz9pU7PUypJjPJonTBIESiumK8FaiEW73gvYqdFcfTt0wsq6R88R_BPRP2lzcmso6-KXaLd9YfEovC_vuR9HRvCTbyJsPC6PYSlzmSaPS5nJ1p1=w791-h51-no?authuser=0)

> **Conclusion:**
> - Thus, a **32KB unified cache** has `slightly lower effective miss rate` than **two 16KB caches**.
- The **average memory access time formula** can be divided into:
   - Instruction accesses.
   - Data accesses.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dKYNS67Vc763U0KmXMmjhsAgb3hBMnJoBO-WV1MvdirsBJi2-tTtCfK8fd-DLCm0JkIAK1qe3QCrLsUwi-tHbrWCFBs8q0SQxl6W0c0bJtauEew3l0PE78Pev0UQwsYsFsCXvD-SvOozGGfkLe8RMB=w804-h120-no?authuser=0)
- Therefore, the time for each organization is:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eIzsm9L27IIiy0-4JS_3doxy2yAgMGiE1BR58ewquAb6zqGMqs0IbjnJb7_lGkuZvvzWEdcJIlENgUEUwJHcxox6_4fvOnF6-jBc9eLjSB_yZbJnblgPISy5jpTjvl-sJtHop-cxU90kG6VFNZAgIg=w790-h209-no?authuser=0)
- **Note:** 
   - Hence, the split caches in this example-which offer `two memory ports` per clock cycle, thereby avoiding the <u>structural hazard</u>- have a `better average memory access time` than the single-ported unified cache.
   - ***Despite*** having a `worse effective miss rate`.

## B.3 Six Basic Cache Optimizations
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3eQUIuPGE4m1YRAo7ZpbThbMySQHvEANKe_NFSm5Gc5NzqxFkDhzglzPSemy_XrNysCzwxbw2mUamht-1uXdN3cTCFsuSQ78k4FVNbsHuxjpnTTpbyyhNdvFqpr4szACGF1IyE_VoM9KBNSjufDL45y=w746-h43-no?authuser=0)
- Hence, we organize six cache optimizations into three categories:
1. ***Reducing the miss rate*** --> 
    - Larger block size.
    - Larger cache size.
    - Higher associativity.
2. ***Reducing the miss penalty*** -->
   - Multilevel caches.
   - Giving reads priority over writes.
3. ***Reducing the time to hit in the cache*** -->
   - Avoiding address translation when indexing the cache.
***
	Miss rate
- The classical approach to improving cache behavior is to `reduce miss rates`, and we present <u>three techniques</u> to do so.\
&nbsp;
- To gain better insights into the causes of misses, we first start with a **`model`** that sorts all misses into **`three categories`**:
    - ***<u>Compulsory:</u>*** The very first access to a block *cannot* be in the cache.
         - So the block must be brought into the cache.
         - These are also called ***cold-start misses*** or ***first-references misses***.
    - ***<u>Capacity</u>:*** If the cache cannot contain all blocks needed during execution of a program, 
        - Capacity misses (in addition to compulsory misses) will occur because of blocks `being discarded` and `later retrieved`.
    - ***<u>Conflict:</u>*** If the block placement strategy is set set associative or direct-mapped,
        - Conflict misses (in addition to compulsory and capacity misses) will occur.
        - Because a block may be `discarded` and `later retrieved` **`if too many blocks map to its set`**.
        - These misses are also called ***collision misses***.
        - The idea is that `hits` in a <u>fully associative cache</u> that become `misses` in an ***n***-way <u>set-associative cache</u> are due to more than ***n*** requests on ***some popular sets***.

> **Figure B.8** shows the `relative frequency` of `cache misses`, broken down by the three C's.
- **Recap:**
   - `Compulsory misses` are those that occur in an `infinite cache`.
   - `Capacity misses` are those that occur in a `fully associative cache`.
   - `Conflict misses` are those that occur going from **fully-associative** to **eight-way associative**, **four-way associative**, and so on.

> **Figure B.9** presents the same data graphically.
> - **The top graph:** shows absolute miss rates.
> - **The bottom graph:**  plots the percentage of all the misses by type of miss as a function of cache size.
- To show the `benefit` of **`associativity`**, conflict misses are divided into misses caused by each decrease in associativity.
- Here are the four divisions of conflict misses and how they are calculated:
   - ***Eight way*** --> Conflict misses due to going from `fully associative` (no conflicts) to `eight-way associative`.
   - ***Four way*** --> Conflict misses due to going from `eight-way associative` to `four-way associative`.
   - ***Two way*** --> Conflict misses due to going from `four-way associative` to `two-way associative`.
   - ***One way*** --> Conflict misses due to going from `two-way associative` to `one-way associative (direct-mapped)`.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c02UZeXprGxH7JcCplgv4SUd7HCtBkaNSH15TnEUA4F8xp8cWTCaV5UH6T1Y_4fIZqeoiZ4Q5Sa4WBVeCkd3wJo9qgP0FqX0ydqRPcCgS6zcFvRZV4FcQ4huFw88OLU70VfQOTDtEAGpxnFECEEKsR=w509-h569-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3cFFbxDtCPUN-HlLfaW1ugiFkzmN-_s3bD48NtfLgBK0KO_dGxEx9jrt17bdCGfP_Q4hCrW4UnPMpHnZunLefZ0cA3yoOYQ5fh1OtsYDLb6UkAcHUJwaZfnArlxAfmHnJahpaWSfTxtpfosKD7f4e4g=w559-h500-no?authuser=0)
> As we can see from the figures, the **compulsory miss rate** of the **SPEC200** programs is <u>very small</u>, as it is for many long-running programs.

- **Question:** Having identified the three C's, what can a computer designer do about them?
- **Note 1:** Conceptually, conflicts are the <u>easiest</u>.
    - Fully associative placement avoids all conflict misses.
    - Full associativity is `expensive` in `hardware`, however, and may slow the `processor clock rate`, leading to **`lower overall performance`**.
- **Note 2:** There is little to be done about capacity except to enlarge the cache.
   - If the upper-level memory is **`much smaller`** than **`what is needed`** for a program.
   - And a **`significant percentage of time`** is spent moving data between two levels in the hierarchy.\
   &nbsp;
   - The memory hierarchy is said to be ***thrash***.\
   &nbsp;
   - Because so many replacements are required, thrashing means the computer runs close to the speed of the lower-level memory, or maybe even slower because of the miss overhead.
***
	Final notes
- The three C's give insights into the cause of misses, but this simple model has its ***limits***:
   1. It gives you `insight` into <u>average behavior</u> but may not explain an <u>individual miss</u>.
   - For example, `changing` **cache size** `changes` **conflict misses** as well as **capacity misses**, since a larger cache spreads out references to more blocks.
   - Thus, a miss might move from a capacity miss to a conflict miss as cache size changes.\
   &nbsp;
   2. Note that the three C's also ignore **replacement policy**.
   - Since it is difficult to model.
   - Since, in general, it is less significant.
   - In specific circumstances the replacement policy can actually lead to **`anomalous behavior`**, such as <u>poorer miss rates</u> for <u>larger associativity</u>, which contradicts the three C's model.

> Alas, many of the techniques that reduce miss rates also increase **hit time** or **miss penalty**.
> - The desirability of reducing miss rates using the three optimizations must be balanced against the goal of making the whole system fast.

## First Optimization: Larger Block Size to Reduce Miss Rate
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3c6REm5gJQonXxzs6qgAmJhXhtFNRmSryX2bEmzUFQeHoF6VywjFiiwHJcVtJy52_ZMtPeJ5hJ-ebIAArmHMEQqQebcWiC-tyHLxJ2ZX638vfWjW468vYggN9284uUBLBiBik1itsQqI_3Kr8fZmjUH=w856-h545-no?authuser=0)

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dRi9XX-dok287HMhjSWLnvYnJNYa0qKM-l5f9dl0daB_jlmjv9NQlSPObRoH-8zIDu4eXUpMm047MD8XF1AGs5bndMxRgUe7tTZla03vyemqfEFry7fFLGmPdGdYyEPdX3lKm3_t_RDXoiLACyoiOw=w853-h462-no?authuser=0)


> **Figure B.10** shows the trade-off of block size versus miss rate for:
>    - A set of programs.
>    - Cache sizes.

> **Figure B.11** shows the actual miss rates plotted in **Figure B.10**.
- **Advantage:** 
  - Larger block sizes will also reduce **compulsory misses**.
   - This reduction occurs because the principle of locality has two components:
      - Temporal locality.
      - Spatial locality.
      - Larger blocks take advantage of spatial locality.
- **Disadvantage:** 
   - Larger blocks increase the miss penalty.
   - Since they reduce the number of blocks in the cache, larger blocks may increase **conflict misses** and even **capacity misses** if the cache is small.
> Clearly, there is little reason to increase the block size to such a size that it ***increases*** the miss rate.

> There is also no benefit to reducing miss rate if it increases the average memory access time.
> - The increase in miss penalty may outweigh the decrease in miss rate.

### Example
- Assume the memory system takes 80 clock cycles of overhead.
- And then delivers 16 bytes every 2 clock cycles.\
&nbsp;
- Thus, it can supply:
   - 16 bytes in **82 clock cycles**.
   - 32 bytes in **84 clock cycles**.
   - And so on.

> Which block size has the smallest average memory access time for each cache size in **Figure B.11**?
***
	Answer
- Average memory access time is:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3f4EJc2h3gLkjeOa7E1Rk5QM8vC-g8jxyr3w_XvvaiqwiwGrVQWXTL_Hpyze4CsZoUM_Rk4YOyLePoO2wEtYphPEh3D8vDT8H3bkIVkesWNsk2NexrExkoIUFkdaEUx28pH2kiz90ShiXf_GaKIwBy3=w916-h61-no?authuser=0)
- If we assume the hit time is **1 clock cycle** independent of block size, then the access time for a **16-byte block** in a **4KB cache** is:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fLav5ou1ctL-4T7bLM8nDob9kQ_mRSmxV0y886pVWGHXMuvTHnBl4609UjnS4MIgVfGyHokPSN0iPOW-ab7m8Bfp2aLImqIHQweODS7HB4ohnkMptvIMzHtmob5O_mFvn96j24O3uH8TVW57joPaue=w791-h53-no?authuser=0)
- And for a **256-byte block** in a **256KB cache** the average memory access time:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dm3HR7SMnVpOR_k8vajCrAHNvCGVtTz7v3q3DVN6HUGFv804HtiwgO0re-_0petbNM0WL0sxpnOM3jxFGGv2-bAcHGh6u3dOLhf7lC7DnilC0XYw1YT1uLFW86gfnynJZiaqPOTSbwayDONw4hWGgt=w795-h72-no?authuser=0)

> **Figure B.12** shows the average memory access time for all block and cache sizes between those two extremes. 
> - The **`boldfaced entries`** show the **`fastest block size`** for a **`given cache size`**:
>     - 32 bytes for 4KB.
>     - 64 bytes for the larger caches.

> These sizes are, in fact, popular block sizes for processor cache today.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dT4Puk3ZztQppLl7YnJc2Ke4t2Nsf-PVrN7aRHLo22zSn7gSvWTLKYkFs0u0T3c5Zt0tB3xZWnRciJC0vA7e7WNxoemZKnVt0wQnvehPndfAURAsi8lJAWa5DWoS--IuapG3C4XmTj7242gpSweaIh=w875-h390-no?authuser=0)

> As in all of these techniques, the cache designer is trying to minimize both the miss rate and the miss penalty.
- The selection of block size depends on both the:
   - **Latency**.
   - **Bandwidth**.\
   of the lower-level memory.
> **`High latency`** and **`high bandwidth`** encourage large block size since the cache gets many more bytes per miss for a small increase in miss penalty.

> Conversely, **`low latency`** and **`low bandwidth`** encourage smaller block sizes since there is little time saved from a larger block.

## Fourth Optimization: Multilevel Caches to Reduce Miss Penalty
> Reducing cache misses has been the traditional focus of cache research, but the cache performance formula assures us that:
>    - <u>Improvements</u> in **`miss penalty`** can be just as beneficial as <u>improvements</u> in **`miss rate`**.

> Moreover, **Figure 2.2** on page **74** shows that technology trends have improved the speed of processors faster than DRAMs, making the `relative cost` of `miss penalties` ***increase over time***.

> This performance gap between performance and memory leads the architect to **this question**:
>    - Should I make the cache faster to keep pace with the speed of processors?
>    - Or make the cache larger to overcome the widening gap between the processor and main memory?

> **One answer** is, do both.
> - Adding another level of cache between the original cache and memory simplifies the decision.
> - The `first-level cache` --> 
>    - Can be small enough to match the clock cycle time of the fast processor.
> - The `second-level cache` -->
>    - Can be large enough to capture many accesses that would go to main memory, thereby lessening the ***effective miss penalty***.

- Although the concept of adding another level in the hierarchy is straightforward, it complicated **`performance analysis`**.
  - Definitions for a second level of cache are not always straightforward.
***
> Let's start with the definition of ***average memory access time*** for a `two-level cache`.
- Using the subscripts **L1** and **L2** to refer, respectively, to a **first-level** and a **second-level** cache, the original formula is:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fhSYOXKuAQf7cxDfjt17Ci3VzSOqhVB6SQWfp4kKTP4tYvFwjWQSWxTuTwIX9vwVS-RqLRRcCEw4QYQZ00JFUxgMyYhtwilEQprTy7HnbtOMY0sqoJQ4hRMUoOkjP8neQJW866MZ4gunGrcE6IC_4n=w768-h46-no?authuser=0)\
and\
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3crwBwM6haIcJicrmLCrSEE8M5OflOwaUQOftS_vIYgJndlbGxC-qFShstLgRAL_rflPKSHhimaYp4TKBXX3EP9kPZEDALduQIenKNfICSu9NMNqgp6OtIGADNboRaK-49CFrvOKy0kgW1c08dr1nmm=w734-h41-no?authuser=0)\
so\
![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3dGBIHm5fUbTSoqLVfwdvDQvPGwBIbvnWNqotq8Uq0xf9CpM7hU0ujOQLqKWEvaDfL6QGm2dTr8mW-hK33NXY0OFjWZS3SILLvcuCJ6_DaWDGDvYkkdhv-Q5Ps1iun_NyoIdzEqN0VsYFUq2nahnUHz=w704-h80-no?authuser=0)
- In this formula, the second-level miss rate is measured on the leftovers from the first-level cache.
> To avoid ***ambiguity***, these terms are adopted here for a two-level cache system:
- ***Local miss rate:*** 
   - This rate is simply the number of misses in a cache divided by the total number of memory accesses to this cache.
   - As you would expect, 
      - For the first-level cache it is equal to Miss rate_L1.
      - For the second-level cache it is Miss rate_L2.
- ***Global miss rate:***
   - The number of misses in the cache divided by the total number of memory accesses generated by the processor.
   - Using the terms above, 
       - The global miss rate for the `first-level cache` --> Miss rate_L1.
       - The global miss rate for the `second-level cache` --> Miss rate_L1 x Miss rate_L2.

> The local miss rate is **large** for **second-level** caches because the first-level cache skims the cream of the memory accesses.
- This is why the **global miss rate** is the more useful measure:
    - It indicates what fraction of the memory accesses that ***leave the processor*** go ***all the way to the memory***.

> Here is a place where the misses per instruction metric shines.
- Instead of confusion about local or global miss rates, we just expand **`memory stalls per instruction`** to add the impact of a **`second-level cache`**.

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fhwnfPMvHeUAaXKmdRI350tXnltecC0SuJn6hi9LzTGzdDyScjDv8y2OpHh1YbfYQ0TVpzwhM-RBcWEJoF0CO4vgBLX1rCL7Z5Vkjm14LtOjhDVCxbs1Jijk-e-z0tYvfssadoYIMJTIAqbHIQQXiW=w1006-h98-no?authuser=0)

### Example
- Suppose that in 1000 memory references there are:
   - 40 misses in the first level.
   - 20 misses in the second cache.
> What are the various miss rates?
- Assume:
   - The miss penalty from the L2 cache to memory is **200 clock cycles**,
   - The hit time of the L2 cache is **10 clock cycles**.
   - The hit time of L1 is **1 clock cycle**.
   - There are **1.5 memory references per instruction**.
> What is the average memory access time and average stall cycles per instruction>
> - Ignore the impact of writes.
***
- The miss rate (either local or global) for the `first-level cache` is **40/1000** or **4%**.
- The local miss rate for the `second-level cache` is **20/40** or **50%**.
- The global miss rate for the `second-level cache` is **20/1000** or **2%**.\
&nbsp;
1. **Average memory access time:**

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fEUGkZcwmRtcAfbUAREo-xkXhwA-0G8L9X_qdQkLeFXHNnrjpQXY30WYHzhdesptB52x6RZ66P3kQZ7nG-EDc5UtfpQx9w4QMGdYQtixCYNUnxz7ZyH19qsE7_qtqwI247Fl_Xx3FDTOedoDYgUN1H=w926-h77-no?authuser=0)
- To see how many misses we get per instruction, 
    - We divide **1000 memory references** by **1.5 memory references** per instruction, which yields 667 instructions.
    - Thus, we need to multiply the misses by **1.5** to get the number of **misses per 1000 instructions**.
    - We have 40 x 1.5 or 60L1 misses per 1000 instructions.
    - And 20 x 1.5 or 30L2 misses per 1000 instructions.

> For average memory stalls per instruction, assuming the misses are distributed uniformly between instructions and data:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3fBM-P5C5QjWn6t0IgploAUZOb8Dwl-6trOeXZ6TYMbJZ3AmMCJeifWSa7SB0K82odG3Nqfw7sX3HdRLLLm-zdyw50RMWL9pjZ-fE_l-ui9yYWaIElyaKFa2yT7jPpYfZgf2B05e1wPbfFDdbO4TFJQ=w946-h132-no?authuser=0)
