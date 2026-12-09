# Example

Deck: slides.mcs-intro (`slides.mcs-intro.pdf`), pages 55-61. Part: Isolation properties.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 55: Example

![page 55](pages/p055.jpg)

````text
VIRTUALISATION AND MCS > ISOLATION PROPERTIES > TEMPORAL ISOLATION

Example
Railway EN50128
The standard states that for
• Software Verification (ref. EN50128 section 6.2) and
• Architecture and Design (ref EN50128 section 7.3)
  activities,
developers should provide the analysis of distribution
time (avg, and worst case), resource usage and elapsed
time.

                                                                     Cinque et al. - 2024 - Temporal assessment in virtualised
                                                                     safety critical systems, p.5
````

## p. 56: Spatial isolation

![page 56](pages/p056.jpg)

````text
VIRTUALISATION AND MCS > ISOLATION PROPERTIES

Spatial isolation
• Ability to isolate code and data between virtual domains and between virtual domains and hosts
• A task should not be able to alter private data belonging to other tasks, including devices assigned to a specific
  task
• Spatial isolation is usually implemented using hardware memory protection mechanisms, such as the Memory
  Management Unit (MMU) or Memory Protection Unit
````

## p. 57: Fault isolation

![page 57](pages/p057.jpg)

````text
VIRTUALISATION AND MCS > ISOLATION PROPERTIES

Fault isolation
• This is an additional requirement that should be supported by a safety-critical hypervisor.
• Fault isolation, or fault/error containment, prevents that failures, occurring in a virtual domain, are propagated to
  the hypervisor and/or to other virtual domains, causing blockages or even stopping the whole system.
````

## p. 58: 

![page 58](pages/p058.jpg)

## p. 59: VIRTUALISATION AND MCS

![page 59](pages/p059.jpg)

````text
VIRTUALISATION AND MCS
````

## p. 60: Hardware support

![page 60](pages/p060.jpg)

````text
                      Hardware support
````

## p. 61: Main difference with respect to general purpose virtualisation: Embedded CPUs do not support virtual to physical

![page 61](pages/p061.jpg)

````text
Main difference with respect to general purpose virtualisation: Embedded CPUs do not support virtual to physical
address translation.
Two aspects to consider:
     1. (Micro)architecture virtualisation

     2. Device virtualisation
Note: we will concentrate on ARM R profile as a significant part of safety critical embedded systems is based on
that.
````
