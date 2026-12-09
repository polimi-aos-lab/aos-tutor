# Goals of an operating system

Deck: slides.mcs-intro (`slides.mcs-intro.pdf`), pages 1-7. Part: Pre-introduction on OSes.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: slides.mcs-intro

![page 1](pages/p001.jpg)

````text
                              AO$
                              SLIDES·001

                      Course introduction
                           Vittorio Zaccaria
````

## p. 2: Pre-introduction on OSes

![page 2](pages/p002.jpg)

````text
                      Pre-introduction on OSes
````

## p. 3: Goals of an operating system

![page 3](pages/p003.jpg)

````text
PRE-INTRODUCTION ON OSES

Goals of an operating system
````

## p. 4: Resource Management

![page 4](pages/p004.jpg)

````text
PRE-INTRODUCTION ON OSES > GOALS OF AN OPERATING SYSTEM

Resource Management
As a resource manager, the OS:
• Allows programs to be created and run as if they were assigned their individual resources and ensure fair
  utilisation
• Typical resources are:
  ‣ CPU(s)
  ‣ Memory
  ‣ Disk
````

## p. 5: Isolation and protection

![page 5](pages/p005.jpg)

````text
PRE-INTRODUCTION ON OSES > GOALS OF AN OPERATING SYSTEM

Isolation and protection
An OS ensures reliability and security by
• Regulating/enforcing access rights to resources (e.g.,
  memory) to avoid conflicts or one application
  clobbering the other or reading confidential data
• Enforcing data access rights (e.g., file permissions)
• Ensure mutual exclusion when needed

                                                           “Chrysler Recalls 1.4 Million Vehicles After Jeep Cherokee PoC
                                                           Hack”
````

## p. 6: Portability of applications

![page 6](pages/p006.jpg)

````text
PRE-INTRODUCTION ON OSES > GOALS OF AN OPERATING SYSTEM

Portability of applications
Interface/Implementation abstractions are used everywhere in an OS to:
• hide complexity of hardware access and management from applications (facade pattern)
• allow the same applications to work on systems equipped with different physical resources (e.g., old
  applications on new systems)
“Breaking user programs simply isn’t acceptable. (…) We know that people use old binaries for years and years, and that making a new
release doesn’t mean that you can just throw that out. You can trust us. — Linus Torvalds”
````

## p. 7: Extensibility

![page 7](pages/p007.jpg)

````text
PRE-INTRODUCTION ON OSES > GOALS OF AN OPERATING SYSTEM

Extensibility
Interface/Implementation abstractions are used everywhere in an OS to:
• create uniform interfaces to lower layers so that upper layers can be reused (device drivers)
• hiding complexity associated to variants (peripheral models etc.) (bridge pattern)
````
