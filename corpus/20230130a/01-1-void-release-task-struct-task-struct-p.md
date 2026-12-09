# 1    void release_task(struct task_struct *p) {

Deck: 20230130a (`20230130a.pdf`), pages 1-4.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20230130a

![page 1](pages/p001.jpg)

````text
                             Advanced Operating Systems - Part A, January 30th, 2023

                                        Exercises and solutions
Exam finalization

Question 1.1
This is part A of the AOS’s exam and today you are finalising your entire grade. You must express now how you
have finalised part B. The answer is mandatory for the entire exam.

Exercise 2 — Open and closed questions (Points 15)

Question 2.1 (Points 5)
Describe the following concepts related to locking and synchronization in the Linux kernel. Please use capital
letters and respect the space allocated to each class.

Solution
  1. seq_lock

           • A seq_lock is a synchronization mechanism in the Linux kernel used to protect data structures that
             are frequently read but infrequently written.
           • The lock uses a sequence number to detect conflicting accesses by readers and writers.
           • When a reader wants to access the shared data structure, it reads the sequence number and stores
             the value in a local variable (e.g. seq). The reader then checks whether the sequence number has
             changed, and if it has, the reader repeats the process.
       1    do {
       2      //    V---- loops if seq. counter odd
       3      seq = read_seqbegin(&mr_seq_lock);        // ^
       4      /* read/copy data here ...                   | check if seq. counter equal. */
       5    } while (read_seqretry(&mr_seq_lock, seq)); // V

           • This process is used to ensure that the reader has a consistent view of the shared data structure.
           • When a writer wants to modify the shared data structure, it first acquires the lock by incrementing the
             sequence number which signals to any readers that they must start over and obtain a new view of the
             shared data structure.
       1    write_seqlock(&mr_seq_lock);    // increment seq. counter
       2    /* write lock is obtained... */
       3    write_sequnlock(&mr_seq_lock); // increment seq. counter

  2. RCU

           • Read-copy-update (RCU) is a synchronization mechanism used in computer science to enable multiple
             threads to concurrently read and update elements of shared data structures without the use of lock
             primitives.
           • It is an example of space-time tradeoff, with fast operations at the cost of more space.
           • It involves creating a new structure, copying data from the old structure, modifying the new structure,
             and updating the global pointer to refer to the new structure.
           • To deallocate the old structure, writers sleep until the operating system kernel determines that there
             are no readers left using the old structure (grace period); for example, in the Linux kernel, this is
             done by using synchronize_rcu() or call_rcu; once awakened by the kernel, they deallocate the old
             structure.
           • An example of structure of the writer is the following (see course notes for details):
````

## p. 2: 1    void release_task(struct task_struct *p) {

![page 2](pages/p002.jpg)

````text
       1    void release_task(struct task_struct *p) {
       2      write_lock(&tasklist_lock);
       3      list_del_rcu(&p->tasks); // copy and update phase (allow concurrent reads to go undisturbed)
       4      write_unlock(&tasklist_lock);
       5      call_rcu(&p->rcu, delayed_put_task_struct); // register actions for reclaim
       6    }

  3. MCS and qspinlock

           • The Mellor-Crummey Scott spinlock is a type of spinlock in the Linux kernel that provides a scalable
             and efficient way to synchronize access to shared data structures in a multi-processor/multi-core
             environment.
           • The operating principle of the MCS lock is based on a lock-free linked-list data structure, where each
             CPU acquires a node in the list and spin-waits on its own node, rather than spinning on a global lock
             variable.
           • This avoids ping pong transactions between caches and memory due to contention over a single lock
           • The structure is such that every node has a pointer to the next one to be woken up so that when the
             current processor releases the lock it will trigger the execution of the next one directly.
           • qspinlocks are based on the MCS lock but use it only if there are more than two processors trying to
             use the lock.

Question 2.2 (Points 5)
Describe the following concepts related to memory management in linux. Please use capital letters and respect
the space allocated to each concept.

Solutions
  1. Buddy pages

           • In a buddy system, pages are organized into blocks, which are further subdivided into two smaller
             blocks (called buddies).
           • Every memory block in this system has an order, and the size of a block of order n is proportional to
             2n , so that the blocks are exactly twice the size of blocks that are one order lower.
           • Power-of-two block sizes makes address computation simple, as all buddies are aligned on memory
             address boundaries that are powers of two.
           • When a larger block is split, it is divided into two smaller blocks, and each smaller block becomes a
             unique buddy to the other.
           • A split block can only be merged with its unique buddy block, which then reforms the larger block they
             were split from.

  2. Node vs Zone

           • All physical memory of a Linux system is arranged into non-uniform-memory-access (NUMA) banks
             or nodes that correspond to clusters of CPU directly connected to that memory bank.
           • A cpu on node n accessing node m might incur a penalty.
           • Zones categorize the use of (ranges of) physical pages within a node:
              – ZONE_DMA – low 16MB for legacy HW (ISA buses)
              – ZONE_DMA32 – low 4GB for 32b restricted devices
              – ZONE_NORMAL – memory usable by the kernel directly
              – ZONE_HIGHMEM – memory for userspace on 32b systems
           • Buddy memory allocation works within a zone.
           • Background reclaim of pages is triggered by watermark parameters of a zone.
````

## p. 3: 3. LRUVEC / PFRA

