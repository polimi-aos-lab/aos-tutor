# Locking

Handout: Concurrency. Part: Linux synchronization.
Slide text only; open the images in img/ when a slide is a figure.

## Locking > Introduction

The kernel needs several lock families because the legal way to wait depends on the execution context.
- **Sleeping locks (Mutexes & Semaphores)**: Employed in process context for mutual exclusion in subsystems like filesystems, networking stacks, and device drivers where **operations may block**.
- **Spinlocks**: Utilized in interrupt handlers and atomic contexts to protect shared kernel data structures **without sleeping**.
- **Read-Write Locks**: Frequent read operations and fewer writes. **Might starve writers**.
- **Seqlocks**: Used in situations with high read concurrency and infrequent writes, ensure **writers not starving**.

## Sleeping locks

``` c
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
```

> [!important]
> Note that semaphores use their own task queue instead of `wait_queue_head_t`

## Spinning locks > Basic spinlocks

- If you had a uniprocessor machine, atomic context and interrupt enable/disable facilities would be enough.
- On SMP machines however you need explicit mechanisms to ensure mutual exclusion between cores.

```c
DEFINE_SPINLOCK(mr_lock);
spin_lock(&mr_lock);
/* critical region ... */
spin_unlock(&mr_lock);
```

> [!important]
> A spinlock continuously polls the lock until it becomes available. it is generally useful when contention rates and critical section length are small.

## Spinning locks > Basic spinlocks > IRQ variants

```c
static DEFINE_SPINLOCK(xxx_lock);

unsigned long flags;

spin_lock_irqsave(&xxx_lock, flags);
//... critical section here ..
spin_unlock_irqrestore(&xxx_lock, flags);
```

## Spinning locks > Basic spinlocks > Theoretical implementation

From the point of view of a Linux kernel programmer, spinlocks are often implemented exploiting machine-provided atomic instructions such as the atomic **compare-and-swap** (**CAS**) or the **atomic-swap**.

A simple spinlock lock, in fact, could be simply constructed with a CAS as:

```c
void spin_lock(spinlock_t *lock) {
   while(_atomic_compare_xchg(lock,0,1)) {};
}
```

where the CAS has the following semantics:

```c
T _atomic_compare_xchg(T *p, T expected, T new) {
   T cur = *p;
   if(cur == expected)
     *p = new;           // assign only if cur == expected
   return cur            // returns always cur value
}
```

## Spinning locks > Basic spinlocks > Practical implementation (RISC-V)

![](img/handout.th-20241005_0.excalidraw.png)

> [!important]
> All architectures in Linux provide their own `arch_spin_*` functions. x86 implementation in Linux is **a tad more complicated** than this, we'll see in the next slides.

## Spinning locks > Readwrite locks

Allow multiple threads to read a shared resource simultaneously, but only one thread can hold the lock for writing.

``` c
DEFINE_RWLOCK(mr_rwlock);
read_lock(&mr_rwlock);
/* critical section (can only read) ... */
read_unlock(&mr_rwlock);

write_lock(&mr_rwlock);
/* critical section (can also write) ... */
write_unlock(&mr_rwlock);
```

> [!important]
> These are still spinlocks, and come with irq save and restore variants as generic spinlocks.

## Spinning locks > Seqlocks

A `seqlock` allows writers to **push through concurrent reads** and, at the same time, avoid to use locks if there are no concurrent writes. Writers will not get blocked by concurrent reads and are assumed to interrupt reads.

``` c
// WRITER
write_seqlock(&mr_seq_lock);   // increment seq. counter
// can write here
write_sequnlock(&mr_seq_lock); // increment seq. counter
```

``` c
// READER
do {
  //    ↓---- internally loops if seq. counter odd
  seq = read_seqbegin(&mr_seq_lock);

  // read/copy data here ...

} while (read_seqretry(&mr_seq_lock, seq));
  //      ↑-check if seq. counter changed.
```

`jiffies`, the variable that stores a Linux machine's uptime, is frequently read but written rarely by the timer interrupt handler; a seqlock is thus used for machines that do not have atomic 64 bit read

```c
u64 get_jiffies_64(void) {
  unsigned long seq;
  u64 ret;
  do {
	seq = read_seqbegin(&xtime_lock);
	ret = jiffies_64;
  } while (read_seqretry(&xtime_lock, seq));
  return ret;
}
```

## Kernel deadlocks

The Linux kernel is equally impacted by the problem of deadlocks. However, when configured (`CONFIG_PROVE_LOCKING=y`), the kernel can be run with a run-time mechanism for checking deadlocks.

The mechanism is called `lockdep` and detects **situations that could bring to a deadlock**, such as:
- **Locks** acquired in **different order** (keeps track of locking sequences and compares them).
- **Spinlocks** acquired in **interrupt handlers** and also in **process context** when interrupts are enabled.

A **class** is a set of lock instances that are logically similar with respect to locking rules. **Lockdep** keeps track of the 'state' of the lock classes.

For example, each `struct inode` has its own `i_lock` spinlock. The locks `inode_a->i_lock` and `inode_b->i_lock` are distinct instances of the **same lock class**: lockdep combines their observed usage and locking dependencies when checking that class

![Lock classes and ordering.](img/handout.th-20231019.excalidraw.png)

## Deadlocks and interrupt handlers

Deadlocks can be generated by the same class of locks. For example, e a lock class is taken during a process context and  an interrupt arrives and takes the same lock. This will result in a lockup, i.e., the interrupt will never finish. **The lock is called non-safe**.

![If you share a lock with an interrupt, you should always disable that interrupt.](img/handout.th-20231019_0.excalidraw.png)

> [!important]
> Obviously, to make it safe, you should use `spin_lock_irqsave/restore()` in process context.

Another interesting case is the following in a multiprocessing scenario. CPU0 did its homework and acquired red with interrupt disabled. However, if an interrupt arrives on CPU1 trying to acquire red there is an unwanted ABBA circular chain created.

![Don't forget the dependency chains in the kernel. Even if you dont directly share a lock with an interrupt, someone depending on you might.](img/handout.th-20231019_1.excalidraw.png)

> [!important]
> A lock can be unsafe even due to the behavior of the other locks involved. Here, to make red safe, you should make blue safe as well.
