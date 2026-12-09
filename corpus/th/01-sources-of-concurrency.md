# Sources of concurrency

Handout: Concurrency. Part: Linux kernel space concurrency.
Slide text only; open the images in img/ when a slide is a figure.

## Motivation

Understanding kernel concurrency is crucial for **modules to work correctly in multithreaded scenarios**.

However, the kernel is not your average user-space multithreaded program:
- It includes interrupt handling, spinning waits, reentrancy.
- Deadlocks can bring to system freeze or crashes
- Must be performant as otherwise the whole system will suffer;

More in detail, the sources of concurrency are the following:

- Interrupts
- Multiple processors
- Kernel preemption

> [!important]
> **Kernel preemption** is a bit tricky, let us see what it is.

## No Kernel Preemption

![](img/handout.th-20231013_0.excalidraw.png)

> [!important]
> Only when the kernel has finished working for A the kernel can return to user space process B.

## Kernel Preemption

![](img/handout.th-20231013.excalidraw.png)

> [!important]
> Upon returning from I0, rather than continuing Process A kernel activities, the kernel preempts it and switches to Process B.

## Linux Preemption points

From 2.6, Linux kernel became **optionally** preemptive. The **preemption points** are:

- At the **end of interrupt/exception handling**, when `TIF_NEED_RESCHED` flag in the thread descriptor has been set (*forced process switch*)
- If a **task in the kernel explicitly blocks** and calls `schedule()` (*planned process switch*). It is however always assumed that the code that explicitly calls `schedule()` knows it is safe to reschedule.

## When preemption is unsafe > Atomic context

> [!important]
> **Atomic context** refers to the places in the Linux source code where, while it could be possible to admit a preemption it is not safe to do so.

Typical atomic contexts are when
- the kernel is within an interrupt handler
- the kernel is holding a spinning lock
- the kernel is modifying the per-cpu structures
- the kernel state cannot restored completely with a context switch (e.g., *floating point registers*)

```c
struct this_needs_locking tux[NR_CPUS];  // ①
tux[smp_processor_id()] = some_value;    // ②
/* task is preempted here...                ③ */
something = tux[smp_processor_id()];     // ④
```
when a preempted task is finally rescheduled (after ③), the previous value of `smp_processor_id()` (at ②) may not equal the one at ④. You must protect these situations by disabling preemption around them.

> [!important]
> I know what your are thinking...

```c
p = smp_processor_id();                  // ① (CPU0)
tux[p] = some_value;                     // ② (CPU0)
/* task is preempted here...                ③ */
something = tux[p]                       // ④ (CPU1)
```
> [!important]
> In principle, CPU-specific variables **should not need** any kind of lock.

## When preemption is unsafe > Ensuring atomic context

![](img/handout.th-20231013_1.excalidraw.png)

> [!important]
> `thread_info->preempt_count` is used to prevent preemption of A

![](img/handout.th-20241005.excalidraw.png)

> [!important]
> To enable atomic context (i.e., disable preemption). You use `preempt_disable()` macro. To re-enable it, you use the  `preempt_enable()` macro.

## Real-time preemption (PREEMPT_RT)

- **Goal:** reduce scheduling latency and jitter, so high-priority tasks can respond predictably to events.
- **Typical uses:** industrial control, robotics, low-latency audio, and telecommunications.
- **Choose it when:** measured latency under load exceeds the application's timing budget and Linux's drivers and software ecosystem are needed.
- **Trade-off:** more scheduling and locking overhead, potentially lower throughput, and additional system tuning. Meeting deadlines still requires validating the whole system.
- **Enable it:** install a distribution's RT kernel, or build with `CONFIG_PREEMPT_RT=y`, then reboot into that kernel.

![](img/handout.th-20231013_2.excalidraw.png)

> [!important]
> In a kernel with PREEMPT_RT enabled, **critical sections** (spinlock) become preemptible.

![](img/handout.th-20231013_3.excalidraw.png)

> [!important]
> In a kernel with PREEMPT_RT enabled, **interrupts** become preemptible threads.