![page 3](pages/p003.jpg)

````text
  3. LRUVEC / PFRA

           • Page frame reclaim algorithm is ideally LRU However, simple LRU is not enough; many files are ac-
             cessed once and then never again, i.e., putting them at the top of the LRU list is thus not optimal.
           • Linux manages the space (possibly evicting pages) through its own version of the LRU algorithm
             which works on a node basis
              – Keep two lists of clean pages for each node, active and inactive (marked as such in the page
                flags). These lists are struct lruvec.
              – Victims are taken from the inactive list and must be not dirty.
              – Pages go into the active list only after two accesses.

  4. COW

           • Copy-on-write (COW), also known as implicit sharing or shadowing, is a resource-management tech-
             nique used in computer programming for sharing resources across processes.
           • If a resource is not modified, it is not necessary to create a new resource; it can be shared.
           • Modifications must create a copy, hence “copy-on-write”.
           • This technique reduces resource consumption of unmodified copies, while adding a small overhead
             to resource-modifying operations.
           • In Linux this is used when cloning a process. The child originally share the same data with the parent,
             but in read only mode. If written, these pages are copied.

Question 2.3 (Points 3)
Describe the role and benefits provided by an IOMMU

Solution
   • An Input/Output Memory Management Unit (IOMMU) is a hardware component used to enable virtualiza-
     tion in modern computing systems. It works by mapping virtual to physical addresses for devices.

   • This allows the guest operating system to access I/O devices directly and program them with virtual ad-
     dresses (called IO Passthrough).

   • When a device attempts to access memory, the IOMMU checks the virtual address to ensure that the device
     is allowed to access the memory. If the device is not allowed to access the memory, an error is reported
     and the transaction is aborted.

Question 2.4 (Points 2)
What is the difference between a preemptive vs non-preemptive kernel? How does that apply to the Linux kernel?

Solution
   • In a non-preemptive kernel, process-context code in kernel model runs until either it returns to user space
     or it reaches a blocking (sleep) operation.

   • In a preemptive kernel

        – a process running in kernel mode might be replaced by another process even before, for example,
          upon completion of an interrupt in kernel-mode.
        – the dispatch latency of the User Mode processes (the delay between the time they become runnable
          and the time they actually begin running) is reduced

   • From 2.6, Linux kernel became preemptive. The preemption points are:

        – At the end of interrupt/exception handling, when TIF_NEED_RESCHED flag in the thread descriptor has
          been set (forced process switch)
````

## p. 4: – If a task in the kernel explicitly blocks (which results in a call to schedule()) (planned process switch).

![page 4](pages/p004.jpg)

````text
            – If a task in the kernel explicitly blocks (which results in a call to schedule()) (planned process switch).
              It is however always assumed that the code that explicitly calls schedule() knows it is safe to resched-
              ule.

Exercise 3 — Scheduling (Points 7)

Question 3.1 (Points 7)
      Exercise
Given the       3 task set:
          following

       Given the following task  set, you
                              Task   Arrivalare asked
                                             time (Ai ) to draw the Gantt
                                                         Computation        diagram of the schedule
                                                                      time (Ci )
       obtained by applying the
                              T0Round-Robin (RR) 3  algorithm, with time  quantum q=3.
                                                                              6
                                                  T1                                         1                                    10
                                                  T2                                         6                                      5
                                                  Task
                                                  T3                                 Arrival 2time                  Computation time8
                                                       0                                       3                                       6
  1. Draw the Gantt diagram of the schedule obtained by applying the Round Robin algorithm
                                                       1                                       1                                   10
  2. Compute the turnaround time
                              2 Z and waiting time
                                                6 W for each task
                                                                5 i in the schedule and then the average
     values of those.
                                                       3                                       2                                       8

Solution

        0
                                          x x x                                                     x x x
        1
                 x x x                                 x x x                                                       x x x                              x
        2
                                                                      x x x                                                       x x
        3
                             x x x                                                   x x x                                                  x x
             1   2   3   4   5    6   7   8   9   10   11   12   13   14   15   16   17   18   19   20   21   22   23   24   25   26   27   28   29   30   31   32   33   34   35   36   37   38   39   40

       Status
         Task ofArrival
                the queue
                        time (Ai )                          Computation time (Ci )                             Waiting time (Wi )                          Turnaround time (Zi )
          T0                                      3                            6                                              13                                            19
       T4:T1t3, t0, t1                            1                           10                                              19                                            29
       T7:T2t0, t1, t2, t3                        6                            5                                              16                                            21
       T10:T3t1, t2, t3, t0                       2                            8                                              19                                            27
       T13: t2, t3, t0, t1
  W =T1616: t3, t0, t1, t2
  Z = T24
        19: t0, t1, t2, t3
       T22: t1, t2, t3
       T25: t2, t3, t1
       T27: t3, t1
       T29: t1

       Then, compute the average values of waiting time W and turnaround time Z.

         Task            Arrival                       Start                          Finish                  Computation                         Waiting                      Turnaround
                                                                                                                  (C)                               (W)                            (Z)
             0                3                             7                             22                             6                                 13                            19
             1                1                             1                             30                             10                                19                            29
             2                6                            13                             27                             5                                 16                            21
             3                2                             4                             29                             8                                 19                            27

       W = (13 + 17 + 19 + 17) / 4 = 16
````
