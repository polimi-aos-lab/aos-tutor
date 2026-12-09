# Introduction to devices in Linux

Deck: I/O and peripherals (`slides.io.pdf`), pages 31-35. Part: Linux High-Level Device management.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 31: Linux High-Level Device management

![page 31](pages/p031.jpg)

````text
                      Linux High-Level Device management
````

## p. 32: Introduction to devices in Linux

![page 32](pages/p032.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT

                                     Introduction to devices in Linux
````

## p. 33: Device categories

![page 33](pages/p033.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > INTRODUCTION TO DEVICES IN LINUX

Device categories
• Devices are divided into three categories:
  ‣ A character device exposes driver-defined operations, often as a byte stream. Buffering depends on the driver
    or subsystem.
  ‣ A block device exposes addressable sectors. Filesystems commonly access it through the page cache (random
    access).
  ‣ A network device exchanges packets through the networking stack.
````

## p. 34: Device special files

![page 34](pages/p034.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > INTRODUCTION TO DEVICES IN LINUX

Device special files
• Linux integrates devices into the file system as special
  files
• Each device is assigned a path name, usually in /dev .
  For example, if you had a uart device named ‘serialaos’
  🙂, this would be assigned the file /dev/serialaos .
````

## p. 35: Device major and minor numbers

![page 35](pages/p035.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > INTRODUCTION TO DEVICES IN LINUX

Device major and minor numbers
• Each driver has what is called a [major device number that serves to identify it](https://www.kernel.org/doc/
  Documentation/admin-guide/devices.txt).
• If a driver supports multiple devices, say, two disks of the same type, each disk has a minor device number that
  identifies it.
• Example (same driver, different disks or partitions)

      bash
      ls -l #raw("/dev/sd*")
      #                      +--- major
      #                      V V--- minor
      brw-rw---- 1 root disk 8, 1 9 apr 09.31 #raw("/dev/sda1")
      brw-rw---- 1 root disk 8, 2 9 apr 09.31 #raw("/dev/sda2")
````
