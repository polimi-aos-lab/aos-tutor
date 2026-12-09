# 6. For which platforms is the Advanced Configuration and Power Interface (ACPI) standard mainly used?

Deck: 20240209a (`20240209a.pdf`), pages 1-4.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20240209a

![page 1](pages/p001.jpg)

````text
                               Advanced Operating Systems - Part A, Feb 9th, 2024

                                          Exercises and solutions
Exam finalization

Question 1.1
This is part A of the AOS’s exam and today you are finalising your entire grade. You must express now how you
have finalised part B. The answer is mandatory for the entire exam.

Exercise 2 — General knowledge - Closed questions (Points 7)

Question 2.1 (Points 7)
Select the correct answer in the following quiz on general knowledge of operating systems. 0 correct answers
will get you a D, up to two 2 correct answers will get you C, up to 4 you’ll get a B, above that you’ll get an A.

Solution
  1. In the context of Linux processes, what is the primary difference between a thread and a process?

           •  Threads have separate address spaces, while processes share one.
           •  Processes are schedulable and preemptable, but threads are not.
           •  Threads are tasks that share address space, while processes have isolated address spaces.
           •  Processes can only exist in user-space, while threads exist solely in kernel-space.

  2. Which of the following components is not stored in a Process Control Block (PCB)?

           •  Process identifier (PID)
           •  Virtual memory mappings
           •  Current and root directory references
           •  Peripheral device standards

  3. What distinguishes a Type 1 Hypervisor from a Type 2 Hypervisor?

           •  Type 1 runs within an OS, whereas Type 2 runs directly on bare metal.
           •  Type 1 runs directly on bare metal, whereas Type 2 runs within an OS.
           •  Type 1 supports only Linux guests, whereas Type 2 supports all operating systems.
           •  Type 1 cannot ensure isolation, whereas Type 2 can.

  4. What does the ’Task Turnaround Time’ represent?

           •  The difference between finishing time and arrival time of a task
           •  The time spent waiting in the ready queue
           •  The amount of time needed by the processor to execute the task
           •  The total time of executing and I/O operations

  5. Linux Kernel-level threads are characterized by which of the following?

           •  Being non-preemptable
           •  Having isolated address spaces
           •  Sharing the entire kernel’s address space
           •  Exclusive access to user-level resources
````

## p. 2: 6. For which platforms is the Advanced Configuration and Power Interface (ACPI) standard mainly used?

![page 2](pages/p002.jpg)

````text
  6. For which platforms is the Advanced Configuration and Power Interface (ACPI) standard mainly used?

           •  General-purpose platforms like Intel
           •  Exclusively embedded platforms
           •  Mobile-only platforms
           •  Network devices and routers

Exercise 3 — Open questions (Points 15)

Question 3.1 (Points 5)
Address the following 3 sub-questions related to concurrency in the Linux kernel. Please USE CAPITAL LETTERS
and respect the space allocated to each sub-question.

Solution
  1. Queued spinlocks. Linux queued spinlocks (qspinlock) are an extension of traditional cache-aware MCS
     locks. Describe briefly the structure of the MCS lock and the Linux extension.
      A: The MCS (Mellor-Crummey and Scott) lock is a type of spinlock that minimizes cache coherence traffic
      in a multiprocessor system by arranging the threads wanting the lock into a queue. It employs a linked list
      where each node (of type mcs_struct) represents a processor awaiting acquisition of the lock. Each node
      in the list contains two primary fields: a boolean (locked) signal and a pointer (next) aiming at the next
      node. Any processor wanting to get the lock, will spin on its own locked field which will be released by
      the previous process in the list once it has finished. The MCS lock maintains a unique pointer to the last
      element (last) to make insertion in the list easy.
      The additional field used by Linux is the pending field. It is used to account for contention over the spinlock.
      If there is only one locker and one waiter there is no need to activate the MCS right away and the waiter
      spins over the locked field of the locker’s node. Only after a third processor enters the critical section then
      the actual MCS list is used.

  2. Memory consistency. Assuming x is initialised to 0, describe the conditions under which the following
     multi-threaded program could end printing 0:

  1   // Thread 1                // Thread 2
  2   x = 1;                     while(done == 0) { /* loop */ }
  3   done = 1;                  print(x);

      A: This might happen on a partially store ordered machine (PSO, e.g. ARM) where the order of stores is not
      preserved (unless memory barriers are used).

  3. Atomic context concurrency. Explain, given the following snippet executed in kernel mode process context,
     why the task may read a different value at step 3 than the one it wrote in step 2, despite using the same
     index (smp_processor_id()) for both operations. Propose a modification to the code that ensures the task
     reads the same value it writes. Note, locks and spinlocks are the wrong answer.

  1   struct this_needs_locking tux[NR_CPUS];
  2   tux[smp_processor_id()] = some_value;
  3   something = tux[smp_processor_id()];

      A: The task may read a different value than the one it wrote due to preemption between lines 2 and 3. When
      the task is preempted and later resumed, the (smp_processor_id()) might return a different processor ID
      because the task could be scheduled on a different CPU. The critical section, where the task writes to and
      reads from the (tux) array, is not protected against preemption, leading to potential inconsistencies.
      To ensure the task reads the same value it writes, it’s essential to disable preemption around critical sec-
      tions. One way to achieve this is by using preemption disabling and enabling functions available in the
      Linux kernel. Here’s how the modified code would look:
