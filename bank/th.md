# Example questions: Concurrency (`th`)

Models of style and difficulty for the tutor. Each item gives the type, the slide that answers it, the question and a reference answer. Generate new questions in the same spirit; do not replay these verbatim.

## 1. Per-CPU data and migration (open)

Source: `corpus/th/01-sources-of-concurrency.md › When preemption is unsafe > Atomic context`

**Q.** A task saves `p = smp_processor_id()` on CPU0, writes `tux[p]`, is preempted, resumes on CPU1 and reads `tux[p]`. Using the saved index fixes the mismatch of the two calls. Why is the code still wrong, and what is the right fix?

**A.** The slot `tux[0]` belongs to CPU0, not to the task. After migration, another task running on CPU0 may legitimately modify the same slot, so the two tasks interfere. A lock would work but defeats the purpose of per-CPU data. The fix is to keep the task on one CPU for the short sequence: disable preemption (`preempt_disable`/`preempt_enable`, or `get_cpu_var`/`put_cpu_var`).

## 2. Nested interrupts and preempt_count (multiple choice)

Source: `corpus/th/01-sources-of-concurrency.md › When preemption is unsafe > Ensuring atomic context`

**Q.** Process A is in the kernel; interrupt I0 arrives and I1 nests inside I0. I1 returns. With kernel preemption enabled, can the scheduler now switch to process B?

- (a) Yes: the end of an interrupt handler is a preemption point.
- (b) No: `preempt_count` is still 1 because execution is still inside I0.
- (c) Yes, provided `TIF_NEED_RESCHED` is set.
- (d) No: kernel code can never be preempted.

**A.** (b). Each interrupt entry increments `preempt_count` and each exit decrements it; preemption is possible only when it returns to 0, after I0 also returns. (c) is the typical mistake: the flag requests a switch but does not override a nonzero count.

## 3. PREEMPT_RT (true/false)

Source: `corpus/th/01-sources-of-concurrency.md › Real-time preemption (PREEMPT_RT)`

**Q.** "In a kernel with PREEMPT_RT, a critical section protected by a spinlock can be preempted." True or false, and why?

**A.** True. PREEMPT_RT makes most spinlock-protected critical sections preemptible, and interrupt handlers become preemptible threads. The goal is lower and more predictable scheduling latency, at the price of more overhead and possibly lower throughput.

## 4. Spinlock shared with an interrupt handler (open)

Source: `corpus/th/02-locking.md › Deadlocks and interrupt handlers`

**Q.** A driver takes `spin_lock(&l)` in process context, and its interrupt handler takes the same lock. What can happen on one CPU, and how do you fix it?

**A.** The interrupt arrives while process context holds `l`; the handler spins on `l`, but the only code that can release it is the interrupted process, which cannot resume until the handler returns. The CPU locks up. Process context must use `spin_lock_irqsave`/`spin_unlock_irqrestore`, so the local interrupt cannot arrive while the lock is held.

## 5. Deadlock through an interrupt on another CPU (open)

Source: `corpus/th/02-locking.md › Deadlocks and interrupt handlers`

**Q.** CPU0 takes `red` with interrupts disabled, then requests `blue`. CPU1 holds `blue` in process context with interrupts enabled; an interrupt on CPU1 requests `red`. Is there a deadlock? What must change?

**A.** Yes: CPU0 waits for `blue` (held by the interrupted process on CPU1), and the handler on CPU1 waits for `red` (held by CPU0). The red-to-blue and blue-to-red edges form an ABBA cycle. `blue` must also be taken with interrupts disabled: a lock can be unsafe because of a dependency chain even if no interrupt handler takes it directly.

## 6. Readers and writers (multiple choice)

Source: `corpus/th/02-locking.md › Locking > Introduction`, `› Seqlocks`

**Q.** Data is read very often by many CPUs and written rarely, and the writer must never wait for readers. Which mechanism fits?

