# Microprocessors - Instruction Level Parallelism
## Dynamic Scheduling: The Idea
> A major limitation of simple pipelining techniques is that they use **in-order instruction issue and execution**:
>    - Instructions are issued in `program order`.
>    - If an **`instruction`** is **`stalled`** in the **`pipeline`** no later instructions **`can proceed`**.
>> Thus, if there is a <u>dependence</u> between <u>two closely spaced instructions</u> in  the pipeline, this will lead to a hazard and a stall will result.
>- If instruction ***j*** depends on a long-running instruction ***i***, currently in execution in the pipeline, then all instructions after ***j*** must be stalled until ***i*** is finished and ***j*** can execute.
- For example, consider the following code:

![enter image description here](https://lh3.googleusercontent.com/pw/ACtC-3euvUzotkBOdh2R00-0_k1it3jRaT380xafLpETdtLfNnKCTlzDz53IBJqJhBkxtOL_jl3O_w4AXwQ7HX6oKsRsTRedY9vezo9HnDwtNFq8vUSlpCC7aQkhEFZlLXzOky8vqzu7Tfcd40WhMdbJcNut=w856-h118-no?authuser=0)
- The SUB.D instruction cannot execute because the dependence of ADD.D on DIV.D causes the pipeline to stall.
- Yet, SUB.D is **`not data dependent on anything`** in the pipeline.
> This hazard creates a <u>performance limitation</u> that can be eliminated by `not requiring instructions` to execute in `program order`. 
***
