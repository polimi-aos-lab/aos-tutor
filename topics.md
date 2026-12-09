# Topics covered

Built from the slide PDFs of AOS 2026-2027; do not edit by hand.
Page numbers are those of the PDFs students download. After the dash: the slide titles of each file.

## Part 2: Introduction (`0_introduction.pdf`)

- `corpus/0_introduction/01-introduction.md` (pp. 1-4): Introduction — Part 2: Introduction; Introduction; Contribution to the following course ELOs; End of the introduction

## Introduction to C++ (`1_cpp.pdf`)

- `corpus/1_cpp/01-introduction-to-c.md` (pp. 1-10): Introduction to C++ — Introduction to C++; Before we begin: large software projects in C/C++; Large software projects in C/C++; Hello world in C++; Namespaces
- `corpus/1_cpp/02-function-overloading.md` (pp. 11-20): Function overloading — Function overloading; String type; References; Heap memory allocation; Exceptions; Lambda functions; Object-oriented programming; Towards classes; Classes
- `corpus/1_cpp/03-getter-and-setter-methods.md` (pp. 21-30): Getter and setter methods — Getter and setter methods; Constructors; Default constructors and initializer lists; The other three: destructors; The other three: copy constructors and operator=; More object-oriented programming: inheritance
- `corpus/1_cpp/04-more-object-oriented-programming-polymorphism.md` (pp. 31-40): More object-oriented programming: polymorphism — More object-oriented programming: polymorphism; Inheritance and polymorphism; Just because you can doesn’t mean you should; Templates: introduction; The C++ standard template library (STL); STL containers: list; STL containers: vector; STL containers: map; STL containers: smart pointers
- `corpus/1_cpp/05-write-your-own-template-functions.md` (pp. 41-42): Write your own template functions — Write your own template functions; Write your own template classes

## Multi-threaded programming in C++ (`2_threads.pdf`)

- `corpus/2_threads/01-outline.md` (pp. 1-10): Outline — Multi-threaded programming in C++; Outline; Multi-threaded programming; Introducing threads; Threads; Threads in C++; Thread examples
- `corpus/2_threads/02-joining-threads.md` (pp. 11-20): Joining threads — Joining threads; Sharing variables; Race conditions; Possible executions; Mutex; Mutual exclusion; How does a mutex work?
- `corpus/2_threads/03-mutex-pitfalls-deadlocks.md` (pp. 21-30): Mutex pitfalls: deadlocks — Mutex pitfalls: deadlocks; RAII approach to mutex locking; unique_lock example; Mutex pitfalls: more deadlocks; Recursive mutexes; Mutex pitfalls: even more deadlocks; Deadlock-avoidance algorithms; Even more mutex pitfalls
- `corpus/2_threads/04-even-more-mutex-pitfalls.md` (pp. 31-40): Even more mutex pitfalls — Even more mutex pitfalls; Reader-writer locks; Reader-writer lock example; Atomics; Condition variables; Condition variable example; Outline
- `corpus/2_threads/05-design-patterns.md` (pp. 41-50): Design patterns — Design patterns; Producer/consumer; Producer/consumer pitfalls; Active object
- `corpus/2_threads/06-active-object.md` (pp. 51-60): Active object — Active object; Reactor; Thread pool; Outline; Sequential vs. parallel programming
- `corpus/2_threads/07-sequential-vs-parallel-programming.md` (pp. 61-63): Sequential vs. parallel programming — Sequential vs. parallel programming

## Embedded and real-time operating systems (`3_embedded_and_rt_os_v3.pdf`)

