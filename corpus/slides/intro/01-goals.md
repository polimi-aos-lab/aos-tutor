# Goals

Deck: OS introduction (`slides.intro.pdf`), pages 1-8. Part: Definition, goals and techniques of an OS.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: OS introduction

![page 1](pages/p001.jpg)

````text
                                            AO$
                                            SLIDES·001

                              ADVANCED OPERATING SYSTEMS

                         OS introduction
                                      Vittorio Zaccaria
                  Systems Architecture Group | DEIB | Politecnico di Milano
````

## p. 2: Definition, goals and techniques of an OS

![page 2](pages/p002.jpg)

````text
                  Definition, goals and techniques of an OS
````

## p. 3: Goals

![page 3](pages/p003.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS

                                                                 Goals
````

## p. 4: Definition of OS

![page 4](pages/p004.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > GOALS

Definition of OS
• The OS is a program that acts as an intermediate layer between applications and the hardware.
• It has the following goals/requirements:
  ‣ Resource management between multiple applications
  ‣ Isolation and protection of the applications
  ‣ Simplify portability of applications
  ‣ Be easily portable and extensible itself
````

## p. 5: Resource Management

![page 5](pages/p005.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > GOALS

Resource Management
As a resource manager, the OS allows programs to be created and run as if they were assigned their individual
resources and ensure fair utilisation.
In a bare metal system, applications would
have to cooperate explicitly to access
resources. In a modern OS, almost everything
is a virtualised:
• CPUs: programs behave like they have their
  own independent CPU
• Memory: programs behave like they have all
  the physical memory for themselves                                 Figure 1: Programs have the illusion of having the resource state only depending on their own
                                                                                                                actions
Containers virtualise even more:
• File systems (though chroot existed even
  before Docker)
• Process name spaces etc..
````

## p. 6: Isolation and protection

![page 6](pages/p006.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > GOALS

Isolation and protection
An OS ensures reliability, integrity and availability by regulating/enforcing access rights to resources (e.g.,
memory) to avoid conflicts or one application reading confidential data
• Virtual memory
• File permissions
• Mutual exclusion

                                                                                  Figure 2: An OS strictly enforces isolation for reliability reasons
````

## p. 7: Portability of applications

![page 7](pages/p007.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > GOALS

Portability of applications
Interface/Implementation abstractions are used everywhere in an OS to:
• hide complexity of hardware access and
  management from applications (facade
  pattern)
• allow the same applications to work on
  systems equipped with different physical
  resources (e.g., old applications on new
  systems)
• system calls are the one of the most
  important examples
WHAT LINUS SAID                                                                        Figure 3: A succesfull OS must be extensible and portable

“Breaking user programs simply isn’t acceptable. (…)
We know that people use old binaries for years and
years, and that making a new release doesn’t mean
that you can just throw that out. You can trust us. —
Linus Torvalds”
````

## p. 8: Extensibility

![page 8](pages/p008.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > GOALS

Extensibility
Interface/Implementation abstractions are used everywhere in an OS to:
• create uniform interfaces to lower layers so
  that upper layers can be reused
• hiding complexity associated to variants
  (peripheral models etc.)
Device drivers are perhaps the most evident
example. But you could find these kind of
abstractions even in the virtual file system,
where full, implementation agnostic
algorithms are introduced.
                                                                     Figure 4: A succesfull OS must be extensible and portable. On the left, a syscall with direct
                                                                     visibility of variants would need to be extended every time a new peripheral is added. On the
                                                                       right, the syscall is made agnostic and glue logic has been factored out in the interface
                                                                                                              abstraction
````
