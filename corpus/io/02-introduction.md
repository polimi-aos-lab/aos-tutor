# Introduction

Deck: I/O and peripherals (`slides.io.pdf`), pages 4-10. Part: System architecture and IO.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 4: Introduction

![page 4](pages/p004.jpg)

````text
SYSTEM ARCHITECTURE AND IO

Introduction
The logical view of CPU-to-device communication—via memory-mapped IO or port-based IO—is abstract.
Devices are connected through
• point-to-point links or
• intermediate chips, such as an IO chipset
  communicating with the CPU by protocols like Intel’s
  DMI.
PCI Express (PCIe) is a high-speed, serial, point-to-point
interconnect; switches can connect peripherals (network
cards, SSDs, graphics cards) into a PCIe fabric.
• In this example, the graphics card connects directly to
  the CPU, while several other devices are attached
  through the chipset.
• PCIe uses multiple lanes—e.g., 4 for SSDs, 16 for a
  GPU—reflecting practical motherboard design.
                                                                                         Figure 1: A modern system architecture
````

## p. 5: CPU to device communication

![page 5](pages/p005.jpg)

````text
SYSTEM ARCHITECTURE AND IO

                             CPU to device communication
````

## p. 6: Port I/O Instructions

![page 6](pages/p006.jpg)

````text
SYSTEM ARCHITECTURE AND IO > CPU TO DEVICE COMMUNICATION

Port I/O Instructions
• Port bus I/O operations are done through special I/O instructions.
• Some devices are assigned a port number in the I/O address space which names the device and must be used
  with the instructions
• For example on intel you use the in and out (privileged)
````

## p. 7: Example legacy UART

![page 7](pages/p007.jpg)

````text
SYSTEM ARCHITECTURE AND IO > CPU TO DEVICE COMMUNICATION > PORT I/O INSTRUCTIONS

Example legacy UART
Example: on a legacy x86 PC, a UART configured as COM2 commonly uses I/O base port 0x2f8.

                                                     Figure 2: IO Control Registers for a classic UART device

To read a character received through the receive wire, you would use the following assembly code.

   movw $0x2f8, %dx             # UART base port; RBR when read
   inb %dx, %al                 # read one received byte into AL
````

## p. 8: Available ports

![page 8](pages/p008.jpg)

````text
SYSTEM ARCHITECTURE AND IO > CPU TO DEVICE COMMUNICATION > PORT I/O INSTRUCTIONS

Available ports
   % cat /proc/ioports
   0000-0cf7 : PCI Bus 0000:00
     0000-001f : dma1
     0020-0021 : pic1
     0040-0043 : timer0
     0050-0053 : timer1
     0060-0060 : keyboard
     0064-0064 : keyboard
     0070-0071 : rtc0
     0080-008f : dma page reg
     00a0-00a1 : pic2
     00c0-00df : dma2
     ...
     03f8-03ff : serial
````

## p. 9: Memory-mapped IO

![page 9](pages/p009.jpg)

````text
SYSTEM ARCHITECTURE AND IO > CPU TO DEVICE COMMUNICATION

Memory-mapped IO
Gained importance as in / out instructions are inefficient and limited in their use of registers. Additionally, there
is a restriction of only 216 port numbers.
In fact, devices registers can operated on with loads/stores to specific physical addresses (also called memory
mapped registers).
In a Linux driver, map the device’s physical MMIO region before writing 0x80 to a 32-bit register at illustrative
address 0xc0100 :

   void __iomem *device_control = ioremap(0xc0100, sizeof(u32));
   if (!device_control)
       return -ENOMEM;
   writel(0x80, device_control);
   /* When the mapping is no longer needed: iounmap(device_control); */
````

## p. 10: Available mapped devices

![page 10](pages/p010.jpg)

````text
SYSTEM ARCHITECTURE AND IO > CPU TO DEVICE COMMUNICATION > MEMORY-MAPPED IO

Available mapped devices
Example, the ethernet device e1000

   % cat /proc/iomem
   ...
   08000000-febfffff : PCI Bus 0000:00
     ...
     feb80000-feb9ffff : 0000:00:03.0
       feb80000-feb9ffff : e1000
   ...
````