- `corpus/3_embedded_and_rt_os_v3/01-embedded-and-real-time-oses.md` (pp. 1-10): Embedded and real-time OSes — Embedded and real-time operating systems; Embedded and real-time OSes; Hardware choice: microcontroller; Operating system choice: Miosix; Outline; Memory management and boot; What the hardware provides; How to use our memory map; Linker script
- `corpus/3_embedded_and_rt_os_v3/02-writing-a-linker-script-for-c.md` (pp. 11-20): Writing a linker script for C++ — Writing a linker script for C++; Booting an embedded OS; Booting a kernel written in C/C++; Assembly boot code for C++; Memory management in Miosix; Miosix without userspace (unikernel); Miosix with userspace (fluid kernel); Processes without virtual memory
- `corpus/3_embedded_and_rt_os_v3/03-memory-protection-without-virtual-mem.md` (pp. 21-30): Memory protection without virtual mem — Memory protection without virtual mem; Outline; Memory mapped I/O; Memory mapped I/O in C and C++; Bit manipulation; Numeric bit fields; Concurrency in memory mapped I/O
- `corpus/3_embedded_and_rt_os_v3/04-an-introduction-to-interrupts.md` (pp. 31-40): An introduction to interrupts — An introduction to interrupts; Concurrency with interrupts; Concurrency and the kernel; Outline; Writing device drivers
- `corpus/3_embedded_and_rt_os_v3/05-serial-peripheral-interface.md` (pp. 41-50): Serial Peripheral Interface — Serial Peripheral Interface; SPI datasheet; Polling driver; Interrupt driver SpiDriver.h; Interrupt driver
- `corpus/3_embedded_and_rt_os_v3/06-interrupt-driver.md` (pp. 51-60): Interrupt driver — Interrupt driver; DMA driver; DMA; Outline; Drivers and the virtual filesystem; The Miosix virtual filesystem
- `corpus/3_embedded_and_rt_os_v3/07-example-with-our-spi-driver.md` (pp. 61-61): Example with our SPI driver — Example with our SPI driver

## Exercises (`4_exercises.pdf`)

- `corpus/4_exercises/01-linker-script-and-boot-from-exam-23dec2016.md` (pp. 1-5): Linker script and boot (from exam 23dec2016) — Exercises; Linker script and boot (from exam 23dec2016); System-level concurrency (from exam 15jul2021); Miosix device drivers (from exam 18dec2015); Linux device drivers (part B from exam 31aug2023)

## Course introduction (`slides.admin.pdf`)

- `corpus/admin/01-overview.md` (pp. 1-15): Course intro › Overview — Course introduction; Course intro; Overview; Goals; Bird's eye view; Why Linux?; Comparison with ACSO course; Reference architectures; Timeline; Rooms; Preparing for the labs; Material and Webpage; Written exam and optional activities; Development projects; Seminars (TBD)

## Platform configuration and Boot (`slides.boot.pdf`)

- `corpus/boot/01-discoverability.md` (pp. 1-10): ACPI › Discoverability — Platform configuration and Boot; PLATFORM CONFIGURATION; ACPI; Discoverability; Introduction; Representation; Namespace; Device example (Battery); Device example (Fan)
- `corpus/boot/02-power-and-thermal-management.md` (pp. 11-14): ACPI › Power and thermal management — Power and thermal management; Background; Thermal design power
- `corpus/boot/03-the-power-management-problem.md` (pp. 15-21): ACPI › The power management problem — The power management problem; ACPI Power states; Global states; Sleep states; CPU states & device states; DVFS states; PLATFORM CONFIGURATION
- `corpus/boot/04-discoverability.md` (pp. 22-26): Device trees › Discoverability — Device trees; Discoverability; Introduction; Syntax; Interrupt controller
- `corpus/boot/05-introduction.md` (pp. 27-30): Booting › Introduction — Booting; Introduction; Booting techniques
- `corpus/boot/06-booting-a-general-purpose-linux.md` (pp. 31-34): Booting › Booting a general purpose Linux — Booting a general purpose Linux; UEFI; GUID partition table; Example disk structure
- `corpus/boot/07-booting-an-embedded-linux.md` (pp. 35-36): Booting › Booting an embedded Linux — Booting an embedded Linux; Introduction

## OS introduction (`slides.intro.pdf`)

