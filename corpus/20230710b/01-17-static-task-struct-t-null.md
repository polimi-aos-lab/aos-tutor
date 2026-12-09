# 17   static task_struct *t = NULL;

Deck: 20230710b (`20230710b.pdf`), pages 1-2.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20230710b

![page 1](pages/p001.jpg)

````text
                                    Advanced Operating Systems - Part A, July 10th, 2023

                                             Exercises and solutions
     Exercise 1 — Kernel programming (Points 8)

     Modern computer architectures exhibit an increasing power density reaching values that are increasingly difficult
     to handle with conventional heat dissipation solutions. To overcome this issue, run-time thermal management
     policies are used to monitor device temperatures and act on the processor’s operating frequency (and some-
     times voltage) to make sure temperature is kept under control.
       You are a Linux kernel developer tasked with adding a driver for an already designed thermal control policy.
     You are required to write a kernel module that upon initialization:

     Question 1.1 (Points 4)
     You are required to write a termalcontrol kernel module that upon initialization (thermalcontrol_init):

           • claims access of a 4 byte peripheral register region at address 0x200 in the IO port space that contains
             two 16 bit registers IO ports: The first port at 0x200 allows to read the core temperature in °C with a 1°C
             resolution, and the second port at 0x202 allows to set the core frequency in MHz.

           • Spawns a kernel thread that executes a thermalcontrol_loop function

       Write also the appropriate thermalcontrol_cleanup driver method.

     Solution
     Question 1.2 (Points 4)
     Write the function thermalcontrol_loop that every 10ms

       1. reads the core temperature.

       2. runs the already developed thermal control policy by calling the function

       1    void controller_run(unsigned short temperature, unsigned short *frequency);

            that takes as input the measured core temperature and returns the frequency to set in order not to damage
            the processor.

       3. Set the core frequency accordingly.

     Solution
1    #include <asm/io.h>
2    #include <linux/delay.h>
3    #include <linux/init.h>
4    #include <linux/ioport.h>
5    #include <linux/kernel.h>
6    #include <linux/module.h>
7

8    MODULE_LICENSE("GPL");
9    MODULE_AUTHOR("Federico Terraneo");
10   MODULE_DESCRIPTION("Prototype thermal control policy for an AOS exam.");
11

12   #define IO_BASE 0x200
13   #define IO_SIZE 0x4
14   #define IO_TEMPERATURE IO_BASE
15   #define IO_FREQUENCY IO_BASE + 2
````

## p. 2: 17   static task_struct *t = NULL;

![page 2](pages/p002.jpg)

````text
17   static task_struct *t = NULL;
18

19   void thermalcontrol_loop(void *) {
20     unsigned short temperature, frequency;
21     for (;;) {
22       if (kthread_should_stop())
23         break;
24       temperature = inw(IO_TEMPERATURE);
25       controller_run(temperature, &frequency);
26       outw(frequency, IO_FREQUENCY);
27       msleep(10);
28     }
29   }
30

31   static int __init thermalcontrol_init(void) {
32     if (!request_region(IO_BASE, IO_SIZE, "thermalcontrol")) {
33       printk("thermalcontrol: can't access peripheral registers\n");
34       return -1;
35     }
36     t = kthread_run(thermalcontrol_loop, NULL, "thermalcontrol");
37     if (!t) {
38       printk("thermalcontrol: can't create thread\n");
39       release_region(IO_BASE, IO_SIZE);
40       return -1;
41     }
42     return 0;
43   }
44

45   static void __exit thermalcontrol_cleanup(void) {
46     kthread_stop(t);
47     release_region(IO_BASE, IO_SIZE);
48   }
49

50   module_init(thermalcontrol_init);
51   module_exit(thermalcontrol_cleanup);
````
