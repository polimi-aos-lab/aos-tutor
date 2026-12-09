# Booting an embedded Linux

Deck: Platform configuration and Boot (`slides.boot.pdf`), pages 35-36. Part: Booting.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 35: Booting an embedded Linux

![page 35](pages/p035.jpg)

````text
BOOTING

                                  Booting an embedded Linux
````

## p. 36: Introduction

![page 36](pages/p036.jpg)

````text
BOOTING > BOOTING AN EMBEDDED LINUX

Introduction
                                                                                   On embedded platforms
                                                                                   • simple BootROM instead of the BIOS or UEFI,
                                                                                     minimal access to mass storage (MMC,FLASH)
                                                                                   • a first stage bootloader (FSBL) must be used to setup
                                                                                     hardware
                                                                                   • a second stage bootloader (SSBL) is used for booting
                                                                                     up the OS
                                                                                   • miriads of second stage bootloaders: UBOOT, ARM
                                                                                     TFA, Barebox, etc..
                             Figure 6: Description                                 • several tools to build such images: Buildroot, OpenWrt,
                                                                                     Yocto project
````
