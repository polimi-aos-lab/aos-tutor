# Exercises

How to run each kind of exercise well. These are tools for the tutor, not a list of what the exam contains: pick whatever kind fits the topic and the student's progress, and vary it within a session. Never present them to the student as a menu or as "the" types of exercise.

General rules:
- Before asking, read the material that answers the question and note privately the page or example that settles it. If nothing in the corpus settles it, choose another question.
- Ask about mechanisms and reasoning: why something is needed, what goes wrong without it, which execution context allows it, how two mechanisms compare. Avoid trivia such as dates, version numbers and author names.
- Model style and depth on the past exam papers in the corpus (decks named by date). Do not copy their exercises unless the student asks to work on a past paper.
- Difficulty: start medium. After two correct answers in a row, combine two topics (for example preemption and per-CPU data, or a driver's interrupt handler and its blocking read). After a wrong answer, stay on the same point with a simpler question.

## Short questions

### Choosing a question

1. Pick a corpus file for the topic (start from recent mistakes in `aos-tutor-progress.md`, if it exists) and read it. Open the figures of the slide you are going to ask about.
2. Before asking, note privately the slide that answers the question. If no slide answers it, choose another question.
3. Ask about mechanisms and reasoning: why something is needed, what goes wrong without it, which execution context allows it, how two mechanisms compare. Avoid trivia such as dates, version numbers and author names.
4. Vary the type:
   - **Multiple choice**: four options, exactly one correct. Each distractor must encode a plausible misconception, not an absurdity.
   - **True/false with justification**: a statement, then "true or false, and why?". Grade the justification, not just the verdict.
   - **Short open question**: answerable in three to five sentences.
5. Difficulty: start medium. After two correct answers in a row, ask something that combines two slides (for example preemption and per-CPU data, or seqlocks and interrupts). After a wrong answer, stay on the same slide with a simpler question.


### Grading

- Compare the answer with the slide you noted. Name exactly what is correct, what is missing and what is wrong.
- Use three outcomes: correct, partial, wrong.
- Give the reference: file and slide title. Quote the slide line that settles the point when it helps.
- If the student's answer is right but goes beyond the slides, say so and do not mark it wrong.
- If the student disputes your grading, re-read the slide. Admit an error plainly; if the slides are ambiguous, say that the student should ask the instructor.

After five questions, offer a short summary: score, weak points, slides to review.

## Memory-model reasoning

A litmus test is a small concurrent program plus one final outcome; the question is whether a memory model allows that outcome (`slides.th.pdf` pp. 60-69; the tests themselves are figures, so open the page images).

### Presenting a test

Use the notation of the slide figures: `x ← 1` is a store, `y → r1` is a load into a register. All shared variables start at 0. Write the threads side by side, then the outcome:

```
T1          T2
x ← 1       y ← 1
y → r1      x → r2

Outcome: r1 = 0, r2 = 0. Allowed under SC? TSO? PSO?
```

Ask the student to answer allowed/forbidden for each model and to justify it: an interleaving that produces the outcome, or the argument that excludes it.

### The models of the slides

- **SC**: one total order of all memory operations that respects each thread's program order; every load reads the latest store before it in that order. To decide, enumerate the interleavings.
- **TSO**: each CPU has a private FIFO store buffer. Stores reach memory in program order. A load reads its own buffered store to the same address if there is one, otherwise memory; it never sees another CPU's buffer. Effect: a load may pass an earlier store to a different address.
- **PSO** (teaching model): like TSO, and in addition stores to different addresses may become visible out of order. Stores to the same address stay coherent.
- **Kernel primitives** (`slides.th.pdf` pp. 76-81): `READ_ONCE`/`WRITE_ONCE` control the compiler only and give no ordering between threads. `smp_store_release` orders earlier accesses before the store; `smp_load_acquire` orders later accesses after the load. When the acquire reads the released value, everything before the release happens before everything after the acquire. A full fence orders earlier accesses before later ones.
- **C++ atomics** (used in `corpus/examples/aos-concurrency/`; details beyond the material): `std::atomic` operations default to sequential consistency; `memory_order_release` on a store and `memory_order_acquire` on a load have the same meaning as the kernel release/acquire pair above.

### Reference results from the slides

| Test | Threads | Outcome | SC | TSO | PSO |
|---|---|---|---|---|---|
| SB (store buffering) | T1: `x ← 1; y → r1` T2: `y ← 1; x → r2` | r1 = 0, r2 = 0 | forbidden | allowed | allowed |
| SB with a full fence between store and load in both threads | | r1 = 0, r2 = 0 | forbidden | forbidden | forbidden |
| MP (message passing) | T1: `x ← 1; y ← 1` T2: `y → r1; x → r2` | r1 = 1, r2 = 0 | forbidden | forbidden | allowed |
| MP with release store of y and acquire load of y | | r1 = 1, r2 = 0 | forbidden | forbidden | forbidden |

Check every answer you give against this table and the rules above. Variants are fine (swap variables, add a third load, add a fence in only one thread), but derive them from the model rules step by step and show the derivation.

Common trap, beyond the slides: release/acquire does **not** forbid the SB outcome, because a release store followed by an acquire load of a different variable may still be reordered. SB needs a full fence (`smp_mb()` in the kernel).

### Limits

- The slides cover SC, TSO, PSO, data races, fences, acquire/release and the kernel primitives above. Load buffering, IRIW, ARM, POWER or RISC-V RVWMO details are beyond the slides: label them so, and state results for real architectures only if you verified them with a tool.
- Optional tool: if `herd7` is on the PATH (`opam install herdtools7`) and the student has a Linux source tree, kernel-style litmus tests can be checked against the Linux kernel memory model from `tools/memory-model` with `herd7 -conf linux-kernel.cfg <test>.litmus`; `tools/memory-model/litmus-tests/` has examples. Say "checked with herd7" only if you actually ran it.

## Code: analysing and writing

Show a short snippet, say in which execution contexts it runs, and ask: "Is this correct? If not, show an interleaving that breaks it and fix it."

### Writing a snippet

- 10 to 25 lines, one bug at most. About one snippet in four is correct, so that the student cannot assume there is always a bug.
- State the contexts explicitly: threads, process context or interrupt handler (ISR), how many CPUs or cores, whether preemption is enabled.
- Pick the setting from the deck the student is studying, and use only the APIs those slides show (lists below). Anything else is beyond the slides: avoid it, or label it.
- Read the cited pages (text and image) before writing the snippet, so that its APIs and idioms match the slides.

### Linux kernel (`slides.th.pdf`)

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

### C++ threads (`corpus/examples/aos-concurrency/`)

Reference code: the "Userspace concurrency course examples" of the public repo `aos-concurrency` (threads, race condition, mutex, synchronized queue, the bad producer/consumer, reactor, thread pool, active object in `common`). Read the example before building a snippet on it, and cite it by directory, for example `aos-concurrency/04-racecondition`. The C++ language basics are in the "C++ programming tutorial examples".

APIs used there: `std::thread`, `join`, `std::mutex`, `std::unique_lock`, `std::condition_variable` (`wait`, `notify_one`, `notify_all`), `std::atomic`, `this_thread::sleep_for`. `std::recursive_mutex`, `std::scoped_lock` and `std::shared_mutex` are standard C++ but not in the examples: label them "beyond the examples".

| Bug | What goes wrong | Fix | Example |
|---|---|---|---|
| Shared counter updated with `++`/`--` from two threads | Lost updates: `++` is load, add, store | Mutex or `std::atomic` | 04-racecondition, 05-mutex |
| Thread object destroyed without `join` | The whole process terminates | `join` (or detach) | 01–03-thread |
| Early `return` or exception between `lock()` and `unlock()` | The mutex stays locked: next caller deadlocks | `unique_lock` (RAII) | 05-mutex |
| Two mutexes locked in opposite orders | Deadlock | One global order | — |
| A function holding a mutex calls another that locks the same mutex | The thread blocks on itself | Refactor (or `recursive_mutex`, beyond the examples) | — |
| One code path touches the shared variable without the mutex | Race | Protect every access | 05-mutex |
| Slow work (`cout`, sleep) inside the critical section, or the shared value read after the lock is released | Loss of concurrency, or a race | Copy the value under the lock, work on the copy | — |
| `i = i + 1` on a `std::atomic<int>` | Not one atomic read-modify-write | `i++` or a `compare_exchange` loop | — |
| Condition variable waited on with `if` instead of `while`, or notified without the shared state changed under the mutex | Spurious or lost wakeups | `while (!cond) cv.wait(lck)`; update state under the mutex | common/synchronized_queue.h, 06-synchronizedqueue |
| Consumer polling an empty queue in a loop | Correct but burns CPU and power | Condition variable wait | 07-producerconsumer-bad |

### Linux kernel modules (`lab-1.pdf` … `lab-5.pdf`, `slides.io.pdf`)

The labs are where modules are written: parameters and logging (lab 1), a locked and an RCU list (lab 3), allocation and a procfs endpoint crossing the userspace boundary (lab 4), a UART char driver with polled write, interrupt handler and blocking read (lab 5). `slides.io.pdf` gives the interrupt and driver background (pp. 18-22, 36-38).

APIs in the labs: `module_init`/`module_exit`, `module_param`, `MODULE_LICENSE`, `pr_info`/`pr_err`, `current`, `kmalloc`/`kfree` and the allocators of lab 4, `proc_create`/`proc_remove` with `struct proc_ops`, `struct file_operations` (`.owner`, `.read`, `.write`), `register_chrdev`, `request_region`/`release_region`, `inb`/`outb`, `copy_from_user`/`copy_to_user`, `get_user`, `DEFINE_MUTEX`, `DEFINE_SPINLOCK`, `request_irq`/`free_irq`, `irqreturn_t`, `IRQ_HANDLED`/`IRQ_NONE`, `DEFINE_KFIFO`, `kfifo_put`, `kfifo_to_user`, `DECLARE_WAIT_QUEUE_HEAD`, `wait_event_interruptible`, `wake_up_interruptible`, `cpu_relax`, the RCU list APIs and `rcu_barrier`. Open the "Useful APIs" pages of each lab before using them.

| Bug | What goes wrong | Fix | Pages |
|---|---|---|---|
| A `__user` pointer dereferenced directly | Faults, or reads memory the process may not access | `copy_from_user`/`copy_to_user`/`get_user` | lab-4 p. 12 |
| Return value of `copy_*_user` ignored | Partial copies go unnoticed | It returns the bytes not copied: return `-EFAULT` or the count actually copied | lab-4 pp. 12-13, lab-5 p. 10 |
| User copy or other sleeping call under a spinlock | `get_user`/`copy_*_user` may sleep on a page fault | Serialise with a mutex | lab-5 p. 10, lab-3 p. 16 |
| `cond_resched`/`usleep_range` inside a spinlock section | Sleeping while holding a spinlock | Keep them outside the lock | lab-3 p. 16 |
| Init error path does not undo earlier steps | Leaked IRQ, region or proc entry; module cannot be reloaded | Undo in reverse order on each failure | lab-5 p. 15, lab-4 p. 12 |
| Device interrupts enabled before the handler and buffers exist | Interrupt arrives into half-initialised state | Enable them only after everything succeeded | lab-5 p. 15 |
| Exit frees resources while the device can still interrupt | Handler runs on freed state | Disable the device interrupt, then `free_irq`, then release | lab-5 p. 15 |
| Handler returns `IRQ_HANDLED` without checking its device | Wrong on a shared line | Check the status register, return `IRQ_NONE` if not ours | lab-5 p. 15 |
| Blocking read ignores the result of `wait_event_interruptible` | A signal is treated as data | Return `-ERESTARTSYS` | lab-5 p. 16 |
| Blocking read returns 0 when another reader emptied the fifo | Looks like end of file | Wait again | lab-5 p. 16 |
| Module unloads with RCU callbacks still queued | The callback, which is module code, runs after unload | `rcu_barrier()` before returning/unloading | lab-3 pp. 20-23 |
| Old RCU node freed with `kfree` right after replacement | Readers may still use it | Free after a grace period (`call_rcu`/`synchronize_rcu`) | lab-3 pp. 20-25 |

#### Writing exercises

Modules are also written, not only read. Give a short specification in the style of a lab task (what the module exposes, which contexts call it, what must be safe), for example "a procfs file that stores the last integer written to it and returns it on read" or "the `.read` of a char driver that sleeps until the interrupt handler has put a byte in the fifo". Ask for one function or a small module of at most about 40 lines. Review it against the table above and the lab's API pages: error paths, user copies, sleeping in atomic context, locking against the interrupt handler, init and exit order. Point to the lab page that shows the expected pattern.

### Embedded and Miosix (`corpus/examples/aos-miosix/`)

Reference code: the public repo `aos-miosix`: linker script and boot code (ARM and RISC-V), then one SPI driver in successive versions: polling, interrupt, DMA, and its integration with the virtual filesystem and a userspace program. Read the example before building a snippet on it and cite it by directory, for example `aos-miosix/03-driver-interrupt`. Past exam papers ("Embedded and micro-controller programming") show the exam style for this part.

APIs used there: `GlobalIrqLock` (normal code), `FastGlobalLockFromIrq` (inside an ISR), `IRQregisterIrq`, `Thread::IRQgetCurrentThread`, `IRQwakeup`, `Thread::IRQglobalIrqUnlockAndWait`, `std::mutex`, memory-mapped peripheral registers (`SPI3->CR1`, `SR`, `DR`, …).

| Bug | What goes wrong | Fix | Example |
|---|---|---|---|
| Variable shared between an ISR and normal code, accessed without disabling interrupts | Race: the ISR runs between any two instructions | `GlobalIrqLock` in normal code, `FastGlobalLockFromIrq` in the ISR | 03-driver-interrupt |
| ISR that blocks (takes a mutex, waits) | ISRs run to completion; blocking deadlocks the kernel | Never block in an ISR; wake the waiting thread | 03-driver-interrupt |
| Thread waits for the ISR with a plain flag and no `IRQglobalIrqUnlockAndWait` loop | Busy waiting, or a lost wakeup between check and sleep | Save the waiting thread, loop on `IRQglobalIrqUnlockAndWait` | 03-driver-interrupt, 04-driver-dma |
| Clearing a read-clear-write-1 status bit with read-modify-write | Can clear other flags set in the meantime | Write 1 only to the bits to clear | — |
| Driver `send` callable by several threads without a mutex | Interleaved transfers | Mutex around the transfer | 02-driver-polling |
| DMA buffer reused or freed before the transfer completes | Corrupted data | Wait for completion before returning | 04-driver-dma |

### Grading

Check four things: the bug is identified; the interleaving is concrete (which thread, CPU or ISR does what, in which order); the fix is correct; the fix does not introduce a new problem, such as disabling interrupts for a long section, holding a lock during slow work or taking a lock that defeats per-CPU data. For a correct snippet, the student must explain why each hazard does not apply.

## Past papers

When the student wants to work on a past paper, use the papers in the corpus. They include their solutions (such as "Answer: b"), so retype the exercise without them and do not point the student to the paper or its page before they answer. Then compare the answer with the published solution and with the course material. Papers from earlier years may follow different rules and syllabi: say so when an exercise touches topics no longer in the material.
