# 2. Bottom halves. Discuss the commonalities and differences between a tasklet and a workqueue. Linux’s

Deck: 20240115a (`20240115a.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20240115a

![page 1](pages/p001.jpg)

````text
                               Advanced Operating Systems - Part A, Jan 15th, 2024

                                        Exercises and solutions
Exam finalization

Question 1.1
This is part A of the AOS’s exam and today you are finalising your entire grade. You must express now how you
have finalised part B. The answer is mandatory for the entire exam.

Exercise 2 — Open and closed questions (Points 15)

Question 2.1 (Points 5)
Address the following 3 sub-questions related to concurrency in the Linux kernel. Please USE CAPITAL LETTERS
and respect the space allocated to each sub-question.

Solution
  1. Preemption points. From 2.6, Linux kernel became optionally preemptive. The preemption points are:

           • At the end of interrupt/exception handling, when TIF_NEED_RESCHED flag in the thread descriptor has
             been set (forced process switch)
           • If a task in the kernel explicitly blocks and calls schedule() (planned process switch). It is however
             always assumed that the code that explicitly calls schedule() knows it is safe to reschedule.

  2. preempt_count. The kernel is keeping track of nested atomic contexts with a process-local preempt_count
     variable. The kernel bumps up its value whenever it kickstarts an interrupt or grabs a spinlock. Preemption
     points decrease the variable and check if it’s not zero, which means: “Nope, a context switch isn’t still
     possible right now.” It’s only once we’ve dealt with our final level of interrupt or released our last spinlock
     that preemption gets the green light again.

  3. The ABA problem. The ABA problem occurs in concurrent programming when a location in memory is
     read twice, and both reads return the same value, but the value could have changed in between the two
     reads. Specifically, when using compare-and-swap (CAS) operations, a thread might read a value A, get
     preempted, and then another thread might change the value from A to B and back to A. When the first thread
     resumes, its CAS operation will succeed because the value it checks against (A) matches the current value,
     even though the value has changed in the meantime. This can lead to incorrect or unpredictable behavior
     because the first thread is oblivious to the changes that occurred while it was preempted. In particular, in
     the course we have presented an example where a whole list was modified during the preemption.

Question 2.2 (Points 5)
Address the following 3 subsquestions related to IO management in the Linux kernel. Please USE CAPITAL
LETTERS and respect the space allocated to each sub-question.

Solution
  1. Block layer data structures. In the context of the block layer, discuss the concept of segment and the bio
     data structure. The segments of a page are the parts of the page that correspond to contiguous sectors on
     disk by accessing the file system information. Internally the mapping layer works with multiples of sectors
     called blocks; a bio_vec represents a single segment in memory and includes information about the page
     where the data should be read or written, and also gives information about offset within that page and
     length of this segment.
     A bio can contain multiple bio_vecs; each bio_vec points to a segment in memory where data resides or
     will be placed when it comes back from IO. This means that multiple non-contiguous areas in memory can
     be linked together by one bio, allowing for efficient handling of scattered IO operations.
````

## p. 2: 2. Bottom halves. Discuss the commonalities and differences between a tasklet and a workqueue. Linux’s

![page 2](pages/p002.jpg)

````text
  2. Bottom halves. Discuss the commonalities and differences between a tasklet and a workqueue. Linux’s
     interrupt management operates on two levels to improve responsiveness and benefit from aggregation
     (many small operations merged into a single one).
       It works by splitting interrupts into two parts; first, the top half. Here, a minimal amount of work executes
       in a non-interruptible scheme. The non critical remaining work is deferred through the SoftIRQs APIs. A
       key point about SoftIRQs is that they run in interrupt context. This means they preserve the normal atomic
       context of interrupts. However, they run with all interrupts enabled.
       Tasklets are a just type of SoftIRQ with an interface that ensures non-reentrancy (you can’t have a certain
       tasklet run on more than one processor). Tasklets, like interrupts, cannot sleep.
       Instead, A work queue is a schedulable work entity that runs in process context to execute your bottom half.
       It’s the general mechanism for submitting work to a worker kernel thread, typically labeled as ’events/n’.
       Work elements can sleep. That is the main difference with tasklets.

Question 2.3 (Points 3)
Discuss the Popek and Goldberg theorem

Solution
An instruction is said to be virtualization-sensitive if it meets at least one of three criterias:

      • Control sensitive. This means the instruction directly modifies the machine state, like enabling or disabling
        interrupts or tweaking the interrupt vector table.

      • Behavior sensitive. These are instructions that act differently depending on whether they’re used in user
        or supervisor mode. This can have an impact on fidelity.

   The Popek and Goldberg theorem states that, for any conventional computer, a virtual machine monitor may
be built if the set of sensitive instructions for that computer is a subset of the set of privileged instructions.
   Basic x86 processors without VT-x don’t adhere to Popek and Goldberg’s theorem. Yet, this isn’t a dealbreaker
as their theorem simply provides a sufficient condition. It doesn’t mean that non-VT-x processors cannot achieve
virtualisation because there have been mechanisms developed over time that allow for this possibility. For ex-
ample, Just in time compilation.

Question 2.4 (Points 2)
The following temporal diagram shows a process A which is interrupted by interrupt I1 when it is executing
a syscall in process context. At the end of the interrupt management, the kernel schedules process without
resuming the operations of A. Discuss IF this is possible and, if yes, WHEN.

  †
````

## p. 3: Solution

![page 3](pages/p003.jpg)

````text
Solution
Yes. It is possible when the Linux Kernel is configured in preemptive mode to allow this. Essentially, returning
into process-context in kernel mode becomes a new valid preemption point.

Exercise 3 — Scheduling (Points 7)

Question 3.1 (Points 7)
Consider the following task information:

                                     Task   Arrival time   Completion time
                                        1              0                 3
                                        2              1                10
                                        3              2                 5
                                        4              3                 7
                                        5             10                 2

    • Complete the below Gantt diagram of the schedule obtained by applying the Short Job First (SJF) schedul-
      ing algorithm

    • Compute the turnaround time Zi for each task i in the schedule and fill up the above table by adding a
      column “Turnaround time”.

Solution

†
                           Task    Arrival time   Completion time    Turnaround (Z)
                              1               0                 3                 3
                              2               1                10               26
                              3               2                 5                 6
                              4               3                 7               12
````
