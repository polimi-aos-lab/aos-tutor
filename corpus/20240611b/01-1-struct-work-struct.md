# 1    struct work_struct {

Deck: 20240611b (`20240611b.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20240611b

![page 1](pages/p001.jpg)

````text
                                   Advanced Operating Systems - Part B, June 11th, 2024

                                           Exercises and solutions
    Exercise 1 — Kernel programming (Points 8)

    In this exam, you will demonstrate your competence in designing a Linux kernel module that interfaces with
    a Digital-to-Analog Converter (DAC). The task involves handling hardware interrupts, executing I/O operations
    with I/O memory, and logging those interactions to a file. You are tasked with writing a Linux kernel module for a
    DAC with its control and data registers at fixed locations in I/O space. The module should respond to interrupts
    from this DAC, fetch data from its data register, and log it to a file. Recall that an IRQ cannot block and that file
    operations are blocking.

    DAC Hardware Specifications

       • Sample size: 16 bits

       • Base I/O Address of DAC (DAC_BASE): 0x400

       • Control Register: 1 byte, directly at the base address (DAC_BASE)

       • Data Register: 16 bits, at address (DAC_BASE) + 4

       • Interrupt Line: IRQ 3

       • Interrupt Enable Bit: Bit 1 of the Control Register

    The DAC generates an interrupt every time it has new data available.

    Question 1.1 (Points 4)
    Given the following definitions

1   #define DAC_BASE 0x400
2   #define DAC_CONTROL (DAC_BASE + 0)
3   #define DAC_CONTROL_EN_BIT 1 // 1st bit=1 means interrupts enabled
4   #define DAC_DATA (DAC_BASE + 4)
5   #define DAC_LEN 8
6   #define DAC_IRQ 3
7

8   irqreturn_t dac_interrupt_handler(int irq, void *dev_id) {...};
9   static int __init dac_init(void) {

    complete the function dac_init initialise the DAC and attach the dac_interrupt_handler to it

    Solution
    See next question’s solution

    Question 1.2 (Points 4)
    Complete the code of the interrupt handler to retrieve data from the DAC data register and log it to a local file
    located at (/tmp/dac_data.log):

1   irqreturn_t dac_interrupt_handler(int irq, void *dev_id) {...

    Notes before proceeding
    Recall that an IRQ cannot block and that file operations are blocking, so you will have to use work tasks to do
    this in process context. A work task is built with a function handler with some data which you schedule with
    Linux API’s schedule_work():
````

## p. 2: 1    struct work_struct {

![page 2](pages/p002.jpg)

````text
1    struct work_struct {
2        atomic_long_t data;
3        ...
4        work_func_t func;
5    };
6    bool schedule_work(struct work_struct *work);

     For simplicity, when writing the dac_interrupt_handler, assume that you have at your disposal the function
     datum_handler which writes data to /tmp/dac_data.log (so you don’t have to write it):

1    void datum_handler(struct work_struct *dt) {..}

     Finally, note that data is an atomic_long_t value. To write a value i into it you must use:

1    void atomic_long_set(atomic_long_t *v, long i);

     Solution
1    #include "linux/stat.h"
2    #include "linux/workqueue.h"
3    #include <linux/fs.h>
4    #include <linux/init.h>
5    #include <linux/interrupt.h>
6    #include <linux/io.h>
7    #include <linux/ioport.h>
8    #include <linux/kernel.h>
9    #include <linux/module.h>
10   #include <linux/sched/task.h>
11

12   #define DAC_BASE 0x400
13   #define DAC_CONTROL (DAC_BASE + 0)
14   #define DAC_CONTROL_EN_BIT 1
15   #define DAC_DATA (DAC_BASE + 4)
16   #define DAC_LEN 8
17   #define DAC_IRQ 3
18

19   MODULE_LICENSE("GPL"); // The license under which the module is distributed.
20   MODULE_AUTHOR("Vittorio Zaccaria"); // The original author of the module (VZ).
21   MODULE_DESCRIPTION(
22       "Test Linux Kernel Module."); // The Description of the module.
23                                     //
24   static struct file *file;
25

26   void datum_handler(struct work_struct *dt) {
27     static char *file_path =
28         "/tmp/dac_data.log"; // The path to the file where data will be logged
29     int datum = atomic_long_read(
30         &(dt->data)); // Retrieve the data stored in the workdatum
31     char buf[20];     // Buffer to store the data to write
32

33     if (!file) {
34       file = filp_open(file_path, O_WRONLY | O_APPEND | O_CREAT, 0666);
35     }
36

37     // Write the datum to the file
38     snprintf(buf, sizeof(buf), "%d\n",
39              datum); // Convert int to string and store in buf
````

## p. 3: 40     vfs_write(file, buf, strlen(buf), &file->f_pos);

![page 3](pages/p003.jpg)

````text
40     vfs_write(file, buf, strlen(buf), &file->f_pos);
41   }
42   DECLARE_WORK(workdatum, datum_handler);
43

44   irqreturn_t dac_interrupt_handler(int irq, void *dev_id) {
45     unsigned char datum = inw(DAC_DATA);
46     atomic_long_set(&workdatum.data, datum);
47     schedule_work(&workdatum);
48     return IRQ_HANDLED;
49   }
50

51   static int __init dac_init(void) {
52     if (!request_region(DAC_BASE, DAC_LEN, "dac")) {
53       printk(KERN_ALERT "Cannot reserve I/O port range");
54       return -EBUSY;
55     }
56

57       // Requesting IRQ line for DAC interrupt handling
58       if (request_irq(DAC_IRQ, dac_interrupt_handler, IRQF_SHARED, "dac_irq",
59                        (void *)(dac_interrupt_handler))) {
60         printk(KERN_ALERT "DAC: Cannot allocate IRQ");
61         release_region(DAC_BASE, DAC_LEN);
62         return -EBUSY;
63       }
64       // Enable DAC interrupts
65       outb(1 << DAC_CONTROL_EN_BIT, DAC_BASE + DAC_CONTROL);
66

67       return 0; // Non-zero return means that the module couldn't be loaded.
68   }
69

70   // This function defines what happens when this module is removed from the
71   // kernel. ie.when you run rmmod command.
72   static void __exit dac_cleanup(void) {
73     pr_info("Cleaning up module.\n");
74

75       free_irq(DAC_IRQ, (void *)(dac_interrupt_handler)); // Free the IRQ
76       release_region(DAC_BASE, DAC_LEN); // Release the I/O port range
77

78       if (file) // Close the file
79         filp_close(file, NULL);
80   }
81

82   module_init(dac_init);    // Registers the __init function for the module.
83   module_exit(dac_cleanup); // Registers the __exit function for the module.
````
