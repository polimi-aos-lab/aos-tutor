# Open Source

Deck: slides.mcs-taxonomy (`slides.mcs-taxonomy.pdf`), pages 8-26. Part: Taxonomy.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 8: Open Source

![page 8](pages/p008.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD

Open Source
````

## p. 9: Xen

![page 9](pages/p009.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE

Xen
• Xen is a Type-1 hypervisor that runs directly on
  hardware, enabling virtualization by managing CPU,
  memory, and devices.
  ‣ Traditionally, Xen relies on Domain-0 (Dom0), a
    privileged guest domain responsible for managing
    hardware drivers and virtual machines (DomUs),
    typically a full blown Linux).
  ‣ Often, for hardware virtualised guests, QEMU in
    Dom0 is used for full device emulation (disks,
    network, bios), guest boot.

“Martins and Pinto - 2023 - Shedding Light on Static Partitioning Hypervisors”
````

## p. 10: Dom0-less

![page 10](pages/p010.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE > XEN

Dom0-less
• What is Dom0-Less?
  ‣ A feature introduced to bypass the need for Dom0 during system startup.
  ‣ Allows multiple virtual machines (DomUs) to boot directly from the hypervisor without waiting for Dom0
    initialization.
• Key Benefits of Dom0-Less:
  ‣ Faster startup times as DomUs launch in parallel with the hypervisor.
  ‣ Simplified architecture suitable for resource-constrained systems.
  ‣ Reduced reliance on Xen tools and Dom0-specific configurations.
````

## p. 11: Dom0-less

![page 11](pages/p011.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE > XEN

Dom0-less
• Static Partitioning:
  ‣ Partial device trees to define resources allocated to
    each DomU at boot.
  ‣ Configuration is handled via U-Boot or similar
    bootloaders.
• Device Passthrough:
  ‣ Enables direct access to hardware devices by DomUs
    for near-native performance.
  ‣ Configured using device tree bindings specifying
    memory regions, interrupts, and device paths,
    automatically configures SMMU.
• Boot Process:
  ‣ U-Boot loads the Xen hypervisor along with kernels
    and ramdisks for all DomUs.
````

## p. 12: ‣ The hypervisor starts each domain automatically

![page 12](pages/p012.jpg)

````text
  ‣ The hypervisor starts each domain automatically
    without requiring Dom0 intervention.
• Limitations:
  ‣ No runtime management of DomUs (e.g., restart or
    shutdown) without Dom0.
  ‣ Paravirtualization (PV) features are not fully
    supported in Dom0-less setups.
````

## p. 13: Cache Coloring

![page 13](pages/p013.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE > XEN

Cache Coloring
Used to partition cache to different processes/VMs to enable freedom from interference. Cache coloring explores the
intersection of the virtual addresses’ cache index and page number when creating virtual-to-physical memory
mappings. Each color is a specific bit pattern in this intersection that maps only to specific cache sets.
````

## p. 14: Cache Coloring

![page 14](pages/p014.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE > XEN

Cache Coloring
In practice: by choosing the physical page number, we can decide in which set(s) the page will be cached. On
physical allocation, we control the sets in which the page will be.
````

## p. 15: On real-time performance

![page 15](pages/p015.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE > XEN

On real-time performance
YouTube video player
````

## p. 16: Basic scheduler API

![page 16](pages/p016.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE > XEN

Basic scheduler API
````

## p. 17: Schedulers

![page 17](pages/p017.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE > XEN

Schedulers
• NULL: Statically assign vCPUs to pCPUs
• RTDS: Real-Time Deferrable Server
• ARINC653: Partitioned Real-Time Scheduler
“There is also Credit2 which is not interesting for real-time systems.”
````

## p. 18: NULL

![page 18](pages/p018.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE > XEN > SCHEDULERS

NULL
````

## p. 19: ARINC 653

![page 19](pages/p019.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE > XEN > SCHEDULERS

ARINC 653
````

## p. 20: RTDS

![page 20](pages/p020.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE > XEN > SCHEDULERS

RTDS
It is the global earliest deadline first (EDF) with deferrable servers
Each vCPU (deferrable server) in the Xen RTDS scheduler is characterized by its budget 𝐵𝑖 (maximum allowable
execution time per period) and 𝑃𝑖 is the inter-arrival time
Each vCPU is assigned a deadline according to:

                                                                       𝑑𝑖 = 𝑡release
                                                                             𝑖       + 𝑃𝑖

The scheduler then employs the EDF rule by choosing the vCPU with the earliest deadline from among those with a
remaining budget.
````

## p. 21: Jailhouse

![page 21](pages/p021.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE

Jailhouse
````

## p. 22: Introduction

![page 22](pages/p022.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE > JAILHOUSE

Introduction

• Hypervisor implemented as a Linux kernel module, just like Xen or KVM.
````

## p. 23: • It does not perform any kind of scheduling, and simply provides static partitioning, directly allocating hardware

![page 23](pages/p023.jpg)

````text
• It does not perform any kind of scheduling, and simply provides static partitioning, directly allocating hardware
  resources to each partition.
• Legacy applications can be run with no active hypervisor overhead and simplifies certification efforts.
• It requires other software elements (UEFI Firmware code or bootloader, for example) that must be considered in
  the certification process.
````

## p. 24: Demo

![page 24](pages/p024.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE > JAILHOUSE

Demo
YouTube video player
````

## p. 25: SeL4 CAmkES VMM

![page 25](pages/p025.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE

SeL4 CAmkES VMM
SEL4 is a formally verified microkernel                    Running Certified Operating Systems under the seL4
                                                           Hypervisor - Christopher Guikema
• Formal verification ensures mathematical correctness
  of security properties (unique in hypervisor space)
• Capability-based access control enforces least
  privilege (isolates drivers and VMs)
CAmkES is its extension to a full blown hypervisor (trap
and emulate).
• Mixed-criticality support through hardware-enforced
  partitions (avionics, industrial control)
• VirtIO driver model enables secure device sharing
  between VMs (back-end/front-end architecture)
“seL4 Summit Presentation”
````

## p. 26: BAO

![page 26](pages/p026.jpg)

````text
TAXONOMY > SEPARATION KERNELS > REAL WORLD > OPEN SOURCE

BAO
• Lightweight design with strong isolation guarantees
  (under 6k SLOC)
• Static resource partitioning with 1:1 vCPU-pCPU
  mapping
• Safety-critical focus through hardware-assisted
  virtualization (ARM/x86)
  ‣ Inter-VM communication via shared memory and
    hypercalls

“1: Bao: Modern Embedded Hypervisor”
````