````

## p. 3: 1   preempt_disable(); // Disable preemption.

![page 3](pages/p003.jpg)

````text
       1   preempt_disable(); // Disable preemption.
       2   struct this_needs_locking tux[NR_CPUS];
       3   tux[smp_processor_id()] = some_value;
       4   something = tux[smp_processor_id()];
       5   preempt_enable(); // Re-enable preemption.

           In the modified solution, preemption is disabled before entering the critical section and re-enabled after
           exiting.
           Some have proposed to to do this with a temporary idx

       1   // assume this runs on processor n. 0
       2   idx = smp_processor_id(); // idx = 0
       3   tux[idx] = some_value;
       4   // preempt here a resume at processor n. 1
       5   something = tux[idx] // processor 1 reads variable of processor 0

           However, here you’d have that processor 1 reads a variable of processor 0, which might happen to modify
           it with some other code. So you’d still need locking.
           Another proposal was to use atomic instructions. However, atomic instructions work on base data types,
           not structs.

     Question 3.2 (Points 5)
     Address the following subsquestions related to IO management in the Linux kernel. Please USE CAPITAL LET-
     TERS and respect the space allocated to each sub-question.

     Solution
     In a Linux system, communication between the CPU and devices is primarily accomplished through two main
     methods: the memory bus and the port bus. Each method has its unique approach and application scenarios.
        The Memory bus involves communication happening through loads and stores; device registers to send or
     receive data are exposed as memory addresses on the address space of the CPU. This is referred to as Memory-
     mapped IO, which is pivotal because it allows reading or writing data from the peripheral and sending commands.
        Port bus, on the other hand, utilizes special instructions and special addressing modes (port indices), known
     as Port-based I/O. For example, on Intel systems, the ’in’ and ’out’ instructions (which are privileged) are used for
     communication with devices.
        On a Linux system, port-based I/O is executed by first allocating the port region (UART example):
1    #define UART_BASE 0x2f8 // Set port base to 0x2f8
2    #define UART_LEN 8
3    #define UART_RBR (UART_BASE + 0)
4    #define UART_THR (UART_BASE + 0)
5    ...
6

7    if (!request_region(UART_BASE, UART_LEN, "uart_speed")) {
8        printk(KERN_ALERT "UART: Cannot reserve I/O port range");
9        return -EBUSY;
10   }

       To read a character received through the UART, the following code then be used to read a character from the
     receive register of the UART:
1    char c = inb(UART_RBR)

       or sending a character c by writing into the THR
1    outb(c, UART_THR)

       Port regions must be deallocated on exit
1    release_region(UART_BASE, UART_LEN);
````

## p. 4: Question 3.3 (Points 3)

![page 4](pages/p004.jpg)

````text
Question 3.3 (Points 3)
Explain the concept of “deprivileging” in the context of software-based virtualization.

Solution
Deprivileging is when a virtual machine functions with lesser access to hardware and system resources than
it would if it ran on a physical system. In the context of an x86 host this could mean that the guest’s ring 0 is
demoted to function in ring one on the host.
   It is an essential mechanism to make virtualisation safe in the sense specified by Popek and Goldberg.
If all virtualisation sensitive instructions are privileged, deprivileging them enables the VMM to intervene when
necessary to keep the abstraction intact which means trapping all guest accesses to host resources.
   Deprivileging might pose a problem in terms of fidelity because, if not taken care of, a guest could under-
stand that it is running in unprivileged mode. This is resolved, for software virtualisation, through just in time
compilation.

Question 3.4 (Points 2)
Why is the Shortest Job First (SJF) scheduling algorithm considered to be more efficient than FIFO in terms of
average waiting time, and what is its potential drawback?

Solution
The SJF algorithm prioritizes tasks based on their execution time, aiming to execute the shortest tasks first.
This approach minimizes the average waiting time across all tasks, as shorter tasks are less likely to be delayed
behind longer ones. However, its potential drawback is the risk of starvation, where longer tasks could be per-
petually delayed if shorter tasks keep arriving. This makes SJF less ideal in environments with a high variance
in task length or where fairness among tasks is a crucial requirement.
````
