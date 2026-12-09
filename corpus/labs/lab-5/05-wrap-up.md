# Wrap-up

Deck: Lab 5 — Writing a UART driver for Linux (`lab-5.pdf`), pages 22-24.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 22: Wrap-up

![page 22](pages/p022.jpg)

````text
                                          Wrap-up
````

## p. 23: Done when

![page 23](pages/p023.jpg)

````text
Done when
•   /dev/serialaos sends text to terminal 2 and cat prints what you type there;

• IRQ 3 counts one interrupt per received byte; dropped is reported on removal;
• after rmmod module , /proc/ioports and /proc/interrupts no longer show serialaos ;
• your flame graph shows your write function on top of dd ;
•   dmesg | grep -E 'BUG:|WARNING:|Oops:' prints nothing.
````

## p. 24: Linkography

![page 24](pages/p024.jpg)

````text
Linkography
• https://linux-kernel-labs.github.io/refs/heads/master/labs/interrupts.html
• https://www.kernel.org/doc/html/latest/driver-api/basics.html
• https://www.kernel.org/doc/html/latest/locking/locktypes.html
• https://alexrhodes.io/blog/post/22/ (good tutorial, but code has some bugs)
• https://en.wikipedia.org/wiki/16550_UART
• https://github.com/fedetft/miosix-kernel/blob/master/miosix/arch/common/drivers/serial_lpc2000.cpp
````
