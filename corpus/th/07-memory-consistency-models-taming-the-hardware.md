# Memory consistency models > Taming the hardware

Handout: Concurrency. Part: Linux synchronization.
Slide text only; open the images in img/ when a slide is a figure.

> [!important]
> Are there any rules for which, “if you follow these easy rules, your program will only produce results **as if by some sequentially consistent interleaving** even on PSO.”?

## Definition of data race

![](img/fig-th-13-1.png)

> [!important]
> A **data race** occurs when two conflicting ordinary accesses are not ordered by happens-before.

## Reaching for sequential consistency > Data-race-free programs

**Memory model**: specifies the observable behaviors allowed by the platform.

Matching **synchronization operations** create cross-thread ordering. Together with program order, these edges generate the **happens-before** relation. Two ordinary memory accesses **conflict** if they target the same location and at least one is a write.

**DRF discipline (software)**: a program is data-race-free if, in every sequentially consistent reference execution, every pair of conflicting ordinary accesses is ordered by happens-before.

> [!important]
> **SC-for-DRF guarantee (platform)**: every execution of a DRF program has the same observable behavior as some sequentially consistent execution.

## Reaching for sequential consistency > Fences

Fences constrain how selected operations may cross a point in the program. Used in a correct synchronization pattern, they can restore the ordering required by the algorithm.

![](img/fig-th-11.png)

> [!important]
> Such an approach restricts processors and compilers from employing necessary optimizations, resulting in degraded performance.

## Reaching for sequential consistency > Acquire/Release (of ownership) semantics

![](img/fig-th-13-3.png)

Assume a load and store pair with acquire/release semantics. In this case, it ensures that, if (2) is observed by the second thread, then (1) as surely occurred before (3).

![](img/fig-th-13-4.png)

The above program is **data-race-free** (DRF), so we can safely say that writes in one thread happen before the reads in the other thread, given the presence of the **acquire/release** pair. However, this does not enforce strict ordering between instructions ① and ②.