- `corpus/intro/01-goals.md` (pp. 1-8): Definition, goals and techniques of an OS › Goals — OS introduction; Definition, goals and techniques of an OS; Goals; Definition of OS; Resource Management; Isolation and protection; Portability of applications; Extensibility
- `corpus/intro/02-resource-management.md` (pp. 9-18): Definition, goals and techniques of an OS › Resource management — Resource management; Increase CPU Utilization; Reducing latency; Process State; Process Control Block; Context switch; General criteria adopted by the OS; GPOSes; RTOSes; The real world
- `corpus/intro/03-isolation-and-protection.md` (pp. 19-21): Definition, goals and techniques of an OS › Isolation and protection — Isolation and protection; Virtual address space; Virtual memory
- `corpus/intro/04-portability-of-apps-and-extensibility.md` (pp. 22-30): Definition, goals and techniques of an OS › Portability of apps and extensibility — Portability of apps and extensibility; Introduction; System calls; System calls (Linux example); Bridge; Path lookup; File system; Other patterns
- `corpus/intro/05-general-taxonomy.md` (pp. 31-43): Architecture of OSes › General taxonomy — Architecture of OSes; General taxonomy; Introduction; Bare metal (No OS); Monolithic; Monolithic with modules; Microkernel; Hybrid; ARM CMSIS; ZEPHYR; FreeRTOS; Autosar; Unikernels

## I/O and peripherals (`slides.io.pdf`)

- `corpus/io/01-introduction.md` (pp. 1-3): System architecture and IO › Introduction — I/O and peripherals; System architecture and IO; Introduction
- `corpus/io/02-introduction.md` (pp. 4-10): System architecture and IO › Introduction — Introduction; CPU to device communication; Port I/O Instructions; Example legacy UART; Available ports; Memory-mapped IO; Available mapped devices
- `corpus/io/03-device-to-cpu-communication.md` (pp. 11-14): System architecture and IO › Device to CPU communication — Device to CPU communication; Polling; Interrupts; DMA
- `corpus/io/04-low-level-io.md` (pp. 15-17): Linux Low-Level Programming Mechanics › Low level IO — Linux Low-Level Programming Mechanics; Low level IO; Requesting access to devices
- `corpus/io/05-interrupt-management.md` (pp. 18-22): Linux Low-Level Programming Mechanics › Interrupt management — Interrupt management; Interrupt controllers; Interrupt entry; Level-triggered example; Registering an action
- `corpus/io/06-deferring-work.md` (pp. 23-30): Linux Low-Level Programming Mechanics › Deferring work — Deferring work; Idea; SoftIRQs; Tasklets; Workqueues; Repeated events; Threaded IRQs; Timers
- `corpus/io/07-introduction-to-devices-in-linux.md` (pp. 31-35): Linux High-Level Device management › Introduction to devices in Linux — Linux High-Level Device management; Introduction to devices in Linux; Device categories; Device special files; Device major and minor numbers
- `corpus/io/08-char-devices.md` (pp. 36-38): Linux High-Level Device management › Char devices — Char devices; Low level driver interface; Low level driver interface » Hands-on lab topics
- `corpus/io/09-block-devices.md` (pp. 39-48): Linux High-Level Device management › Block devices — Block devices; Introduction; Low level driver interface; Page cache to Block requests; Block requests' management
- `corpus/io/10-io-schedulers.md` (pp. 49-51): Linux High-Level Device management › IO Schedulers — IO Schedulers; Introduction
- `corpus/io/11-introduction.md` (pp. 52-59): Linux High-Level Device management › Introduction — Introduction; What is a device model?; Reusable building blocks for drivers; How subsystem cores reduce driver code; The Bus/Driver/Device triplet; Driver/Device matching; Runtime representation (Sysfs and Kobjects); Device events
- `corpus/io/12-bus-frameworks.md` (pp. 60-72): Linux High-Level Device management › Bus frameworks — Bus frameworks; The Platform bus framework; Example; Simple device matching; Device-tree-based device matching; The PCI bus framework; Logical/Physical view; Discovery; probe() method; Inspection
- `corpus/io/13-subsystem-specific-frameworks-and-classes.md` (pp. 73-79): Linux High-Level Device management › Subsystem-specific frameworks and classes — Subsystem-specific frameworks and classes; Introduction; List of frameworks; The UART framework; Device classes; Example TTY class

