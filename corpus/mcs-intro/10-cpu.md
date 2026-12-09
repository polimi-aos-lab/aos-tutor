# CPU

Deck: slides.mcs-intro (`slides.mcs-intro.pdf`), pages 62-65. Part: Hardware support.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 62: CPU

![page 62](pages/p062.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT

CPU
````

## p. 63: Goals of hardware virtualisation

![page 63](pages/p063.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > CPU

Goals of hardware virtualisation
Main goals
• Avoid the problems of de-privileging, i.e., g.supervisor works as a in a traditional supervisor (no ring aliasing), by
  adding new modes
• Allow the state of the guest can be explicitly and comprehensively saved and resumed and which is used for some
  shadow structure
Secondary goals:
• Finally to obey Obey Popek-Goldberg requirements
• Improve performance
  ‣ Reduce # of traps from system calls and interrupts
  ‣ Avoid shadow paging overhead
````

## p. 64: Virtualisation patterns

![page 64](pages/p064.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > CPU

Virtualisation patterns
• Some implement the additional mode as a second dimension (e.g., x86)
• Others like ARM add just a new level. This is a problem when supporting type-2 hypervisors since, e.g., KVM is
  meant to be run in EL1.
• RISC-V w/hypervisor extension is hybrid; it extends supervisor mode (allowing to run type-2 hypervisor) and adds
  new privilege levels (VS/VU)
````

## p. 65: 

![page 65](pages/p065.jpg)
