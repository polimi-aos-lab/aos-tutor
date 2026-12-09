# Separation kernels

Deck: slides.mcs-taxonomy (`slides.mcs-taxonomy.pdf`), pages 1-7. Part: Taxonomy.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: slides.mcs-taxonomy

![page 1](pages/p001.jpg)

````text
                                              AO$
                                              SLIDES·001

        A Classification of Embedded Hypervisors
                                           Vittorio Zaccaria
````

## p. 2: Taxonomy

![page 2](pages/p002.jpg)

````text
                                           Taxonomy
````

## p. 3: • Separation kernels

![page 3](pages/p003.jpg)

````text
• Separation kernels
• Lightweight virtualisation
````

## p. 4: Separation kernels

![page 4](pages/p004.jpg)

````text
TAXONOMY

Separation kernels
````

## p. 5: Definition

![page 5](pages/p005.jpg)

````text
TAXONOMY > SEPARATION KERNELS

Definition
• Special type of very small baremetal hypervisor that utilizes hardware virtualization features to

       1. define fixed virtual machines and

       2. control information flows.
• Contains no device drivers, no user model, no shell access, and no dynamic memory
• Excellent fit for embedded real-time and safety-critical systems.
• Also called partition kernels
````

## p. 6: Origins

![page 6](pages/p006.jpg)

````text
TAXONOMY > SEPARATION KERNELS

Origins
• Security critical systems, much like safety-critical systems, require stringent control over information flow and
  operational integrity. Therefore, techniques and theories developed can be reasonably applied directly to safety-
  critical systems.
• In fact, separation kernels were originally born in the context of secure computing to ensure information security
  (confidentiality, integrity, and availability)
• The security/safety proof of the system lies in enforcing that the execution of operations by subjects with higher
  privileges should not have observable effects on subjects with lower privileges (non-interference)
• This is typically summarised as: a separation kernel must provide to guests the illusion that they live on their own
  physical system.
• The absence of cascading failures between two or more guests that could lead to the violation of a safety
  requirement is called freedom from interference.
“Note that in the safety world, the privilege arrows are inverted. Lower criticality guests cannot have effects observable by higher-
criticality guests”
````

## p. 7: Real world

![page 7](pages/p007.jpg)

````text
TAXONOMY > SEPARATION KERNELS

Real world
In practice, separation kernels do not:
• Provide device drivers, a dynamic memory heap, and shell access
• Provide copies of the physical machine
• Provide security policies
• Provide any “traffic cop” to which other software in the system must request CPU time, memory, and I/O device
  access via its APIs.
However, they do:
• Minimize inter-core interference
  ‣ shared cache partitioning
  ‣ locking
  ‣ bandwidth access monitoring
• Configure VMs at boot at then code is thrown away
````
