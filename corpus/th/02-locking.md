# Locking

Deck: Concurrency (`slides.th.pdf`), pages 16-30. Part: Linux synchronization.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 16: Linux synchronization

![page 16](pages/p016.jpg)

````text
              Linux synchronization
````

## p. 17: Locking

![page 17](pages/p017.jpg)

````text
LINUX SYNCHRONIZATION

                                           Locking
````

## p. 18: Introduction

![page 18](pages/p018.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > LOCKING

Introduction
The kernel needs several lock families because the legal way to wait depends on the execution context.
• Sleeping locks (Mutexes & Semaphores): Employed in process context for mutual exclusion in subsystems like
  filesystems, networking stacks, and device drivers where operations may block.
• Spinlocks: Utilized in interrupt handlers and atomic contexts to protect shared kernel data structures without
  sleeping.
• Read-Write Locks: Frequent read operations and fewer writes. Might starve writers.
• Seqlocks: Used in situations with high read concurrency and infrequent writes, ensure writers not starving.
````

## p. 19: Sleeping locks

![page 19](pages/p019.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING

Sleeping locks
   /* define and declare a semaphore, named mr_sem, with a count of one */
   static DECLARE_MUTEX(mr_sem);

   /* attempt to acquire the semaphore ... */
   if (down_interruptible(&mr_sem)) {
     /* signal received, semaphore not acquired ... */
   } else {
     /* critical region ... */
     ...
     /* release the given semaphore */
     up(&mr_sem);
   }

   I MP OR TA NT — Note that semaphores use their own task queue instead of          wait_queue_head_t
````

## p. 20: Basic spinlocks

![page 20](pages/p020.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS

Basic spinlocks
• If you had a uniprocessor machine, atomic context and interrupt enable/disable facilities would be enough.
• On SMP machines however you need explicit mechanisms to ensure mutual exclusion between cores.

   DEFINE_SPINLOCK(mr_lock);
   spin_lock(&mr_lock);
   /* critical region ... */
   spin_unlock(&mr_lock);

   I MP OR TA NT — A spinlock continuously polls the lock until it becomes available. it is generally useful when contention rates and
   critical section length are small.
````

## p. 21: IRQ variants

![page 21](pages/p021.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > BASIC SPINLOCKS

IRQ variants
   static DEFINE_SPINLOCK(xxx_lock);

   unsigned long flags;

   spin_lock_irqsave(&xxx_lock, flags);
   //... critical section here ..
   spin_unlock_irqrestore(&xxx_lock, flags);
````

## p. 22: Theoretical implementation

![page 22](pages/p022.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > BASIC SPINLOCKS

Theoretical implementation
From the point of view of a Linux kernel programmer, spinlocks are often implemented exploiting machine-provided
atomic instructions such as the atomic compare-and-swap (CAS) or the atomic-swap.
A simple spinlock lock, in fact, could be simply constructed with a CAS as:

   void spin_lock(spinlock_t *lock) {
      while(_atomic_compare_xchg(lock,0,1)) {};
   }

where the CAS has the following semantics:

   T _atomic_compare_xchg(T *p, T expected, T new) {
      T cur = *p;
      if(cur == expected)
        *p = new;           // assign only if cur == expected
      return cur            // returns always cur value
   }
````

## p. 23: Practical implementation (RISC-V)

![page 23](pages/p023.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > BASIC SPINLOCKS

Practical implementation (RISC-V)

   I MP OR TA NT — All architectures in Linux provide their own             arch_spin_* functions. x86 implementation in Linux is a tad
   more complicated than this, we’ll see in the next slides.
````

## p. 24: Readwrite locks

![page 24](pages/p024.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS

Readwrite locks
Allow multiple threads to read a shared resource simultaneously, but only one thread can hold the lock for writing.

   DEFINE_RWLOCK(mr_rwlock);
   read_lock(&mr_rwlock);
   /* critical section (can only read) ... */
   read_unlock(&mr_rwlock);

   write_lock(&mr_rwlock);
   /* critical section (can also write) ... */
   write_unlock(&mr_rwlock);

   I MP OR TA NT — These are still spinlocks, and come with irq save and restore variants as generic spinlocks.
````

## p. 25: Seqlocks

![page 25](pages/p025.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS

Seqlocks
A seqlock allows writers to push through concurrent reads and, at the same time, avoid to use locks if there are
no concurrent writes. Writers will not get blocked by concurrent reads and are assumed to interrupt reads.

   // WRITER
   write_seqlock(&mr_seq_lock);   // increment seq. counter
   // can write here
   write_sequnlock(&mr_seq_lock); // increment seq. counter

   // READER
   do {
     //    ↓---- internally loops if seq. counter odd
     seq = read_seqbegin(&mr_seq_lock);

      // read/copy data here ...

   } while (read_seqretry(&mr_seq_lock, seq));
     //      ↑-check if seq. counter changed.
````

## p. 26: Seqlocks

![page 26](pages/p026.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS

Seqlocks
 jiffies , the variable that stores a Linux machine’s uptime, is frequently read but written rarely by the timer
interrupt handler; a seqlock is thus used for machines that do not have atomic 64 bit read

   u64 get_jiffies_64(void) {
     unsigned long seq;
     u64 ret;
     do {
     seq = read_seqbegin(&xtime_lock);
     ret = jiffies_64;
     } while (read_seqretry(&xtime_lock, seq));
     return ret;
   }
````

## p. 27: Kernel deadlocks

![page 27](pages/p027.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING

Kernel deadlocks
The Linux kernel is equally impacted by the problem of deadlocks. However, when configured
( CONFIG_PROVE_LOCKING=y ), the kernel can be run with a run-time mechanism for checking deadlocks.
The mechanism is called lockdep and detects situations that could bring to a deadlock, such as:
• Locks acquired in different order (keeps track of locking sequences and compares them).
• Spinlocks acquired in interrupt handlers and also in process context when interrupts are enabled.
````

## p. 28: Kernel deadlocks

![page 28](pages/p028.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING

Kernel deadlocks
A class is a set of lock instances that are logically similar with respect to locking rules. Lockdep keeps track of the
‘state’ of the lock classes.
For example, each struct inode has its own i_lock spinlock. The locks inode_a->i_lock and
 inode_b->i_lock are distinct instances of the same lock class: lockdep combines their observed usage and
locking dependencies when checking that class

                                                  Figure 1: Lock classes and ordering.
````

## p. 29: Deadlocks and interrupt handlers

![page 29](pages/p029.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING

Deadlocks and interrupt handlers
Deadlocks can be generated by the same class of locks. For example, e a lock class is taken during a process context
and an interrupt arrives and takes the same lock. This will result in a lockup, i.e., the interrupt will never finish. The
lock is called non-safe.

                                  Figure 2: If you share a lock with an interrupt, you should always disable that interrupt.

   I MP OR TA NT — Obviously, to make it safe, you should use          spin_lock_irqsave/restore() in process context.
````

## p. 30: Deadlocks and interrupt handlers

![page 30](pages/p030.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING

Deadlocks and interrupt handlers
Another interesting case is the following in a multiprocessing scenario. CPU0 did its homework and acquired red with
interrupt disabled. However, if an interrupt arrives on CPU1 trying to acquire red there is an unwanted ABBA circular
chain created.

       Figure 3: Don’t forget the dependency chains in the kernel. Even if you dont directly share a lock with an interrupt, someone depending on you might.

   I MP OR TA NT — A lock can be unsafe even due to the behavior of the other locks involved. Here, to make red safe, you should
   make blue safe as well.
````
