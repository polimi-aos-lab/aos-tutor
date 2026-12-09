# • POPEK AND GOLDBERG THEOREM For any conventional computer, a virtual machine monitor may be built

Deck: 20230112a (`20230112a.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20230112a

![page 1](pages/p001.jpg)

````text
                           Advanced Operating Systems - Part A, January 12th, 2023

                                      Exercises and solutions
Exam finalization

Question 1.1
This is part A of the AOS’s exam and today you are finalising your entire grade. You must express now how you
have finalised part B. The answer is mandatory for the entire exam.

Exercise 2 — Open and closed questions (Points 15)

Question 2.1 (Points 5)
Describe the following scheduling classes in the Linux operating system. Please use capital letters and respect
the space allocated to each class.

Solution
   • SCHED_RR: used for the set of real-time processes, with normal priority π ∈ [0, 99]. Threads of equal priority
     π are scheduled in a round-robin fashion with a certain timeslice.

   • SCHED_FIFO: used of the set of real-time processes, with normal priority π ∈ [0, 99]. When a task of this
     type is picked up by the scheduler, it will not be preempted.

   • SCHED_OTHER: Class used for the conventional time-shared processes. In modern linux it is based on the
     completely fair scheduling algorithm and that uses soft priority mechanism based on the ’nice’ value ν
     (ν ∈ [−20, +19], π ∈ [100 − 139]).
     For each process p, its time-slice is computed as:

                                                                                          λp τ̄
                                  τp = f (ν0 , . . . , νp , . . . , νn−1 , τ̄ , µ) ∼ max( P , µ)
                                                                                            λi
     where τ̄ is called schedule latency, µ is called minimum granularity while λi (νi ) is the weight associated
     with a process, a sort of priority. It has exponential formula, i.e., λi = k × b−νi (current values k = 1024,
     b=1.25)

   • SCHED_BATCH: Like SCHED_OTHER but with a longer timeslice (1.5s) thereby allowing tasks to run longer and
     make better use of caches but at the cost of interactivity. This is well suited for batch jobs.

   • SCHED_DEADLINE: Higher priority with respect to FIFO/RR; it is an implementation of the Earliest Deadline
     First (EDF) scheduling algorithm. Each task is characterized by 3 parameters: runtime, period and deadline.
     Essentially, it gives runtime to a task every period making sure that this is given within deadline. Typically
     deadline = period. In newer versions, If a task uses more time than needed, it is throttled or decreased in
     priority. Also, if tasks occasionally need more bandwidth then they are given some.

Question 2.2 (Points 5)
Describe the following concepts related to virtualisation. Please use capital letters and respect the space allo-
cated to each concept.

Solutions
   • SENSITIVE INSTRUCTION: An instruction is virtualization-sensitive if it is:

        – Control sensitive: it modifies directly the machine status (e.g., enabling or disabling interrupts, modi-
          fying the interrupt vector table) It might affect Safety.
        – Behavior sensitive: instructions that behave differently when used in either user or supervisor mode.
          It might affect Fidelity.
````

## p. 2: • POPEK AND GOLDBERG THEOREM For any conventional computer, a virtual machine monitor may be built

![page 2](pages/p002.jpg)

````text
   • POPEK AND GOLDBERG THEOREM For any conventional computer, a virtual machine monitor may be built
     if the set of sensitive instructions for that computer is a subset of the set of privileged instructions. We
     have seen that basic x86 processors (pre-VT-x) do not comply with Popek and Goldberg theorem. However,
     this is a sufficient condition, not a necessary one as some mechanism exist(ed) to achieve virtualisation
     for x86 processors not equipped with VT-x.

   • DEPRIVILEGING Ring deprivileging in virtualization refers to the process of reducing the privilege level of a
     virtual machine by moving it from a higher privilege ring to a lower one, such as from Ring 0 to Ring 3 and
     1. Together with shadowing it is a basic constituent of software virtualisation.

   • SHADOWING: It is the process with which the host supervisor installs its own structure on the machine,
     instead of those dictated by the guest supervisors. In general, the one installed is derived from the one
     seen by the guest, i.e., its “shadow” but allows the host to intervene and/or mediate the actual physical
     access by the guest.
     Shadow data structures are used mainly for memory virtualization. For example, when a guest OS on x86
     tries to install its own page table, this is done by the host supervisor intercepting the guest OS setting
     the virtual CR3, and then constructing the shadow page table by iterating over the guest page table. The
     shadow page table translates every guest physical address into a host physical address. The VMM then
     sets the real CR3 to point to the shadow page table.

   • PARAVIRTUALISATION: Paravirtualization is a type of virtualization that allows a virtual machine (VM) to
     run with a modified or “paravirtualized” version of its operating system (OS) that is aware it is running on
     a virtualized environment. The paravirtualized OS communicates directly with the virtual machine monitor
     (VMM) to access the underlying physical resources, rather than using the traditional method of emulating
     real hardware. One example of paravirtualisation is Virtio. Virtio is a standard for virtual I/O devices, which
     is implemented in the paravirtualized OS to allow it to communicate with the VMM. This allows the virtual
     machine to operate at near native speeds, as it communicates directly with the VMM through the VirtIO
     interfaces, rather than emulating real hardware.

Question 2.3 (Points 3)
Assume you must write an interrupt routine for Linux that has to write to a log to disk; how would you structure
your interrupt handler?

Solution
In Linux, interrupt handlers are executed in a critical section of the kernel and are responsible for handling hard-
ware interrupts. They are executed at the highest priority level, with minimal overhead and minimal latency, and
they must complete quickly to avoid disrupting the normal flow of the system. Because of this, interrupt handlers
are not allowed to block or sleep, as this would cause the system to become unresponsive.
When a disk write operation is initiated from an interrupt handler, the disk may not be immediately available, and
the write operation may need to wait for the disk to become ready. This is called “block I/O” and it can’t be done
inside an interrupt context.
Instead one must defer work through an appropriate mechanism; unfortunately Softirq mechanisms cannot be
used for writing to disk from an interrupt handler in the Linux system, because they cannot block or sleep. In-
stead, a work queue is used to perform the disk write operation asynchronously, outside of the interrupt context,
in order to avoid disrupting the normal flow of the system. A work queue is a mechanism that allows actions
to be executed in a normal task, outside of the interrupt context. The task is added to a queue, and a worker
thread picks it up and executes it. This allows the interrupt handler to return quickly, without waiting for the disk
write operation to complete. The work queue mechanism uses a dedicated thread to perform the blocking I/O
operation, which does not interrupt the normal flow of the system.

Question 2.4 (Points 2)
Up to the CPU word-size, is there a way to safely increment a shared counter without locks?
````

## p. 3: Solution

![page 3](pages/p003.jpg)

````text
Solution
In the Linux kernel, it is possible to safely increment a shared counter without locks, up to the CPU word-size
(typically 32 or 64 bits), by using atomic operations. Atomic operations are a set of special CPU instructions that
can perform operations on shared memory in a way that guarantees that the operation will be atomic, meaning
that it will be completed in its entirety, or not at all. This ensures that the shared counter will be updated correctly,
even when multiple CPUs or threads are incrementing it simultaneously.
The Linux kernel provides a set of atomic operations that can be used to safely increment a shared counter, such
as atomic_inc(), atomic_add(), and atomic_add_return(). These operations are implemented using special
CPU instructions such as x86’s “lock” prefix or ARM’s “LDREX” and “STREX” instructions. They allow to perform
a read-modify-write operation on a shared counter in a single instruction, without the need for locks.

Exercise 3 — Scheduling (Points 7)

Question 3.1 (Points 7)
Given the following task set:

       Exercise 3            Task Arrival time (Ai ) Computation time (Ci )
                             T0                  3                       6
                             T1                  1                      10
       Given the following task set, you are asked to draw the Gantt diagram of the schedule
                             T2 Shortest Remaining
       obtained by applying the                  6 Time First (SRTF) algorithm.
                                                                         5
                             T3                  2                       8

  1. Draw the Gantt diagram ofTask
                                 the schedule obtained   by applying
                                              Arrival time           the Shortest
                                                               Computation time Remaining Time First (SRTF)
     scheduling algorithm (for remote students, you can use a grid of characters with tasks assigned to rows
                                 0                 3                    6
     and time ticks assigned to columns; use character ’.’ when task is not running and an ’R’ when task is
     running)                    1                 1                   10
                                                     2                                       6                                       5
  2. Compute the turnaround time Zi and waiting time Wi for each task i in the schedule.
                                                     3                                       2                                       8

Solution

        0
                        x x x x x x
        1
                x                                                                                           x x x x x x x x x
        2
                                                x x x x x
        3
                    x                                                    x x x x x x x
            1   2   3   4   5   6   7   8   9   10   11   12   13   14   15   16   17   18   19   20   21   22   23   24   25   26   27   28   29   30   31   32   33   34   35   36   37   38   39   40

            Task  Arrival time (Ai )                      Computation time (Ci )                             Waiting time (Wi )                          Turnaround time (Zi )
       Stato
        T0 della coda:           3                                           6                                               0                                             6
         T1                      1                                          10                                              19                                            29
       T1T2
         : t1                    6                                           5                                               3                                             8
       T2T3
         : t1, t3                2                                           8                                              11                                            19
       T3: t1, t3, t0
       T6: t1, t3, t0, t2
       T9: t1, t3, t2
       T14: t1, t3
       T21: t1

       Then, compute the average values of waiting time W and turnaround time Z.

        Task            Arrival                      Start                         Finish                   Computation                         Waiting                      Turnaround
                                                                                                                (C)                               (W)                            (Z)
            0               3                             3                             9                              6                                 0                              6
            1               1                             1                             30                             10                                19                            29
            2               6                             9                             14                             5                                 3                              8
````
