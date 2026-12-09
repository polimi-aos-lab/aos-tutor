# Question 1.2 (Points 3)

Deck: 20250113b (`20250113b.pdf`), pages 1-4.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20250113b

![page 1](pages/p001.jpg)

````text
                               Advanced Operating Systems - Part B, Jan. 13, 2025

                                       Exercises and solutions
Exercise 1 — Kernel programming (Points 8)

You are asked to complete a Linux kernel module that simulates a basic character device driver, specifically a
kernel-memory character buffer (pipeline) of a fixed size. Essentially, processes can write into the device and
read from it as a regular pipe:
shell-1> echo 'hello aos student!' > /dev/pipe

shell-2> cat /dev/pipe
# hello aos student

The module should demonstrate the following functionalities and aspects:
    1. Device Registration: Register a character device driver with the kernel using a dynamically allocated major
       number.
    2. Read and Write Operations: Implement functions analogous to file_operations to support read and write
       operations through the character device. These operations should handle a buffer of predefined capacity.
    3. Concurrency Control: Ensure safe concurrent access to the buffer using appropriate synchronization mech-
       anisms, such as spinlocks, to protect critical sections and avoid data races.
    4. Wait Queues: Utilize wait queues to manage blocking and waking up of processes attempting to read from
       or write to the buffer.

Question 1.1 (Points 3)
Complete the initialisation of the driver (don’t bother about pipe_read and pipe_write; you are going to write
them in the next questions):
#define BUFSIZE 64
static int major;
static volatile char pbuffer[BUFSIZE];
static volatile int putpos = 0;
static volatile int getpos = 0;
static volatile int numchar = 0;
static spinlock_t buflock;
static wait_queue_head_t wq_writers;
static wait_queue_head_t wq_readers;

static const struct file_operations pipe_fops = { .owner = THIS_MODULE,
  .write = pipe_write, .read = pipe_read, };

static int __init my_module_init(void) {

    return 0;
}

Solution
See final question
````

## p. 2: Question 1.2 (Points 3)

![page 2](pages/p002.jpg)

````text
    Question 1.2 (Points 3)
    Complete the lines marked with → in the pipe_write. You can assume that the write starts when the buffer is
    empty, otherwise it sleeps.

    static ssize_t pipe_write(struct file *f, const char __user *buf, size_t size,
                               loff_t *o) {
      int i = 0;
      spin_lock_irq(&buflock);
      while (1) {
        →
        for (i = 0; i < size && numchar < BUFSIZE; i++, numchar++) {
          →
          →
          →
          putpos = (putpos + 1) % BUFSIZE;
        }
        wake_up_interruptible(&wq_readers);
        →
        →
        →
      }
      spin_unlock_irq(&buflock);
      return size;
    }

    Solution
    See final question.

    Question 1.3 (Points 2)
    Complete the lines marked with → in the pipe_read function. This function can sleep on the wait queue until at
    least one character is present in the buffer.

    static ssize_t pipe_read(struct file *f, char __user *buf, size_t size,
                             loff_t *o) {
      int i = 0;
      spin_lock_irq(&buflock);
      →
      for (i = 0; i < size && numchar > 0; i++, numchar--) {
        →
        →
        →
        getpos = (getpos + 1) % BUFSIZE;
      }
      wake_up_interruptible(&wq_writers);
      spin_unlock_irq(&buflock);
      return i;
    }

    Solution
1

2   #include "asm-generic/iomap.h"
3   #include "linux/spinlock.h"
4   #include "linux/spinlock_types.h"
5   #include "linux/types.h"
````

## p. 3: 6    #include "linux/wait.h"

![page 3](pages/p003.jpg)

````text
6    #include "linux/wait.h"
7    #include <linux/file.h>
8    #include <linux/fs.h>
9    #include <linux/init.h>
10   #include <linux/io.h>
11   #include <linux/ioport.h>
12   #include <linux/kernel.h>
13   #include <linux/module.h>
14   #include <linux/timer.h>
15

16

17   #define BUFSIZE 64
18   static int major;
19   static volatile char pbuffer[BUFSIZE];
20   static volatile int putpos = 0;
21   static volatile int getpos = 0;
22   static volatile int numchar = 0;
23   static spinlock_t buflock;
24   static wait_queue_head_t wq_writers;
25   static wait_queue_head_t wq_readers;
26

27   static ssize_t pipe_write(struct file *f, const char __user *buf, size_t size,
28                              loff_t *o) {
29     int i = 0;
30     spin_lock_irq(&buflock);
31     while (1) {
32       wait_event_interruptible_lock_irq(wq_writers, numchar == 0, buflock);
33       for (i = 0; i < size && numchar < BUFSIZE; i++, numchar++) {
34         if (copy_from_user((void *)&pbuffer[putpos], buf + i, 1) != 0) {
35           return -1;
36         }
37         putpos = (putpos + 1) % BUFSIZE;
38       }
39       wake_up_interruptible(&wq_readers);
40       if(i==size)
41         break;
42     }
43     spin_unlock_irq(&buflock);
44     return size;
45   }
46

47   static ssize_t pipe_read(struct file *f, char __user *buf, size_t size,
48                            loff_t *o) {
49     int i = 0;
50     spin_lock_irq(&buflock);
51     wait_event_interruptible_lock_irq(wq_readers, numchar > 0, buflock);
52     for (i = 0; i < size && numchar > 0; i++, numchar--) {
53       if (copy_to_user((void *)buf + i, (void *)&pbuffer[getpos], 1) != 0) {
54         return -1;
55       }
56       getpos = (getpos + 1) % BUFSIZE;
57     }
58     wake_up_interruptible(&wq_writers);
59     spin_unlock_irq(&buflock);
60     return i;
````

## p. 4: 61   }

![page 4](pages/p004.jpg)

````text
61   }
62

63   static const struct file_operations pipe_fops = {
64       .owner = THIS_MODULE,
65       .write = pipe_write,
66       .read = pipe_read,
67   };
68

69   static int __init my_module_init(void) {
70     major = register_chrdev(0, "pipe", &pipe_fops);
71     spin_lock_init(&buflock);
72     init_waitqueue_head(&wq_readers);
73     init_waitqueue_head(&wq_writers);
74     pr_info("pipe: loaded, major number %d - \n", major);
75     return 0;
76   }
77

78   static void __exit my_module_exit(void) { unregister_chrdev(major, "pipe"); }
79

80   module_init(my_module_init);
81   module_exit(my_module_exit);
82

83   MODULE_LICENSE("GPL");
84   MODULE_AUTHOR("Vittorio Zaccaria");
85   MODULE_DESCRIPTION("Custom GPIO Timer Module");
````
