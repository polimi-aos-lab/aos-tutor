# 6    #define PWM_G PWM_BASE + 0x9

Deck: 20220101b3 (`20220101b3.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20220101b3

![page 1](pages/p001.jpg)

````text
                                 Advanced Operating Systems - Part B, January 1st 2022

                                            Exercises and solutions
     Exercise 1 — Data sheet (Points 8)

     Consider the following fragment of an hypothetical datasheet which describes some registers of a PWM periph-
     eral for RGB LEDs. A PWM (pulse width modulation) peripheral is a timer that generates square waves on output
     pins with a configurable duty-cycle, in order to turn ON the individual Red, Green and Blue LEDs at a user-defined
     brightness, producing light of any color.

1    Bit access modes:
2    - u undefined, writing has no effect, reading returns zero
3    - rw software reading and writing is allowed
4    Register PWM_CTRL: IO Port: 0xed0, Initial value upon reset: 0x000f
5

6     15 14 13 12 11 10        9   8   7   6   5   4   3   2   1   0
7    ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐
8    │EN │IRQ│   │   │   │   │   │   │   │   │   │   │F3 │F2 │F1 │F0 │
9    └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘
10    rw rw    u   u   u   u   u   u   u   u   u   u rw rw rw rw

        • EN: set to 1 to enable the peripheral

        • IRQ: set to 1 to enable an interrupt at the end of each PWM period

        • F3..F0: PWM frequency in Khz, from 1 to 15KHz. Example, for a PWM frequency of 4KHz set F3=0 F2=1
          F1=0 F0=0. For a PWM frequency of 3KHz set F3=0 F2=0 F1=1 F0=1. Avoid setting all four bits to zero.
          This also determines the frequency at which the interrupt is called.

1    Register: PWM_R: IO Port: 0xed8, Initial value upon reset: undefined
2    Register: PWM_G: IO Port: 0xed9, Initial value upon reset: undefined
3    Register: PWM_B: IO Port: 0xeda, Initial value upon reset: undefined

     These are 8 bit registers to configure the duty cycle, and hence the brightness of the Red, Green and Blue LEDs.

     Question 1.1 (Points 2)
     Define the appropriate macros to access conveniently the IO Ports, by prefixing them with PWM_.

     Question 1.2 (Points 6)
     Assume incr is an integer variable shared between process-context, kernel-mode code and the ISR. Assume
     that the variable can be changed at any time by process-context code and that the machine is a multi processor
     machine. Write an intialization function void PWM_Init(int freq); to initialize the peripheral and configure it to
     generate interrupts at a frequency in kHz specified by the freq parameter, from 1 to 15. Write an interrupt routine
     function void irqreturn_t PWMIRQ_Handler(int irq, void *arg); that cycles the LED colors in the following
     way: first the LED is OFF, then every second the red channel is increased by incr brightness step every second
     till full power, then the LED is turned OFF and the same gradual increase in brightness is applied to the green
     channel, and finally to the blue channel. The process then starts over for the red channel and repeats indefinitely.
     Add the necessary locks assuming that this is code running under the Linux OS.

     Solution
1    #define PWM_BASE 0xed0
2    #define PWM_SIZE 0xa
3

4    #define PWM_CTRL PWM_BASE + 0x0
````

## p. 2: 6    #define PWM_G PWM_BASE + 0x9

![page 2](pages/p002.jpg)

````text
6    #define PWM_G PWM_BASE + 0x9
7    #define PWM_B PWM_BASE + 0xa
8

9    static volatile int isrPeriod; //Shared between init function and ISR
10   volatile int incr;
11   spinlock_t incrlock;
12

13   void PWM_Init(int freq) {
14     spin_lock_init(&incrlock);
15     if (freq < 1 || freq > 15)
16       freq = 1;
17     isrPeriod = freq * 1000;
18     request_region(PWM_BASE, PWM_SIZE, "pwm");
19     outb(0, PWM_R);
20     outb(0, PWM_G);
21     outb(0, PWM_B);
22     outw((1 << 15) | (1 << 14) | freq, PWM_CTRL);
23     incr = 0;
24   }
25

26   irqreturn_t PWMIRQ_Handler(int irq, void *arg) {
27     static int counter = 0;
28     int incr_copy;
29     if (++counter < isrPeriod)
30       return IRQ_HANDLED;
31     counter = 0;
32     //We reach here every second
33     spin_lock(&incrlock);
34     incr_copy = incr;
35     spin_unlock(&incrlock);
36     enum color { RED, GREEN, BLUE };
37     static enum color phase = RED;
38     switch (phase) {
39     case RED:
40       if (inb(PWM_R) == 255) {
41         outb(0, PWM_R);
42         phase = GREEN;
43       } else
44         outb(min(255, inb(PWM_R) + incr_copy), PWM_R);
45       break;
46     case GREEN:
47       if (inb(PWM_R) == 255) {
48         outb(0, PWM_G);
49         phase = BLUE;
50       } else
51         outb(min(255, inb(PWM_G) + incr_copy), PWM_G);
52       break;
53     case BLUE:
54       if (inb(PWM_R) == 255) {
55         outb(0, PWM_B);
56         phase = RED;
57       } else
58         outb(min(255, inb(PWM_B) + incr_copy), PWM_B);
59       break;
60     }
````

## p. 3: 61       return IRQ_HANDLED;

![page 3](pages/p003.jpg)

````text
61       return IRQ_HANDLED;
62   }
````
