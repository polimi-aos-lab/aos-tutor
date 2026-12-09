# Software based virtualization

Deck: System virtualisation (`slides.kvm.pdf`), pages 7-11. Part: Virtualization.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 7: Virtualization

![page 7](pages/p007.jpg)

````text
                              Virtualization
````

## p. 8: Software based virtualization

![page 8](pages/p008.jpg)

````text
VIRTUALIZATION

                        Software based virtualization
````

## p. 9: Introduction

![page 9](pages/p009.jpg)

````text
VIRTUALIZATION > SOFTWARE BASED VIRTUALIZATION

Introduction
Software-based virtualization means running the guest in
deprivileged mode, via a trap and emulate mechanism:
•    g.supervisor is translated into h.user

• privileged instruction or memory access produces an
  interceptable trap
•    h.supervisor installs its own structures instead of
    those dictated by g.supervisor and emulates the
    trapped instructions.

                                                                                  Figure 2: Software based virtualisation is typically based on the trap and
                                                                                                               emulate concept.
````

## p. 10: Sufficient condition

![page 10](pages/p010.jpg)

````text
VIRTUALIZATION > SOFTWARE BASED VIRTUALIZATION > TRAP AND EMULATE

Sufficient condition
Instruction types: Unprivileged and privileged. The latter are those that trap in user mode.
Virtualization idea: Run privileged instructions in a de-privileged mode.
Instruction sensitivity An instruction is virtualization-sensitive if it is:
• Control sensitive: it modifies directly the machine state (e.g., enabling or disabling interrupts, modifying the
  interrupt vector table)
• Behavior sensitive: instructions that behave differently when used in either user or supervisor mode. It might affect
  fidelity.
Theorem (Popek and Goldberg) For any conventional computer, a virtual machine monitor may be built if the set of
sensitive instructions for that computer is a subset of the set of privileged instructions.
````

## p. 11: Shadow page tables

![page 11](pages/p011.jpg)

````text
VIRTUALIZATION > SOFTWARE BASED VIRTUALIZATION > TRAP AND EMULATE

Shadow page tables

       Figure 3: When a guest is running, the actual page table installed is the one created by the hypervisor (shadow), not the one installed by the guest.
````
