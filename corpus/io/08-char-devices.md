# Char devices

Deck: I/O and peripherals (`slides.io.pdf`), pages 36-38. Part: Linux High-Level Device management.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 36: Char devices

![page 36](pages/p036.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > LOW LEVEL DEVICE MANAGEMENT

                                                                   Char devices
````

## p. 37: Low level driver interface

![page 37](pages/p037.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > LOW LEVEL DEVICE MANAGEMENT > CHAR DEVICES

Low level driver interface
   struct file_operations {
    ...

    ssize_t (*read)
       (struct file *, char __user *,...);

    ssize_t (*write)
       (struct file *, const char __user *,...);

    int (*open)
       (struct inode *, struct file *);

    ...
   }
````

## p. 38: Low level driver interface » Hands-on lab topics

![page 38](pages/p038.jpg)

````text
LINUX HIGH-LEVEL DEVICE MANAGEMENT > LOW LEVEL DEVICE MANAGEMENT > CHAR DEVICES

Low level driver interface » Hands-on lab topics

                                                                        Figure 7: figure-2
````
