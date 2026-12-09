# list_add_rcu(&ctx->clist, &cancel_list);

Deck: 20250130a (`20250130a.pdf`), pages 1-5.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20250130a

![page 1](pages/p001.jpg)

````text
                                Advanced Operating Systems - Part A, Jan 30, 2025

                                        Exercises and solutions
Exercise 1 — General purpose operating systems and the Linux kernel (Points 15)

Question 1.1 (Points 5)
Select the correct answer in the following quiz on general knowledge of operating systems. 0 correct answers
will get you a D, up to two 2 correct answers will get you C, up to 4 you’ll get a B, above that you’ll get an A.

Solution
  1. What is the common attribute between a thread and a Unix process in the Linux kernel?

           •  Both are represented by a task in the kernel

  2. What does the preempt_count variable track in a Linux task?

           •  The depth of nested atomic contexts

  3. How does KSM reduce memory usage for virtual machines?

           •  By consolidating identical memory pages into a read-only page

  4. What is the principal role of RCU in concurrent updates in the Linux kernel?

           •  It allows all readers to access data without locks

  5. In which context do work queues in the Linux kernel typically execute tasks?

           •  In process context to allow sleeping

  6. In a seqlock, how is consistent data access ensured during reader operations?

           •  By retrying the read operation if a concurrent write is detected

Question 1.2 (Points 5)
The following is an excerpt from the Linux kernel and belongs to a functionality which exposes to a process
the capability to manipulate a timer by using a file descriptor. Any such timer has a unique timerfd_ctx struct
associated with it and multiple threads can manipulate concurrently:

struct timerfd_ctx {
...
    struct list_head clist;
    bool might_cancel;
    spinlock_t cancel_lock;
...
};

  A timer timerfd_ctx *ctx can be flagged (or unflagged) multiple times by a thread so that it must be can-
celed upon certain events. Flagging a timer means putting it in a RCU protected list (see clist field) while
unflagging it means removing it from that list. To flag/unflag a timer, a thread invokes the following function
(timerfd_setup_cancel) with appropriate flags:

#define SHOULD_BE_CANCELED     1
#define SHOULD_NOT_BE_CANCELED 0
static void timerfd_setup_cancel(struct timerfd_ctx *ctx, int flags) {
    if(flags & SHOULD_BE_CANCELED) {
        if (!ctx->might_cancel) {
            ctx->might_cancel = true;
            spin_lock(&cancel_lock);
````

## p. 2: list_add_rcu(&ctx->clist, &cancel_list);

![page 2](pages/p002.jpg)

````text
               list_add_rcu(&ctx->clist, &cancel_list);
               spin_unlock(&cancel_lock);
          }
      } else if (ctx->might_cancel) {
          timerfd_remove_cancel(ctx);
      }
}

static void timerfd_remove_cancel(struct timerfd_ctx *ctx) {
    if (ctx->might_cancel) {
        ctx->might_cancel = false;
        spin_lock(&cancel_lock);
        list_del_rcu(&ctx->clist);
        spin_unlock(&cancel_lock);
    }
}

    Now assume a program composed of two threads:

void thread1() { while(1) timerfd_setup_cancel( myctx, SHOULD_BE_CANCELED); }
void thread2() { while(1) timerfd_setup_cancel( myctx, SHOULD_NOT_BE_CANCELED); }

    What is your opinion on correctness of the above program and the stability of the system?

