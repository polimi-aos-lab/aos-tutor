# 1. General purpose operating systems and the Linux kernel

Deck: 20260204a (`20260204a.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 1.1. Selected topics in operating systems (points 5)

![page 1](pages/p001.jpg)

````text
                     Advanced Operating Systems — February 4th, 2026 — part A

1. General purpose operating systems and the Linux kernel
1.1. Selected topics in operating systems (points 5)
Select the correct answer in the following quiz on general knowledge of operating systems. 0 correct answers will get
you a D, up to two 2 correct answers will get you C, up to 4 you’ll get a B, above that you’ll get an A.
Q1 (Memory Management): Why is the Slab allocator specifically designed to use per-CPU caches
(kmem_cache_cpu) in a multi-processor system?
□ a) To ensure that all physical pages are contiguous for DMA access.
□ b) To allow CPUs to allocate and free frequently used objects without the overhead of acquiring global spinlocks.
□ c) To prevent the Buddy allocator from splitting large blocks into smaller buddies.
□ d) To force the kernel to use vmalloc for small memory allocations instead of kmalloc.
Answer: b
Q2 (Virtualization): In a 'Trap and Emulate' software virtualization scheme, what is the purpose of marking the
guest's page tables as read-only?
□ a) To prevent the guest OS from ever changing its memory mappings.
□ b) To allow the guest to access the host's physical memory directly.
□ c) To trigger a trap that allows the VMM to intercept changes and update the corresponding shadow page tables.
□ d) To ensure that the guest OS remains in supervisor mode at all times.
Answer: c
Q3 (I/O Systems): Which scenario would most likely require the use of a 'Work Queue' rather than a 'Tasklet' for an
interrupt's bottom half?
□ a) The operation needs to be as fast as possible and will not block.
□ b) The operation must run in an atomic context and never sleep.
□ c) The task needs to be executed only once even if scheduled multiple times.
□ d) The operation needs to perform a blocking action, such as obtaining a semaphore or performing disk I/O.
Answer: d
Q4 (Concurrency): In lock-free programming, why is the 'ABA problem' considered a risk when using a simple
Compare-and-Swap (CAS) on a list-based stack?
□ a) CAS only compares values; it cannot detect if a node was popped, freed, and then reallocated at the same address
  before the swap occurs.
□ b) CAS causes a circular wait condition that leads to a permanent system deadlock.
□ c) It allows a reader to perform a context switch during an RCU critical section.
□ d) It prevents the kernel from using per-CPU variables to reduce shared data.
Answer: a
Q5 (Power Management): According to the ACPI hierarchical state model, what is the fundamental difference
between a C-state and a P-state?
□ a) C-states manage peripheral devices, while P-states manage the entire system sleep.
□ b) C-states describe CPU power consumption when idle (e.g., halting the clock), while P-states describe perfor­
  mance levels (voltage/frequency) when the CPU is active.
□ c) P-states are only available in the S3 'Suspend to RAM' state.
□ d) C-states require a mechanical off switch, while P-states are managed by the BIOS only.
Answer: b
Q6 (Scheduling): In the EEVDF scheduler, how is a process's eligibility to be scheduled determined relative to its 'lag'?
□ a) A process is only eligible if its lag is negative, meaning it has used too much CPU.
□ b) Eligibility is determined solely by the 'nice' value, regardless of the virtual runtime.
□ c) A process is eligible if it has a positive lag, indicating it has received less CPU time than its fair share.
````

## p. 2: 1.2. Concurrency (points 5)

![page 2](pages/p002.jpg)

````text
□ d) Eligible processes are those that have already exceeded their virtual deadlines.
Answer: c

1.2. Concurrency (points 5)
A kernel object obj is accessed through a file descriptor fd. It has a reference counter refcnt, managed through
hold() (increment) and put() (decrement). When refcnt drops to 0, the object is freed. Calling put() on a freed
object crashes the system. When a valid file descriptor exists, refcnt is at least 1.
struct obj {
    atomic_t refcnt; // freed when it drops to 0
                     // put() on freed object -> crash
};
void hold(struct obj *o); // increments refcnt
void put(struct obj *o);   // decrements refcnt; frees if it reaches 0

The function do_work() resolves a file descriptor into an obj, then tries to attach it. If the system is congested, it
releases the reference and retries:
int do_work(int fd) {
    struct obj *o = NULL;
retry:
    if (!resolve(fd))             // fails if fd was closed
         goto out;
     o = get_and_hold(fd);        // sets o, calls hold()
    if (congested(o)) {
         put(o);
         goto retry;
    }
    return 0;
out:
    if (o)
         put(o);                  // cleanup path
    return -1;
}

Now consider two threads operating on the same file descriptor:

 void *thread1(void *arg) {                                   void *thread2(void *arg) {
     int fd = ...;                                                int fd = ...;
     do_work(fd);                                                 close(fd);   // calls put()
     return NULL;                                                 return NULL;
 }                                                            }

Under certain conditions and interleavings, these two threads make the system crash. The problem is that reference
counting for obj is flawed.

Solution.
1. Where do you think it crashes and what is the reason?
   If at some point congested(o) returns true, the crash occurs at the next the put(o) call inside the out cleanup
   path. The key insight is that o is not reset to NULL before goto retry. So after the retry path releases the reference
   (via put(o) in the congestion branch), the pointer o still holds the old address. If the retry then fails (because
   resolve(fd) returns NULL due to thread 2 having closed fd), execution jumps to out, where o is non-NULL — so
   the cleanup calls put(o) on an already-freed object.
2. What is the task interleaving that brings to the crash? Show it by completing the following table, where up to 1 task
   can execute an instruction in each row. If evaluating conditions, assumptions about outcomes must be explicit
   (see first example line). Remember to update the final refcnt value at each line.
````

## p. 3: 1.3. IO (points 3)

![page 3](pages/p003.jpg)

````text
    refcnt         T1 "do_work"                                                            T2 "close"
        1            resolve(fd)                    // success
        2            o = get_and_hold(fd);          // calls hold()
        2            congested(o);                  // congested(o)=true
        1            put(o);
        1            goto retry;
        0                                                                                  close(fd);        // put()
        -            resolve(fd);                   // fails (=0, file closed)
        -            goto out;
       (!)           put(o);                        // crashes; o != NULL
                                                    // but already freed

Note: this exercise is a simplified version of a real Linux kernel vulnerability, CVE-2017-11176 (“mq_notify: double
sock_put()”), which affected the Linux kernel through version 4.11.9. In the original bug, the mq_notify() syscall failed
to set the Netlink sock pointer to NULL upon entry into its retry logic. A concurrent close() of the socket’s file descriptor
by another thread could then trigger a use-after-free in the cleanup path, leading to denial of service or potential privilege
escalation. The fix was a one-line patch: setting sock = NULL before goto retry.

1.3. IO (points 3)
A process issues a read() system call to read 12KB of data from a file. The filesystem determines that this data is
stored in the following non-contiguous disk blocks (assume 1 block = 2 sectors = 1KB):

  Offset    0-1KB 1-2KB 2-3KB 3-4KB 4-5KB 5-6KB 6-7KB 7-8KB 8-9KB 9-10KB 10-11KB 11-12KB
  block       45    46    47    50    51    52    53    60    61    70      71      72
  (blk)

The system uses 4KB pages and the page cache is initially empty and clearly you will need 3 pages for 12KB of data;

Solution. You will just need 4 bios:
            BIO1                           BIO2                            BIO3                            BIO4
blk 45 → blk 47                 blk 50 → blk 53                 blk 60 → blk 61                 blk 70 → blk 72

bio_vec page offset len         bio_vec page offset len         bio_vec page offset len         bio_vec page offset len
   #1       0    0KB 3KB           #1      0     3KB 1KB           #1        1   3KB 1KB           #1       2    1KB 3KB
                                   #2      1     0KB 3KB           #2        2   0KB 1KB

1.4. Memory consistency (points 2)
Consider the following RISC-V code executed on a multiprocessor system, where initially M[a0] = 0 and M[a1]
= 0:

     # Core 0                                                           # Core 1
     li   t0, 42                                                        loop:
     sw   t0, 0(a0)                                                       lw   t2, 0(a1)
     fence w, w                                                           beqz t2, loop
     li   t1, 1                                                           lw   t3, 0(a0)
     sw   t1, 0(a1)

Solution.
1. After Core 1 exits the loop, is it possible for t3 to hold the value 0?
   YES. Without the load-acquire, yes, t3 can hold 0. Although the fence w, w on Core 0 guarantees that the store
   to M[a0] becomes visible before the store to M[a1], Core 1 has no ordering constraint between its two loads. The
   hardware may reorder lw t3, 0(a0) before lw t2, 0(a1), causing Core 1 to read the stale value of M[a0] even
   after observing M[a1] = 1.
2. Would your answer change if the lw t2, 0(a1) instruction were replaced with lw.aq t2, 0(a1) (which has a
   load acquire semantics)?
````
