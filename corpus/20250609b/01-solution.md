# Solution

Deck: 20250609b (`20250609b.pdf`), pages 1-4.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20250609b

![page 1](pages/p001.jpg)

````text
                                  Advanced Operating Systems - Part B, June 9th, 2025

                                           Exercises and solutions
     Exercise 1 — Kernel programming (Points 8)

     You are asked to complete a Linux kernel module that supports a 16 bits sensor device with the following fea-
     tures:

         • the driver has an internal buffer of 1 sample which is used to temporarily store data from the sensor,

         • whenever a new sample is available, interrupt n. 8 is triggered,

         • whenever /dev/sim_sensor is read it must provide to userspace the latest 16bit sample received in the
           internal buffer and the buffer must be invalidated so that the next read must wait for a new sample if
           necessary,

         • The sensor data hardware register’s size is 16 bits and is accessible at memory mapped address 0x1a000000.

     Question 1.1 (Points 3)
     Complete the following initialisation of the driver (note not all the variables have been provided, add what you
     think are the necessary ones)

1    #define DEVICE_NAME "sim_sensor"
2    #define SENSOR_PHYS_ADDR 0x1A000000
3    #define SENSOR_REG_SIZE 0x4
4    #define SENSOR_IRQ 8
5

6    static int major;
7    static void __iomem *sensor_base;
8

9    static u16 sensor_value;
10   static bool data_ready;
11   static spinlock_t lock;
12

13   static const struct file_operations sensor_fops = {
14       .owner = THIS_MODULE,
15       .read = sensor_read,
16   };
17

18   // OTHER VARIABLES HERE ↓
19

20

21

22

23   static int __init sensor_init(void) {
24

25

26

27

28

29

30

31

32

33

34   }
````

## p. 2: Solution

![page 2](pages/p002.jpg)

````text
     Solution
     See final question

     Question 1.2 (Points 3)
     Complete the irq handler:

1

2    static irqreturn_t sensor_irq_handler(int irq, void *dev_id) {
3

4

5

6

7

8

9

10

11

12

13

14

15

16       return IRQ_HANDLED;
17   }

     Solution
     See final question.

     Question 1.3 (Points 2)
     Complete the device .read operation

1    static ssize_t sensor_read(struct file *file, char __user *buf, size_t count,
2                               loff_t *ppos) {
3

4

5

6

7

8

9

10

11

12

13

14

15

16

17

18   }

     Solution
1    /*
2     * 16-bit MMIO sensor at 0x1A000000, IRQ 8
3     * Plain character device, users must mknod /dev/sim_sensor themselves
````

## p. 3: 4        */

![page 3](pages/p003.jpg)

````text
4        */
5

6    #include <linux/fs.h>
7    #include <linux/init.h>
8    #include <linux/interrupt.h>
9    #include <linux/io.h>
10   #include <linux/kernel.h>
11   #include <linux/module.h>
12   #include <linux/spinlock.h>
13   #include <linux/uaccess.h>
14   #include <linux/wait.h>
15

16   #define DEVICE_NAME "sim_sensor"
17   #define SENSOR_PHYS_ADDR 0x1A000000
18   #define SENSOR_REG_SIZE 0x4
19   #define SENSOR_IRQ 8
20

21   static int major;
22   static void __iomem *sensor_base;
23

24   /* protected state */
25   static u16 sensor_value;
26   static bool data_ready;
27   static spinlock_t lock;
28   static DECLARE_WAIT_QUEUE_HEAD(sensor_wq);
29

30   /* IRQ handler */
31   static irqreturn_t sensor_irq_handler(int irq, void *dev_id) {
32     u16 val;
33

34        /* read the 16-bit register */
35        val = ioread16(sensor_base);
36

37        /* record and wake */
38        spin_lock_irq(&lock);
39        sensor_value = val;
40        data_ready = true;
41        spin_unlock_irq(&lock);
42

43        wake_up_interruptible(&sensor_wq);
44        return IRQ_HANDLED;
45   }
46

47   /* read(): block until data_ready, then copy out one u16 */
48   static ssize_t sensor_read(struct file *file, char __user *buf, size_t count,
49                              loff_t *ppos) {
50     u16 tmp;
51     int ret;
52

53        if (count < sizeof(tmp))
54          return -EINVAL;
55        if (*ppos > 0)
56          return 0; /* EOF after one read */
57

58        spin_lock_irq(&lock);
````

## p. 4: 59

![page 4](pages/p004.jpg)

````text
 59

 60       ret = wait_event_interruptible_lock_irq(sensor_wq, data_ready, lock);
 61       if (ret)
 62         return -ERESTARTSYS; /* interrupted by signal */
 63

 64       tmp = sensor_value;
 65       data_ready = false;
 66       spin_unlock_irq(&lock);
 67

 68       if (copy_to_user(buf, &tmp, sizeof(tmp)))
 69         return -EFAULT;
 70

 71       *ppos += sizeof(tmp);
 72       return sizeof(tmp);
 73   }
 74

 75   static const struct file_operations sensor_fops = {
 76       .owner = THIS_MODULE,
 77       .read = sensor_read,
 78   };
 79

 80   static int __init sensor_init(void) {
 81     int err;
 82

 83       major = register_chrdev(0, DEVICE_NAME, &sensor_fops);
 84       request_mem_region(SENSOR_PHYS_ADDR, SENSOR_REG_SIZE, DEVICE_NAME);
 85       sensor_base = ioremap(SENSOR_PHYS_ADDR, SENSOR_REG_SIZE);
 86

 87       spin_lock_init(&lock);
 88       data_ready = false;
 89

 90       err = request_irq(SENSOR_IRQ, sensor_irq_handler, 0, DEVICE_NAME, NULL);
 91

 92       pr_info("sim_sensor: loaded, major=%d irq=%d\n", major, SENSOR_IRQ);
 93       pr_info(" Create device node with:\n"
 94               "    mknod /dev/%s c %d 0\n",
 95               DEVICE_NAME, major);
 96       return 0;
 97   }
 98

 99   static void __exit sensor_exit(void) {
100     free_irq(SENSOR_IRQ, NULL);
101     iounmap(sensor_base);
102     unregister_chrdev(major, DEVICE_NAME);
103     pr_info("sim_sensor: unloaded\n");
104   }
105

106   module_init(sensor_init);
107   module_exit(sensor_exit);
108

109   MODULE_LICENSE("GPL");
110   MODULE_AUTHOR("AOS Exam");
111   MODULE_DESCRIPTION("Simple char-dev for a 16-bit MMIO sensor at 0x1A000000 + "
112                      "IRQ 8, no device class");
````
