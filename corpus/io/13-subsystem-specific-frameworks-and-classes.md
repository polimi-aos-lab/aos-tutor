# Subsystem-specific frameworks and classes

Deck: I/O and peripherals (`slides.io.pdf`), pages 73-79. Part: Linux High-Level Device management.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 73: Subsystem-specific frameworks and classes

![page 73](pages/p073.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL

                           Subsystem-specific frameworks and classes
````

## p. 74: Introduction

![page 74](pages/p074.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > SUBSYSTEM-SPECIFIC FRAMEWORKS AND CLASSES

Introduction

                                                                      Figure 13: Description
````

## p. 75: List of frameworks

![page 75](pages/p075.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > SUBSYSTEM-SPECIFIC FRAMEWORKS AND CLASSES

List of frameworks
• RTC (Real Time Clock) framework: For clocks, provides APIs for time read/set, alarms, etc.
• UART/serial framework: For serial interfaces and UARTs
• GPIO framework: For generic input/output pin control
• IIO (Industrial I/O): For sensors, ADCs, and industrial data acquisition devices
• DMAEngine framework: For direct memory access management
• Media (V4L2/Camera/Audio) frameworks: For cameras, microphones, and multimedia devices
• Memory Technology Devices (MTD): For flash and other memory chips
• Thermal framework: For temperature sensors and cooling devices
• MMC/SD/SDIO framework: For SD/memory cards
• SCSI and ATA frameworks: For disks and storage interfaces
• Netdevice framework: For network cards and network interfaces
• Framebuffer/display framework: For graphics display devices
• Input device framework: For keyboards, mice, touchscreens
````

## p. 76: The UART framework

![page 76](pages/p076.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > SUBSYSTEM-SPECIFIC FRAMEWORKS AND CLASSES > EXAMPLE

The UART framework

                                                                        Figure 14: figure-2
````

## p. 77: The UART framework

![page 77](pages/p077.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > SUBSYSTEM-SPECIFIC FRAMEWORKS AND CLASSES > EXAMPLE

The UART framework
````

## p. 78: Device classes

![page 78](pages/p078.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > SUBSYSTEM-SPECIFIC FRAMEWORKS AND CLASSES

Device classes
• Many subsystem cores publish devices by function under /sys/class , independently of their physical bus.
• A class groups related devices; their user-facing operations are defined by the corresponding subsystem, not by
  class membership alone.
• How it works:
  ‣ Entries under /sys/class/<class>/ point to devices in the physical hierarchy.
  ‣ Some class devices have nodes in /dev , such as /dev/ttyS0 or /dev/input/event0 ; network interfaces
    normally do not.
  ‣ Subsystem cores provide common user-facing interfaces while hardware drivers implement device-specific
    behavior.
````

## p. 79: Example TTY class

![page 79](pages/p079.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > SUBSYSTEM-SPECIFIC FRAMEWORKS AND CLASSES > DEVICE CLASSES

Example TTY class
• TTY ports backed by platform UARTs, PCI serial cards, or USB serial adapters can appear as /dev/ttyS* or
   /dev/ttyUSB* .

•    /sys/class/tty/<name>/ links to the registered TTY device; available attributes depend on the device and
    driver.
• Terminal settings such as baud rate are configured through termios, for example with stty -F /dev/ttyS0 , not
  through a standard sysfs baudrate file.
• UART and USB-serial drivers register ports through their respective subsystem cores, which connect them to TTY.
````
