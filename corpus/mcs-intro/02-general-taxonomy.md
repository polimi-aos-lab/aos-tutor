# General taxonomy

Deck: slides.mcs-intro (`slides.mcs-intro.pdf`), pages 8-18. Part: Pre-introduction on OSes.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 8: General taxonomy

![page 8](pages/p008.jpg)

````text
PRE-INTRODUCTION ON OSES

General taxonomy
````

## p. 9: Introduction

![page 9](pages/p009.jpg)

````text
PRE-INTRODUCTION ON OSES > GENERAL TAXONOMY

Introduction
The design of an operating system can follow an hybrid of different architectural approaches
• No OS at all - bare metal programming
• Monolithic with modules
• Micro-kernel
• Hybrid
• Library OS
````

## p. 10: Monolithic

![page 10](pages/p010.jpg)

````text
PRE-INTRODUCTION ON OSES > GENERAL TAXONOMY > GENERAL PURPOSE OSES

Monolithic
• Single large kernel binary
• Device drivers and kernels are part of the same executable and reside in the same memory area
• Examples: Linux, Embedded Linux, AIX, HP-UX, Solaris, *BSD
````

## p. 11: Figure 1: width: 200px

![page 11](pages/p011.jpg)

````text
                      Figure 1: width: 200px
````

## p. 12: Monolithic with modules

![page 12](pages/p012.jpg)

````text
PRE-INTRODUCTION ON OSES > GENERAL TAXONOMY > GENERAL PURPOSE OSES

Monolithic with modules
• The kernel includes only a subset of core components
• Additional services are implemented via external modules
• Modules can be dynamically linked on demand, at run-time
````

## p. 13: 

![page 13](pages/p013.jpg)

## p. 14: Microkernel

![page 14](pages/p014.jpg)

````text
PRE-INTRODUCTION ON OSES > GENERAL TAXONOMY > GENERAL PURPOSE OSES

Microkernel
• All “non-essential” components of the kernel are
  implemented as processes in user space
• A single small kernel provides minimal process and
  memory management, as well as communication
  facility through message passing
• Due to its asynchronous nature, a crash of a system
  process does not mean a crash of the entire system
• Service invocation between user-level client/server
  programs done through message passing
• Examples: SeL4, GNU Hurd, MINIX, MkLinux, QNX and
  Redox OS
````

## p. 15: ARM CMSIS / ZEPHYR

![page 15](pages/p015.jpg)

````text
PRE-INTRODUCTION ON OSES > GENERAL TAXONOMY > EMBEDDED OSES > HAL-BASED

ARM CMSIS / ZEPHYR
````

## p. 16: Autosar

![page 16](pages/p016.jpg)

````text
PRE-INTRODUCTION ON OSES > GENERAL TAXONOMY > EMBEDDED OSES > HAL-BASED

Autosar
````

## p. 17: Unikernels

![page 17](pages/p017.jpg)

````text
PRE-INTRODUCTION ON OSES > GENERAL TAXONOMY > SPECIAL OSES

Unikernels
• An Unikernel is a single program or application
  statically linked with the OS.
• Benefits:
  ‣ Performance
  ‣ Size
  ‣ Security
• Drawbacks:
  ‣ Scarce compatibility
  ‣ No standardization over interfaces
• Examples:
  ‣ IncludeOS (application interface C++)
  ‣ MirageOS (application interface OCAML)
````

## p. 18: VIRTUALISATION AND MCS

![page 18](pages/p018.jpg)

````text
VIRTUALISATION AND MCS
````
