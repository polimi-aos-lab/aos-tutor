# Introduction

Deck: I/O and peripherals (`slides.io.pdf`), pages 52-59. Part: Linux High-Level Device management.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 52: Introduction

![page 52](pages/p052.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL

                                                                  Introduction
````

## p. 53: What is a device model?

![page 53](pages/p053.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > INTRODUCTION

What is a device model?
• The Linux kernel runs on several architectures and hardware platforms
• How maximize the reusability of code between platforms?
  ‣ Example: the same USB device driver to be usable on a x86 PC, or an ARM platform, even though the USB
    controllers used on these platforms are different.
• How to manage device lifetime (new device plugged in for example) without reinventing the wheel?
• This requires a clean organization of the code which is enforced by the kernel through an appropriate API based on
  a framework/bus matrix
````

## p. 54: Reusable building blocks for drivers

![page 54](pages/p054.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > INTRODUCTION

Reusable building blocks for drivers
                                                    Bus                   Device instances                 Driver

                                                                          Intel Gigabit NIC
                                                                            interface eth0
                                                    PCI                                                    e1000e
                                                                          Intel Gigabit NIC
                                                                            interface eth1

                                                                                                          FTDI–I2C
                                                    USB                   FTDI USB bridge
                                                                                                         bridge driver

                                                  Platform             16550-compatible UART              of serial

                                                                                      exposes

                                                   I2C bus                   I2C sensor                  Sensor driver

                                                    Reusable subsystem APIs: networking, serial/TTY, and I2C core
````

## p. 55: How subsystem cores reduce driver code

![page 55](pages/p055.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > INTRODUCTION

How subsystem cores reduce driver code
     Device instance                      Driver implements                              Core provides           Linux interface

                                            Chip register reads                          IIO core
                                                                                                             Readings per channel
           I2C sensor                        sample conversion                      device registration
                                                                                                            optional sample buffers
                                            channel description                 standard channel attributes

                                               Register access                           Serial core
                                                                                                                 TTY serial port
       Platform UART                           IRQ handling                      port state + TX buffering
                                                                                                                 terminal settings
                                               port callbacks                        TTY registration
````

## p. 56: The Bus/Driver/Device triplet

![page 56](pages/p056.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > INTRODUCTION

The Bus/Driver/Device triplet

                                                                       Figure 9: Description
````

## p. 57: Driver/Device matching

![page 57](pages/p057.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > INTRODUCTION

Driver/Device matching
````

## p. 58: Runtime representation (Sysfs and Kobjects)

![page 58](pages/p058.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > INTRODUCTION

Runtime representation (Sysfs and Kobjects)
• A kobject is the kernel’s generic object: a name, a                       Example: assume an I2C sensor 1-0048 where the driver exposes an attribute state .
                                                                            It does this via device_create_file
  reference count, a parent.
                                                                               struct device {
• Every device-model object embeds one:                                            struct kobject kobj;          /* embedded */
   struct device contains a struct kobject ;                                       ...
                                                                               };
  their parents form the tree under /sys/devices .
                                                                               static ssize_t state_show(struct device *dev,
• sysfs shows each registered kobject as a directory.                                  struct device_attribute *attr, char *buf)
                                                                               {
  Only the attributes a driver defines become files.                               struct my_sensor *s = dev_get_drvdata(dev);
                                                                                   return sysfs_emit(buf, "%s\n", s->fault ? "fault" : "ready");
• Kobjects emit uevents when they appear or                                    }
                                                                               static DEVICE_ATTR_RO(state);          /* -> dev_attr_state */
  disappear (add, remove); a changed attribute
  sends none unless the driver asks.                                           /* in probe() */
                                                                               device_create_file(dev, &dev_attr_state);

                                                                            This creates a file which can be read by user space processes.

                                                                               cat /sys/bus/i2c/devices/1-0048/state
                                                                               ready
````

## p. 59: Device events

![page 59](pages/p059.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > HIGH LEVEL DEVICE MANAGEMENT > THE DEVICE MODEL > INTRODUCTION

Device events
There are two main channels where a userspace                                                      Kernel                                          Userspace

application can listen for device events.                                               1. The device appears

• the uevent channel (used by the kernel e.g. when a                                    device register(&client->dev);
                                                                                                                          uevent       udevadm monitor --kernel
                                                                                                                                       KERNEL[..] add /devices/.../1-0048
  device appears or disappears). This is typically used by                                                               (netlink)

  the kernel to perform automatic activities when a
  device is added to the system.                                                        2. Its state changes

• the attribute’s file itself whenever it changes, waited                                s->fault = true;
                                                                                                                                     fd = open(".../1-0048/state", O RDONLY);
                                                                                                                                     read(fd, buf, n);       /* ready */
                                                                                                                          wake
  for with poll() . This can be used by any application                                  sysfs notify(&dev->kobj,
                                                                                                      NULL, "state");
                                                                                                                                     poll(fd, POLLPRI | POLLERR);
                                                                                                                                     lseek(fd, 0, SEEK SET);
  to be notified of specific device changes.                                                                                         read(fd, buf, n);       /* fault */

                                                                                        Independent: a state change sends no uevent,
                                                                                        unless the driver also calls kobject uevent(..., KOBJ CHANGE).
````
