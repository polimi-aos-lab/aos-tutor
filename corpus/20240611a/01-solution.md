# Solution

Deck: 20240611a (`20240611a.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20240611a

![page 1](pages/p001.jpg)

````text
                              Advanced Operating Systems - Part A, June 11th, 2024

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
  1. What is the primary purpose of the (write_seqlock) function in Linux?

           • Answer: To allow writers to push through concurrent reads without getting blocked.

  2. In the context of the Linux kernel, what is the role of the ’buddy allocator’?

           • Answer: To allocate continuous ranges of pages using a node-local policy.

  3. Which of the following tasks is NOT an accurate description of a ’task’ in Linux?

           • Answer: It always shares its address space with other tasks.

  4. What function is used to create VMAs with an arbitrary backing store explicitly in Linux?

           • Answer: mmap()

  5. In demand paging, which kernel function is used to check VMA’s permissions of a load/store and could
     lead to a segmentation fault?

           • Answer: find_vma()

  6. What could happen if a task gets preempted while it is modifying the per-cpu structures without disabling
     preemption?

           • Answer: Unexpected behavior due to the current value of ’smp_processor_id’ may not equal the value
             when the task was preempted.

Exercise 3 — Open questions (Points 15)

Question 3.1 (Points 5)
Assume the weakest memory model possible and the acquire/release Linux kernel API (you can’t use locks
and/or condition variables). In the following code snippet, two threads communicate through a shared vari-
able (signal). Your task is to fill in the blanks with the appropriate instructions to ensure the correct order of
operations, guaranteeing that updates to (b.y) are visible when (signal) is set and read by the other thread.
````

## p. 2: Solution

![page 2](pages/p002.jpg)

````text
     Solution
1    void writer_thread() {
2        b.y = 1;
3        smp_store_release(&signal, &b);
4    }
5

6    void reader_thread() {
7        struct payload *content;
8        content = smp_load_acquire(&signal);
9        if (content != NULL) {
10           printk(KERN_INFO "b.y = %d\n", content->y);
11       }
12   }

     Question 3.2 (Points 5)
     You are responsible for configuring a high-throughput database server that frequently handles time-critical read
     and write operations. The server needs to ensure low latency for read operations while also efficiently managing
     write operations to avoid delays. Users regularly execute complex queries involving extensive data scans. High
     performance and responsiveness of the server are crucial for the application’s effectiveness. The application
     does not require the manual latency target tuning and configuration flexibility provided by some schedulers,
     instead, it demands an out-of-the-box solution that prioritizes timely data access.
       Given the following IO schedulers available in Linux 5.0:

       1. Noop

       2. BFQ (Budget Fair Queueing)

       3. Kyber

       4. MQ-Deadline

       Identify which IO scheduler is most suited for this scenario and justify your choice based on at least three
     characteristics and how it meets the specific needs.

     Solution
     The most suited IO scheduler for this scenario is MQ-Deadline, because of:

        • Time-Sensitive Read and Write Operations: MQ-Deadline prioritizes read operations over write operations
          considering their deadlines, which is essential for maintaining low latency in read-heavy database environ-
          ments.

        • Efficient Scheduling: It ensures that write operations are handled efficiently without causing significant
          delays, which helps in maintaining a balance between read and write performance.

        • High-Throughput Support: By considering deadlines, MQ-Deadline is optimized for workloads with strict
          timing constraints, making it ideal for applications requiring timely data access and updates.

       Other schedulers like Noop and Kyber might not be as effective in handling the timing requirements and bal-
     anced performance for both read and write operations, while BFQ focuses more on fair bandwidth distribution
     rather than time-sensitive performance aspects specific to database workloads.

     Question 3.3 (Points 3)
     What is the primary purpose of memory ballooning? Check the correct flag and explain its workings

     Solution
       2. To dynamically adjust the amount of physical memory allocated to virtual machines.
````

## p. 3: Question 3.4 (Points 2)

![page 3](pages/p003.jpg)

````text
Question 3.4 (Points 2)
Define and explain the Highest Response Ratio Next (HRRN) scheduling algorithm. Illustrate how the response
ratio is calculated and how this algorithm determines which process to run next by considering three processes:

   • Process A: Arrival Time = 0, Computation Time = 4

   • Process B: Arrival Time = 1, Computation Time = 5

   • Process C: Arrival Time = 2, Computation Time = 2

Solution
The Highest Response Ratio Next (HRRN) scheduling algorithm is a non-preemptive scheduling strategy that
aims to optimize overall process responsiveness while ensuring fairness. It dynamically adjusts the order of
execution by considering both the waiting time and the burst time of the processes. The algorithm selects the
process with the highest response ratio to execute next.
  HRRN Calculation: The response ratio R of a process is calculated as:
                                                       W +S
                                                  R=
                                                         S
Where:

   • W is the waiting time of the process.

   • S is the computation time (burst time) of the process.

  Considering the given processes,

   • At time 0, Process A starts execution since it is the only process available.

   • At time 4:

         – Process A completes
         – Process B: Waiting Time = 3, Response Ratio R = 3+5
                                                            5 = 1.6 )
         – Process C: Waiting Time = 2, Response Ratio ( R = 2+2
                                                              2 = 2.0 )
         – Process C has a higher response ratio and is chosen to execute next.

   • At time 6:

         – Process C completes
         – Process B: Waiting Time = 5, Response Ratio ( R = 5+5
                                                              5 = 2.0)

   • At time 11: Process B completes
````
