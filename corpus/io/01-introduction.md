# Introduction

Deck: I/O and peripherals (`slides.io.pdf`), pages 1-3. Part: System architecture and IO.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: I/O and peripherals

![page 1](pages/p001.jpg)

````text
                                                AO$
                                                SLIDES·001

                                  ADVANCED OPERATING SYSTEMS

                        I/O and peripherals
                                          Vittorio Zaccaria
                      Systems Architecture Group | DEIB | Politecnico di Milano
````

## p. 2: System architecture and IO

![page 2](pages/p002.jpg)

````text
                      System architecture and IO
````

## p. 3: Introduction

![page 3](pages/p003.jpg)

````text
SYSTEM ARCHITECTURE AND IO

Introduction
A bus is a connection channel between the CPU and the
peripherals.
Communication between the CPU and devices can
happen over two buses, the memory bus and the port
bus.
• Memory bus: Communication happens through loads
  and stores; here device registers to send/receive data
  are exposed as memory addresses on the address
  space of the CPU. This is also called Memory-mapped
  IO.
• Port bus: Uses special instructions and special
  addressing modes (port indices). This is called Port-
  based IO.
````
