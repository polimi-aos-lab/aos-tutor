# Solution

Deck: 20220201b (`20220201b.pdf`), pages 1-2.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20220201b

![page 1](pages/p001.jpg)

````text
                                  Advanced Operating Systems - Part B, February 1st 2022

                                             Exercises and solutions
     Exercise 1 — Kernel programming (Points 8)

     An embedded system provides two buttons connected to two pins of a GPIO (general purpose input/output)
     peripheral, as well as a timer peripheral that can generate interrupts periodically at a given frequency. What
     follows is a fragment of the peripherals datasheet describing the associated registers.
     Bit access modes: u = undefined (writing has no effect, reading returns zero), rw (software reading and writing
     is allowed).

1    name                          address                initial value upon reset
2    ┌─────────────────────────────┬──────────────────────┬──────────────────────┐
3    │GPIOA_DIR                    │      0x50001000      │      undefined       │
4    └─────────────────────────────┴──────────────────────┴──────────────────────┘
5
6      7   6   5   4   3   2   1   0      Dx: GPIO direction. Writing 1 configures the corresponding
7    ┌───┬───┬───┬───┬───┬───┬───┬───┐        GPIO pin as input, allowing software to read the logic
8    │D7 │D6 │D5 │D4 │D3 │D2 │D1 │D0 │        level of whatever is attached to the GPIO, while writing
9    └───┴───┴───┴───┴───┴───┴───┴───┘        0 configures the GPIO pin as output, allowing software
10    rw rw rw rw rw rw rw rw                 to impose a logic level on the corresponding pin.

1    name                          address                initial value upon reset
2    ┌─────────────────────────────┬──────────────────────┬──────────────────────┐
3    │GPIOA_PORT                   │      0x50001001      │      undefined       │
4    └─────────────────────────────┴──────────────────────┴──────────────────────┘
5
6      7   6   5   4   3   2   1   0      Px: GPIO port. If the corresponding GPIO pin is configured
7    ┌───┬───┬───┬───┬───┬───┬───┬───┐        as input, reading allows to query the logic level of the
8    │P7 │P6 │P5 │P4 │P3 │P2 │P1 │P0 │        pin, and writing has no effect. If the pin is configured
9    └───┴───┴───┴───┴───┴───┴───┴───┘        as output, writing drives the pin with the desired logic
10    rw rw rw rw rw rw rw rw                 level and reading just reads back the last set value.

1    name                          address                initial value upon reset
2    ┌─────────────────────────────┬──────────────────────┬──────────────────────┐
3    │TIMER0_PERIOD                │      0x50002000      │         0x00         │
4    └─────────────────────────────┴──────────────────────┴──────────────────────┘
5
6      7   6   5   4   3   2   1   0     Px: Timer period. These 7 bits form a binary number
7    ┌───┬───┬───┬───┬───┬───┬───┬───┐       representing the period at which the timer interrupt
8    │IE │P6 │P5 │P4 │P3 │P2 │P1 │P0 │       will be called. For example 0000001 is 1Hz, and 1111111
9    └───┴───┴───┴───┴───┴───┴───┴───┘       is 127Hz. Writing 0 stops the timer.
10    rw rw rw rw rw rw rw rw
11                                       IE: If this bit is 1, the interrupt will be fired
12                                           periodically, otherwise the peripheral is turned off

     In this system, Button 1 is connected to GPIO 0, while button 2 is connected to GPIO 1. When the button is
     pressed, logic level 1 is present on the corresponding GPIO port, while when not pressed, the GPIO reads as 0.
     Using these peripherals you are required to write a device driver composed of four parts.

     Question 1.1 (Points 4)
     Assume that the OS used in this embedded system is Miosix. You are not required to expose the driver through
     /dev, assume the driver functions described above are to be used elsewhere inside the kernel.
     Write data structures GPIO_struct (containing both direction and port value) and TIMER_struct together with the
     macros to access these peripheral registers, in a C/C++ coded program, using a syntax similar to GPIOA->PORT
     and TIMER0->PERIOD and an initialization function void buttonInit() that configures the button pins as input
     and configures the timer interrupt to fire at a 10Hz period.
````

## p. 2: Solution

![page 2](pages/p002.jpg)

````text
     Solution
1    #define GPIOA ((struct GPIO_Struct *)0x50001000)
2    #define TIMER0 ((struct TIMER_Struct *)0x50002000)
3

4    struct GPIO_Struct {
5       volatile unsigned char DIR;
6       volatile unsigned char PORT;
7    };
8

9    struct TIMER_Struct {
10      volatile unsigned char PERIOD;
11   };
12

13   void buttonInit() {
14     GPIOA->DIR = 0b11;
15     TIMER0->PERIOD = (1 << 7) | 10;
16   }
17

     Question 1.2 (Points 4)
     Declare an integer queue buttonQueue of 16 elements. This queue will contain the following events:
        • short press event: 1 (for button 1), 2 (for button 2)
        • long press event: 11 (for button 1), 12 (for button 2).
     Write an interrupt function void TIMER0_IRQImpl() that monitors both buttons and if button b is pressed for
     less than two seconds, on button release adds a short press event for b to buttonQueue. On the contrary, if b is
     pressed for more than two seconds, it adds a long press event. In either case, if a thread is waiting on the queue
     with a higher priority than the interrupted one, it must be woken up immediately.

     Solution
1    Queue<int, 16> buttonQueue;
2    // Helper function to avoid code duplication
3    void buttonLogic(int buttonPressed, int &state, int code) {
4      if (buttonPressed) {
5        state++; // Button pressed, increase state to monitor how long it has been pressed
6      } else {
7        // Button just released or not pressed at all
8        bool hppw = false;
9        if (state > 20)
10         queue.IRQput(code + 10, hppw); // Pressed longer than 2s
11       else if (state > 0)
12         queue.IRQput(code, hppw); // Pressed shorter than 2 second
13       if (hppw)
14         Scheduler::IRQfindNextThread(); // Wake higher priority thread if any
15       state = 0;                        // Finally reset state
16     }
17   }
18   void TIMER0_IrqImpl() {
19     static int button1state = 0, button2state = 0;
20     int gpioStatus = GPIO->PORT;
21     buttonLogic(gpioStatus & (1 << 0), button1state, 1);
22     buttonLogic(gpioStatus & (1 << 1), button2state, 2);
23   }
````
