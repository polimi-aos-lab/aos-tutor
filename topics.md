# Topics covered

Generated from the AOS 2026-2027 slides; do not edit by hand.
Each file holds one section of a handout; the slide titles it contains follow the dash.

## Concurrency (`th`)

### Linux kernel space concurrency

- `corpus/th/01-sources-of-concurrency.md`: Sources of concurrency — Motivation; No Kernel Preemption; Kernel Preemption; Linux Preemption points; When preemption is unsafe > Atomic context; When preemption is unsafe > Ensuring atomic context; Real-time preemption (PREEMPT_RT)

### Linux synchronization

- `corpus/th/02-locking.md`: Locking — Locking > Introduction; Sleeping locks; Spinning locks > Basic spinlocks; Spinning locks > Basic spinlocks > IRQ variants; Spinning locks > Basic spinlocks > Theoretical implementation; Spinning locks > Basic spinlocks > Practical implementation (RISC-V); Spinning locks > Readwrite locks; Spinning locks > Seqlocks; Kernel deadlocks; Deadlocks and interrupt handlers
- `corpus/th/03-locking-spinning-locks-cache-aware-spinlocks.md`: Locking > Spinning locks > Cache aware spinlocks — The cache ping pong problem; MCS locks > Basic Idea; MCS locks > Basic C data structures; ...; MCS locks > Linux queued spinlocks (x86)
- `corpus/th/04-lock-free-primitives-and-basic-problems.md`: Lock-free > Primitives and basic problems — Per-CPU Variables; Atomics; Atomics > CAS - ABA problem
- `corpus/th/05-lock-free-read-copy-update.md`: Lock-free > Read copy update — Introduction; Idea; List example; Mechanics; Examples
- `corpus/th/06-memory-consistency-models-hardware-models.md`: Memory consistency models > Hardware models — Introduction; Sequential consistency; Total Store Order; Partial Store Order
- `corpus/th/07-memory-consistency-models-taming-the-hardware.md`: Memory consistency models > Taming the hardware — Definition of data race; Reaching for sequential consistency > Data-race-free programs; Reaching for sequential consistency > Fences; Reaching for sequential consistency > Acquire/Release (of ownership) semantics
- `corpus/th/08-memory-consistency-models-taming-the-hardware-linux-kernel-support.md`: Memory consistency models > Taming the hardware > Linux kernel support — Introduction; Preventing fancy compiler optimizations; Synchronisation; Synchronisation > Acquire/release; Synchronisation > Store release implementation