## System virtualisation (`slides.kvm.pdf`)

- `corpus/kvm/01-virtual-machine.md` (pp. 1-3): Introduction › Virtual machine — System virtualisation; Introduction; Virtual machine
- `corpus/kvm/02-why-a-virtual-machine.md` (pp. 4-6): Introduction › Why a virtual machine — Why a virtual machine; Terminology; Hardware vs software virtualization
- `corpus/kvm/03-software-based-virtualization.md` (pp. 7-11): Virtualization › Software based virtualization — Virtualization; Software based virtualization; Introduction; Sufficient condition; Shadow page tables
- `corpus/kvm/04-intel-processors.md` (pp. 12-14): Virtualization › Intel processors — Intel processors; Problems with pure trap and emulate
- `corpus/kvm/05-hardware-based-virtualisation.md` (pp. 15-20): Virtualization › Hardware-based virtualisation — Hardware-based virtualisation; Goals; Rationale; New instructions; Extended page tables
- `corpus/kvm/06-kvm.md` (pp. 21-29): Virtualization › KVM — KVM; Introduction; Memory overcommitment; Ballooning; Kernel same-page merging; Qemu; Emulating devices normally; Emulating devices with VIRTIO
- `corpus/kvm/07-xen-paravirtualization.md` (pp. 30-32): Virtualization › Xen Paravirtualization — Xen Paravirtualization; Introduction; The Xen hypervisor
- `corpus/kvm/08-introduction.md` (pp. 33-35): Containerization › Introduction — Containerization; Introduction; Namespaces

## slides.mcs-intro (`slides.mcs-intro.pdf`)

- `corpus/mcs-intro/01-goals-of-an-operating-system.md` (pp. 1-7): Pre-introduction on OSes › Goals of an operating system — slides.mcs-intro; Pre-introduction on OSes; Goals of an operating system; Resource Management; Isolation and protection; Portability of applications; Extensibility
- `corpus/mcs-intro/02-general-taxonomy.md` (pp. 8-18): Pre-introduction on OSes › General taxonomy — General taxonomy; Introduction; Monolithic; Figure 1: width: 200px; Monolithic with modules; Microkernel; ARM CMSIS / ZEPHYR; Autosar; Unikernels; VIRTUALISATION AND MCS
- `corpus/mcs-intro/03-preface-on-safety-critical-systems.md` (pp. 19-24): Overview › Preface on safety critical systems — Overview; Preface on safety critical systems; Safety vs security; Reliability; Diagnostic Coverage; PFH
- `corpus/mcs-intro/04-on-virtualisation-and-mixed-criticality.md` (pp. 25-41): Overview › On virtualisation and mixed-criticality — On virtualisation and mixed-criticality; Mixed safety critical system; Current challenges in industrial systems; Why; Automotive; Federated architecture; IMA; ARINC Overview; Medical/devices; Challenges (opportunities?); 𝜎(∑ 𝑔𝑖 𝑜 + ℎ) ≥ ∑ 𝜎(𝑔𝑖 ) + 𝜎(ℎ); Solutions; VIRTUALISATION AND MCS
- `corpus/mcs-intro/05-definition-of-a-virtual-machine.md` (pp. 42-44): General virtualisation concepts › Definition of a virtual machine — General virtualisation concepts; Definition of a virtual machine; Goals of a virtual machine
- `corpus/mcs-intro/06-terminology.md` (pp. 45-47): General virtualisation concepts › Terminology — Terminology; Taxonomy; Instruction sensitivity
- `corpus/mcs-intro/07-popek-and-goldberg-theorem.md` (pp. 48-50): General virtualisation concepts › Popek and Goldberg Theorem — Popek and Goldberg Theorem; Hardware vs software virtualization; VIRTUALISATION AND MCS
- `corpus/mcs-intro/08-general-idea.md` (pp. 51-54): Isolation properties › General idea — Isolation properties; General idea; Temporal isolation; “Cinque et al. - 2024 - Temporal assessment in virtualised safety critical systems, p.4”
- `corpus/mcs-intro/09-example.md` (pp. 55-61): Isolation properties › Example — Example; Spatial isolation; Fault isolation; VIRTUALISATION AND MCS; Hardware support; Main difference with respect to general purpose virtualisation: Embedded CPUs do not support virtual to physical
- `corpus/mcs-intro/10-cpu.md` (pp. 62-65): Hardware support › CPU — CPU; Goals of hardware virtualisation; Virtualisation patterns
- `corpus/mcs-intro/11-devices.md` (pp. 66-76): Hardware support › Devices — Devices; Full emulation; Paravirtualisation; Passthrough; Security issues; General solution - IOMMU; Embedded solution - IOMPU (or SMPU or XMPU…); Driver domains; A peek into hardware virtualisation for real-time MCS; VIRTUALISATION AND MCS > HARDWARE SUPPORT
- `corpus/mcs-intro/12-overview.md` (pp. 77-81): Examples › Overview — Examples; Overview; Exception levels; Privilege levels
- `corpus/mcs-intro/13-microarchitecture-virtualisation.md` (pp. 82-91): Examples › Microarchitecture virtualisation — Microarchitecture virtualisation; Trap and emulate; Generic interrupt controller; Conventional interrupt management; Virtual interrupts; Simple delegation (one shot); “You cannot prioritize IRQs nor generate virtual interrupts out of the blue. For this, you should use GIC virtualisation (see next)”; Interrupt injection; Lifecycle
- `corpus/mcs-intro/14-r-profile.md` (pp. 92-98): Examples › R Profile — R Profile; Cortex-R in the wild; Functional block diagram; Safety Critical Configurations; “†: It is not triple core redundancy.”; 2 stage MPU
- `corpus/mcs-intro/15-a-profile.md` (pp. 99-102): Examples › A Profile — A Profile; Two stage memory translation; Page directory trees
- `corpus/mcs-intro/16-device-virtualisation.md` (pp. 103-105): Examples › Device virtualisation — Device virtualisation; Recall: passthrough support; ARM SMMU Architecture
- `corpus/mcs-intro/17-risc-v.md` (pp. 106-109): Examples › RISC-V — RISC-V; Virtualisation extension; PMP, SPMP and other; Interrupt virtualisation

