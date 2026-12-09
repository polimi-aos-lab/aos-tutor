# Solution

Deck: 20240722a (`20240722a.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20240722a

![page 1](pages/p001.jpg)

````text
                               Advanced Operating Systems - Part A, July 22nd, 2024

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
  1. Which of the following statements about spinlocks in the Linux kernel is correct?

           •  Spinlocks can be substituted by atomic context and interrupt disabling on uniprocessors.

  2. Which statement best describes how the free_area array is used in the context of linux kernel memory
     management?

           •  It organizes free pages into lists according to their order (size).

  3. In the Linux Completely Fair Scheduler (CFS), how does the (pick_next_entity) function decide which
     task to run next?

           •  Picks the entity with the smallest virtual runtime.

  4. What role do Virtual Memory Areas (VMAs) play in Linux’s handling of a process’s memory?

           •  VMAs determine valid addresses in the process’s memory.

  5. In Total Store Order (TSO) memory consistency used by x86 processors, what mechanism is employed
     to manage memory writes?

           •  Writes are managed via a local write queue which temporarily holds the information before visibility.

  6. What is the function of (rcu_read_lock) and (rcu_read_unlock) in a task preemption context?

           •  They inform the reclaimer and disable task preemption to prevent context switching.

Exercise 3 — Open questions (Points 15)

Question 3.1 (Points 5)
Complete the code of thread2 so that it prints (“Partial store order detected”) if it detects that indeed it’s the
case according to its litmus test. Note,

   • You cannot add more variables or locks.

   • The order of the reads of shared variables from thread2 is of utter importance, use the local variables and
     barriers/fences to enforce it (if you dont recall the name of the barrier, you can just write « barrier » ).
````

## p. 2: Solution

![page 2](pages/p002.jpg)

````text
     Solution
1    volatile int a = 0; // shared variable a
2    volatile int b = 0; // shared variable b
3

4    void thread1(){
5      a = 1;
6      b = 1;
7    }
8

9    void thread2(){
10     int tmp_a;
11     int tmp_b;
12

13       tmp_b = b;
14       «read barrier»
15       tmp_a = a;
16

17       if(tmp_b && !tmp_a) {
18         printf("Partial store order detected");
19       }
20   }

     Question 3.2 (Points 5)
     Consider the following scenario in a Linux system:

           A hardware device routinely generates signals indicating the arrival of new data, which must be pro-
           cessed by the operating system. The data is not critical and can have some delay in processing. The
           data packets are variable in size and the processing involves accessing filesystem resources.

       Based on the specifics of the scenario described above, describe which method would be best to handle the
     deferring of this interrupt work. Justify your selection by comparing the capabilities and limitations of each
     approach.

     Solution
     Workqueues are the correct method. They are processed in process context, allowing them to sleep and perform
     longer tasks, including critical sections that involve blocking operations like waiting for file I/O operations to
     complete. This makes them suitable for the described scenario where the data packets are variable in size and
     the processing necessitates filesystem access.

     Question 3.3 (Points 3)
     Define what makes an instruction “virtualization-sensitive”. What are the categories of sensitivity that impact
     the behavior of such instructions? Describe briefly the fundamental theorem of virtualisation.

     Solution
     Instruction sensitivity An instruction is virtualization-sensitive if it is:

          • Control sensitive: it modifies directly the machine state (e.g., enabling or disabling interrupts, modifying
            the interrupt vector table)

          • Behavior sensitive: instructions that behave differently when used in either user or supervisor mode. It
            might affect fidelity.

       Theorem (Popek and Goldberg) For any conventional computer, a virtual machine monitor may be built if the
     set of sensitive instructions for that computer is a subset of the set of privileged instructions.
````

## p. 3: Question 3.4 (Points 2)

![page 3](pages/p003.jpg)

````text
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
