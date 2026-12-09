# Sources of concurrency

Deck: Concurrency (`slides.th.pdf`), pages 1-15. Part: Linux kernel space concurrency.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: Concurrency

![page 1](pages/p001.jpg)

````text
                                        AO$
                                        SLIDES·001

                          ADVANCED OPERATING SYSTEMS

                          Concurrency
                                  Vittorio Zaccaria
              Systems Architecture Group | DEIB | Politecnico di Milano
````

## p. 2: Linux kernel space concurrency

![page 2](pages/p002.jpg)

````text
              Linux kernel space concurrency
````

## p. 3: Sources of concurrency

![page 3](pages/p003.jpg)

````text
LINUX KERNEL SPACE CONCURRENCY

                                 Sources of concurrency
````

## p. 4: Motivation

![page 4](pages/p004.jpg)

````text
LINUX KERNEL SPACE CONCURRENCY > SOURCES OF CONCURRENCY

Motivation
Understanding kernel concurrency is crucial for modules to work correctly in multithreaded scenarios.
However, the kernel is not your average user-space multithreaded program:
• It includes interrupt handling, spinning waits, reentrancy.
• Deadlocks can bring to system freeze or crashes
• Must be performant as otherwise the whole system will suffer;
More in detail, the sources of concurrency are the following:
• Interrupts
• Multiple processors
• Kernel preemption

   I MP OR TA NT — Kernel preemption is a bit tricky, let us see what it is.
````

## p. 5: No Kernel Preemption

![page 5](pages/p005.jpg)

````text
LINUX KERNEL SPACE CONCURRENCY > SOURCES OF CONCURRENCY

No Kernel Preemption

   I MP OR TA NT — Only when the kernel has finished working for A the kernel can return to user space process B.
````

## p. 6: Kernel Preemption

![page 6](pages/p006.jpg)

````text
LINUX KERNEL SPACE CONCURRENCY > SOURCES OF CONCURRENCY

Kernel Preemption

   I MP OR TA NT — Upon returning from I0, rather than continuing Process A kernel activities, the kernel preempts it and switches to
   Process B.
````

## p. 7: Linux Preemption points

![page 7](pages/p007.jpg)

````text
LINUX KERNEL SPACE CONCURRENCY > SOURCES OF CONCURRENCY

Linux Preemption points
From 2.6, Linux kernel became optionally preemptive. The preemption points are:
• At the end of interrupt/exception handling, when TIF_NEED_RESCHED flag in the thread descriptor has been set
  (forced process switch)
• If a task in the kernel explicitly blocks and calls schedule() (planned process switch). It is however always
  assumed that the code that explicitly calls schedule() knows it is safe to reschedule.
````

## p. 8: Atomic context

![page 8](pages/p008.jpg)

````text
LINUX KERNEL SPACE CONCURRENCY > SOURCES OF CONCURRENCY > WHEN PREEMPTION IS UNSAFE

Atomic context
   I MP OR TA NT — Atomic context refers to the places in the Linux source code where, while it could be possible to admit a
   preemption it is not safe to do so.

Typical atomic contexts are when
• the kernel is within an interrupt handler
• the kernel is holding a spinning lock
• the kernel is modifying the per-cpu structures
• the kernel state cannot restored completely with a context switch (e.g., floating point registers)
````

## p. 9: Atomic context

![page 9](pages/p009.jpg)

````text
LINUX KERNEL SPACE CONCURRENCY > SOURCES OF CONCURRENCY > WHEN PREEMPTION IS UNSAFE

Atomic context
   struct this_needs_locking tux[NR_CPUS];                           // ①
   tux[smp_processor_id()] = some_value;                             // ②
   /* task is preempted here...                                         ③ */
   something = tux[smp_processor_id()];                              // ④

when a preempted task is finally rescheduled (after ③), the previous value of smp_processor_id() (at ②) may not
equal the one at ④. You must protect these situations by disabling preemption around them.

   I MP OR TA NT — I know what your are thinking…
````

## p. 10: Atomic context

![page 10](pages/p010.jpg)

````text
LINUX KERNEL SPACE CONCURRENCY > SOURCES OF CONCURRENCY > WHEN PREEMPTION IS UNSAFE

Atomic context
   p = smp_processor_id();                                           // ① (CPU0)
   tux[p] = some_value;                                              // ② (CPU0)
   /* task is preempted here...                                         ③ */
   something = tux[p]                                                // ④ (CPU1)

   I MP OR TA NT — In principle, CPU-specific variables should not need any kind of lock.
````

## p. 11: Ensuring atomic context

![page 11](pages/p011.jpg)

````text
LINUX KERNEL SPACE CONCURRENCY > SOURCES OF CONCURRENCY > WHEN PREEMPTION IS UNSAFE

Ensuring atomic context

   I MP OR TA NT —      thread_info->preempt_count is used to prevent preemption of A
````

## p. 12: Ensuring atomic context

![page 12](pages/p012.jpg)

````text
LINUX KERNEL SPACE CONCURRENCY > SOURCES OF CONCURRENCY > WHEN PREEMPTION IS UNSAFE

Ensuring atomic context

   I MP OR TA NT — To enable atomic context (i.e., disable preemption). You use                 preempt_disable() macro. To re-enable it, you
   use the preempt_enable() macro.
````

## p. 13: Real-time preemption (PREEMPT_RT)

![page 13](pages/p013.jpg)

````text
LINUX KERNEL SPACE CONCURRENCY > SOURCES OF CONCURRENCY

Real-time preemption (PREEMPT_RT)
• Goal: reduce scheduling latency and jitter, so high-priority tasks can respond predictably to events.
• Typical uses: industrial control, robotics, low-latency audio, and telecommunications.
• Choose it when: measured latency under load exceeds the application’s timing budget and Linux’s drivers and
  software ecosystem are needed.
• Trade-off: more scheduling and locking overhead, potentially lower throughput, and additional system tuning.
  Meeting deadlines still requires validating the whole system.
• Enable it: install a distribution’s RT kernel, or build with CONFIG_PREEMPT_RT=y , then reboot into that kernel.
````

## p. 14: Real-time preemption (PREEMPT_RT)

![page 14](pages/p014.jpg)

````text
LINUX KERNEL SPACE CONCURRENCY > SOURCES OF CONCURRENCY

Real-time preemption (PREEMPT_RT)

   I MP OR TA NT — In a kernel with PREEMPT_RT enabled, critical sections (spinlock) become preemptible.
````

## p. 15: Real-time preemption (PREEMPT_RT)

![page 15](pages/p015.jpg)

````text
LINUX KERNEL SPACE CONCURRENCY > SOURCES OF CONCURRENCY

Real-time preemption (PREEMPT_RT)

   I MP OR TA NT — In a kernel with PREEMPT_RT enabled, interrupts become preemptible threads.
````
