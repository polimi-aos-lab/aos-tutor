# Device to CPU communication

Deck: I/O and peripherals (`slides.io.pdf`), pages 11-14. Part: System architecture and IO.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 11: Device to CPU communication

![page 11](pages/p011.jpg)

````text
SYSTEM ARCHITECTURE AND IO

                             Device to CPU communication
````

## p. 12: Polling

![page 12](pages/p012.jpg)

````text
SYSTEM ARCHITECTURE AND IO > DEVICE TO CPU COMMUNICATION

Polling
• Polling is a method of interaction with devices where the processor waits until the device requires attention.
• This can result in wasted processor cycles if the device is slow, but it is inexpensive if the device is fast.

   // Here we are using in/out instructions
   // to wait until the UART is ready to send;
   while((inb(LSR) & RDY)==0) ;
   outb(c, THR); // send character
````

## p. 13: Interrupts

![page 13](pages/p013.jpg)

````text
SYSTEM ARCHITECTURE AND IO > DEVICE TO CPU COMMUNICATION

Interrupts
• Instead of polling the device repeatedly, the OS can issue a request, put the calling process to sleep, and context
  switch to another task.
• When the device is finally finished with the operation, it will raise a hardware interrupt, causing the CPU to jump
  into the OS at a predetermined interrupt service routine (ISR) or more simply an interrupt handler.

                                Figure 3: Interrupts allow to asynchronously control an activity (like sending data in this case.)
````

## p. 14: DMA

![page 14](pages/p014.jpg)

````text
SYSTEM ARCHITECTURE AND IO > DEVICE TO CPU COMMUNICATION

DMA
The fundamental concept behind DMA is the introduction of an additional device (DMA controller) that can manage
transfers between different devices and memory autonomously, without requiring the CPU’s involvement.

                                                                       Figure 4: Description
````
