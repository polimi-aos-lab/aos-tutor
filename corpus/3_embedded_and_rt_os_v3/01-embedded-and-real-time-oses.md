# Embedded and real-time OSes

Deck: Embedded and real-time operating systems (`3_embedded_and_rt_os_v3.pdf`), pages 1-10.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: Embedded and real-time operating systems

![page 1](pages/p001.jpg)

````text
 DIPARTIMENTO DI ELETTRONICA,
INFORMAZIONE E BIOINGEGNERIA

                                Advanced Operating Systems

  Embedded and real-time operating systems

                                      Federico Terraneo federico.terraneo@polimi.it
````

## p. 2: Embedded and real-time OSes

![page 2](pages/p002.jpg)

````text
Embedded and real-time OSes
In this part of the course we’ll address real-time and
embedded operating systems
•
    From the point of view of an embedded developer

Different experience compared to mainstream OSes
•
    The embedded hardware you’re using has usually just been
    designed by your hardware colleagues
•
    You don’t begin by installing the OS, you begin by porting the
    OS to your brand new board
    ➔
        Need to write code to make the kernel boot
    ➔
        Need to write missing device drivers
````

## p. 3: Hardware choice: microcontroller

![page 3](pages/p003.jpg)

````text
Hardware choice: microcontroller
•
    CPU + memories + peripherals all in a single chip
•
    Optimized architectures for real-time / low-cost / low-energy
    ➔
        No MMU → there can’t be TLB misses no swapping, copy-on-write
    ➔
        Often no cache → deterministic memory access
    ➔
        Vectored interrupt controllers → deterministic interrupt latencies
    ➔
        Memory-mapped FLASH memories → can boot in milliseconds
•
    Introduce specific challenges for programmers
    ➔
        Forget about virtual memory, everything including applications
        runs in physical addresses
    ➔
        Often very little memory (KB to MB)
    ➔
        Often single-core and “slow” CPU (1 .. 500MHz)
    ➔
        Memory-mapped FLASH → how to do eXecute-In-Place (XIP)?
````

## p. 4: Operating system choice: Miosix

![page 4](pages/p004.jpg)

````text
Operating system choice: Miosix
•
    Embedded / Real-time OS written in C++
•
    Targeting microcontrollers
•
    Developed at Politecnico di Milano
•
    Only some aspects in those slides are Miosix-specific though,
    many concepts apply generally to all embedded kernels
Miosix is a fluid kernel [1], a blend of two kernel
architectures: monolithic and unikernel
•
    Userspace support is a compile-time option
    ➔
        If userspace disabled, becomes unikernel: applications and kernel
        in the same firmware and address space
    ➔
        If userspace enabled, can load executable files (ELF format),
        provides memory protection
    ➔
        Miosix is POSIX-compliant twice, in uerspace and in kernelspace
````

## p. 5: Operating system choice: Miosix

![page 5](pages/p005.jpg)

````text
Operating system choice: Miosix
 We’ll focus on
 •
     Memory
     management
 •
     Boot
 •
     Device drivers
 •
     Virtual filesystem
````

## p. 6: Outline

![page 6](pages/p006.jpg)

````text
Outline
Introduction
Memory management and boot
•
    Linker script and startup code
•
    Memory management in Miosix
Device drivers
•
    Memory-mapped I/O
•
    Concurrency towards hardware
•
    Writing drivers: Polling, interrupt and DMA
Filesystem
•
    The Miosix virtual filesystem
````

## p. 7: Memory management and boot

![page 7](pages/p007.jpg)

````text
Memory management and boot
Most of the code you’ve written so far lived in a process
 •
     No need to care about
     where it end up in memory
 •
     The kernel through the
     abstraction of virtual
     memory and hardware
     through the MMU took care
     of that for you

 Different perspective now
 •
     Here you’re in charge of first
     booting the kernel
 •
     And even after that you still
     won’t have an MMU
````

## p. 8: What the hardware provides

![page 8](pages/p008.jpg)

````text
    What the hardware provides
•
     Every microcontroller provides a different
     physical memory map with memory regions
     for                                        Example Memory map
     ➔
         Nonvolatile Flash memory                                    0xFFFFFFFF

     ➔
         Volatile RAM memory
                                                       Peripherals
     ➔
         Peripherals (Memory-mapped I/O devices)
     ➔
         There could be external (off-chip) memories                 0x40000000

            Their address depends on how the                         0x2001FFFF
            hardware designer made the board
                                                          RAM
            Even two boards with the same                            0x20000000
            microcontroller could have different
            memory maps                                              0x080FFFFF

     ➔
         Part of the address space is unmapped           Flash
                                                                     0x08000000
            Accessing it triggers a fault interrupt
````

## p. 9: How to use our memory map

![page 9](pages/p009.jpg)

````text
    How to use our memory map
•
     Most microcontrollers are optimized for
     executing code directly from the Flash
                                                        Example Memory map
     ➔
         Harvard architecture
                                                                      0xFFFFFFFF
     ➔
         Faster boot (no program copy to RAM at boot)
•
     Flash writes are slow and subject to wear          Peripherals
     ➔
         Must use RAM for read-write variables
We need to build our kernel so that                                   0x40000000

                                                                      0x2001FFFF
•
     Kernel code is linked to reside in the
     addresses of the Flash (XIP)                          RAM
                                                                      0x20000000
•
     Kernel global variables, stacks, heap are
     linked to reside in the addresses of RAM
                                                                      0x080FFFFF

                                                          Flash
•
     We’ll see how to deal with processes and                         0x08000000
     memory protection when we get there
````

## p. 10: Linker script

![page 10](pages/p010.jpg)

````text
Linker script
The address of each function/global variable is chosen by
the linker
•
    Linkers support a script syntax to specify the memory map
•
    For processes in virtual memory environments a default linker
    script is used, for physical memory you must provide one
````
