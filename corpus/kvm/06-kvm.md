# KVM

Deck: System virtualisation (`slides.kvm.pdf`), pages 21-29. Part: Virtualization.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 21: KVM

![page 21](pages/p021.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION

                                                                       KVM
````

## p. 22: Introduction

![page 22](pages/p022.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION > KVM

Introduction
• KVM (Kernel-based Virtual Machine) is an open source virtualization technology built into the Linux kernel that
  allows Linux to function as a hypervisor.
• KVM converts Linux into a type 1 hypervisor, with Linux providing operating system components like memory
  management, scheduling, I/O, etc. that are needed to run VMs. VMs run like threads.
• To use KVM, you need a version of Linux from 2007 or later that supports hardware virtualization on an x86
  processor.
````

## p. 23: Introduction

![page 23](pages/p023.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION > KVM

Introduction
````

## p. 24: Memory overcommitment

![page 24](pages/p024.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION > KVM

Memory overcommitment
• Most of VMs do not use 100% memory available all the time, so we could allocate VMs memory more than the total
  physical memory that hosts have.
“If your dedicated server has 15GB memory, without memory overcommit, you can create 15 VPS of 1GB each. In this scenario if all the
VMs are only utilizing 200MB of 1 GB assigned, then all the remaining 800MB from 15 VMs will not be utilized and left in the server.
Instead of wasting 800 × 15 = 11GB, you can create 11 new VMs with that remaining space.”

• As KVM VMs are processes, Linux virtual memory allows by default to have each process consume all of its address
  space, so you can do overcommitment by default.
````

## p. 25: Ballooning

![page 25](pages/p025.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION > KVM

Ballooning
• Ballooning is a way to enforce that some of your VMs actually stay with their usage of physical memory under a
  certain threshold.
• This is achieved by a driver that reserves a certain amount of physical pages within the VM, forcing swapping.
  Which memory pages are given back is the decision of the guest operating system (OS).

                                            Figure 8: Balooning allows the hypervisor to force VMs to swap out to disk.
````

## p. 26: Kernel same-page merging

![page 26](pages/p026.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION > KVM

Kernel same-page merging
“AKA page deduplication”

• Goal is to share memory pages that have identical contents between multiple processes or virtualized guests.
• Scans for physical pages that have identical content, and identifies the virtual pages that are mapped to those
  physical pages.
  ‣ It leaves one page unchanged,
  ‣ Re-maps each duplicate page to point to the same physical page
  ‣ Releases the extra physical pages for re-use.
  ‣ It also marks both virtual pages as copy on write
• KSM was originally developed for use with KVM but it can be useful to any application which generates many
  instances of the same data.
• Comparing pages can consume lot of computing power. Be careful when using this.
````

## p. 27: Qemu

![page 27](pages/p027.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION > KVM

Qemu
Writing a VMM, even with KVM, is not an easy feat. You’d have to handle all the interaction with the hardware, i.e.:
Emulated devices: devices that do not happen to be attached to your host: a virtual disk, a virtual network card etc.
Hardware passthrough: actual hardware attached to your host that you must somehow expose to the virtual
machine, i.e., a physical GPU or a physical network card
QEMU can be used as a VMM based on kvm if you use the --enable-kvm switch.
QEMU provides a solid ecosystem of existing “emulated” devices and can provide fast access to them thanks to the
VIRTIO interface.
````

## p. 28: Emulating devices normally

![page 28](pages/p028.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION > KVM > QEMU

Emulating devices normally

                        Figure 9: Traditional emulation involves a VM exit each time an emulated hardware register is touched by the guest.
````

## p. 29: Emulating devices with VIRTIO

![page 29](pages/p029.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION > KVM > QEMU

Emulating devices with VIRTIO

                                              Figure 10: Paravirtualisation based on VIRTIO allows to reduce VM exits.
````
