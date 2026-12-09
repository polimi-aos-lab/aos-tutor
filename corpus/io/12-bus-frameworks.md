# Bus frameworks

Deck: I/O and peripherals (`slides.io.pdf`), pages 60-72. Part: Linux High-Level Device management.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 60: Bus frameworks

![page 60](pages/p060.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL

                                                             Bus frameworks
````

## p. 61: The Platform bus framework

![page 61](pages/p061.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > BUS FRAMEWORKS

The Platform bus framework
What is it
• Designed for system-on-chip (SoC) and embedded devices
• Manages non-easily-discoverable hardware components
• Represent fixed hardware resources
• Defined in board-specific code or Device Tree
Key Advantages
• Simplifies driver development for embedded systems
• Encourages code reusability
• Maintains clean and maintainable codebase for board-specific logic
````

## p. 62: Example

![page 62](pages/p062.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > BUS FRAMEWORKS > THE PLATFORM BUS FRAMEWORK

Example
````

## p. 63: Simple device matching

![page 63](pages/p063.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > BUS FRAMEWORKS > THE PLATFORM BUS FRAMEWORK

Simple device matching

                                                                      Figure 10: Description
````

## p. 64: Device-tree-based device matching

![page 64](pages/p064.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > BUS FRAMEWORKS > THE PLATFORM BUS FRAMEWORK

Device-tree-based device matching

                                                                      Figure 11: Description
````

## p. 65: The PCI bus framework

![page 65](pages/p065.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > BUS FRAMEWORKS

The PCI bus framework
````

## p. 66: Logical/Physical view

![page 66](pages/p066.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > BUS FRAMEWORKS > THE PCI BUS FRAMEWORK

Logical/Physical view
````

## p. 67: Discovery

![page 67](pages/p067.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > BUS FRAMEWORKS > THE PCI BUS FRAMEWORK

Discovery
````

## p. 68: Discovery

![page 68](pages/p068.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > BUS FRAMEWORKS > THE PCI BUS FRAMEWORK

Discovery
   $ dmesg
   # The Linux kernel parses PCI configuration one by one
   ...             # [VID : DID]
   pci 0000:00:01.3: [4431:2212] type 00 class 0x040000
   pci 0000:00:01.3: quirk: [io 0x0600-0x063f] claimed by PIIX4 ACPI # ACPI I/O reservation
   pci 0000:00:01.3: quirk: [io 0x0700-0x070f] claimed by PIIX4 SMB # SMBus I/O reservation
   ...
   ...             # [VID : DID]
   pci 0000:00:02.0: [1234:1111] type 00 class 0x030000
   pci 0000:00:02.0: reg 0x10: [mem 0xfd000000-0xfdffffff pref]      # BAR 0
   pci 0000:00:02.0: reg 0x18: [mem 0xfebb0000-0xfebb0fff]           # BAR 2
   pci 0000:00:02.0: reg 0x30: [mem 0xfeba0000-0xfebaffff pref]      # expansion ROM

   # From lspci -vv
   00:02.0: ...
     Interrupt: pin A routed to IRQ 23
````

## p. 69: Discovery

![page 69](pages/p069.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > BUS FRAMEWORKS > THE PCI BUS FRAMEWORK

Discovery

                                                                      Figure 12: Description
````

## p. 70: probe() method

![page 70](pages/p070.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > BUS FRAMEWORKS > THE PCI BUS FRAMEWORK > DISCOVERY

 probe()       method
• To access the device memory, we need to request the memory region, start and stop offsets and map this memory
  region to some local pointer.

  /* Request the memory region associated with BAR b (essentially reserves it so that
     other calls will find it "busy"*/

                      // ↓ passed as parameter
  pci_enable_device_mem(pdev);
                      //   ↓ BAR number
  pci_request_region(pdev, b, "My PCI driver");

  /* Get the start and stop memory positions */
  mmio_start = pci_resource_start(pdev, b);
  mmio_len = pci_resource_len(pdev, b);

  u8 __iomem *hwmem; /* Memory pointer for the I/O operations */
  /* map provided resource to the local memory pointer */
  hwmem = ioremap(mmio_start, mmio_len);
  ...
  iowrite32(0xbaddcafe, hwmem); // example write into the device memory mapped region
````

## p. 71: probe() method

![page 71](pages/p071.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > BUS FRAMEWORKS > THE PCI BUS FRAMEWORK > DISCOVERY

 probe()       method
To register a handler for a PCI device, first allocate an interrupt vector, then obtain its Linux IRQ number. With
 PCI_IRQ_ALL_TYPES , the kernel may choose MSI-X, MSI, or legacy INTx, depending on device and platform
support:

  /* Request one vector; this may be MSI-X, MSI, or INTx. Error management not shown*/
  ret = pci_alloc_irq_vectors(pdev, 1, 1, PCI_IRQ_ALL_TYPES);

  irq = pci_irq_vector(pdev, 0);

  ret = request_irq(irq, irq_fnc, 0, "my-pci-device", pdev);

  /* Continue initializing the device; on success, return 0. */
  return 0;
````

## p. 72: Inspection

![page 72](pages/p072.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > BUS FRAMEWORKS > THE PCI BUS FRAMEWORK

Inspection
   root@e43fd856ef30:/scripts# lspci
   +---- bus number
   | +---- device number
   V V V---- function
   00:00.0 Host bridge: Intel Corporation ...
   ...
   00:0a.0 PCI bridge: Intel Corporation 8
   00:0d.0 SATA controller: Intel Corporation ...
   ...
   01:03.0 Ethernet controller: Intel Corporation 82540EM
````
