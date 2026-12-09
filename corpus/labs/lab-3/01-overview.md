# Overview

Deck: Lab 3 — Locking and lockless reads (`lab-3.pdf`), pages 1-5.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: Lab 3 — Locking and lockless reads

![page 1](pages/p001.jpg)

````text
                                              AO$
                                              SLIDES·001

                                     ADVANCED OPERATING SYSTEMS

                    Lab 3 — Locking and lockless reads
                                          Vittorio Zaccaria
                                          Politecnico di Milano
````

## p. 2: Overview

![page 2](pages/p002.jpg)

````text
                                     Overview
````

## p. 3: What you will build

![page 3](pages/p003.jpg)

````text
What you will build
A warm-up on a provided module, then one module of your own, rewritten twice.
• Warm-up — atomics. Run a racy counter and an atomic one; explain why only one of them ends at zero.
• Checkpoint 0 — the unsafe list. Copy the scaffold: a shared list, three readers and one writer, with no
  synchronization. Read it and measure it.
• Task 1 — spinlock. Make the same file correct with one spinlock.
• Task 2 — RCU. Remove the lock: readers traverse without locking, the writer copies, publishes and reclaims.
Each step ends with a build and a checkpoint in QEMU with four vCPUs. Answer the questions on each checkpoint
slide before moving on.
The lab answers two questions: what does it take to keep a two-field invariant correct under concurrency, and what
does it cost the readers?
````

## p. 4: Set up QEMU with four vCPUs

![page 4](pages/p004.jpg)

````text
Set up QEMU with four vCPUs
A one-vCPU guest can interleave threads but cannot run them at the same time. Use either frontend from Lab 1 and
boot QEMU with four virtual CPUs.
With the host-terminal frontend:

   # Host
   T=amd64 E=full make dev-up
   T=amd64 E=full make dev-build
   T=amd64 E=full SMP=4 make dev-run

With the browser frontend, use Terminal → Run Build Task, then run the AOS: Run QEMU (4 vCPUs) task.
Inside the guest, grep -c '^processor' /proc/cpuinfo must print 4. Exit QEMU with Ctrl-] , then x .
````

## p. 5: Set up the working copy

![page 5](pages/p005.jpg)

````text
Set up the working copy
The starter is modules/lab-3-th-rcu-scaffold . Do not edit it: copy it once and work only on the copy.

   # Host
   cp -R modules/lab-3-th-rcu-scaffold modules/lab-3-th-list-work

 make dev-build finds the new directory and installs /modules/lab-3-th-list-work.ko in the guest. Edit
 modules/lab-3-th-list-work/module.c with make dev-vi F=modules/lab-3-th-list-work/module.c or from
the browser Explorer. Rebuild after every change, then boot with SMP=4 again.
All timings come from QEMU: compare them only within the same run.
````
