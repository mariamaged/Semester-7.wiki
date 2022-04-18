# SEDA Paper
> **Staged event-driven architecture (SEDA)** --> Highly concurrent Internet Services.
> - It is intended to:
>   - Support massive concurrency demands.
>   - Simplify the construction of well-conditioned services.
>  - SEDA combines aspects of **threads** and **event-based programming models** to manage the:
>    - Concurrency.
>    - I/O.
>    - Scheduling.
>    - Resource management.\
>    needs of Internet Services.\
>    &nbsp;
> - In SEDA, **`applications`**:
>   - Consist of a `network` of `event-driven stages` connected by `explicit queues`.
>   - Each stage represents a **robust building block** that may be **individually** conditioned to load by `thresholding` or `filtering` its event queue.
>   - In addition, making event queues explicit allows applications to make informed scheduling and resource-management decisions, 
>     - Such as reordering, filtering, or aggregation of requests.
> &nbsp;
> - This architecture allows **`services`** to be:
>   - Well-conditioned to load.
>   - Preventing `resources` from being `overcommitted` when **<u>demand exceeds service capacity<u>**.
>   - By making use of a set of `dynamic resource controllers/throttling`.
>   - To keep stages within their operating regime despite large fluctuations in load.

## 1 Introduction
- **Problem**: The internet presents a computer system problem of **`unprecedented scale`**:
	- That of supporting millions of users demanding access to services that must be:
		- Responsive.
		- Robust.
		- Always available.
	- The number of `concurrent sessions` and `hits per day to Internet sites` translates into an even **higher**:
		- Number of I/O.
		- Number of network.\
		requests, placing enormous demands on underlying resources.
- **3 trends magnifying problem:**
	1. Complexity.
		- With `static content` replaced by `dynamic content` that involves **`extensive computation`** and **`extensive I/O`**.
	2. Service logic changing rapidly.
		- Increases the complexity of engineering and deployment.
	3. Hosting on general-purpose facilities,
		- Rather than on platforms that are `carefully engineered` for a particular service.
***
	Replication & Load Management
> Key aspect of service scalability.
- Given a **<u>service instance</u>** that **<u>can sustain a certain level of performance</u>**:
	- It must be replicated to sustain a many-fold increase in load.
- **Problem:** Because the `peak load` may be `orders of magnitude greater` than the `average`, 
	- It is `not practical` to replicate most services to handle the maximum potential demand.
***
	Operating systems & Load Management
- Commodity operating systems focus on providing **maximal transparency** by:
	-  Giving each `process` the `abstraction` of a `virtual machine`.
	- With its own CPU, memory, disk, and network.
- This goal is **somewhat at odds** with the needs of Internet services, which demand:
	- Massive concurrency.
	- Extensive control over resource usage.
- Processes and threads are well-supported models of **concurrent programming**, but often entail **`high overhead`** in terms of:
	- Context-switch time.
	- Memory footprint.\
	which limits concurrency.
> `Summary:` Transparent resource virtualization prevents applications from making informed decisions, which are vital to managing excessive load.

## 2 Background and Related Work
- A service is **well-conditioned** if:
	- It behaves like a simple pipeline.
	- Where the `depth` of the pipeline is determined by the **`path`** through the **`network`** and the **`processing stages`** within the service itself.
1. **Throughput wise:** As the offered load increases, the **`delivered throughput increases proportionally`**.
	- Until the pipeline is full.
	- The throughput saturates.
	- `Additional load should not degrade throughput`.

