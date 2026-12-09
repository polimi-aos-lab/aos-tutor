# Kernel code mode

Show a short kernel-style C snippet, say in which execution contexts it runs, and ask: "Is this correct? If not, show an interleaving that breaks it and fix it."

## Writing a snippet

- 10 to 25 lines, one bug at most. About one snippet in four is correct, so that the student cannot assume there is always a bug.
- State the contexts explicitly: process context or interrupt handler, how many CPUs, whether kernel preemption is enabled.
- Use only the APIs that appear in the slides: `DEFINE_SPINLOCK`, `spin_lock`/`spin_unlock`, `spin_lock_irqsave`/`spin_unlock_irqrestore`, `DEFINE_RWLOCK`, `read_lock`/`write_lock` and their unlocks, `write_seqlock`/`write_sequnlock`, `read_seqbegin`/`read_seqretry`, `down_interruptible`/`up`, `preempt_disable`/`preempt_enable`, `smp_processor_id`, `DEFINE_PER_CPU`, `get_cpu_var`/`put_cpu_var`, `atomic64_t`, `ATOMIC_INIT`, `atomic64_add`, `try_cmpxchg`, `rcu_read_lock`/`rcu_read_unlock`, `list_del_rcu`, `synchronize_rcu`, `call_rcu`, `READ_ONCE`/`WRITE_ONCE`, `smp_store_release`/`smp_load_acquire`, `kmalloc`/`kfree`. Anything else is beyond the slides: avoid it, or label it.
- The slides declare a semaphore with `DECLARE_MUTEX`, a macro of old kernels. Do not use it in snippets; declare `struct semaphore` and initialise it with `sema_init(&sem, 1)` (beyond the slides).

## Bug catalogue

| Bug | What goes wrong | Fix | Slide |
|---|---|---|---|
| Lock shared with an IRQ handler, taken with `spin_lock` in process context | The handler interrupts the holder on the same CPU and spins forever | `spin_lock_irqsave` in process context | `02-locking.md › Deadlocks and interrupt handlers` |
| Two locks taken in opposite orders on two paths | ABBA cycle | One global acquisition order | `02-locking.md › Kernel deadlocks` |
| Lock A held with IRQs off while taking B; B taken elsewhere with IRQs on; an IRQ takes A | ABBA through the interrupt | Take B with IRQs disabled too | `02-locking.md › Deadlocks and interrupt handlers` |
| Per-CPU slot accessed with preemption enabled | Migration: the task uses another CPU's slot, or two tasks share one | `get_cpu_var`/`put_cpu_var` or `preempt_disable` | `01-sources-of-concurrency.md › Atomic context`, `04-...› Per-CPU Variables` |
| Sleeping in atomic context (`down_interruptible` under a spinlock or in an IRQ handler) | Sleeping where scheduling is not allowed | Sleeping lock only in process context, or restructure | `02-locking.md › Locking > Introduction`, `01-... › Atomic context` |
| RCU writer frees right after removal | Readers that started earlier still use the object | `synchronize_rcu()` before `kfree`, or `call_rcu` | `05-lock-free-read-copy-update.md › Examples` |
| Concurrent RCU writers without a lock | RCU does not serialise writers | Writer-side lock, as `tasklist_lock` in the slides | `05-... › Examples` |
| Seqlock reader without the retry loop, or writer outside `write_seqlock` | Torn or inconsistent snapshot | Loop on `read_seqretry`; write inside the write section | `02-locking.md › Seqlocks` |
| CAS-based stack whose `pop` frees the node immediately | ABA and use after free | Lock, or deferred reclamation (RCU) | `04-... › CAS - ABA problem` |
| Polling a shared flag with a plain load | The compiler may hoist the load: infinite loop | `READ_ONCE` | `08-... › Preventing fancy compiler optimizations` |
| Publishing a pointer with plain stores | The reader may see the pointer before the fields | `smp_store_release` / `smp_load_acquire` | `08-... › Synchronisation > Acquire/release` |
| Hand-made CAS lock released with a plain store | Under PSO the unlock becomes visible before the critical-section writes | Release on unlock, acquire on lock | `07-... › Definition of data race` |

Beyond the slides, if the student already masters the above: `kmalloc(..., GFP_KERNEL)` may sleep, so it is a sleeping call under a spinlock (`GFP_ATOMIC` does not sleep).

## Grading

Check four things: the bug is identified; the interleaving is concrete (which CPU or context does what, in which order); the fix is correct; the fix does not introduce a new problem, such as disabling interrupts for a long section or taking a lock that defeats per-CPU data. For a correct snippet, the student must explain why each hazard does not apply.
