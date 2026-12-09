# Booting a general purpose Linux

Deck: Platform configuration and Boot (`slides.boot.pdf`), pages 31-34. Part: Booting.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 31: Booting a general purpose Linux

![page 31](pages/p031.jpg)

````text
BOOTING

                                  Booting a general purpose Linux
````

## p. 32: UEFI

![page 32](pages/p032.jpg)

````text
BOOTING > BOOTING A GENERAL PURPOSE LINUX

UEFI
• Replacement of BIOS
• Modular (you can extend it with drivers)
• Runs on various platforms and written in C
• Takes control right after the system is powered on and loads the firmware settings into RAM from nvRAM
• Startup files:
  ‣ Stored in a dedicated FAT32 partition
  ‣ Use standard pathnames, e.g., Linux: elilo.efi , OS X: boot.efi
````

## p. 33: GUID partition table

![page 33](pages/p033.jpg)

````text
BOOTING > BOOTING A GENERAL PURPOSE LINUX

GUID partition table
• No need for MBR code (ignore block 0)
• Uses GUID Partition Table (GPT)
  ‣ Describes layout of the partition table on a disk
  ‣ Occupies blocks 1-33
• UEFI understands Microsoft FAT file systems
  ‣ Apple’s UEFI knows HFS+ in addition

                                                                                             Figure 5: The GUID partition table format
````

## p. 34: Example disk structure

![page 34](pages/p034.jpg)

````text
BOOTING > BOOTING A GENERAL PURPOSE LINUX > GUID PARTITION TABLE

Example disk structure
````