## slides.mcs-taxonomy (`slides.mcs-taxonomy.pdf`)

- `corpus/mcs-taxonomy/01-separation-kernels.md` (pp. 1-7): Taxonomy › Separation kernels — slides.mcs-taxonomy; Taxonomy; • Separation kernels; Separation kernels; Definition; Origins; Real world
- `corpus/mcs-taxonomy/02-open-source.md` (pp. 8-26): Taxonomy › Open Source — Open Source; Xen; Dom0-less; ‣ The hypervisor starts each domain automatically; Cache Coloring; On real-time performance; Basic scheduler API; Schedulers; NULL; ARINC 653; RTDS; Jailhouse; Introduction; • It does not perform any kind of scheduling, and simply provides static partitioning, directly allocating hardware; Demo; SeL4 CAmkES VMM; BAO
- `corpus/mcs-taxonomy/03-proprietary.md` (pp. 27-30): Taxonomy › Proprietary — Proprietary; XTRATUM Hypervisor; WindRiver Helix; Many others
- `corpus/mcs-taxonomy/04-lightweight-virtualisation.md` (pp. 31-34): Taxonomy › Lightweight virtualisation — Lightweight virtualisation; RT-CASE: Real-Time Containers for Mixed-Criticality Systems; Comparisons; Arm-based Mixed-Criticality Systems

## Processes (`slides.proc.pdf`)

