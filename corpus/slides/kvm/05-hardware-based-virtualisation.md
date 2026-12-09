# Hardware-based virtualisation

Deck: System virtualisation (`slides.kvm.pdf`), pages 15-20. Part: Virtualization.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 15: Hardware-based virtualisation

![page 15](pages/p015.jpg)

````text
VIRTUALIZATION

                        Hardware-based virtualisation
````

## p. 16: Goals

![page 16](pages/p016.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION

Goals
Main goals
• Avoid the problems of deprivileging, i.e., g.supervisor works as a traditional supervisor (no ring aliasing), by adding
  new modes
• Allow the state of the guest to be explicitly and comprehensively saved and resumed, which removes some shadow
  structures
Secondary goals:
• On x86, finally obey the Popek-Goldberg requirements
• Improve performance
  ‣ Reduce # of traps from system calls and interrupts
  ‣ Avoid shadow paging overhead
````

## p. 17: Rationale

![page 17](pages/p017.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION

Rationale

                          Figure 4: PowerPC and ARM add a third mode below supervisor. x86 VTx adds a second dimension. RISCV mixes both.
````

## p. 18: New instructions

![page 18](pages/p018.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION > EXAMPLE > INTEL VT-X

New instructions

                 Figure 5: VT-x duplicates the processor state in two modes. Root mode is for the host and the VMM. Non-root mode is for the guest.
````

## p. 19: Extended page tables

![page 19](pages/p019.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION > EXAMPLE > INTEL VT-X

Extended page tables

   Figure 6: In traditional shadow page tables the guest cr3, in non-root ring 0, is only an illusion. The real cr3, in root ring 0, points to the shadow table.
````

## p. 20: Extended page tables

![page 20](pages/p020.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION > EXAMPLE > INTEL VT-X

Extended page tables

                                  Figure 7: In EPT, guest has a real table, that is composed by hardware with the host page table.
````
