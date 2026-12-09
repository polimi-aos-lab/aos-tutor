# Definition of a virtual machine

Deck: slides.mcs-intro (`slides.mcs-intro.pdf`), pages 42-44. Part: General virtualisation concepts.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 42: General virtualisation concepts

![page 42](pages/p042.jpg)

````text
                      General virtualisation concepts
````

## p. 43: Definition of a virtual machine

![page 43](pages/p043.jpg)

````text
VIRTUALISATION AND MCS > GENERAL VIRTUALISATION CONCEPTS

Definition of a virtual machine
Definition
• A (system) virtual machine is a complete compute environment with its own isolated processing capabilities,
  memory, and communication channels.
• A virtual machine monitor (hypervisor) relies solely on direct execution to provide such environment while in
  control of all system resources
The definition boils down to the following requirements
• Fidelity: equivalence of behavior with the real machine
• Safety: the virtual machine cannot override the VMM’s control of virtualized resources
• Efficiency: programs should "show at worst only minor decreases in speed"
````

## p. 44: Goals of a virtual machine

![page 44](pages/p044.jpg)

````text
VIRTUALISATION AND MCS > GENERAL VIRTUALISATION CONCEPTS

Goals of a virtual machine
• Consolidate and partition hardware
  ‣ Use one physical machine at 100% instead of two at 50% (consolidation)
  ‣ Fewer bigger machines
• React to variable workloads
  ‣ Reduced hardware and administration costs for data-centers
  ‣ Horizontal scalability
• Standardized infrastructure
  ‣ Simplifies software distribution for complex environments
  ‣ Simplifies maintenance (VM migration)
  ‣ Isolated network and storage
• Security sandboxing, fault tolerance (checkpointing and rollback)
````