>![](https://lh3.googleusercontent.com/pw/AM-JKLUW4lRaHPUMJhXyGtTQ5gV7GnLr9brOBhUjhpMk8a6ZwQ84C5kdJjETRN01JxC0YSQYDvzqjd6KxWUcE_vJztgHybT6uX2Si4PJqP1dYM_QLpd9xjSTJZpiLpDRRgBQJ_WSnRwKdwh_KmvLN8jk8MG5=w1162-h356-no?authuser=0)
- **Response time wise:** Similarly, the response time exhibited by the service is **`roughly constant at light load`**, because it is dominated by the depth of the pipeline.
	- As load approaches saturation, the queuing delay dominates.
	- In the closed-loop scenario typical of many services, where each client waits for a response before delivering the next request, response time should increase linearly with the number of clients.

>![](https://lh3.googleusercontent.com/pw/AM-JKLVUN56AduKi9E6-NUTXuLjWA9bF8vN_B0X_VNeJ9T5TyIrjJOZm5_TVz2EoBwZW46qK1yS3HYgQdiGkVNAkcIs5axQbNuP9SUtwMVtcvY3LU_z9kUxfbsh-9mLifG0EM48TAeEBm7nBF8ntsrQR4sUS=w955-h317-no?authuser=0)

> **The key property: graceful degradation**.
> - As offered load exceeds capacity, the service (1) `maintains high throughput` with a (2) `linear response time penalty` that impacts all clients equally, or at least predictably according to some service-specific policy.
> > Note that this is **not** the **typical Web experience**.
> - Rather, as load increases, (1) `throughput decreases` and (2) `response time increases dramatically`,
> - Creating the impression that the service has crashed.  

### 2.1 Thread-based concurrency
> The most commonly used design for server applications is the **thread-per-request model**, as embodied in:
> - RPC packages.
> - Java Remote Method Invocation.
> - DCOM.

![](https://lh3.googleusercontent.com/pw/AM-JKLXQ5RF5rbQxOvfQOA05qdkNN-UEvFB-jNHidmuaI5lxnMAFuMpR8w8sHJM0abS4lJ06KWjd-3bfflQuTnkp85yXVt5GaGyZWZuZQrZv0yUvR_iwmczITBAp-4EdZBDrTBlJlLWc4RBNZhrAUpIhaMpG=w1005-h688-no?authuser=0)
- **Procedure:** 
	- Each accepted request consumes a thread to process it, with ***synchronization operations*** protecting ***shared resources***.
	- The operating system **overlaps computation** and **I/O** by **`transparently switching among threads`**.
- **Advantages:**
	- Relatively easy to program.
- **Disadvantages:** overheads associated with
	- Cache.
	- TLB misses.
	- Scheduling.
	- Lock contention.\
	can lead to serious performance degradation when the number of threads is large.

>![](https://lh3.googleusercontent.com/pw/AM-JKLUosjPBbV7XMSMJvWppS8DOAay7CirGMJQ2aLqPsAEWIXBVodGeYyy9jr3AaOaq4t6WxXi8bKM5y33O7UBM1pXlNleI6DVIWmgNDcVy5O8IUXllVrKnXtNwzj4x5Aty0_oETbfo6zy_6puFNeY04TcZ=w918-h380-no?authuser=0)


> Example: performance of a simple threaded server as the number of threads increases.

<img src="https://lh3.googleusercontent.com/pw/AM-JKLW1RhRcrHKy7DcU5RaYHNN4fdx_HKjhvna6gREI9QLfPA17CSrvhkxd7VXDRm0SLdVEPUHO6HYJdTPWX4z6v9qRcJxDAOvMrJUv_OGwz0yd2_tgZWbAyC1L80bXRk9hAxLp4VtWP8yw1gPtkYBpJsD6=w672-h765-no?authuser=0" width="300" height="300">

> Threads and processes are primarily designed to support **multiprogramming**, and existing OSs strive to **<u>virtualize hardware components in a way that is transparent to applications</u>**.
> - Virtualization fundamentally hides the fact that resources are actually `limited` and `shared`.
> -  Applications are rarely given the opportunity to participate in:
>    - System-wide resource management decisions.
>    - Given indication of resource availability in order to adapt their behavior to changing conditions.
- **Potential solution attempts:**
	- Scheduler activations.
	- Application-specific handlers.
	- Operating systems such as **`SPIN`**, **`Exokernel`**, and **`Nemesis`** are all attempts to augment limited operating system interfaces by giving applications the ability to specialize the policy decisions made by the kernel.

## 2.2 Bounded Thread Pools
- **Goal:** to avoid the overuse of threads.
- **Tool:** A number of systems adopt a coarse form of load conditioning that serves to **`bound`** the **`size`** of the **`thread pool`** associated with a service.
- **Method:** When the number of requests in the server `exceeds some fixed limit`, <u>additional connections</u> are <u>not accepted</u>.
- **Used by:** 
	- Web servers such as:
		- Apache.
		- IIS.
		- Netscape Enterprise Server.
	- Application servers such as:
		- BEA Weblogic.
		- IBM WebShare.
- **Advantage:** By limiting the number of concurrent threads, 
	- The server can avoid `throughput degradation` .
	- The overall performance is more robust than the `unconstrained thread-per-task model`.
- **Disadvantages:** This approach can introduce a great deal of ***unfairness*** to clients.
	- When all server threads are **`busy`** or **`blocked`**, client requests queue up in the network for servicing.
	- This can cause clients to experience ***arbitrarily long waiting times***.