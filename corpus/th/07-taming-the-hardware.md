# Taming the hardware

Deck: Concurrency (`slides.th.pdf`), pages 70-75. Part: Linux synchronization.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 70: Taming the hardware

![page 70](pages/p070.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS

                                                      Taming the hardware
   I MP OR TA NT — Are there any rules for which, “if you follow these easy rules, your program will only produce results as if by some
   sequentially consistent interleaving even on PSO.”?
````

## p. 71: Definition of data race

![page 71](pages/p071.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > TAMING THE HARDWARE

Definition of data race

   I MP OR TA NT — A data race occurs when two conflicting ordinary accesses are not ordered by happens-before.
````

## p. 72: Data-race-free programs

![page 72](pages/p072.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > TAMING THE HARDWARE > REACHING FOR SEQUENTIAL CONSISTENCY

Data-race-free programs
Memory model: specifies the observable behaviors allowed by the platform.
Matching synchronization operations create cross-thread ordering. Together with program order, these edges
generate the happens-before relation. Two ordinary memory accesses conflict if they target the same location and
at least one is a write.
DRF discipline (software): a program is data-race-free if, in every sequentially consistent reference execution, every
pair of conflicting ordinary accesses is ordered by happens-before.

   I MP OR TA NT — SC-for-DRF guarantee (platform): every execution of a DRF program has the same observable behavior as some
   sequentially consistent execution.
````

## p. 73: Fences

![page 73](pages/p073.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > TAMING THE HARDWARE > REACHING FOR SEQUENTIAL CONSISTENCY

Fences
Fences constrain how selected operations may cross a point in the program. Used in a correct synchronization
pattern, they can restore the ordering required by the algorithm.

   I MP OR TA NT — Such an approach restricts processors and compilers from employing necessary optimizations, resulting in
   degraded performance.
````

## p. 74: Acquire/Release (of ownership) semantics

![page 74](pages/p074.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > TAMING THE HARDWARE > REACHING FOR SEQUENTIAL CONSISTENCY

Acquire/Release (of ownership) semantics

Assume a load and store pair with acquire/release semantics. In this case, it ensures that, if (2) is observed by the
second thread, then (1) as surely occurred before (3).
````

## p. 75: Acquire/Release (of ownership) semantics

![page 75](pages/p075.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > TAMING THE HARDWARE > REACHING FOR SEQUENTIAL CONSISTENCY

Acquire/Release (of ownership) semantics

The above program is data-race-free (DRF), so we can safely say that writes in one thread happen before the reads in
the other thread, given the presence of the acquire/release pair. However, this does not enforce strict ordering
between instructions ① and ②.
````
