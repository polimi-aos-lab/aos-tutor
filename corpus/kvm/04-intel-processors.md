# Intel processors

Deck: System virtualisation (`slides.kvm.pdf`), pages 12-14. Part: Virtualization.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 12: Intel processors

![page 12](pages/p012.jpg)

````text
VIRTUALIZATION > SOFTWARE BASED VIRTUALIZATION

                                                         Intel processors
````

## p. 13: Problems with pure trap and emulate

![page 13](pages/p013.jpg)

````text
VIRTUALIZATION > SOFTWARE BASED VIRTUALIZATION > INTEL PROCESSORS

Problems with pure trap and emulate
Virtualization sensitive instructions Originally, intel had unprivileged virtualisation sensitive instructions:
• Instructions manipulating the interrupt flags ( pushf , popf ..) → either creating confusion in g.supervisor or
   h.supervisor cannot track the state of interrupts correctly.

• Reading and writing segment descriptors and registers ( pop seg , push seg , mov seg , sgdt ) →
   g.supervisor can see that it has been deprivileged by reading the Current Privilege Level and/or VMM state.
````

## p. 14: Problems with pure trap and emulate

![page 14](pages/p014.jpg)

````text
VIRTUALIZATION > SOFTWARE BASED VIRTUALIZATION > INTEL PROCESSORS

Problems with pure trap and emulate
Excessive faulting On x86-32, sysenter and sysexit are used for each system call but trap into the VMM any
time they are executed by the guest OS.
Several operation modes (real mode, protected mode, v8086 mode, and system management mode) mean higher
complexity.
Indeed, before the introduction of VMware, engineers from Intel Corporation were convinced their processors could
not be virtualized in any practical sense.
````
