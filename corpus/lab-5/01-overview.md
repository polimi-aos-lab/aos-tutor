# Overview

Deck: Lab 5 — Writing a UART driver for Linux (`lab-5.pdf`), pages 1-5.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: Lab 5 — Writing a UART driver for Linux

![page 1](pages/p001.jpg)

````text
                                                   AO$
                                                   SLIDES·001

                                          ADVANCED OPERATING SYSTEMS

             Lab 5 — Writing a UART driver for Linux
                                               Vittorio Zaccaria
                                               Politecnico di Milano
````

## p. 2: Overview

![page 2](pages/p002.jpg)

````text
                                          Overview
````

## p. 3: What you will build

![page 3](pages/p003.jpg)

````text
What you will build
One character driver for the second PC serial port (COM2: a 16550 UART at I/O ports 0x2F8–0x2FF , IRQ 3), written
in two stages, then used for real.
• Part A — polled transmit. Claim the ports, program the UART, register /dev/serialaos , and send bytes by
  polling a status bit.
• Part B — interrupt-driven receive. Handle IRQ 3, queue received bytes in a ring buffer, and make read sleep
  until data arrives.
• Part C — use the driver. Profile your own driver with perf and carry the profile out of the guest through
   /dev/serialaos .

Each stage ends with a build and a checkpoint in QEMU. Answer the questions on each checkpoint slide before
moving on.
````

## p. 4: The driver we are going to build

![page 4](pages/p004.jpg)

````text
The driver we are going to build
````

## p. 5: Set up the module and COM2

![page 5](pages/p005.jpg)

````text
Set up the module and COM2
   # Host
   mkdir -p modules/lab-5-work
   printf '%s\n' 'include $(dir $(lastword $(MAKEFILE_LIST)))../common.mk' \
     > modules/lab-5-work/Makefile

Write modules/lab-5-work/module.c from the Lab 1 hello module. You need two host terminals:

   # Terminal 1: guest console, QEMU with COM2 on TCP port 6000
   T=amd64 E=full make dev-up          # once
   T=amd64 E=full make dev-build       # after every change
   T=amd64 E=full make UART2=6000 dev-run
   # Terminal 2: the "other end of the cable"
   T=amd64 E=full make UART2=6000 dev-uart2

Terminal 2 shows what the guest sends on COM2 and sends each line you type. Close it with Ctrl-C . Browser
frontend: tasks AOS: Run QEMU with COM2 on port 6000 (1 vCPU) and AOS: Connect to COM2 (port 6000). Exit
QEMU with Ctrl-] , then x .
The guest kernel registers only ttyS0 (the console), so COM2 is free for you.
````
