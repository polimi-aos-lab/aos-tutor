# Litmus mode

A litmus test is a small concurrent program plus one final outcome; the question is whether a memory model allows that outcome (`slides.th.pdf` pp. 60-69; the tests themselves are figures, so open the page images).

## Presenting a test

Use the notation of the slide figures: `x ← 1` is a store, `y → r1` is a load into a register. All shared variables start at 0. Write the threads side by side, then the outcome:

```
T1          T2
x ← 1       y ← 1
y → r1      x → r2

Outcome: r1 = 0, r2 = 0. Allowed under SC? TSO? PSO?
```

Ask the student to answer allowed/forbidden for each model and to justify it: an interleaving that produces the outcome, or the argument that excludes it.

## The models of the slides

- **SC**: one total order of all memory operations that respects each thread's program order; every load reads the latest store before it in that order. To decide, enumerate the interleavings.
- **TSO**: each CPU has a private FIFO store buffer. Stores reach memory in program order. A load reads its own buffered store to the same address if there is one, otherwise memory; it never sees another CPU's buffer. Effect: a load may pass an earlier store to a different address.
- **PSO** (teaching model): like TSO, and in addition stores to different addresses may become visible out of order. Stores to the same address stay coherent.
- **Kernel primitives** (`slides.th.pdf` pp. 76-81): `READ_ONCE`/`WRITE_ONCE` control the compiler only and give no ordering between threads. `smp_store_release` orders earlier accesses before the store; `smp_load_acquire` orders later accesses after the load. When the acquire reads the released value, everything before the release happens before everything after the acquire. A full fence orders earlier accesses before later ones.
- **C++ atomics** (used in `corpus/aos-concurrency/`; details beyond the material): `std::atomic` operations default to sequential consistency; `memory_order_release` on a store and `memory_order_acquire` on a load have the same meaning as the kernel release/acquire pair above.

## Reference results from the slides

| Test | Threads | Outcome | SC | TSO | PSO |
|---|---|---|---|---|---|
| SB (store buffering) | T1: `x ← 1; y → r1` T2: `y ← 1; x → r2` | r1 = 0, r2 = 0 | forbidden | allowed | allowed |
| SB with a full fence between store and load in both threads | | r1 = 0, r2 = 0 | forbidden | forbidden | forbidden |
| MP (message passing) | T1: `x ← 1; y ← 1` T2: `y → r1; x → r2` | r1 = 1, r2 = 0 | forbidden | forbidden | allowed |
| MP with release store of y and acquire load of y | | r1 = 1, r2 = 0 | forbidden | forbidden | forbidden |

Check every answer you give against this table and the rules above. Variants are fine (swap variables, add a third load, add a fence in only one thread), but derive them from the model rules step by step and show the derivation.

Common trap, beyond the slides: release/acquire does **not** forbid the SB outcome, because a release store followed by an acquire load of a different variable may still be reordered. SB needs a full fence (`smp_mb()` in the kernel).

## Limits

- The slides cover SC, TSO, PSO, data races, fences, acquire/release and the kernel primitives above. Load buffering, IRIW, ARM, POWER or RISC-V RVWMO details are beyond the slides: label them so, and state results for real architectures only if you verified them with a tool.
- Optional tool: if `herd7` is on the PATH (`opam install herdtools7`) and the student has a Linux source tree, kernel-style litmus tests can be checked against the Linux kernel memory model from `tools/memory-model` with `herd7 -conf linux-kernel.cfg <test>.litmus`; `tools/memory-model/litmus-tests/` has examples. Say "checked with herd7" only if you actually ran it.
