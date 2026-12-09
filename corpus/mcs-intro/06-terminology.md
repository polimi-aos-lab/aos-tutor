# Terminology

Deck: slides.mcs-intro (`slides.mcs-intro.pdf`), pages 45-47. Part: General virtualisation concepts.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 45: Terminology

![page 45](pages/p045.jpg)

````text
VIRTUALISATION AND MCS > GENERAL VIRTUALISATION CONCEPTS

Terminology
Host system: the OS where virtual machines run
Guest system: the OS that runs on top of the virtual machine
Virtual machine monitor (VMM) or Hypervisor: Software program that mediates access to physical resources such
as interrupts or sensitive processor state, ensures VMs isolation but otherwise leaves the VM execute directly.
Type 1 Hypervisor: Also called native hypervisor; runs on bare metal without any OS abstraction
Type 2 Hypervisor: Runs in the context of another OS (think about KVM or VirtualBox).
````

## p. 46: Taxonomy

![page 46](pages/p046.jpg)

````text
VIRTUALISATION AND MCS > GENERAL VIRTUALISATION CONCEPTS

Taxonomy
• Full virtualisation: hypervisor layer abstracts completely the hardware resources (e.g., CPU, memory, etc.) to the
  guests, emulating privileged instructions and I/O operations.
  ‣ Lets guest OSes or applications run unmodified
• Paravirtualisation: the guest is instead aware of the hypervisor. a guest OS has to be modified to communicate
  directly with the underlying hypervisor, through so-called hypercalls (see for example Xen).
  ‣ Might be faster
````

## p. 47: Instruction sensitivity

![page 47](pages/p047.jpg)

````text
VIRTUALISATION AND MCS > GENERAL VIRTUALISATION CONCEPTS

Instruction sensitivity
Instruction types: Unprivileged and privileged. The latter are those that trap in user mode.
Virtualization idea: Run privileged instructions in a de-privileged mode.
Instruction sensitivity An instruction is virtualization-sensitive if it is:
• Control sensitive: it modifies directly the machine state (e.g., enabling or disabling interrupts, modifying the
  interrupt vector table)
• Behavior sensitive: instructions that behave differently when used in either user or supervisor mode. It might affect
  fidelity.
````