- (a) A reader-writer spinlock
- (b) A seqlock
- (c) A semaphore with count 1
- (d) A plain spinlock

**A.** (b). Seqlock writers do not wait for readers; readers check the sequence counter and retry when a write overlapped (odd or changed counter). A reader-writer lock (a) admits concurrent readers but can starve the writer; (c) and (d) serialise readers too, and (c) cannot be used where sleeping is forbidden.

## 7. jiffies_64 (open)

Source: `corpus/th/02-locking.md › Spinning locks > Seqlocks`

**Q.** Why does `get_jiffies_64()` read `jiffies_64` inside a seqlock retry loop instead of simply returning it?

**A.** On machines without an atomic 64-bit load, the read takes two halves, and the timer interrupt may update the value between them, giving a torn value. The seqlock detects an overlapping update and retries, while the writer (the timer interrupt) is never delayed by readers.

## 8. Cache ping pong and MCS (open)

Source: `corpus/th/03-locking-spinning-locks-cache-aware-spinlocks.md` (figures)

**Q.** Why does a compare-and-swap spinlock scale badly with many waiters, even though their attempts fail? How does an MCS lock avoid this?

**A.** Each CAS is a read-modify-write and needs exclusive ownership of the cache line holding the lock, so every failed attempt still moves the line between caches: the line bounces continuously. In an MCS lock, each waiter appends its own node to a queue and spins on the `locked` field of that node, which stays in its own cache. Release clears only the successor's field: one targeted transfer, FIFO handoff. Linux x86 queued spinlocks keep a CAS fast path, use a pending bit for a single waiter and build the MCS queue only when contention grows.

## 9. ABA (open)

Source: `corpus/th/04-lock-free-primitives-and-basic-problems.md › Atomics > CAS - ABA problem`

**Q.** In the lock-free stack of the slides, `pop` reads `curh = s->top` and `nexth = curh->next`, then calls `try_cmpxchg(&s->top, &curh, nexth)` and finally `kfree(curh)`. Give an interleaving with three threads that corrupts the stack.

**A.** T1 reads `curh = A`, `nexth = B` and stops before the CAS. T2 pops A and B and frees both. T3 pushes a new node, and the allocator returns A's old address. T1 resumes: `top` equals A again, so the CAS succeeds and installs B, which has been freed. The comparison is on values, so it cannot see that `top` went A → B → A. Delaying reclamation until no reader can hold the pointer (RCU) avoids it.

## 10. RCU writer (open)

Source: `corpus/th/05-lock-free-read-copy-update.md › Examples`, `› Mechanics`

**Q.** In `release_task()`, why is `synchronize_rcu()` called before `kfree(p)`? And why is `tasklist_lock` still taken if RCU is "lock-free"?

**A.** Readers inside `rcu_read_lock()` may still hold a pointer to `p` after `list_del_rcu` removed it. `synchronize_rcu()` waits for a grace period, after which every reader that started before the removal has finished; only then is freeing safe (`call_rcu` would defer it asynchronously). RCU makes readers lock-free but does not serialise writers against each other: `tasklist_lock` does that.

## 11. Store buffering (litmus)

Source: `corpus/th/06-memory-consistency-models-hardware-models.md › Total Store Order` (figure `fig-th-12-3.png`), `corpus/th/07-memory-consistency-models-taming-the-hardware.md › Fences`

**Q.** T1: `x ← 1; y → r1`. T2: `y ← 1; x → r2`. Is `r1 = 0, r2 = 0` allowed under SC? Under TSO? What changes with a fence between store and load in both threads?

**A.** SC: forbidden; in any total order the last of the four operations is a load, and both stores precede it, so that load reads 1. TSO: allowed; both stores can wait in their store buffers while the loads read 0 from memory. With a full fence after each store, each load waits for the earlier store to drain, so the outcome is forbidden again.

## 12. Message passing (litmus)

