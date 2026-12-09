# Introduction

Deck: Processes (`slides.proc.pdf`), pages 1-8. Part: Tasks in Linux.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: Processes

![page 1](pages/p001.jpg)

````text
                                      AO$
                                      SLIDES·001

                        ADVANCED OPERATING SYSTEMS

                            Processes
                                Vittorio Zaccaria
            Systems Architecture Group | DEIB | Politecnico di Milano
````

## p. 2: Tasks in Linux

![page 2](pages/p002.jpg)

````text
                 Tasks in Linux
````

## p. 3: Introduction

![page 3](pages/p003.jpg)

````text
TASKS IN LINUX

                              Introduction
````

## p. 4: The task concept

![page 4](pages/p004.jpg)

````text
TASKS IN LINUX > INTRODUCTION

The task concept

                                     Figure 1: A task is the common factor between a unix process and a thread

   I MP OR TA NT — In Linux, a task is the common factor between a Unix process and a thread. Thread and process are just
   subcategories.
````

## p. 5: Internal structures

![page 5](pages/p005.jpg)

````text
TASKS IN LINUX > INTRODUCTION > TASK CONTROL BLOCK

Internal structures

                                               Figure 2: The task control block of Linux - pictorial representation
````

## p. 6: Memory map

![page 6](pages/p006.jpg)

````text
TASKS IN LINUX > INTRODUCTION > TASK CONTROL BLOCK

Memory map

                                             Figure 3: The memory management field of the Linux process control block
````

## p. 7: Task state

![page 7](pages/p007.jpg)

````text
TASKS IN LINUX > INTRODUCTION > TASK CONTROL BLOCK

Task state

                                                                  Figure 4: Linux process states
````

## p. 8: Data structures

![page 8](pages/p008.jpg)

````text
TASKS IN LINUX > INTRODUCTION > WAIT QUEUES

Data structures
   struct wait_queue_entry {
     unsigned int flags;
     void *private;
      wait_queue_func_t func;
     struct list_head entry;
   };

   struct wait_queue_head {
      spinlock_t lock;
     struct list_head head;
   };
   typedef struct wait_queue_head
   wait_queue_head_t;

   struct task_struct;

   I MP OR TA NT — In kernel code, you typically enter the wait state/queue with          wait_event and
     wait_event_interruptible calls, respectively.
````
