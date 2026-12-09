# 4    #include <linux/spinlock.h>

Deck: 20220610b (`20220610b.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20220610b

![page 1](pages/p001.jpg)

````text
                                  Advanced Operating Systems - Part B, June 10th 2022

                                            Exercises and solutions
     Exercise 1 — Kernel programming (Points 8)

     FIFOs are an inter-process communication system presenting themselves as files on a filesystem, while having a
     limited size and storing their data in RAM instead of on the disk. Multiple processes can open the same file, and
     what a producer process writes gets read and implicitly erased by a consumer process, therefore implementing
     a producer-consumer queue through the filesystem that is read in first-in, first-out order.
     Your goal is to complete a linux kernel module that provides, through the character device interface, a single fifo
     file with the name “/dev/aosfifo”; assume as given the following initialization code:

1    #define BUFFERSIZE 4096
2

3    struct mutex m;
4    static char buffer[BUFFERSIZE];
5    static int putpos=0, getpos=0, size=0;
6

7    ...
8

9    static int major;
10   static struct file_operations aosfifo_fops = {
11       .owner = THIS_MODULE,
12       .write = aosfifo_write,
13       .read = aosfifo_read,
14   };
15

16   static int __init aosfifo_init(void) {
17       mutex_init(&m);
18       major = register_chrdev(0, "aosfifo", &aosfifo_fops);
19       return 0;
20   }

     where buffer is a circular 4KB buffer that will hold the fifo data while putpos and getpos are, respectively, the
     current (writing) head of the buffer and the current (reading) tail of the buffer. Assume that read and write
     operations on this virtual file implement a nonblocking FIFO queue (i.e., they should not block if there isn’t enough
     data or space but return -1 instead), answer the following questions.

     Question 1.1 (Points 4)
     Write the function

1    ssize_t aosfifo_write(struct file *f, const char __user *b, size_t s, loff_t *o)

     Solution
     Question 1.2 (Points 4)
     Write the function

1    ssize_t aosfifo_read(struct file *f, char __user *b, size_t s, loff_t *o)

     Solution
1    #include <linux/init.h>
2    #include <linux/kernel.h>
3    #include <linux/module.h>
````

## p. 2: 4    #include <linux/spinlock.h>

![page 2](pages/p002.jpg)

````text
4    #include <linux/spinlock.h>
5    #include <linux/fs.h>
6

7    MODULE_LICENSE("GPL");
8    MODULE_AUTHOR("Federico Terraneo");
9    MODULE_DESCRIPTION("Nonblocking single FIFO driver used for teaching.");
10

11   #define MIN(a, b) (a) < (b) ? (a) : (b)
12   #define BUFFERSIZE 4096
13

14   struct mutex m;
15   static char buffer[BUFFERSIZE];
16   static int putpos = 0, getpos = 0, size = 0;
17

18   ssize_t aosfifo_write(struct file *f, const char __user *b, size_t s,
19                         loff_t *o) {
20     int tot_copy, chunk_copy, second_chunk_copy;
21     //Different userspace processes/threads are going to read/write concurrently
22     //after all, that's the purpose of a fifo!
23     mutex_lock(&m);
24

25     //Nonblocking fifo, copy as much data as we have space for, discard the rest
26     tot_copy = MIN(BUFFERSIZE - size, s);
27

28     // Even if we have room for tot_copy bytes, we may have to wrap around
29     chunk_copy = MIN(tot_copy, BUFFERSIZE - putpos);
30     if (copy_from_user(buffer + putpos, b, chunk_copy) != 0)
31       goto fail;
32     size += chunk_copy;
33     putpos += chunk_copy;
34     if (putpos >= BUFFERSIZE)
35       putpos = 0;
36

37     //If we need to wrap around, advance b, and copy the other half
38     if (chunk_copy != tot_copy) {
39       b += chunk_copy;
40       second_chunk_copy = tot_copy - chunk_copy;
41       if (copy_from_user(buffer + 0, b, second_chunk_copy) != 0)
42         goto fail;
43       size += second_chunk_copy;
44       putpos = second_chunk_copy;
45     }
46

47     mutex_unlock(&m);
48     return tot_copy;
49

50   fail:
51     mutex_unlock(&m);
52     return -1;
53   }
54

55   ssize_t aosfifo_read(struct file *f, char __user *b, size_t s, loff_t *o) {
56     int tot_copy, chunk_copy, second_chunk_copy;
57     //As above
58     mutex_lock(&m);
````

## p. 3: 59

![page 3](pages/p003.jpg)

````text
 59

 60     //Nonblocking fifo, read as much data as we have, if zero return zero
 61     tot_copy = MIN(size, s);
 62     if (tot_copy == 0) {
 63       mutex_unlock(&m);
 64       return 0;
 65     }
 66

 67     // Even if we have tot_copy bytes, we may have to wrap around
 68     chunk_copy = MIN(tot_copy, BUFFERSIZE - getpos);
 69     if (copy_to_user(b, buffer + getpos, chunk_copy) != 0)
 70       goto fail;
 71     size -= chunk_copy;
 72     getpos += chunk_copy;
 73     if (getpos >= BUFFERSIZE)
 74       getpos = 0;
 75

 76     //If we need to wrap around, advance b, and copy the other half
 77     if (chunk_copy != tot_copy) {
 78       b += chunk_copy;
 79       second_chunk_copy = tot_copy - chunk_copy;
 80       if (copy_to_user(b, buffer + 0, second_chunk_copy) != 0)
 81         goto fail;
 82       size -= second_chunk_copy;
 83       getpos = second_chunk_copy;
 84     }
 85

 86     mutex_unlock(&m);
 87     return tot_copy;
 88

 89   fail:
 90     mutex_unlock(&m);
 91     return -1;
 92   }
 93

 94   static int major;
 95   static struct file_operations aosfifo_fops = {
 96       .owner = THIS_MODULE,
 97       .write = aosfifo_write,
 98       .read = aosfifo_read,
 99   };
100

101   static int __init aosfifo_init(void) {
102     mutex_init(&m);
103     major = register_chrdev(0, "aosfifo", &aosfifo_fops);
104     return 0;
105   }
106

107   static void __exit aosfifo_cleanup(void) {
108     unregister_chrdev(major, "aosfifo");
109   }
110

111   module_init(aosfifo_init);
112   module_exit(aosfifo_cleanup);
````
