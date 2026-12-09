# Part B — Interrupt-driven receive

Deck: Lab 5 — Writing a UART driver for Linux (`lab-5.pdf`), pages 13-18.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 13: Part B — Interrupt-driven receive

![page 13](pages/p013.jpg)

````text
                             Part B — Interrupt-driven receive
````

## p. 14: Driver architecture

![page 14](pages/p014.jpg)

````text
Driver architecture

                                          Figure 1: lab 5 driver
````

## p. 15: B1 · Task: an interrupt handler

![page 15](pages/p015.jpg)

````text
B1 · Task: an interrupt handler
    R E GISTER                               V AL UE   M EA NI NG
     IER    ( BASE + 1 )                      0x01     interrupt on received data
     IIR    ( BASE + 2 ) &            0x0f    0x04     received data available: read   RBR
     MCR    ( BASE + 4 )                      0x08     OUT2: routes the UART interrupt to the PC IRQ line

• Add a 64-byte DEFINE_KFIFO(fifo, char, 64) , a DECLARE_WAIT_QUEUE_HEAD(wq) and a dropped counter.
• The handler returns IRQ_NONE unless IIR says “data available”; otherwise it kfifo_put s the byte from RBR
  (counting it in dropped if the fifo is full), wakes readers and returns IRQ_HANDLED .
•                                    request_irq(3, handler, 0, "serialaos",
    In init, after request_region :    &fifo)                                       ; free it if register_chrdev fails.
    Enable the interrupt ( MCR , then IER ) only after everything succeeded. In exit: unregister, IER=0 , free_irq ,
    release, and print dropped=<n> .
````

## p. 16: B2 · Task: a blocking read

![page 16](pages/p016.jpg)

````text
B2 · Task: a blocking read
Add .read :
• sleep until the fifo is not empty with wait_event_interruptible ; if a signal interrupted the wait, return
   -ERESTARTSYS ;

• under the mutex, copy with kfifo_to_user(&fifo, buf, n, &copied) ; return its error or copied ;
• if another reader emptied the fifo first ( copied == 0 ), wait again instead of returning 0.

  N E ED                   API
  IRQ                       request_irq ,    free_irq ,    irqreturn_t ,          IRQ_HANDLED / IRQ_NONE
  byte queue                DEFINE_KFIFO ,   kfifo_put ,      kfifo_is_empty ,        kfifo_to_user   ( <linux/kfifo.h> )
  sleep / wake              DECLARE_WAIT_QUEUE_HEAD ,      wait_event_interruptible ,         wake_up_interruptible
````

## p. 17: B · Checkpoint

![page 17](pages/p017.jpg)

````text
B · Checkpoint
   # Guest
   insmod /modules/lab-5-work.ko
   M=$(awk '$2=="serialaos" {print $1}' /proc/devices)
   mknod -m 600 /dev/serialaos c $M 0
   grep serialaos /proc/interrupts
   mknod -m 666 /dev/null c 1 3
   cat /dev/serialaos & CAT=$!

The guest shell has no controlling terminal: Ctrl-C does not reach cat , so run it in the background (its stdin
becomes /dev/null , missing in the initramfs). Type ciao from the host in terminal 2, then:

   # Guest
   grep serialaos /proc/interrupts
   kill $CAT

Paste a 100-character line in terminal 2 with nobody reading, then head -c 64 /dev/serialaos | wc -c and
 rmmod module .

Expected: the line appears in the guest; IRQ 3 counts 19; 64 ; dropped=37 .
````

## p. 18: B · Questions

![page 18](pages/p018.jpg)

````text
B · Questions
     1. Why can the handler and read share the kfifo without a lock between them?

     2. What is IRQ_NONE for?

     3. Why 19 interrupts for ciao from the host ?

     4. Why not check the fifo and then go to sleep?

     5. What happens when kill hits a cat waiting in read ?

     6. Why a mutex, and not a spinlock, around kfifo_to_user ?

     7. Why 37 bytes lost out of 101?
````
