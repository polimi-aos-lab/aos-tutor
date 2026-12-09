# Part A — Polled transmit

Deck: Lab 5 — Writing a UART driver for Linux (`lab-5.pdf`), pages 6-12.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 6: Part A — Polled transmit

![page 6](pages/p006.jpg)

````text
                                          Part A — Polled transmit
````

## p. 7: The 16550 UART

![page 7](pages/p007.jpg)

````text
The 16550 UART
````

## p. 8: The 16550 registers

![page 8](pages/p008.jpg)

````text
The 16550 registers
  O F FSET        DLA B       REA D                                   W RI TE
  0               0           RBR: received byte                      THR: byte to send
  0               1           DLL: baud divisor, low byte             same
  1               0           IER: interrupt enable                   same
  1               1           DLM: baud divisor, high byte            same
  2               —           IIR: interrupt identification           FCR: FIFO control
  3               —           LCR: line control (bit 7 = DLAB)        same
  4               —           MCR: modem control                      same
  5               —           LSR: line status (bit 5 = THRE)         —

Addresses are 0x2F8 + offset . Baud rate is 115200 / divisor . Full details: 16550 datasheet.
````

## p. 9: A1 · Task: claim the ports, register the device

![page 9](pages/p009.jpg)

````text
A1 · Task: claim the ports, register the device
Use one #define BASE 0x2F8 and address registers as BASE + offset . In init:
     1. reserve the 8 ports with request_region ; if they are busy return -EBUSY ;

     2. then register a character device named serialaos with a dynamic major and print
         serialaos: major=<major> ; on failure release the ports.

Exit undoes both in reverse order. QEMU ignores baud rate and line format, and the FIFO is off after reset: you do not
program them here (see question 7).

  N E ED                                  A PI
  reserve / release I/O ports              request_region ,         release_region    ( <linux/ioport.h> )
  port I/O                                 inb(port) ,      outb(value, port)        ( <linux/io.h> )
  character device, dynamic major          register_chrdev(0, name, &fops) ,           unregister_chrdev
````

## p. 10: A2 · Task: a polled write

![page 10](pages/p010.jpg)

````text
A2 · Task: a polled write
Fill a struct file_operations with .owner = THIS_MODULE and .write . For each byte of the user buffer:
     1. fetch it with get_user(c, buf + i) ; stop on failure;

     2. busy-wait until LSR bit 5 ( 0x20 , THRE: transmit holding register empty) is 1, calling cpu_relax() in the
        loop;

     3. write it to THR .
Return the number of bytes sent, or -EFAULT if not even the first byte of a non-empty request could be read.
Serialize concurrent writers with a DEFINE_MUTEX : get_user may sleep on a page fault.
````

## p. 11: A · Checkpoint

![page 11](pages/p011.jpg)

````text
A · Checkpoint
   # Guest
   grep -c 02f8 /proc/ioports
   insmod /modules/lab-5-work.ko
   grep serialaos /proc/ioports /proc/devices
   M=$(awk '$2=="serialaos" {print $1}' /proc/devices); echo major=$M
   mknod -m 600 /dev/serialaos c $M 0
   echo "hello from the guest" > /dev/serialaos; echo write_status=$?
   cat /dev/serialaos; echo read_status=$?
   rmmod module
   grep -c serialaos /proc/ioports

Expected: 0 , then 02f8-02ff : serialaos and a major (248 in our run), write_status=0 , the text in terminal
2, cat: read error: Invalid argument (no .read yet), 0 after rmmod .
````

## p. 12: A · Questions

![page 12](pages/p012.jpg)

````text
A · Questions
     1. What does request_region prevent? Does it stop anyone from calling inb / outb on those ports?

     2. Why must the guest kernel register only one 8250 port for this lab to work?

     3. Why must you redo mknod after every insmod ?

     4. Why a mutex and not a spinlock in write ?

     5. Where do the bytes go when nothing is connected to terminal 2?

     6. How much CPU does polling cost at a real 115200 baud?

     7. What would a driver for real hardware have to program before sending?
````
