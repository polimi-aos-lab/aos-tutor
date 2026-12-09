# Solution

Deck: 20240209b (`20240209b.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20240209b

![page 1](pages/p001.jpg)

````text
                                 Advanced Operating Systems - Part B, Jan 15th, 2024

                                           Exercises and solutions
    Exercise 1 — Kernel programming (Points 8)

    You are in charge of creating a Linux driver for measuring the actual data rate (Bytes/sec) received from an
    UART. The task can be easily accomplished by installing an interrupt handler that counts bytes as they arrive and
    setting up a periodic timer that every 5 seconds computes the rate and prints it on the kernel log. We are going
    thus to recap some information about the UART (this is the same you have seen during the labs, so it should not
    be something new) and the Linux timers.

    UART RECAP
    For the UART 16550 serial transceiver device we will interact with some of its registers assuming they are mapped
    in port IO space from address 0x2f8, in particular:
                                  Offset    Identifier   Name
                                    0x0     RBR          Receiver Buffer Register
                                    0x2     IIR          Interrupt Identification Register
                                    0x5     LSR          Line Status Register
    where
       • RBR contains the byte just received.
       • IIR allows to identify the type of interrupt arrived, Bit 0 is the interrupt pending bit (0: interrupts pending,
         1: no interrupt pending), Bits 3 to 1 are for interrupt identification where, specifically, 010 corresponds to
         received data available, 011 is typically an error during reception. The first one is cleared by reading RBR,
         the second by reading LSR.
       • LSR contains status flags. You typically must read this register to clear any receiver error.

    TIMERS
    The Linux Kernel provides an API to create timers that are not periodic by default. Each timer has type timer_list
    and the callback invoked when it elapses is set up by using a setup_timer() function:
1   void setup_timer(struct timer_list *timer, void (*func)(struct timer_list *),
2                    int flags); // use flags = 0

    To modify and/or set the absolute expiration time in jiffies of the timer you must use
1   extern int mod_timer(struct timer_list *timer, unsigned long expires);

    For convenience you can convert milliseconds to jiffies with “msecs_to_jiffies(period_in_ms)”

    Question 1.1 (Points 4)
    Given the following definitions
1   #define UART_BASE 0x2f8 // Set port base to 0x2f8
2   #define UART_LEN 8
3   #define UART_IRQ 3 // Set interrupt number to 3
4   #define UART_RBR (UART_BASE + 0)
5   #define UART_IIR (UART_BASE + 2) // Interrupt Identification Register
6   #define UART_LSR (UART_BASE + 5) // Line Status Register
7   static struct timer_list uart_timer;
8   static unsigned long data_received = 0;
9   irqreturn_t uart_interrupt_handler(int irq, void *dev_id) {...

    complete the function uart_interrupt_handler to increase data_received whenever a valid byte is received.
    Note, if an error occurred during the reception, data_received should not be incremented.
````

## p. 2: Solution

![page 2](pages/p002.jpg)

````text
     Solution
     See next question’s solution

     Question 1.2 (Points 4)
     Write the module initialisation code (uart_speed_init()) which must acquire all the necessary resources for
     setting up uart_interrupt_handler() and print the data rate every 5 seconds (using the timer API). Use printk
     to print on the kernel log.

     Solution
     Note that the shared variable data_received must be protected by a lock across interrupt contexts (UART and
     the timer) so we must use a spinlock_t AND disable interrupts.

1    #include "linux/spinlock.h"
2    #include "linux/spinlock_types.h"
3    #include <linux/init.h>
4    #include <linux/interrupt.h>
5    #include <linux/io.h>
6    #include <linux/ioport.h>
7    #include <linux/kernel.h>
8    #include <linux/module.h>
9    #include <linux/timer.h>
10

11   MODULE_LICENSE("GPL");
12   MODULE_AUTHOR("Vittorio Zaccaria");
13   MODULE_DESCRIPTION("A Module to measure UART 16550 interrupt rate and "
14                      "acknowledge character reception");
15

16   #define UART_BASE 0x2f8 // Set port base to 0x2f8
17   #define UART_LEN 8
18   #define UART_IRQ 3 // Set interrupt number to 3
19

20   #define UART_RBR (UART_BASE + 0)
21   #define UART_IIR (UART_BASE + 2) // Interrupt Identification Register
22   #define UART_LSR (UART_BASE + 5) // Line Status Register
23

24   static struct timer_list uart_timer;
25   static unsigned long data_received = 0;
26   DEFINE_SPINLOCK(dr_lock);
27

28   irqreturn_t uart_interrupt_handler(int irq, void *dev_id) {
29     unsigned char iir = inb(UART_IIR);
30     switch ((iir >> 1) & 0xf) {
31     case 0x2:
32       spin_lock_irq(&dr_lock);
33       data_received++; // Increment interrupt count
34       spin_unlock_irq(&dr_lock);
35       (void)inb(UART_RBR);
36       break;
37     case 0x3:
38       (void)inb(UART_LSR);
39       (void)inb(UART_RBR);
40       break;
41     }
42     return IRQ_HANDLED;
````

## p. 3: 43   }

![page 3](pages/p003.jpg)

````text
43   }
44

45   // Timer callback function
46   static void measure_speed(struct timer_list *t) {
47     spin_lock_irq(&dr_lock);
48     printk(KERN_INFO "UART Interrupt Rate: %lu interrupts/second\n",
49            data_received / 5);
50

51       data_received = 0; // Reset counter
52       spin_unlock_irq(&dr_lock);
53       mod_timer(&uart_timer, jiffies + msecs_to_jiffies(5000)); // Reschedule timer
54   }
55

56   static int __init uart_speed_init(void) {
57     if (!request_region(UART_BASE, UART_LEN, "uart_speed")) {
58       printk(KERN_ALERT "UART: Cannot reserve I/O port range");
59       return -EBUSY;
60     }
61

62       // Requesting IRQ line for UART interrupt handling
63       if (request_irq(UART_IRQ, uart_interrupt_handler, IRQF_SHARED,
64                        "uart_speed_irq", (void *)(uart_interrupt_handler))) {
65         printk(KERN_ALERT "UART: Cannot allocate IRQ");
66         release_region(UART_BASE, UART_LEN);
67         return -EBUSY;
68       }
69

70       // Setting up timer to measure speed
71       timer_setup(&uart_timer, measure_speed, 0);
72       mod_timer(&uart_timer, jiffies + msecs_to_jiffies(5000));
73

74       printk(KERN_INFO "UART speed measurement module loaded\n");
75       return 0;
76   }
77

78   static void __exit uart_speed_exit(void) {
79     del_timer_sync(&uart_timer);
80     free_irq(UART_IRQ, (void *)(uart_interrupt_handler));
81     release_region(UART_BASE, UART_LEN);
82     printk(KERN_INFO "UART speed measurement module unloaded\n");
83   }
84

85   module_init(uart_speed_init);
86   module_exit(uart_speed_exit);
````
