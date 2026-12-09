# Discoverability

Deck: Platform configuration and Boot (`slides.boot.pdf`), pages 1-10. Part: ACPI.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: Platform configuration and Boot

![page 1](pages/p001.jpg)

````text
                                                            AO$
                                                            SLIDES·001

                                              ADVANCED OPERATING SYSTEMS

                         Platform configuration and Boot
                                                      Vittorio Zaccaria
                                  Systems Architecture Group | DEIB | Politecnico di Milano
````

## p. 2: PLATFORM CONFIGURATION

![page 2](pages/p002.jpg)

````text
PLATFORM CONFIGURATION
````

## p. 3: ACPI

![page 3](pages/p003.jpg)

````text
                                                     ACPI
````

## p. 4: Discoverability

![page 4](pages/p004.jpg)

````text
PLATFORM CONFIGURATION > ACPI

                                            Discoverability
````

## p. 5: Introduction

![page 5](pages/p005.jpg)

````text
PLATFORM CONFIGURATION > ACPI > DISCOVERABILITY

Introduction
When booting, the OS must know:
• Which devices are already present on the machine
• How interrupts are managed
• How many processors
Peripheral devices standards such as PCI are not enough to find and configure everything in a platform.
Two standards have evolved to provide the kernel with all the data of a platform (comprising PCI data)
• Advanced Configuration and Power Interface ( ACPI ). Used mainly on general purpose platforms ( intel ).
• Device trees. Used mainly on embedded platforms.
````

## p. 6: Introduction

![page 6](pages/p006.jpg)

````text
PLATFORM CONFIGURATION > ACPI > DISCOVERABILITY

Introduction
• Developed by Intel, Microsoft and Toshiba in 1996
• Provides an open standard for operating systems to:
  ‣ discover and configure computer hardware components,
  ‣ perform power management e.g. putting unused hardware components to sleep,
  ‣ perform auto configuration e.g. Plug and Play and hot swapping, and
  ‣ perform status monitoring.
• No need to include platform-specific code for every platform.
• No need to ship a separate (binary) kernel for every platform
````

## p. 7: Representation

![page 7](pages/p007.jpg)

````text
PLATFORM CONFIGURATION > ACPI > DISCOVERABILITY

Representation
                                                                                • The firmware provides a platform description through
                                                                                  ACPI tables. Some tables contain static data, while the
                                                                                  DSDT and SSDTs contain byte-code executable (AML)
                                                                                  definition blocks.
                                                                                • ACPICA loads the tables, builds the ACPI namespace,
                                                                                  handles events, and interprets AML on behalf of the
                                                                                  Linux ACPI subsystem.
                                                                                • Linux ACPI drivers translate ACPI devices and
                                                                                  notifications into standard kernel interfaces; for
                                                                                  example, acpi_button reports lid changes through
                                                                                  the input subsystem.
````

## p. 8: Namespace

![page 8](pages/p008.jpg)

````text
PLATFORM CONFIGURATION > ACPI > DISCOVERABILITY

Namespace
The acpi namespace is a hierarchical data structure describing the underlying hardware platform.

  \                            ; root
  +--+ _PR                     ; processor
  |     +-- CPU0               ; first processor
  ...
  ...
  +--+ _TZ                     ; thermal control
  |     ...
  |     +--- PFAN              ; the fan
  +--+ _SB                     ; system bus
  |     ...
  |     +--- BAT0              ; the battery device
  |     |    +--- _HID         ; the identifier of the battery
  |     |    +--- _BST         ; the method to check for the status of the battery
  |     |    +--- _BIF         ; the method to get the battery information
  ....
  |     +--- PCI0              ; PCI Root bridge
  |          ...
  |          +--- GFX          ; The graphics adapter
  |               +--- _ADR;   ; The PCI bus address
  |               +--- LCD     ; The LCD output device
  |                    +--_BCL ; The method to control the backlight
````

## p. 9: Device example (Battery)

![page 9](pages/p009.jpg)

````text
PLATFORM CONFIGURATION > ACPI > DISCOVERABILITY

Device example (Battery)
• A battery might appear in the ACPI device tree as BAT0.
• Catting these /proc files results in invoking _BIF and _BST methods of the BAT0 object.

   cat /proc/acpi/battery/BAT0/info                                                cat /proc/acpi/battery/BAT0/state
   present:                 yes                                                    present:                 yes
   design capacity:         5100 mAh                                               capacity state:          ok
   last full capacity:      5100 mAh                                               charging state:          charged
   battery technology:      rechargeable                                           present rate:            0 mA
   design voltage:          11100 mV                                               remaining capacity:      5100 mAh
   design capacity warning: 420 mAh                                                present voltage:         11100 mV
   design capacity low:     156 mAh
   cycle count:              0
   capacity granularity 1: 264 mAh
   capacity granularity 2: 3780 mAh
   model number:            PA3465U
   serial number:           3658Q
   battery type:            Li-Ion
   OEM info:                COMPAL
````

## p. 10: Device example (Fan)

![page 10](pages/p010.jpg)

````text
PLATFORM CONFIGURATION > ACPI > DISCOVERABILITY

Device example (Fan)
Here's the actual AML code that the kernel must interpret to control the fan:

    Scope(\_TZ){
      ...
      OperationRegion(FANR, SystemIO, 0x8000, 0x10)
      Field(FANR ...){ FCTL, 8 }
      PowerResource(PFAN, 0, 0) {
        Method(_ON) { Store(0x4,FCTL) }
        Method(_OFF) { Store(0x0,FCTL) } } }

•   OperationRegion(name, space, offset, length) defines the address region associated with this device; here
    SystemIO , i.e., the I/O port space

•   Field defines a register in the region with a specific field. Here we have a single field named FCTL of 8 bits

• To turn on and off the fan, the methods write in this register
````