Solution
The system might not work correctly. One in particular is when thread1 sets might_cancel to true and is pre-
empted by thread2:

                    ┌──────────┐                                       ┌──────────┐
                    │ Thread 1 │                                       │ Thread 2 │
                    └──────────┘                                       └──────────┘

  ┌───────────────────────────────────────┐
  │   // simplified code                  │
  │    if(flags & SHOULD_BE_CANCELED) {   │
  │        if (!ctx->might_cancel) {      │
  │            ctx->might_cancel = true; │
  │                                       │                                           preempt
─ ┴───────────────────────────────────────┴ ─ ─┌───────────────────────────────────────┐─ ─ ─
                                               │   // simplified code                  │
                                               │    if(flags & SHOULD_BE_CANCELED) {   │
                                               │      // Skipped                       │
                                               │    } else if (ctx->might_cancel) {    │
                                               │        timerfd_remove_cancel(ctx)     │
                                               └───────────────────────────────────────┘
                                                                   │
                                                                   ▼
                                               ┌───────────────────────────────────────┐
                                               │if (ctx->might_cancel) {               │
                                               │    ctx->might_cancel = false;         │
                                               │    spin_lock(&cancel_lock);           │
                                               │    list_del_rcu(&ctx->clist);         │
                                               │    spin_unlock(&cancel_lock);         │
                                               │}                                      │
                                               └───────────────────────────────────────┘

  In this case, we are deleting an element list_del_rcu(&ctx->clist) which was never inserted in the list, likely
accessing garbage pointers and ensuing instability of the kernel. Another possibility is to have the timer added
twice to the cancel list when thread2 partially overlaps between two iterations of thread1:
````

## p. 3: ┌──────────┐                                                       ┌──────────┐

![page 3](pages/p003.jpg)

````text
                          ┌──────────┐                                                       ┌──────────┐
                          │ Thread 1 │                                                       │ Thread 2 │
                          └──────────┘                                                       └──────────┘

  ┌───────────────────────────────────────┐
  │   // simplified code                  │
  │    if(flags & SHOULD_BE_CANCELED) {   │
  │        if (!ctx->might_cancel) {      │
  │            ctx->might_cancel = true; │
  │            spin_lock(&cancel_lock);   │
  │            list_add_rcu(&ctx->clist, │
  │&cancel_list);                         │
  │            spin_unlock(&cancel_lock); │
  │        }                              │
  │ }                                     │                                       preempt
─ ┴───────────────────────────────────────┴ ─ ─ ─┌───────────────────────────────────────┐─ ─
                                                 │   // simplified code                  │
                                                 │    if(flags & SHOULD_BE_CANCELED) {   │
                                                 │      // Skipped                       │
                                                 │    } else if (ctx->might_cancel) {    │
                                                 │        timerfd_remove_cancel(ctx)     │
                                                 └───────────────────────────────────────┘
                                                                     │
                                                                     ▼
                                                 ┌───────────────────────────────────────┐
                                                 │                                       │
                                                 │if (ctx->might_cancel) {               │
                                                 │    ctx->might_cancel = false;         │
                                                 │    (preempted)                        │
                                                 │                                       │
                                                 │                                       │
 ─┌───────────────────────────────────────┐─ ─ ─ ┴───────────────────────────────────────┴ ─ ─
  │   // simplified code                  │
  │    if(flags & SHOULD_BE_CANCELED) {   │
  │        if (!ctx->might_cancel) {      │
  │            ctx->might_cancel = true; │
  │            spin_lock(&cancel_lock);   │
  │            list_add_rcu(&ctx->clist, │
  └───────────────────────────────────────┘

  In fact, this is a known vulnerability with its own CVE with some exploits in the wild. It was solved with this
commit by rearranging cancel_lock. See here

Question 1.3 (Points 3)
RISC-V has a weak (or partial) memory consistency model. The fence instruction in RISC-V provides a way to
enforce memory ordering of load (read) and store (write) instructions within the same thread. In particular, you
use

fence P, S

  where P is the called predecessor set and S is called the successor set. Both P and S specify either reads
(r), writes (w) or both reads and writes (rw). Informally, the behavior of the instruction is such that, when it is
executed, no processor can observe any operation in the successor set S before any operation in the predeces-
sor set P. It effectively establishes a happens-before relationship within the same thread. For example, when the
instruction (fence rw, w) is executed all read and write operations before the fence (predecessor set) must be
observed by other CPUs before any subsequent write (successor set).
  Question: how would you use it to implement a load with acquire semantic if you had only simple loads1 ?
   1 Recall that a load in the RISC-V instruction set is represented as ld rd,off(rs) where rd is the register that will contain the value read

from memory address derived from summing the content of register rs with the known offset off.
````

## p. 4: Solution

![page 4](pages/p004.jpg)

````text
    Solution
    A load acquire is such that it is observed before any of the operations that occur subsequently. This means that
    after issuing a simple load, we can use a fence r,rw which ensures that such a load is observed before all the
    other operations:

    ld rd,off(rs) // generic load
    fence r,rw

      For the curious, here’s the Linux kernel implementation of a smp_load_acquire:

1   #define smp_load_acquire(p)           \
2   ({                                    \
3       typeof(*p) ___p1 = READ_ONCE(*p); \
4       RISCV_FENCE(r, rw);               \
5       ___p1;                            \
6   })

    Question 1.4 (Points 2)
    In the context of Linux virtual memory, what do we mean with reverse mapping?

    Solution
    See course notes.

    Exercise 2 — Embedded and RTOS programming (Points 7)

    Question 2.1 (Points 7)
    You are trying to optimize the following program which takes 3.4 seconds to complete. Every function called
    from main() has been annotated with execution times:

    list<int> readFromFile(const string& fileName);
    void writeToFile(const string& fileName,
                     const list<int>& data1,
                     const list<int>& data2,
                     const list<int>& data3);
    list<int> processing1(const list<int>& data);
    list<int> processing2(const list<int>& data);
    list<int> processing3(const list<int>& data);

    int main(int argc, char *argv[]) {
        if(argc != 3) return 1;
        auto inputData = readFromFile(argv[1]);       //Takes 0.2 second
        auto output1 = processing1(inputData);        //Takes 1   second
        auto output2 = processing2(inputData);        //Takes 1   second
        auto output3 = processing3(inputData);        //Takes 1   second
        writeToFile(argv[2],output1,output2,output3); //Takes 0.2 second
        return 0;
    }

      Given the following assumptions:

       • the overhead of creating threads and passing data to threads is negligible

       • the only limit to parallelization are explicit data dependencies. In particular, note that functions (processing*())
         do not share any data in their body

      Is it possible to rewrite the program so that it takes less than 1.5 seconds to complete? Motivate your an-
    swer by listing all the assumptions you make, and if needed, rewrite the program so that it achieves the desired
    execution time.
````

## p. 5: Solution

![page 5](pages/p005.jpg)

````text
     Solution
       1. Yes. By executing in parallel the three processing tasks:

           (a) After data is read from the file (t=0.2s)
           (b) the three processing tasks can execute in parallel on three cores since the only data they depend on
               is the data read from the file (note that each processing task is guaranteed not to modify the input list
               as it is passed by const reference!), (t=1.2s),
           (c) an then the output data can be written to the file (t=1.4s), thus meeting the goal with 0.1s slack.

       2. At least three available cores are needed as each processing tasks takes 1s thus it’s not possible to meet
          the 1.5s goal unless all three run in parallel.

1    int main(int argc, char *argv[]) {
2        if(argc != 3) return 1;
3        auto inputData = readFromFile(argv[1]);
4        list<int> output1, output2, output3;
5        thread t1([&](){ output1 = processing1(inputData); });
6        thread t2([&](){ output2 = processing2(inputData); });
7        thread t3([&](){ output3 = processing3(inputData); });
8        t1.join();
9        t2.join();
10       t3.join();
11       writeToFile(argv[2],output1,output2,output3);
12       return 0;
13   }
14

15   void run1(list<int>* out, const list<int>& in) { *out = processing1(in); }
16   void run2(list<int>* out, const list<int>& in) { *out = processing2(in); }
17   void run3(list<int>* out, const list<int>& in) { *out = processing3(in); }
18

19   int main(int argc, char *argv[]) {
20       if(argc != 3) return 1;
21       auto inputData = readFromFile(argv[1]);
22       list<int> output1, output2, output3;
23       thread t1(run1, &output1, inputData);
24       thread t2(run2, &output2, inputData);
25       thread t3(run3, &output3, inputData);
26       t1.join();
27       t2.join();
28       t3.join();
29       writeToFile(argv[2],output1,output2,output3);
30       return 0;
31   }
````