- `corpus/proc/01-introduction.md` (pp. 1-8): Tasks in Linux › Introduction — Processes; Tasks in Linux; Introduction; The task concept; Internal structures; Memory map; Task state; Data structures
- `corpus/proc/02-task-hierarchy.md` (pp. 9-13): Tasks in Linux › Task hierarchy — Task hierarchy; Task creation; The init task; System V; System D
- `corpus/proc/03-introduction.md` (pp. 14-20): Task scheduling in Linux › Introduction — Task scheduling in Linux; Introduction; Task switch; Scheduling Classes; Fair scheduling policies; Scheduling Classes (priority π); Linux run queues
- `corpus/proc/04-completely-fair-scheduling.md` (pp. 21-26): Task scheduling in Linux › Completely Fair Scheduling — Completely Fair Scheduling; Idea; Timeslice; Virtual run-time; Time accounting; Problems
- `corpus/proc/05-eevdf.md` (pp. 27-30): Task scheduling in Linux › EEVDF — EEVDF; Introduction; Virtual time and eligibility; Virtual deadline
- `corpus/proc/06-enforcing-additional-fairness.md` (pp. 31-37): Task scheduling in Linux › Enforcing additional fairness — Enforcing additional fairness; CGroups; Load balancing; Compute topology; Scheduling domains; Algorithm

## Course projects (`slides.proj.pdf`)

- `corpus/proj/01-introduction.md` (pp. 1-21): Course projects › Introduction — Course projects; Introduction; An optional opportunity; Why undertake a project?; What can become an AOS project?; Work originating in another context; Who decides; Reusing AOS work in another course; Proposal and approval; • A timely proposal is approved unless the instructor sends an explicit, reasoned rejection by January 10, 2027 at; Group projects; If a proposal is rejected; What must be shared; Final submission and viva scheduling; The AOS report; The mandatory viva; What the viva evaluates; Discussing engineering choices; Use of AI-assisted tools; What you can expect from us
- `corpus/proj/02-project-inspirations.md` (pp. 22-29): Course projects › Project inspirations — Project inspirations; Linux Drivers for a peripheral of your choice; Observe and explain operating-system behaviour; Concurrency and memory ordering; Virtual memory and process isolation; Emulate a hardware/software interface; Boot, platform discovery, and system debugging; Extend existing system software

## Concurrency (`slides.th.pdf`)

- `corpus/th/01-sources-of-concurrency.md` (pp. 1-15): Linux kernel space concurrency › Sources of concurrency — Concurrency; Linux kernel space concurrency; Sources of concurrency; Motivation; No Kernel Preemption; Kernel Preemption; Linux Preemption points; Atomic context; Ensuring atomic context; Real-time preemption (PREEMPT_RT)
- `corpus/th/02-locking.md` (pp. 16-30): Linux synchronization › Locking — Linux synchronization; Locking; Introduction; Sleeping locks; Basic spinlocks; IRQ variants; Theoretical implementation; Practical implementation (RISC-V); Readwrite locks; Seqlocks; Kernel deadlocks; Deadlocks and interrupt handlers
- `corpus/th/03-cache-aware-spinlocks.md` (pp. 31-44): Linux synchronization › Cache aware spinlocks — Cache aware spinlocks; The cache ping pong problem; Basic Idea; Basic C data structures; …; Linux queued spinlocks (x86)
- `corpus/th/04-primitives-and-basic-problems.md` (pp. 45-51): Linux synchronization › Primitives and basic problems — Primitives and basic problems; Per-CPU Variables; Atomics; CAS - ABA problem
- `corpus/th/05-read-copy-update.md` (pp. 52-59): Linux synchronization › Read copy update — Read copy update; Introduction; Idea; List example; Mechanics; Examples
- `corpus/th/06-hardware-models.md` (pp. 60-69): Linux synchronization › Hardware models — Hardware models; Introduction; Sequential consistency; Total Store Order; Partial Store Order
- `corpus/th/07-taming-the-hardware.md` (pp. 70-75): Linux synchronization › Taming the hardware — Taming the hardware; Definition of data race; Data-race-free programs; Fences; Acquire/Release (of ownership) semantics
- `corpus/th/08-linux-kernel-support.md` (pp. 76-81): Linux synchronization › Linux kernel support — Linux kernel support; Introduction; Preventing fancy compiler optimizations; Synchronisation; Acquire/release; Store release implementation

## Memory virtualisation (`slides.vm.pdf`)

