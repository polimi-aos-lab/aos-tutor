# Primitives and basic problems

Deck: Concurrency (`slides.th.pdf`), pages 45-51. Part: Linux synchronization.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 45: Primitives and basic problems

![page 45](pages/p045.jpg)

````text
LINUX SYNCHRONIZATION > LOCK-FREE

                                    Primitives and basic problems
````

## p. 46: Per-CPU Variables

![page 46](pages/p046.jpg)

````text
LINUX SYNCHRONIZATION > LOCK-FREE > PRIMITIVES AND BASIC PROBLEMS

Per-CPU Variables
Lock-free algorithms are vital in improving the performance of the Linux kernel. They allow for synchronisation and
concurrent access to shared resources without the need for locks, which can cause contention and stall processing.
The most simple way is to reduce shared data with per-CPU variables
• A Per-CPU variable is an array of data structures, with one element per CPU in the system, typically aligned to the
  size of the hardware cache
• Each CPU can only access and modify its own element
• Access to per-CPU variables should be done with kernel preemption disabled to avoid a CPU change during the
  variable manipulation.
````

## p. 47: Per-CPU Variables

![page 47](pages/p047.jpg)

````text
LINUX SYNCHRONIZATION > LOCK-FREE > PRIMITIVES AND BASIC PROBLEMS

Per-CPU Variables
   #include <linux/percpu.h>
   #include <linux/sched.h>

   DEFINE_PER_CPU(int, counter); // array of struct

   void do_something(void)
   {
       /* Disables preemption as otherwise we could go to sleep and
          wakeup on a different cpu */
       int *__counter = &get_cpu_var(counter);
       (*__counter)++;
       /* Reenables preemption */
       put_cpu_var(counter);
   }
````

## p. 48: Atomics

![page 48](pages/p048.jpg)

````text
LINUX SYNCHRONIZATION > LOCK-FREE > PRIMITIVES AND BASIC PROBLEMS

Atomics
There exists a Linux API to enforce the use of such atomic read-modify-write instructions available in the ISA. It is
based on atomic_t (32bit) and atomic64_t types and always guarantees that such operations are not
interruptible.

   atomic64_t v = ATOMIC_INIT(0);
   ...
   atomic64_add(2, &v);

where the atomic_add is, on most modern architectures, implemented with an ISA instruction.
````

## p. 49: Atomics

![page 49](pages/p049.jpg)

````text
LINUX SYNCHRONIZATION > LOCK-FREE > PRIMITIVES AND BASIC PROBLEMS

Atomics
The API exploits a CAS instruction for more complex operations, such as.

   atomic64_t v = ATOMIC_INIT(0);
   ...
   //                              ↓-if v is 10, do not increment
   atomic64_long_add_unless(&v, 2, 10)

Where atomic64_long_add_unless adds 2 to v only if v != 10 . The implementation uses an architecture
specific CAS:

   atomic64_long_add_unless(atomic64_t *v, s64 a, s64 u) {
     s64 c = arch_atomic64_read(v);
     do {
       if (unlikely(c == u)) break;
     } while (!arch_atomic64_try_cmpxchg(v, &c, c + a));
     return c;
   }
````

## p. 50: CAS - ABA problem

![page 50](pages/p050.jpg)

````text
LINUX SYNCHRONIZATION > LOCK-FREE > PRIMITIVES AND BASIC PROBLEMS > ATOMICS

CAS - ABA problem
There is a problem for atomic CAS operations due to the fact that the comparison is value based. That is, as long as
the value involved in the comparison is the same, the swap can proceed. For example, consider 3 threads popping
and pushing data from a list-based stack where the push and pop operations are implemented through the
kernel atomic CAS try_cmpxchg()

   struct node { int data; struct node *next; };                                      int pop(struct stack *s) {
   struct stack { struct node *top; };                                                    struct node *curh, *nexth; int value;
                                                                                          do {
   void push(struct stack *s, int value) {                                                    curh = s->top;
       struct node *curn = kmalloc(sizeof(struct                                              nexth = curh->next;
   node), GFP_KERNEL);                                                                    } while (!try_cmpxchg(&s->top, &curh,
       curn->data = value; // YOLO!                                                   nexth));
       do {                                                                               value = curh->data;
           curn->next = s->top;                                                           kfree(curh);
       } while (!try_cmpxchg(&s->top, &curn-                                              return value;
   >next, curn));                                                                     }
   }
````

## p. 51: CAS - ABA problem

![page 51](pages/p051.jpg)

````text
LINUX SYNCHRONIZATION > LOCK-FREE > PRIMITIVES AND BASIC PROBLEMS > ATOMICS

CAS - ABA problem

                                                         Figure 14: The ABA problem for list-based stacks

   I MP OR TA NT — Bottom line: here a lock is needed for the whole list, slowing down both reads and writes. But lists are everywhere
   in the Linux kernel. Can we do something about it?
````
