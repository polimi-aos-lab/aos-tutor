# Why a virtual machine

Deck: System virtualisation (`slides.kvm.pdf`), pages 4-6. Part: Introduction.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 4: Why a virtual machine

![page 4](pages/p004.jpg)

````text
INTRODUCTION

Why a virtual machine
• Consolidate and partition hardware
  ‣ Use one physical machine at 100% instead of two at 50% (consolidation)
  ‣ Fewer bigger machines
• React to variable workloads
  ‣ Reduced hardware and administration costs for data-centers
  ‣ Horizontal scalability
• Standardized infrastructure
  ‣ Simplifies software distribution for complex environments
  ‣ Isolated network and storage
• Security sandboxing, fault tolerance (checkpointing and rollback)
````

## p. 5: Terminology

![page 5](pages/p005.jpg)

````text
INTRODUCTION

Terminology
Host system: the OS where virtual machines run
Guest system: the OS that runs on top of the virtual machine
Virtual machine monitor (VMM) or Hypervisor:
• Software program that translates/mediates access to physical resources such as interrupts or sensitive processor
  state
• Ensures isolation
Type 1 Hypervisor: Also called native hypervisor; runs on bare metal without any OS abstraction
Type 2 Hypervisor: Runs in the context of another OS (think about KVM or VirtualBox).
````

## p. 6: Hardware vs software virtualization

![page 6](pages/p006.jpg)

````text
INTRODUCTION

Hardware vs software virtualization

                Figure 1: Software virtualisation runs a guest OS in userspace or equivalent mode. Hardware virtualisation adds new privilege modes
````
