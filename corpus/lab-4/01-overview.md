# Overview

Deck: Lab 4 — Kernel allocation and userspace (`lab-4.pdf`), pages 1-4.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: Lab 4 — Kernel allocation and userspace

![page 1](pages/p001.jpg)

````text
                                                   AO$
                                                   SLIDES·001

                                          ADVANCED OPERATING SYSTEMS

           Lab 4 — Kernel allocation and userspace
                           access
                                               Vittorio Zaccaria
                                               Politecnico di Milano

LAB 4 — KERNEL ALLOCATION AND USERSPACE          POLITECNICO DI MILANO   1
ACCESS
````

## p. 2: Overview

![page 2](pages/p002.jpg)

````text
                                          Overview

LAB 4 — KERNEL ALLOCATION AND USERSPACE    POLITECNICO DI MILANO   2
ACCESS
````

## p. 3: What you will build

![page 3](pages/p003.jpg)

````text
What you will build
One kernel module, written in two stages, plus one small userspace program.
• Part A — kernel memory. Allocate memory with kmalloc , vmalloc and a slab cache, and print where it lives in
  physical memory.
• Part B — the userspace boundary. Expose /proc/lab4 and move bytes between a process and the kernel with
   copy_from_user / copy_to_user , including a copy that runs into an inaccessible page.

Each stage ends with a build and a checkpoint in QEMU. Answer the questions on each checkpoint slide before
moving on.
The two parts answer two questions: does a virtual address tell you where data sits physically (A)? Can the kernel
trust a pointer that comes from a process (B)?

LAB 4 — KERNEL ALLOCATION AND USERSPACE            POLITECNICO DI MILANO                                             3
ACCESS
````

## p. 4: Set up the module

![page 4](pages/p004.jpg)

````text
Set up the module
Create a working module next to the others:

   # Host
   mkdir -p modules/lab-4-work
   printf '%s\n' 'include $(dir $(lastword $(MAKEFILE_LIST)))../common.mk' \
     > modules/lab-4-work/Makefile

Write modules/lab-4-work/module.c , starting from the Lab 1 hello module ( MODULE_LICENSE("GPL") ,
 module_init , module_exit ). make dev-build finds the directory and installs /modules/lab-4-work.ko in
the guest.
Use either frontend from Lab 1; one vCPU is enough:

   T=amd64 E=full make dev-up             # once
   T=amd64 E=full make dev-build          # after every change
   T=amd64 E=full make dev-run

Exit QEMU with Ctrl-] , then x .

LAB 4 — KERNEL ALLOCATION AND USERSPACE            POLITECNICO DI MILANO                                  4
ACCESS
````
