# 16       size_t result = size - copy_to_user(buf, &buffer, min(1024, size));

Deck: 20230130b (`20230130b.pdf`), pages 1-2.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20230130b

![page 1](pages/p001.jpg)

````text
                                Advanced Operating Systems - Part B, January 30th, 2023

                                           Exercises and solutions
     Exercise 1 — Kernel programming (Points 8)

     A Linux kernel module “exam” implements a single fixed size shared memory reader/write buffer buffer ac-
     cessible through the /dev/exam file. This file is meant to be opened at the same time by multiple userspace
     processes or threads, allowing them to read the whole buffer’s content as well as to update the buffer. Find and
     fix the errors in the proposed implementation, or explain why it is correct.

     Question 1.1 (Points 4)
     Let us start with the basic exam_read and exam_write operations. If the code is not correct, rewrite it and fix all
     the errors.

1    static int major;
2    static char buffer[1024];
3

4    static ssize_t exam_write(struct file *f, const char __user *buf, size_t size, loff_t *o) {
5        int i;
6        for(i=0;i<size;i++)
7          buffer[i]=buf[i];
8    }
9

10   static ssize_t exam_read(struct file *f, char __user *buf, size_t size, loff_t *o) {
11       int i;
12       for(i=0;i<size;i++)
13         buf[i]=buffer[i];
14   }

     Solution
     Here we show the complete solution. In practice,

        • there is a missing mutex

        • there is an “access out ouf bound” to kernel memory if size is greater than 1024

        • missing validation funcions copy_to/from_user

        • missing removal of char dev

1    static int major;
2    static struct mutex;
3    static char buffer[1024];
4

5    static ssize_t exam_write(struct file *f, const char __user *buf, size_t size, loff_t *o)
6    {
7        mutex_lock(&mutex);
8        size_t result = size - copy_from_user(&buffer, buf, min(1024, size));
9        mutex_unlock(&mutex);
10       return result;
11   }
12

13   static ssize_t exam_read(struct file *f, char __user *buf, size_t size, loff_t *o)
14   {
15       mutex_lock(&mutex);
````

## p. 2: 16       size_t result = size - copy_to_user(buf, &buffer, min(1024, size));

![page 2](pages/p002.jpg)

````text
16       size_t result = size - copy_to_user(buf, &buffer, min(1024, size));
17       mutex_unlock(&mutex);
18       return result;
19   }
20

21   static const struct file_operations exam_fops = {
22       .owner=THIS_MODULE,
23       .write=exam_write,
24       .read=exam_read,
25   };
26

27   static int __init exam_init(void) {
28       mutex_init(&mutex);
29       major=register_chrdev(0, "exam", &exam_fops);
30       return 0;
31   }
32

33   static void __exit exam_cleanup(void) {
34       unregister_chrdev(major, "exam");
35   }
36

37   module_init(exam_init);
38   module_exit(exam_cleanup);
39

40

     Question 1.2 (Points 4)
     Let us now consider initialisation and destruction. If the code is not correct, rewrite it and fix all the errors.

1    static const struct file_operations exam_fops = {
2        .owner=THIS_MODULE,
3        .write=exam_write,
4        .read=exam_read,
5    };
6

7    static int __init exam_init(void) {
8        major=register_chrdev(0, "exam", &exam_fops);
9        return 0;
10   }
11

12   static void __exit exam_cleanup(void) {
13   }
14

15   module_init(exam_init);
16   module_exit(exam_cleanup);
17

     Solution
````
