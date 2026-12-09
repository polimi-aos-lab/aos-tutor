# Code mode

Show a short snippet, say in which execution contexts it runs, and ask: "Is this correct? If not, show an interleaving that breaks it and fix it."

## Writing a snippet

- 10 to 25 lines, one bug at most. About one snippet in four is correct, so that the student cannot assume there is always a bug.
- State the contexts explicitly: threads, process context or interrupt handler (ISR), how many CPUs or cores, whether preemption is enabled.
- Pick the setting from the deck the student is studying, and use only the APIs those slides show (lists below). Anything else is beyond the slides: avoid it, or label it.
- Read the cited pages (text and image) before writing the snippet, so that its APIs and idioms match the slides.

## Linux kernel (`slides.th.pdf`)

APIs in the slides: `DEFINE_SPINLOCK`, `spin_lock`/`spin_unlock`, `spin_lock_irqsave`/`spin_unlock_irqrestore`, `DEFINE_RWLOCK`, `read_lock`/`write_lock` and their unlocks, `write_seqlock`/`write_sequnlock`, `read_seqbegin`/`read_seqretry`, `down_interruptible`/`up`, `preempt_disable`/`preempt_enable`, `smp_processor_id`, `DEFINE_PER_CPU`, `get_cpu_var`/`put_cpu_var`, `atomic64_t`, `ATOMIC_INIT`, `atomic64_add`, `try_cmpxchg`, `rcu_read_lock`/`rcu_read_unlock`, `list_del_rcu`, `synchronize_rcu`, `call_rcu`, `READ_ONCE`/`WRITE_ONCE`, `smp_store_release`/`smp_load_acquire`, `kmalloc`/`kfree`.

The semaphore slide (p. 19) declares it with `DECLARE_MUTEX`, a macro of old kernels. Do not use it; declare `struct semaphore` and initialise it with `sema_init(&sem, 1)` (beyond the slides).

| Bug | What goes wrong | Fix | Pages |
|---|---|---|---|
| Lock shared with an IRQ handler, taken with `spin_lock` in process context | The handler interrupts the holder on the same CPU and spins forever | `spin_lock_irqsave` in process context | 21, 29 |
| Two locks taken in opposite orders on two paths | ABBA cycle | One global acquisition order | 27-28 |
| Lock A held with IRQs off while taking B; B taken elsewhere with IRQs on; an IRQ takes A | ABBA through the interrupt | Take B with IRQs disabled too | 30 |
| Per-CPU slot accessed with preemption enabled | Migration: the task uses another CPU's slot, or two tasks share one | `get_cpu_var`/`put_cpu_var` or `preempt_disable` | 8-10, 46-47 |
| Sleeping in atomic context (`down_interruptible` under a spinlock or in an IRQ handler) | Sleeping where scheduling is not allowed | Sleeping lock only in process context, or restructure | 8, 18-19 |
| RCU writer frees right after removal | Earlier readers still use the object | `synchronize_rcu()` before `kfree`, or `call_rcu` | 58-59 |
| Concurrent RCU writers without a lock | RCU does not serialise writers | Writer-side lock (`tasklist_lock` in the slides) | 59 |
| Seqlock reader without the retry loop, or writer outside `write_seqlock` | Torn or inconsistent snapshot | Loop on `read_seqretry`; write inside the write section | 25-26 |
| CAS-based stack whose `pop` frees the node immediately | ABA and use after free | Lock, or deferred reclamation (RCU) | 50-51 |
| Polling a shared flag with a plain load | The compiler may hoist the load: infinite loop | `READ_ONCE` | 78 |
| Publishing a pointer with plain stores | The reader may see the pointer before the fields | `smp_store_release` / `smp_load_acquire` | 80 |
| Hand-made CAS lock released with a plain store | Under PSO the unlock becomes visible before the critical-section writes | Release on unlock, acquire on lock | 71 |

Beyond the slides, if the student already masters the above: `kmalloc(..., GFP_KERNEL)` may sleep, so it is a sleeping call under a spinlock (`GFP_ATOMIC` does not sleep).

## C++ threads (`2_threads.pdf`)

APIs in the slides: `std::thread`, `join`, `std::mutex` (`lock`, `try_lock`, `unlock`), `std::unique_lock`, `std::recursive_mutex`, `std::scoped_lock`, `std::shared_mutex` with `std::shared_lock`, `std::atomic` (`load`, `store`, `++`, `--`, `compare_exchange_weak`, `memory_order_acquire`/`memory_order_release`), `std::condition_variable` (`wait`, `wait_for`, `notify_one`, `notify_all`), `this_thread::sleep_for`.

| Bug | What goes wrong | Fix | Pages |
|---|---|---|---|
| Shared counter updated with `++`/`--` from two threads | Lost updates: `++` is load, add, store | Mutex or `std::atomic` | 12-14, 18 |
| Thread object destroyed without `join` | The whole process terminates | `join` (or detach) | 11 |
| Early `return` between `lock()` and `unlock()` | The mutex stays locked: next caller deadlocks | `unique_lock` (RAII) | 21, 23-24 |
| Code that may throw between `lock()` and `unlock()` | Same, through the exception | `unique_lock` (RAII) | 22-24 |
| A function holding a mutex calls another that locks the same mutex | The thread blocks on itself | `recursive_mutex`, or refactor | 25-26 |
| Two mutexes locked in opposite orders | Deadlock | One order, or `scoped_lock` with both | 27-28 |
| One code path touches the shared variable without the mutex | Race | Protect every access | 29 |
| Slow work (`cout`, sleep) inside the critical section | Loss of concurrency | Copy the value under the lock, work on the copy | 30, 32 |
| Shared variable read after the lock's scope ends | Race | Copy it inside the critical section | 31-32 |
| `i = i + 1` on a `std::atomic<int>` | Not one atomic read-modify-write | `i++` or a `compare_exchange` loop | 35 |
| Consumer polling an empty queue in a loop | Correct but burns CPU and power | `condition_variable` wait | 46-48 |

## Embedded and Miosix (`3_embedded_and_rt_os_v3.pdf`)

APIs in the slides: `GlobalIrqLock` (normal code), `FastGlobalLockFromIrq` (inside an ISR), `IRQregisterIrq`/`IRQunregisterIrq`, `Thread::IRQgetCurrentThread`, `IRQwakeup`, `Thread::IRQglobalIrqUnlockAndWait`, the C++ threading API in kernel space, memory-mapped peripheral registers.

| Bug | What goes wrong | Fix | Pages |
|---|---|---|---|
| Variable shared between an ISR and normal code, accessed without disabling interrupts | Race: the ISR runs between any two instructions | `GlobalIrqLock` in normal code, `FastGlobalLockFromIrq` in the ISR | 34, 36 |
| ISR that blocks (takes a mutex, waits) | ISRs run to completion; blocking deadlocks the kernel | Never block in an ISR; wake a waiting thread instead | 31, 34, 38 |
| Clearing an `rc_w1` status bit with read-modify-write | Can clear other flags set in the meantime | Write 1 only to the bits to clear | 29-30 |
| Driver `send` callable by several threads without a mutex | Interleaved transfers | Mutex around the transfer | 45 |

## Grading

Check four things: the bug is identified; the interleaving is concrete (which thread, CPU or ISR does what, in which order); the fix is correct; the fix does not introduce a new problem, such as disabling interrupts for a long section, holding a lock during slow work or taking a lock that defeats per-CPU data. For a correct snippet, the student must explain why each hazard does not apply.
