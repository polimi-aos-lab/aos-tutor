# Virtual machine

Deck: System virtualisation (`slides.kvm.pdf`), pages 1-3. Part: Introduction.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: System virtualisation

![page 1](pages/p001.jpg)

````text
                                                  AO$
                                                  SLIDES·001

                                    ADVANCED OPERATING SYSTEMS

                        System virtualisation
                                            Vittorio Zaccaria
                        Systems Architecture Group | DEIB | Politecnico di Milano
````

## p. 2: Introduction

![page 2](pages/p002.jpg)

````text
                               Introduction
````

## p. 3: Virtual machine

![page 3](pages/p003.jpg)

````text
INTRODUCTION

Virtual machine
Definition (Popek and Goldberg, 1974):
• An efficient, isolated duplicate of the real system
  through its hardware software interface that can run
  a commodity OS (system-level virtualisation).
• Based on a virtual machine monitor that relies solely
  on direct execution
The definition boils down to the following requirements
• Fidelity: equivalence of behavior with the real machine
• Safety: the virtual machine cannot override the VMM’s
  control of virtualized resources
• Efficiency: programs should "show at worst only minor
  decreases in speed"
````
