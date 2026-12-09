# Hardware models

Deck: Concurrency (`slides.th.pdf`), pages 60-69. Part: Linux synchronization.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 60: Hardware models

![page 60](pages/p060.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS

                                                          Hardware models
   I MP OR TA NT — What would happen to locks and lock-free algorithms if CPUs did not execute instructions in order?

• Here we are not concerned here with the internal structure of processor designs, as they are too complex to
  provide a good programming model and are typically confidential.
• We are concerned with the programmer-observable behaviour of implementations.
````

## p. 61: Introduction

![page 61](pages/p061.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > HARDWARE MODELS

Introduction
• Depending on the memory model, programs might work non-intuitively.
• What this program is going to print?

   // Thread 1                         // Thread 2
   x = 1;                              while(done == 0) { /* loop */ }
   done = 1;                           print(x);
````

## p. 62: Introduction

![page 62](pages/p062.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > HARDWARE MODELS

Introduction

• A memory model defines the behavior of the visibility (and consistency) of the operations done by one thread of an
  SMP processor from another thread. Put in another way, it determines which values can be returned by read
  primitives.
• A memory model is best understood in terms of possibilities that are excluded; essentially “if you write this, then
  the following cannot happen…”

   I MP OR TA NT — Due to write buffering, speculation and cache coherency of modern processors, the order in which memory
   accesses are seen by another thread might be different from the order in the issuing thread.
````

## p. 63: Sequential consistency

![page 63](pages/p063.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > HARDWARE MODELS

Sequential consistency
• Defined by Leslie Lamport’s in the 1979 paper: How to Make a Multiprocessor Computer That Correctly Executes
  Multiprocess Programs“
• Define < as the program order within one thread and < as the single global memory order.
              𝑝                                                              𝑚

• A multiprocessor is called sequentially consistent iff for all pairs of instructions (𝐼𝑝,𝑖 , 𝐼𝑝,𝑗 ) you have that 𝐼𝑝,𝑖 <
                                                                                                                        𝑝
  𝐼𝑝,𝑗 → 𝐼𝑝,𝑖 < 𝐼𝑝,𝑗
                  𝑚
• In practice the operations of each individual processor appear in this sequence in the order specified by its
  program.
````

## p. 64: Sequential consistency

![page 64](pages/p064.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > HARDWARE MODELS

Sequential consistency
Can this program end with r1 = 1, r2 = 0 ?
````

## p. 65: Sequential consistency

![page 65](pages/p065.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > HARDWARE MODELS

Sequential consistency

   I MP OR TA NT — Nope! On a sequentially consistent processor, only six interleavings are valid
````

## p. 66: Total Store Order

![page 66](pages/p066.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > HARDWARE MODELS

Total Store Order
TSO models each CPU with a private FIFO store buffer; L represents serialization for atomic instructions.

                                                            Figure 16: Total store order machine model

   I MP OR TA NT — TSO is an abstract ordering model, not a literal processor diagram.
````

## p. 67: Total Store Order

![page 67](pages/p067.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > HARDWARE MODELS

Total Store Order
On SC processors, the following program cannot end with r1 = 0, r2 = 0 ; on TSO?

                                                                      Figure 17: Description
````

## p. 68: Partial Store Order

![page 68](pages/p068.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > HARDWARE MODELS

Partial Store Order
• PSO is a teaching model for store-store relaxation; real architectures have more detailed formal models.
• Stores to different addresses may become visible in a different order.
• Stores to the same address remain coherent.

                                                           Figure 18: Partial store order machine model
````

## p. 69: Partial Store Order

![page 69](pages/p069.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > HARDWARE MODELS

Partial Store Order
This program can output (r1, r2) = (1,0) under PSO, while SC and TSO forbid that result.

   I MP OR TA NT — Small programs used to distinguish memory-model outcomes are called litmus tests.
````
