# Discoverability

Deck: Platform configuration and Boot (`slides.boot.pdf`), pages 22-26. Part: Device trees.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 22: Device trees

![page 22](pages/p022.jpg)

````text
                                          Device trees
````

## p. 23: Discoverability

![page 23](pages/p023.jpg)

````text
PLATFORM CONFIGURATION > DEVICE TREES

                                                  Discoverability
````

## p. 24: Introduction

![page 24](pages/p024.jpg)

````text
PLATFORM CONFIGURATION > DEVICE TREES > DISCOVERABILITY

Introduction
What it is
• Data structure describing hardware
• Device trees have both a binary format for operating systems to use and a textual format for convenient editing and
  management.
What is it for
• Usually passed to OS (e.g., Linux) to provide information about HW topology where it cannot be detected/
  probed
• Move the hardware description out of the kernel binary
  ‣ no more hard-coded initialization functions
  ‣ a single kernel can run on more than one board
````

## p. 25: Syntax

![page 25](pages/p025.jpg)

````text
PLATFORM CONFIGURATION > DEVICE TREES > DISCOVERABILITY

Syntax
• Defined by Power.org Standard for Embedded Power Architecture
  Platform Requirements                                                                        /dts-v1/;
                                                                                               / {
• Nodes are organized in a hierarchy as a collection of property and                              compatible =
  value tokens. The tree is typically compiled from .DTS (source)                                      "acme,coyotes-revenge";
  to .DTB (binary) and sent to the kernel on boot                                                 cpus {
                                                                                                  cpu@0 {
                 / root: acme,coyotes-revenge                                                        compatible = "arm,cortex-a9";
                                                                                                  };
                      cpu@0                                                                       };
                     Cortex-A9
                                                                                                  serial@101F0000 {
                                                     memory-mapped bus
                                                                                                  compatible = "arm,pl011";
                                                                                                  };
                                 serial@101F0000
                                                        external bus
                                                                                                  ...
                                   UART (pl011)
                                                                                                  flash@2,0 {
                                                                                                  compatible = "samsung,k8f1315ebm",
                                                                                                      "cfi-flash";
                                                        flash@2,0                                 };
                                                   chip select 2, offset 0                     };
````

## p. 26: Interrupt controller

![page 26](pages/p026.jpg)

````text
PLATFORM CONFIGURATION > DEVICE TREES > DISCOVERABILITY > SYNTAX

Interrupt controller
• A device tree might express also the interrupt that a peripheral
  might produce in terms of local pin of an existing interrupt                                     / {
                                                                                                     #address-cells = <1>;
  controller, as well as the interrupt controller that handles it.
                                                                                                     #size-cells = <1>;
• Here for example we specify that the serial interface generates                                    interrupt-parent = <&intc>;
  interrupts on pin 1 on the interrupt controller intc .                                             intc: interrupt-controller@10140000 {
                                                                                                      compatible = "arm,pl190";
                        IRQ                                                                           reg = <0x10140000 0x1000 >;
                                                 CPU                                                  interrupt-controller;
                                                                                                      #interrupt-cells = <2>;
                                                                                                   };
                                                                                                   serial@101f0000 {
                                                                                                      compatible = "arm,pl011";
                                                                                                      reg = <0x101f0000 0x1000 >;
                            intc (pl190)                    serial (pl011)
                                                                                                      interrupts = < 1 0 >; // (intno and flags, e.g.,
                            0x10140000                       0x101f0000
                                                                                                   active high or low)
                                                                                                   };
                                          interrupts = <1 0>                                          ...
                                                                                                   }
                   solid: bus and tree   dashed: interrupt links
````
