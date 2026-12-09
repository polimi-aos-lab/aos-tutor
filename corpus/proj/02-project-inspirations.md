# Project inspirations

Deck: Course projects (`slides.proj.pdf`), pages 22-29. Part: Course projects.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 22: Project inspirations

![page 22](pages/p022.jpg)

````text
COURSE PROJECTS > AOS LAB

                                Project inspirations
````

## p. 23: Linux Drivers for a peripheral of your choice

![page 23](pages/p023.jpg)

````text
COURSE PROJECTS > AOS LAB > PROJECT INSPIRATIONS

Linux Drivers for a peripheral of your choice
• I2C (shared serial bus w/clock) Sensor Drivers
  ‣ Temperature, humidity, light sensors
  ‣ Accelerometers and IMUs
  ‣ I2C-based displays
• USB Device Drivers
  ‣ USB-to-Serial adapters
  ‣ HID devices (keyboards, mice, game controllers)
  ‣ USB storage devices (block device drivers)
• SPI displays, sensors
• PCI peripherals - The world is yours to explore!
Good sources where you can find such sensors: Adafruit,
you might also need an I2C/SPI to usb adapter.
````

## p. 24: Observe and explain operating-system behaviour

![page 24](pages/p024.jpg)

````text
COURSE PROJECTS > AOS LAB > PROJECT INSPIRATIONS

Observe and explain operating-system behaviour
Possible starting points                                                         Mechanisms to understand
• Trace scheduling, system calls, page faults, or block I/                       • Run queues, preemption, and context switches
  O
                                                                                 • User/kernel transitions
• Compare CPU-bound and I/O-bound workloads
                                                                                 • Interrupt and wake-up paths
• Investigate wake-up or interrupt latency
                                                                                 • Measurement overhead
• Build a small visualisation based on ftrace , perf ,
                                                                                 • The difference between an observed correlation and its
  or eBPF data
                                                                                   cause
• Analyse a real performance anomaly
````

## p. 25: Concurrency and memory ordering

![page 25](pages/p025.jpg)

````text
COURSE PROJECTS > AOS LAB > PROJECT INSPIRATIONS

Concurrency and memory ordering
Possible starting points                                                         Mechanisms to understand
• Reproduce priority inversion, starvation, or a deadlock                        • Scheduling and preemption
• Compare mutexes, spinlocks, and lock-free solutions                            • Atomicity and visibility
• Measure false sharing and cache contention                                     • Memory barriers and language memory models
• Implement and analyse a producer–consumer system                               • Cache coherence
• Reproduce memory-ordering litmus tests                                         • Progress, fairness, and blocking guarantees

   I MP OR TA NT — The interesting question is not only whether the program works, but why it is correct under all relevant
   executions.
````

## p. 26: Virtual memory and process isolation

![page 26](pages/p026.jpg)

````text
COURSE PROJECTS > AOS LAB > PROJECT INSPIRATIONS

Virtual memory and process isolation
Possible starting points                                                         Mechanisms to understand
• Observe page faults, copy-on-write, or memory                                  • Page tables, TLBs, and page faults
  pressure
                                                                                 • Physical allocation, page cache, and reclaim
• Compare mmap , buffered I/O, and direct I/O
                                                                                 • Namespace-based isolation
• Build a small user-space memory allocator
                                                                                 • Resource accounting and control
• Create a minimal launcher using namespaces and
                                                                                 • Capabilities and system-call filtering
  cgroups
• Apply capabilities or a seccomp policy to a process
````

## p. 27: Emulate a hardware/software interface

![page 27](pages/p027.jpg)

````text
COURSE PROJECTS > AOS LAB > PROJECT INSPIRATIONS

Emulate a hardware/software interface
Possible starting points                                                         Mechanisms to understand
• Implement a small MMIO device in QEMU                                          • Memory-mapped I/O
• Connect a virtual device to a Linux driver                                     • Interrupt delivery and acknowledgement
• Add registers, interrupts, or a minimal DMA interface                          • Synchronisation between hardware and software
• Compare polling and interrupt-driven I/O                                       • Device discovery
• Build a fault injector for a virtual device                                    • The boundary between emulator, guest kernel, and
                                                                                   driver
````

## p. 28: Boot, platform discovery, and system debugging

![page 28](pages/p028.jpg)

````text
COURSE PROJECTS > AOS LAB > PROJECT INSPIRATIONS

Boot, platform discovery, and system debugging
Possible starting points                                                         Mechanisms to understand
• Write a small UEFI application                                                 • Firmware–bootloader–kernel hand-off
• Inspect or visualise a UEFI memory map                                         • Initial memory layout and device discovery
• Modify a device tree and connect it to a driver                                • Symbols, relocation, stacks, and calling conventions
• Measure and explain the stages of a boot sequence                              • Debugging interfaces and privilege boundaries
• Build a GDB extension, syscall tracer, or /proc                                • Limits of what a debugging tool can observe
  analyser
• Decode symbols, stacks, or a small crash dump
````

## p. 29: Extend existing system software

![page 29](pages/p029.jpg)

````text
COURSE PROJECTS > AOS LAB > PROJECT INSPIRATIONS

Extend existing system software
• Fix a bug or add a small feature to an operating system, driver, hypervisor, RTOS, emulator, or system tool
• Improve an existing component developed in another course, internship, personal activity, or open-source project
• Upstream acceptance is welcome but is not required
During the viva, be prepared to explain:
• The system mechanism affected by the contribution
• How the problem and its root cause were identified
• Why the selected solution is appropriate
• How external feedback and review comments were addressed
• What evidence supports the correctness of the result

   I MP OR TA NT — These are starting points, not a fixed catalogue of assigned projects. Scope and relevance must be agreed through
   the proposal process.
````
