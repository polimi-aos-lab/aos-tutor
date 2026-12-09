# Resource management

Deck: OS introduction (`slides.intro.pdf`), pages 9-18. Part: Definition, goals and techniques of an OS.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 9: Resource management

![page 9](pages/p009.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES

                                                     Resource management
````

## p. 10: Increase CPU Utilization

![page 10](pages/p010.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > RESOURCE MANAGEMENT > MULTIPLEXING THE CPU

Increase CPU Utilization

                     Figure 5: When an application is blocked for input, another one can run. CPU multiplexing allows for efficient CPU usage
````

## p. 11: Reducing latency

![page 11](pages/p011.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > RESOURCE MANAGEMENT > MULTIPLEXING THE CPU

Reducing latency

                                             Figure 6: Multiplexing the CPU with timesharing can help improve latency
````

## p. 12: Process State

![page 12](pages/p012.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > RESOURCE MANAGEMENT > PROCESS

Process State
• The state characterises the actual condition of a
  process
• A condition dictates: What the process can/can’t do,
  what resources is using, how to exit from that condition
• Shown here the possible states of a Linux process

                                                                                                            Figure 7: Linux process states
````

## p. 13: Process Control Block

![page 13](pages/p013.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > RESOURCE MANAGEMENT > PROCESS

Process Control Block
Contains other data about the process
• Process identifier (PID) : pid_t pid
• Process context (architectural state) : struct thread_info thread_info;
• Virtual memory mappings : struct mm_struct *mm;
• Open files (including memory mapped files): struct files_struct *files;
• Credentials (user/group ID): const struct cred __rcu                               *cred;

• Signal handling info,
• Controlling terminal
• Priority, accounting statistics, etc..
````

## p. 14: Context switch

![page 14](pages/p014.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > RESOURCE MANAGEMENT > PROCESS

Context switch

                                                 Figure 8: Exceptions and interrupts are used to preempt processes

In preemptive operating systems, process switching is done after the kernel has retaken control through either:
• Interrupts (not only timers but also disk request completed, or packet arrived through network)
• Exceptions/System call, page fault, illegal instruction, etc.
The context of a process is then saved into PCB and the PCB of the next is written in the machine state. This is
called context switch.
````

## p. 15: General criteria adopted by the OS

![page 15](pages/p015.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > RESOURCE MANAGEMENT > SCHEDULING

General criteria adopted by the OS
Deciding which process to run next, policy should balance
• Fairness – don't starve processes
• Throughput – want good overall performance
• Efficiency – minimize overhead of scheduler itself
• Priority – reflect relative importance of processes
• Deadlines – must do 𝑋 (play audio) by certain time
No universal policy
• Conflicting goals (e.g., deadlines vs. fairness)
• Solution depends on the problem domain (General purpose OSes vs RTOSes)
````

## p. 16: GPOSes

![page 16](pages/p016.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > RESOURCE MANAGEMENT > SCHEDULING

GPOSes
GPOSes weigh more fairness and throughput (whose definition is application dependent)
                                                                                   OVERALL FEATURES OF GPOSES

                                                                                   • Generally have a notion of CPU timeslice 𝜏 and
                                                                                     preemption.
                                                                                   • Leave lower priority tasks to consume their share 𝜏
                                                                                   • Organized in the best effort way (no guarantee but do
                                                                                     its best)

Figure 9: GPOSes leave lower tasks consume their share. Here T2, even if it is a
         lower priority process, is let finish even if T1 and T3 wakeup.
````

## p. 17: RTOSes

![page 17](pages/p017.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > RESOURCE MANAGEMENT > SCHEDULING

RTOSes
Generally weigh more deadlines (and priority) and scheduler efficiency.
                                                                                   OVERALL FEATURES OF REAL-TIME OSES

                                                                                   • When a higher priority thread becomes available it is
                                                                                     immediately given control. Don’t wait for the current
                                                                                     thread to finish its share or processor usage.
                                                                                   • Assumption: higher priority thread don’t occupy the
                                                                                     CPU.
                                                                                   • If deadline is critical we say that the OS is Hard RT.

           Figure 10: RTOSes prefer to favor higher priority threads
````

## p. 18: The real world

![page 18](pages/p018.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > RESOURCE MANAGEMENT > SCHEDULING

The real world
What GPOSes use (slightly biased towards Linux) :-)

  N A ME                 TAR GET (GOAL )                                W HE RE I S IT USE D
  FIFO                   turnaround                                     Linux       SCHED_FIFO
  Round-robin            res. time                                      Linux       SCHED_RR
  CFS                    CPU fair share                                 Linux       SCHED_NORMAL          (2.2 < K)
  EEVDF                  Earliest eligible deadline                     Linux       SCHED_NORMAL          (option in K ≥ 6.6)
  EDF                    real-time                                      Linux       SCHED_DEADLINE
  MLFQ                   res. time                                      Solaris, Windows, macOS, BSD
````
