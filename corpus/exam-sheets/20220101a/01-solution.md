# Solution

Deck: 20220101a (`20220101a.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20220101a

![page 1](pages/p001.jpg)

````text
                              Advanced Operating Systems - Part A, January 1st 2022

                                        Exercises and solutions
Exam finalization

Question 1.1
This is part A of the AOS’s exam and today you are finalising your entire grade. You must express now how you
have finalised part B. The answer is mandatory for the entire exam.

Exercise 2 — Open and closed questions (Points 15)

Question 2.1 (Points 5)
Describe the total store ordering (TSO) memory model and how it affects concurrent programming within the
Linux kernel.

Solution
      • In a multiprocessor, a memory model describes how the order of the operations on shared data done by
        one cpu is seen by another CPU.

      • In a TSO processor

          – The apparent ordering is impacted by the use CPU-local write queue to hide memory latency.
          – Stores are not seen immediately but, once seen, all cpus do agree on the (total) order in which they
            reached the shared memory

      • The effect is that loads might be reordered vs stores, e.g.:

  1    store 1, X
  2    load r1, Y
  3    store 1, Y
  4    load r2, X

       might behave like the following sequence

  1    load r1, Y
  2    load r2, X
  3    store 1, X
  4    store 1, Y

      • To force the code execution back into a sequentially consistent behavior, write memory fences (barrier)
        instructions must be used.

  1    store 1, X
  2    wmb
  3    load r1, Y
  4    store 1, Y
  5    wmb
  6    load r2, X

Question 2.2 (Points 5)
What is the purpose of the slab allocator in Linux? What is is overall structure?
````

## p. 2: Solution

![page 2](pages/p002.jpg)

````text
Solution
      • The slab allocator’s purpose is to efficiently allocate/deallocate kernel structures In fact, you can’t use a
        page for each structure because it would bring to considerable internal fragmentation.

      • An object cache is a set of slabs used to store objects of a specific type t.

      • The slab is an intermediary structure which consists of one or more contiguous page frames that contain
        both allocated and free objects of t.

      • When the kernel needs to allocate a new object of type t it looks in the object cache for structures of type
        t, and first tries to find a partially full slab.

      • To allocate objects from a object cache you use:

  1    void * kmem_cache_alloc(kmem_cache_t *cachep, int flags)

       Among the caches available we can find:

          – task_struct_cachep for task_structs
          – malloc_sizes an array of generic caches used by kmalloc itself

Question 2.3 (Points 5)
Describe the principles and tools behind deferring interrupt’s work in Linux.

Solution
The idea of deferring work is to:

      • Move the non-critical management of interrupts to a later time

      • Benefit from aggregation (many small operations merged into a single one)

To exploit deferred work, every interrupt management routine is divided in two levels:

      • Top half: executes a minimal amount of work which is mandatory to later finalize the whole interrupt man-
        agement.

      • Bottom half: Finalizes the work by taking deferred functions (SoftIRQs) from the queue and executing
        them. Invoked in particular reconciliation points in time.

          – On return from hard IRQs
          – Within the ksoftirqd/cpu kernel threads

      • A subset of SoftIRQs can be used through the tasklets interface:

          – no more than 1 instance of the same tasklet can run over all the CPUs (no problem with reentrancy).
          – take care of locking data if they are accessing data shared with other processors
          – disable interrupts if they share data with an interrupt handler.
          – cannot sleep

      • If deferred work must block, then use a worker kernel thread, i.e., a work queue.
````

## p. 3: Exercise 3 — Scheduling (Points 7)

![page 3](pages/p003.jpg)

````text
Exercise 3 — Scheduling (Points 7)

Question 3.1 (Points 7)
Given the following task set, you are asked to draw the Gantt diagram of the schedule obtained by applying the
Round Robin (RR) with quantum t = 2 and to fill in the data in the following table.

                                                         Task            Arrival time                  Completion time
                                                            0                       2                                7
                                                            1                       6                                1
                                                            2                       0                                3
                                                            3                       3                                3
       3 ) Round
Then, compute  theRobin (RR)
                   average    t=2 of waiting time W and turnaround time Z
                           values

Solution
       Schedule

       0

       1

       2

       3

           1   2   3   4   5   6   7   8   9   10   11   12   13   14   15   16   17   18   19   20   21   22   23   24   25   26   27   28   29   30   31   32   33   34   35   36   37   38   39   40

            Task Arrival Start Finish                                             Computation (C) Waiting (W) Turnaround (Z)
               0      2      2     14                                                           7           5            12
               1      6      9     10                                                           1           3              4
       Task Arrival
               2      0Start 0 Finish
                                    5                                             Computation 3 Waiting Response
                                                                                                            2        Turnaround
                                                                                                                           5
              time
               3      3time 5 time 12                                                time
                                                                                                3 time      5time      time
                                                                                                                           8
                                                                                            (C)                           (W)                       (R)                           (Z)
Average 0
       values:             2               2                       14                  7 (5)(3)                                5                        2                             12
           1               6               9                       10                            1                             3                        4                             4
   • W = (0 + 3 + 0 + 2)/4 = 1.25
           2               0               0                       5                    3 (1)                                  2                        2                             5
   • Z = (12 + 4 + 5 + 8)/4 = 7.25
           3               3               5                       12                   3 (1)                                  5                        4                             8

       Queue status:

       t0 : T2
       t2 : T0, T2
       t4 : T2, T3, T0
       t5 : T3, T0
       t7 : T0, T1, T3
       t9 : T1, T3, T0
       t10 : T3, T0
       t11 : T0
       t13 : T0

       W = ( 5 + 3 + 2 + 5) / 4 = 3.75
       R = ( 2 + 4 + 2 + 4) / 4 = 3.00
````
