# Devices

Deck: slides.mcs-intro (`slides.mcs-intro.pdf`), pages 66-76. Part: Hardware support.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 66: Devices

![page 66](pages/p066.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT

Devices
Key questions:
• How do you allocate device resources to multiple safely and securely isolated applications and operating systems?
• How do you scale the resources?
• How do you maintain the principle of least privilege?
There are currently two ways to make a device available to software:
     1. Direct assignment

     2. Mediation
         • Full emulation
         • Paravirtualization.
````

## p. 67: Full emulation

![page 67](pages/p067.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > DEVICES

Full emulation
• Trapping and emulating all accesses to control device
  registers.
• When the device is shared, the driver in the hypervisor
  or the emulation layer must
  ‣ arbitrate between VMs and
  ‣ avoid interference between requestors;
• May introduce a performance cost
• Requires the hypervisor to include a device specific
  driver
                                                            Figure 2: Description
• Increasing challenges in safety, security and
  certification related.
````

## p. 68: Paravirtualisation

![page 68](pages/p068.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > DEVICES

Paravirtualisation
• VM device driver (paravirtualized driver) is aware that
  the device is virtualized
• Collaborates with the hypervisor driver to avoid trap
  and emulate cost,
• Still a VM exit cost for calling this central driver, as well
  as a certification cost, since a common design principle
  requires that the hypervisor be as small as possible.
VirtIO
• VirtIO is a Standard interface for paravirtualising
  drivers                                                         Figure 3: Description

• The driver communicates with the hypervisor through a
  shared memory region. We refer to this region as the
  “virtqueue”.
• Split queue mechanism (driver can manipulate only
  avail, while hypervisor only used)
````

## p. 69: Passthrough

![page 69](pages/p069.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > DEVICES

Passthrough
• Single VM completely owns the device, and
• Can read/write the device registers, share memory, and
  handle the interrupts.
• The VM driver in this case is the native driver, with the
  VM able to achieve near-native performance.
• The drawback in this case is that the device is not
  shared. On virtualized ECUs, LIN and CAN buses for
  example could be passed through.

                                                              Figure 4: Description
````

## p. 70: Passthrough

![page 70](pages/p070.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > DEVICES

Passthrough
• Direct device assignment: improves performance but introduces two main issues:
  ‣ Lack of scalability
  ‣ Security vulnerabilities (e.g., rogue device that does DMA in unprotected memory regions)
• Introduction of hardware support for I/O virtualization:
  ‣ I/O Memory Management Unit (IOMMU) for security
  ‣ Single-Root I/O Virtualization (SRIOV) for scalability
````

## p. 71: Security issues

![page 71](pages/p071.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > DEVICES > PASSTHROUGH

Security issues

                                                                    Figure 5: Description

The problem with direct device assignment is security. If a VM controls a device with DMA, it can perform DMA
operations on any memory location, leading to potential security breaches by accessing other VMs’ memory.
````

## p. 72: General solution - IOMMU

![page 72](pages/p072.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > DEVICES > PASSTHROUGH > PROTECTING OTHER GUESTS

General solution - IOMMU

                                                                         Figure 6: w:750px
````

## p. 73: Embedded solution - IOMPU (or SMPU or XMPU…)

![page 73](pages/p073.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > DEVICES > PASSTHROUGH > PROTECTING OTHER GUESTS

Embedded solution - IOMPU (or SMPU or XMPU…)

                                                                       Figure 7: Description
````

## p. 74: Driver domains

![page 74](pages/p074.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > DEVICES

Driver domains
• Mixes the pass-through with paravirtualization.
• Driver is moved into a guest “driver domain”
• There are typically two kinds of drivers involved in the
  processing in the driver VM:
  ‣ a backend driver receiving commands from the
    paravirtualized driver,
  ‣ and a device specific driver actually owning the
    hardware.
• There is still a performance cost, but one benefit over
  the device emulation design here is avoiding drivers in    Figure 8: Description

  the hypervisor for a smaller TCB and improved security.
````

## p. 75: A peek into hardware virtualisation for real-time MCS

![page 75](pages/p075.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > DEVICES

A peek into hardware virtualisation for real-time MCS
````

## p. 76: VIRTUALISATION AND MCS > HARDWARE SUPPORT

![page 76](pages/p076.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT
````
