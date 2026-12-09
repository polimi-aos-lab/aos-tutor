# Introduction

Deck: Processes (`slides.proc.pdf`), pages 14-20. Part: Task scheduling in Linux.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 14: Task scheduling in Linux

![page 14](pages/p014.jpg)

````text
            Task scheduling in Linux
````

## p. 15: Introduction

![page 15](pages/p015.jpg)

````text
TASK SCHEDULING IN LINUX

                                        Introduction
````

## p. 16: Task switch

![page 16](pages/p016.jpg)

````text
TASK SCHEDULING IN LINUX > INTRODUCTION

Task switch
````

## p. 17: Scheduling Classes

![page 17](pages/p017.jpg)

````text
TASK SCHEDULING IN LINUX > INTRODUCTION

Scheduling Classes
• A scheduling class is an API (set of functions) that
  include policy-specific code, e.g., functions to:
  ‣ update current task time statistics ( task_tick )
  ‣ pick the next task from the queue
    ( pick_next_task )
  ‣ select the core on which the task must be enqueued
    ( select_task_rq )
  ‣ put the task on that queue ( enqueue_task ).
• Reuses generic scheduling code, reducing duplication
  and bugs.
• A class can implement several policies: FIFO/RR share
  the RT class; OTHER/BATCH/IDLE share the Fair class.
````

## p. 18: Fair scheduling policies

![page 18](pages/p018.jpg)

````text
TASK SCHEDULING IN LINUX > INTRODUCTION

Fair scheduling policies
All three policies belong to the Fair scheduling class.

  P O LICY                                      S CH ED UL E R T R EAT M E N T
    SCHED_OTHER          /    SCHED_NORMAL      CPU share weighted by nice; waking tasks may preempt according
                                                to fair-scheduler rules.
    SCHED_BATCH                                 CPU share still weighted by nice; less favorable wakeup
                                                treatment, avoiding immediate preemption of the current task on
                                                wakeup.
    SCHED_IDLE                                  Extremely low fixed weight, independent of nice; a very small
                                                CPU share under contention, not a requirement that all other
                                                tasks be blocked.

The per-CPU idle task ( swapper/N ) is separate: it runs when no other task can run.
````

## p. 19: Scheduling Classes (priority π)

![page 19](pages/p019.jpg)

````text
TASK SCHEDULING IN LINUX > INTRODUCTION

Scheduling Classes (priority 𝜋)
• FIFO/RR: rt_priority 1–99, higher first; 𝜋 = 99 − rt_priority.
• OTHER/BATCH: nice 𝜈 ∈ [−20, 19] static_prio = 120 + 𝜈. Lower nice → more weight.
• DEADLINE: deadline ordering. SCHED_IDLE: fixed, very low weight; nice ignored.

                                                                           ~ » ps ax --format comm,pid,pri_baz,nice,cls
                                                                           | more
                                                                           COMMAND             PID BAZ NI CLS
                                                                           systemd               1 120   0 TS
                                                                           kthreadd              2 120   0 TS
                                                                           rcu_gp                3 100 -20 TS
                                                                           rcu_par_gp            4 100 -20 TS
                                                                           kworker/0:0H-kb       6 100 -20 TS
                                                                           mm_percpu_wq          9 100 -20 TS
                                                                           ksoftirqd/0          10 120   0 TS
                                                                           rcu_sched            11 120   0 TS
                                                                           migration/0          12   0   - FF
````

## p. 20: Linux run queues

![page 20](pages/p020.jpg)

````text
TASK SCHEDULING IN LINUX > INTRODUCTION

Linux run queues
The central data structure of the core scheduler that is used to queue up processes to run is known as the runqueue.
THE RUN QUEUE DATASTRUCTURE

   struct rq {
     unsigned int nr_running;
   ...
     struct load_weight load;
     struct cfs_rq cfs;
     struct rt_rq rt;
     struct task_struct *curr, *idle;
     int cpu;
   }
````
