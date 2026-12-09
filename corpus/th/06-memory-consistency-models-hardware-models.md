# Memory consistency models > Hardware models

Handout: Concurrency. Part: Linux synchronization.
Slide text only; open the images in img/ when a slide is a figure.

> [!important]
> What would happen to locks and lock-free algorithms if CPUs did not execute instructions in order?

- Here we are not concerned here with the internal structure of processor designs, as they are too complex to provide a good programming model and are typically confidential.
- We are concerned with the **programmer-observable behaviour** of implementations.

## Introduction

- Depending on the memory model, programs might work non-intuitively.
- What this program is going to print?

``` c
// Thread 1           // Thread 2
x = 1;                while(done == 0) { /* loop */ }
done = 1;             print(x);
```

![](img/fig-th-10.png)

- A [memory model](https://research.swtch.com/hwmm) defines the behavior of the visibility (and consistency) of the operations done by one thread of an SMP processor from another thread. Put in another way, it determines which values can be returned by read primitives.
- A memory model is best understood in terms of possibilities that are excluded; essentially "if you write this, then the following cannot happen..."

> [!important]
> Due to **write buffering**, **speculation** and **cache coherency** of modern processors, the order in which memory accesses are seen by another thread might be different from the order in the issuing thread.

## Sequential consistency

- Defined by Leslie Lamport's in the 1979 paper: How to Make a Multiprocessor Computer That Correctly Executes Multiprocess Programs"
- Define $<_{p}$ as the program order within one thread and $<_{m}$ as the single global memory order.
- A multiprocessor is called **sequentially consistent** iff for all pairs of instructions $(I_{p,i}, I_{p,j})$ you have that $$I_{p,i} <_{p} I_{p,j} \rightarrow I_{p,i} <_{m} I_{p,j}$$
- In practice the operations of each individual processor appear in this sequence in the order **specified by its program**.

Can this program end with `r1 = 1, r2 = 0`?

 ![](img/fig-th-12-1.png)

![](img/fig-th-12-2.png)

> [!important]
> Nope! On **a sequentially consistent processor**, only six interleavings are valid

## Total Store Order

TSO models each CPU with a private FIFO store buffer; L represents serialization for atomic instructions.

![Total store order machine model](img/fig-th-12-4.png)

> [!important]
> TSO is an **abstract ordering model**, not a literal processor diagram.

On SC processors, the following program cannot end with `r1 = 0, r2 = 0`; on TSO?

![Description](img/fig-th-12-3.png)

## Partial Store Order

- PSO is a teaching model for store-store relaxation; real architectures have more detailed formal models.
- Stores to different addresses may become visible in a different order.
- Stores to the same address remain coherent.

![Partial store order machine model](img/fig-th-12-5.png)

This program can output (r1, r2) = (1,0) under PSO, while SC and TSO forbid that result.

![](img/fig-th-12-6.png)

> [!important]
> Small programs used to distinguish memory-model outcomes are called **litmus tests**.