- `corpus/vm/01-the-virtual-address-space.md` (pp. 1-4): Linux Memory Mechanics › The virtual address space — Memory virtualisation; Linux Memory Mechanics; The virtual address space; Kernel memory layout
- `corpus/vm/02-process-address-space.md` (pp. 5-16): Linux Memory Mechanics › Process Address Space — Process Address Space; Motivation; Virtual memory areas; Example process maps; smem; Page fault; find_vma; handle_mm_fault; handle_pte_fault; Example; Explicit mapping
- `corpus/vm/03-kernel-address-space.md` (pp. 17-25): Linux Memory Mechanics › Kernel address space — Kernel address space; Kmalloc; Get free pages; Recall on NUMA architectures; Alloc pages; Vmalloc; Rationale; The Slab allocator
- `corpus/vm/04-the-physical-address-space.md` (pp. 26-29): Linux Memory Mechanics › The physical address space — The physical address space; Introduction; Kernel space use; User space use
- `corpus/vm/05-zonal-page-allocation.md` (pp. 30-33): Linux Memory Mechanics › Zonal page allocation — Zonal page allocation; Introduction; Zones; Zonal buddy allocator
- `corpus/vm/06-user-space-page-caching-page-cache.md` (pp. 34-42): Linux Memory Mechanics › User space page caching (Page cache) — User space page caching (Page cache); Introduction; Forward mapping (file to page); Reverse mapping (page to VMA); When page reclaim is needed; Basic idea (Corbato's clock); Algorithm; Working set; Refault distance

## Lab 1 — Kernel development and debugging (`lab-1.pdf`)

- `corpus/lab-1/01-overview.md` (pp. 1-5): Overview — Lab 1 — Kernel development and debugging; Overview; What you will build; Set up the environment; Set up the working module
- `corpus/lab-1/02-part-a-a-module-and-its-parameters.md` (pp. 6-11): Part A — A module and its parameters — Part A — A module and its parameters; A1 · Task: build, load and remove the starter; A1 · Useful APIs; A1 · Checkpoint; A2 · Task: validate and update the parameter; A2 · Checkpoint
- `corpus/lab-1/03-part-b-when-kernel-code-fails.md` (pp. 12-16): Part B — When kernel code fails — Part B — When kernel code fails; B · An error return is not an oops; B · Oops and panic; B1 · Task: read an oops report; B1 · Checkpoint
- `corpus/lab-1/04-part-c-the-kernel-under-gdb.md` (pp. 17-30): Part C — The kernel under GDB — Part C — The kernel under GDB; C · Where GDB attaches; C · Useful GDB commands; C1 · Task: stop the system call that loads your module; C1 · Task: inspect the caller and its arguments; C1 · Checkpoint; C2 · Task: from the syscall to your init and back; C2 · Checkpoint; C3 · Task: stop a timer callback before it runs; C3 · Checkpoint; C4 · Optional task: find the list bug after the panic; C4 · Post-fault GDB session; C4 · Checkpoint; Browser frontend: graphical debugging
- `corpus/lab-1/05-wrap-up.md` (pp. 31-33): Wrap-up — Wrap-up; Done when; Further reading

## Lab 2 — System-wide tracing (`lab-2.pdf`)

- `corpus/lab-2/01-overview.md` (pp. 1-5): Overview — Lab 2 — System-wide tracing; Overview; What you will build; Set up the guest; Tracepoints, events and buffers
- `corpus/lab-2/02-part-a-syscall-events.md` (pp. 6-10): Part A — Syscall events — Part A — Syscall events; A1 · Task: trace the file syscalls of cat; A1 · Useful tracefs files; A1 · Record only the workload; A1 · Checkpoint
- `corpus/lab-2/03-part-b-function-graph.md` (pp. 11-14): Part B — Function graph — Part B — Function graph; B1 · Task: the call tree of do_sendfile; B1 · Useful tracefs files; B1 · Checkpoint
- `corpus/lab-2/04-part-c-recording-with-perf.md` (pp. 15-19): Part C — Recording with perf — Part C — Recording with perf; Record now, inspect afterwards; C1 · Task: record, list, aggregate; C1 · Useful perf options; C1 · Checkpoint
- `corpus/lab-2/05-wrap-up.md` (pp. 20-21): Wrap-up — Wrap-up; Done when

## Lab 3 — Locking and lockless reads (`lab-3.pdf`)

- `corpus/lab-3/01-overview.md` (pp. 1-5): Overview — Lab 3 — Locking and lockless reads; Overview; What you will build; Set up QEMU with four vCPUs; Set up the working copy
- `corpus/lab-3/02-warm-up-atomics.md` (pp. 6-9): Warm-up — atomics — Warm-up — atomics; W · Task: run the counter demo; W · Checkpoint; W · Optional: look at the generated code
- `corpus/lab-3/03-checkpoint-0-the-unsafe-list.md` (pp. 10-14): Checkpoint 0 — The unsafe list — Checkpoint 0 — The unsafe list; C0 · The shared list; C0 · Read the scaffold; C0 · Parameters and output; C0 · Checkpoint
- `corpus/lab-3/04-task-1-spinlock.md` (pp. 15-17): Task 1 — Spinlock — Task 1 — Spinlock; T1 · Task: protect the list with one lock; T1 · Checkpoint
- `corpus/lab-3/05-task-2-rcu.md` (pp. 18-25): Task 2 — RCU — Task 2 — RCU; T2 · Idea: copy, publish, reclaim; T2 · Task: lockless readers, copy-publish-reclaim writer; • change the label to variant=rcu .; T2 · Useful APIs; The callback is module code. rcu_barrier() returns after every RCU callback queued so far has run: without it, a; T2 · Inside list_replace_rcu; T2 · Checkpoint
- `corpus/lab-3/06-wrap-up.md` (pp. 26-28): Wrap-up — Wrap-up; Compare the variants; Done when

## Lab 4 — Kernel allocation and userspace (`lab-4.pdf`)

- `corpus/lab-4/01-overview.md` (pp. 1-4): Overview — Lab 4 — Kernel allocation and userspace; Overview; What you will build; Set up the module
- `corpus/lab-4/02-part-a-kernel-pages-and-objects.md` (pp. 5-10): Part A — Kernel pages and objects — Part A — Kernel pages and objects; A1 · Task: four pages, two allocators; A1 · Useful APIs; A1 · Checkpoint; A2 · Task: a slab cache with a constructor; A2 · Checkpoint
- `corpus/lab-4/03-part-b-crossing-the-userspace-boundary.md` (pp. 11-17): Part B — Crossing the userspace boundary — Part B — Crossing the userspace boundary; B1 · Task: a procfs endpoint; B1 · Specification of receive and send; B1 · Checkpoint; B2 · Task: a copy that runs into an inaccessible page; B2 · Build and run; B2 · Checkpoint
- `corpus/lab-4/04-wrap-up.md` (pp. 18-19): Wrap-up — Wrap-up; Done when

## Lab 5 — Writing a UART driver for Linux (`lab-5.pdf`)

- `corpus/lab-5/01-overview.md` (pp. 1-5): Overview — Lab 5 — Writing a UART driver for Linux; Overview; What you will build; The driver we are going to build; Set up the module and COM2
- `corpus/lab-5/02-part-a-polled-transmit.md` (pp. 6-12): Part A — Polled transmit — Part A — Polled transmit; The 16550 UART; The 16550 registers; A1 · Task: claim the ports, register the device; A2 · Task: a polled write; A · Checkpoint; A · Questions
- `corpus/lab-5/03-part-b-interrupt-driven-receive.md` (pp. 13-18): Part B — Interrupt-driven receive — Part B — Interrupt-driven receive; Driver architecture; B1 · Task: an interrupt handler; B2 · Task: a blocking read; B · Checkpoint; B · Questions
- `corpus/lab-5/04-part-c-use-the-driver.md` (pp. 19-21): Part C — Use the driver — Part C — Use the driver; C · Task: profile the driver, export the profile; C · Checkpoint
- `corpus/lab-5/05-wrap-up.md` (pp. 22-24): Wrap-up — Wrap-up; Done when; Linkography
