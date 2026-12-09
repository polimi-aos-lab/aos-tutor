# A: As semiconductor technology advances and allows for more transistors to be integrated onto a single

Deck: 20230831a (`20230831a.pdf`), pages 1-4.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20230831a

![page 1](pages/p001.jpg)

````text
                              Advanced Operating Systems - Part A, July 10th, 2023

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
  1. Queued spinlocks. Linux queued spinlocks (qspinlock) are an extension of traditional cache-aware MCS
     locks. Describe concretely the additional field that characterizes this extension and the rationale.
      A: The additional field is the ’pending’ field. It is used to account for contention over the spinlock. If there is
      only one locker and one waiter, the MCS structure is not used but instead, the waiter spins the waiter spins
      over the ’locked’ field. Only after a third thread enters the critical section then MCS must be used to avoid
      the cache ping-pong effect. The pointer to the last element in the MCS queue is stored in the ’tail’ field of
      the qspinlock structure.

  2. Memory consistency.
      Assuming x is initialised to 0, describe the conditions under which the following multi-threaded program
      could end printing 0:

  1   // Thread 1                // Thread 2
  2   x = 1;                     while(done == 0) { /* loop */ }
  3   done = 1;                  print(x);

      A: This might happen on a partially store ordered machine (e.g. ARM) where the order of stores is not
      preserved (unless memory barriers are used).

  3. CPU scaling. Complete the following chart with the (approximate) behavior of power consumption and
     number of transistors per CPU as observed in the last 20 years and discuss its implications. Use just a line
     for both metrics.
````

## p. 2: A: As semiconductor technology advances and allows for more transistors to be integrated onto a single

![page 2](pages/p002.jpg)

````text
     A: As semiconductor technology advances and allows for more transistors to be integrated onto a single
     chip, power consumption and heat generation also increase. This has led to a situation where, even though
     a chip may have a large number of transistors, it cannot power all of them simultaneously without exceeding
     thermal and power limits.
     Heterogeneous multiprocessing might be a solution to this problem.

Question 2.2 (Points 5)
Address the following 3 subsquestions related to Memory management in linux. Please USE CAPITAL LETTERS
and respect the space allocated to each concept.

Solution
  1. Buddy algorithm. The following diagram has been used during the lectures to show the behavior of the
     buddy allocation algorithm. It shows the allocation state of 16 pages after each of the four process A, B,
     C, D have performed an allocation request. Complete the last three rows of the diagram by adding the
     allocation state after each deallocation request from C, B, and A.

     A: See lecture notes

  2. Sketch with a diagram the intermediate structures employed by the kernel to access a struct page that
     caches the content of an opened file, starting from a file struct.
     A: See lectures’ notes. In general to implement such a forward mapping, each file is equipped with a struc-
     ture address_space which in turn has a unique radix tree stored as page_tree. A radix tree is a type of
     binary tree and enables quick searching for the desired page, given only the file offset. The actual forward
````

## p. 3: mapping is implemented through find_get_page(addrsp, offset)) which either finds or allocates a new

![page 3](pages/p003.jpg)

````text
     mapping is implemented through find_get_page(addrsp, offset)) which either finds or allocates a new
     page in the radix tree. For example, find_get_page is used when managing a filemap_fault (e.g., for
     reading a page from an executable).

  3. How Linux distinguishes between unmapped regions and valid regions that do not have a page table entry?
     A: In general through information stored in the VMAs and in the page tables themselves:
     When an address x results in a page fault, there are several possible reasons for this occurrence:

           • The address is not even mapped to a region
           • The address is mapped to a region, but there is no corresponding page table entry
           • The address is mapped to a region and has a page table entry, but the page is not currently in memory
             (present bit = 0)

     In the latter two cases, the requested page is valid but is not currently present in memory. This can occur
     with code pages that are still on disk or with anonymous memory that has either been swapped out or has
     yet to be initialized. Such page is thus loaded on demand when it is needed, not before (demand paging).
     The page fault handler utilizes the relevant process’s VMA (Virtual Memory Area) in order to resolve the
     address x. If the VMA does not contain the necessary information or if there is a permission mismatch,
     then a segmentation fault will occur. However, if successful, the handler will create a new page table entry
     if none exists and then proceed to either initiate a read from backing store, allocate an anonymous page,
     or perform copy-on-write through. The last case is identified with some trickery involving the page table,
     i.e, if the VMA is writable but the actual page isn’t; this means page to be CoW.

Question 2.3 (Points 3)
Can data within a single Linux page be positioned in non consecutive sectors? If yes, what are the structures
and abstractions involved to manage this in the block layer?

Solution
Yes. A page can be divided into multiple segments which do map into consecutive sectors. When requesting
data from a page, consecutive segments from multiple pages are mapped into a bio request.

Question 2.4 (Points 2)
Describe the concept of extended page tables by comparing it with the conventional, shadowed approach.

Solution
EPT extends the page tables used for memory translation by adding an additional level of translation. The guest
has unlimited access to a guest CR3 which does not involve the hypervisor. Guest physical pages are then
mapped to host physical pages by an additional hardware mapping mechanism.

Exercise 3 — Scheduling (Points 7)

Question 3.1 (Points 7)
Given the following task set, you are asked to draw the Gantt diagram of the schedule obtained by applying the
Round Robin (RR) with quantum t = 2 and to fill in the data in the following table.

                                      Task    Arrival time   Completion time
                                         0               2                 7
                                         1               6                 1
                                         2               0                 3
                                         3               3                 3

  Then, compute the average values of waiting time W and turnaround time Z
````

## p. 4: 3 ) Round Robin (RR) t=2

![page 4](pages/p004.jpg)

````text
      3 ) Round Robin (RR) t=2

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
  Average0values: 2                        2                       14                  7 (5)(3)                                5                        2                             12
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
      Z = (12 + 4 + 5 + 8) / 4 = 7.25
````
