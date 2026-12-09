# Wrap-up

Deck: Lab 1 — Kernel development and debugging (`lab-1.pdf`), pages 31-33.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 31: Wrap-up

![page 31](pages/p031.jpg)

````text
                                           Wrap-up
````

## p. 32: Done when

![page 32](pages/p032.jpg)

````text
Done when
•    modules/lab-1-intro-hello-module is unchanged; your module is in modules/lab-1-work ;

•    insmod with num=-1 fails with status 1 and leaves no module; with num=7 it loads, and after writing 9 to the
    parameter rmmod module logs hello_cleanup: num=9 ;
• you can explain each part of the B1 oops report;
• GDB stopped your insmod in __x64_sys_init_module and do_init_module , and you read the caller, the
  arguments and the return value for num=7 and num=-1 ;
• GDB stopped at the entry of my_timer_handler , and you identified the task it interrupted.
````

## p. 33: Further reading

![page 33](pages/p033.jpg)

````text
Further reading
• Kernel debugging with QEMU
• Provoking crashes with LKDTM
• Linux kernel debugging
• Debugging the kernel using GDB
• bootlin.com/doc/training/debugging/debugging-slides.pdf
• Serial, KDB and KGDB debugging
````
