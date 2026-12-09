# General taxonomy

Deck: OS introduction (`slides.intro.pdf`), pages 31-43. Part: Architecture of OSes.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 31: Architecture of OSes

![page 31](pages/p031.jpg)

````text
                  Architecture of OSes
````

## p. 32: General taxonomy

![page 32](pages/p032.jpg)

````text
ARCHITECTURE OF OSES

                             General taxonomy
````

## p. 33: Introduction

![page 33](pages/p033.jpg)

````text
ARCHITECTURE OF OSES > GENERAL TAXONOMY

Introduction
The design of an operating system can follow an hybrid of different architectural approaches
• No OS at all - bare metal programming
• Monolithic with modules
• Micro-kernel
• Hybrid
• Library OS
````

## p. 34: Bare metal (No OS)

![page 34](pages/p034.jpg)

````text
ARCHITECTURE OF OSES > GENERAL TAXONOMY > MAINSTREAM OSES

Bare metal (No OS)
Typically used when you                                                            BLINKING A LED ON BAREMETAL ARM

• have single purpose app                                                            // STM32 bare metal: LED toggle
                                                                                     #define GPIOA_BASE 0x40020000
• need high control of the hardware and respect tight                                #define RCC_BASE   0x40023800

  timing                                                                             #define GPIOA_MODER     (*(volatile unsigned int*)(GPIOA_BASE +
                                                                                     0x00))
• need low power consumption                                                         #define GPIOA_ODR       (*(volatile unsigned int*)(GPIOA_BASE +
                                                                                     0x14))
                                                                                     #define RCC_AHB1ENR     (*(volatile unsigned int*)(RCC_BASE + 0x30))
• don’t need abstractions such as tasks
                                                                                     void init_led() {
                                                                                       RCC_AHB1ENR |= (1 << 0);        // Enable GPIOA clock
                                                                                       GPIOA_MODER |= (1 << 0);        // PA0 output mode
                                                                                     }

                                                                                     void toggle_led() {
                                                                                       GPIOA_ODR ^= (1 << 0);        // Toggle PA0
                                                                                     }

                                                                                     int main() {
                                                                                       init_led();
                                                                                       while(1) {
                                                                                         toggle_led();
                                                                                         for(volatile int i = 0; i < 1000000; i++); // Delay
                                                                                       }
                                                                                     }
````

## p. 35: Monolithic

![page 35](pages/p035.jpg)

````text
ARCHITECTURE OF OSES > GENERAL TAXONOMY > MAINSTREAM OSES

Monolithic
• Single large kernel binary
• Device drivers and kernels are part of the same
  executable and reside in the same memory area
• Examples: Linux, Embedded Linux, AIX, HP-UX,
  Solaris, *BSD
````

## p. 36: Monolithic with modules

![page 36](pages/p036.jpg)

````text
ARCHITECTURE OF OSES > GENERAL TAXONOMY > MAINSTREAM OSES

Monolithic with modules
• The kernel includes only a subset of core components
• Additional services are implemented via external
  modules
• Modules can be dynamically linked on demand, at run-
  time
````

## p. 37: Microkernel

![page 37](pages/p037.jpg)

````text
ARCHITECTURE OF OSES > GENERAL TAXONOMY > MAINSTREAM OSES

Microkernel
• All “non-essential” components of the kernel are implemented as
  processes in user space
• A single small kernel provides minimal process and memory
  management, as well as communication facility through message
  passing
• Due to its asynchronous nature, a crash of a system process does
  not mean a crash of the entire system
• Service invocation between user-level client/server programs done
  through message passing
• Examples: SeL4, GNU Hurd, MINIX, MkLinux, QNX and Redox OS
````

## p. 38: Hybrid

![page 38](pages/p038.jpg)

````text
ARCHITECTURE OF OSES > GENERAL TAXONOMY > MAINSTREAM OSES

Hybrid
• Similar to micro kernels
• Include some additional code in kernel-space to
  increase performance
  ‣ Run some services (such as the network stack or the
    filesystem) in kernel space
  ‣ Run some device drivers in user space
• Examples: Windows NT, 2000, XP, Vista, 7, 8, 8.1 and
  10, macOS
````

## p. 39: ARM CMSIS

![page 39](pages/p039.jpg)

````text
ARCHITECTURE OF OSES > GENERAL TAXONOMY > EMBEDDED OSES > HARDWARE ABSTRACTION

ARM CMSIS
• Arm: processor core and CMSIS interfaces
• Microcontroller vendor: peripherals, device support,
  and vendor HAL
• Product developer: integrates hardware support,
  RTOS, and libraries
• CMSIS interfaces: help components from different
  providers work together
````

## p. 40: ZEPHYR

![page 40](pages/p040.jpg)

````text
ARCHITECTURE OF OSES > GENERAL TAXONOMY > EMBEDDED OSES > HARDWARE ABSTRACTION

ZEPHYR
• Applications use a common OS API
• Kernel, networking, and other services are integrated
• Drivers use architecture support and vendor HALs
  where appropriate
• Hardware abstraction and user/kernel protection are
  separate choices
````

## p. 41: FreeRTOS

![page 41](pages/p041.jpg)

````text
ARCHITECTURE OF OSES > GENERAL TAXONOMY > EMBEDDED OSES > HARDWARE ABSTRACTION

FreeRTOS
• FreeRTOS is the thread execution kernel
• It provides primitives to spawn tasks, synchronize them etc..
• It is usually a part of a bigger system (as you have seen with CMSIS)
• It might be even encapsulated into more generic libraries (e.g.
   CMSIS-RTOS )
````

## p. 42: Autosar

![page 42](pages/p042.jpg)

````text
ARCHITECTURE OF OSES > GENERAL TAXONOMY > EMBEDDED OSES > HARDWARE ABSTRACTION

Autosar
````

## p. 43: Unikernels

![page 43](pages/p043.jpg)

````text
ARCHITECTURE OF OSES > GENERAL TAXONOMY > SPECIAL OSES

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