Source: `corpus/th/06-memory-consistency-models-hardware-models.md › Partial Store Order` (figure `fig-th-12-6.png`), `corpus/th/08-memory-consistency-models-taming-the-hardware-linux-kernel-support.md › Synchronisation > Acquire/release`

**Q.** T1: `x ← 1; y ← 1`. T2: `y → r1; x → r2`. Which of SC, TSO and PSO allow `r1 = 1, r2 = 0`? How do you forbid it with kernel primitives?

**A.** SC and TSO forbid it: SC keeps program order, and TSO's FIFO store buffer makes the stores visible in order. PSO allows it, because stores to different addresses may become visible out of order, so T2 can see `y = 1` before `x = 1`. Fix: `smp_store_release(&y, 1)` in T1 and `r1 = smp_load_acquire(&y)` in T2; if the acquire reads 1, the store to x happens before the load of x.

## 13. A lock that is not a lock (open)

Source: `corpus/th/07-memory-consistency-models-taming-the-hardware.md › Definition of data race`

**Q.** A lock acquires M with a CAS loop and releases it with a plain store `M = 0`. Thread 1 writes x inside the critical section; thread 2 then acquires M and reads x. Why can thread 2 read the old x on a PSO machine?

**A.** The plain store to M and the earlier store to x go to different addresses, so under PSO the unlock can become visible first. Thread 2 sees M free, acquires it and reads x before the new value arrives. The CAS makes ownership atomic but does not order the ordinary accesses: the unlock needs release semantics and the lock acquire semantics, which create the happens-before edge from the write to the read.

## 14. READ_ONCE (true/false)

Source: `corpus/th/08-memory-consistency-models-taming-the-hardware-linux-kernel-support.md › Preventing fancy compiler optimizations`

**Q.** "Replacing `while (a > 0)` with `while (READ_ONCE(a) > 0)` makes the loop see the other thread's writes and also orders them with the other thread's earlier writes." True or false?

**A.** False, only the first half holds. Without `READ_ONCE` the compiler may load `a` once before the loop and spin forever; `READ_ONCE` forces one load per test. It controls how the compiler emits the access but creates no ordering between threads: that needs acquire/release or fences.

## 15. Store-release on two architectures (open)

Source: `corpus/th/08-memory-consistency-models-taming-the-hardware-linux-kernel-support.md › Synchronisation > Store release implementation` (figure `handout.th-20241010.excalidraw.png`)

**Q.** `__smp_store_release` is `RISCV_FENCE(rw,w); WRITE_ONCE(*p, v)` on RISC-V but `barrier(); WRITE_ONCE(*p, v)` on x86. Why does x86 not need a hardware fence?

**A.** Release requires earlier loads and stores to be ordered before the releasing store. Under x86's TSO contract the hardware already keeps them in that order, so only the compiler must be stopped from moving accesses across the store: `barrier()` is a compiler barrier. RISC-V may reorder them, so it emits `fence rw,w`, which orders all earlier reads and writes before later writes.

## 16. Publishing a structure (kernel code)

Source: `corpus/th/08-memory-consistency-models-taming-the-hardware-linux-kernel-support.md › Synchronisation > Acquire/release`

**Q.** Process context on CPU0 runs the writer, CPU1 runs the reader. Is this correct?

```c
struct cfg { int limit; };
static struct cfg *gcfg;

void publish(void) {                 /* CPU0 */
    struct cfg *c = kmalloc(sizeof(*c), GFP_KERNEL);
    c->limit = 42;
    gcfg = c;
}

int read_limit(void) {               /* CPU1 */
    struct cfg *c = gcfg;
    return c ? c->limit : -1;
}
```

**A.** No. Nothing orders the store to `c->limit` before the store to `gcfg`, so CPU1 can see the new pointer and read an uninitialised `limit` (and the compiler is free to reorder or merge the plain accesses). Publish with `smp_store_release(&gcfg, c)` and read with `c = smp_load_acquire(&gcfg)`: when the acquire returns the new pointer, the initialisation happens before the dereference.
