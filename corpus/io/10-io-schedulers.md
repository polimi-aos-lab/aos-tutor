# IO Schedulers

Deck: I/O and peripherals (`slides.io.pdf`), pages 49-51. Part: Linux High-Level Device management.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 49: IO Schedulers

![page 49](pages/p049.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > LOW LEVEL DEVICE MANAGEMENT > BLOCK DEVICES

                                                                IO Schedulers
````

## p. 50: Introduction

![page 50](pages/p050.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > LOW LEVEL DEVICE MANAGEMENT > BLOCK DEVICES > IO SCHEDULERS

Introduction
When several block requests are ready, an I/O scheduler can choose their dispatch order. Depending on the device
and workload, its goals may include:
• Reducing seeks on rotating disks by ordering nearby sectors.
• Favoring latency-sensitive reads or higher-priority I/O.
• Dividing bandwidth among competing processes or groups.
• Limiting waiting within the scheduler using dispatch deadlines, not guaranteeing hardware completion times.
````

## p. 51: Introduction

![page 51](pages/p051.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > LOW LEVEL DEVICE MANAGEMENT > BLOCK DEVICES > IO SCHEDULERS

Introduction
From single-queue schedulers to blk-mq
• Historical single-queue policies: Linus Elevator, Deadline, CFQ, Noop; Anticipatory was later removed.
• blk-mq policies: none , mq-deadline , bfq (Budget Fair Queueing), kyber .
• Available policies depend on the kernel configuration and device. Inspect
   /sys/block/<device>/queue/scheduler ; brackets mark the active one.
````
