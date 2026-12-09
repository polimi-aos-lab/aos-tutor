# 5         volatile unsigned char G;

Deck: 20220101b2 (`20220101b2.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20220101b2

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
4    Register PWM_CTRL: Address: 0xed004000, Initial value upon reset: 0x000f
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

1    Register: PWM_R: Address: 0xed0040008, Initial value upon reset: undefined
2    Register: PWM_G: Address: 0xed0040009, Initial value upon reset: undefined
3    Register: PWM_B: Address: 0xed004000a, Initial value upon reset: undefined

     These are 8 bit registers to configure the duty cycle, and hence the brightness of the Red, Green and Blue LEDs.

     Question 1.1 (Points 2)
     Write a data structure (namely PWM_Struct) and a macro (namely PWM) which could be used to access these
     peripheral registers, by a C/C++ coded program, using a syntax similar to PWM->R;

     Question 1.2 (Points 6)
     Assume incr is an integer variable shared between process-context, kernel-mode code and the ISR. Assume that
     the variable can be changed at any time by process-context code and that the machine is a single processor
     machine. Write an intialization function void PWM_Init(int freq); to initialize the peripheral and configure it to
     generate interrupts at a frequency in kHz specified by the freq parameter, from 1 to 15. Write an interrupt routine
     function void PWMIRQ_Handler(); that cycles the LED colors in the following way: first the LED is OFF, then every
     second the red channel is increased by incr brightness step every second till full power, then the LED is turned
     OFF and the same gradual increase in brightness is applied to the green channel, and finally to the blue channel.
     The process then starts over for the red channel and repeats indefinitely. Add the necessary locks assuming
     that this is code running under the Miosix OS.

     Solution
1    struct PWM_Struct {
2      volatile unsigned short CTRL; // @ 0xed004000
3      unsigned char padding1[6];
4      volatile unsigned char R;
````

## p. 2: 5         volatile unsigned char G;

![page 2](pages/p002.jpg)

````text
5         volatile unsigned char G;
6         volatile unsigned char B;
7    };
8

9    #define PWM ((struct PWM_Struct *)0xed004000)
10

11   static volatile int isrPeriod; //Shared between init function and ISR
12

13   volatile int incr;
14

15   void PWM_Init(int freq) {
16     if (freq < 1 || freq > 15)
17       freq = 1;
18     isrPeriod = freq * 1000;
19     PWM->R = 0;
20     PWM->G = 0;
21     PWM->B = 0;
22     PWM->CTRL = (1 << 15) | (1 << 14) | freq;
23     incr = 0;
24   }
25

26   void PWM_Init(int freq) {
27     if (freq < 1 || freq > 15)
28       freq = 1;
29     isrPeriod = freq * 1000;
30     PWM->R = 0;
31     PWM->G = 0;
32     PWM->B = 0;
33     PWM->CTRL = (1 << 15) | (1 << 14) | freq;
34     incr = 0;
35   }
36

37   //No lock needed to access incr from the IRQ side, single core
38   void PWMIRQ_Handler() {
39     static int counter = 0;
40     if (++counter < isrPeriod)
41       return;
42     counter = 0;
43     //We reach here every second
44     enum color { RED, GREEN, BLUE };
45     static enum color phase = RED;
46     switch (phase) {
47     case RED:
48       if (PWM->R == 255) {
49         PWM->R = 0;
50         phase = GREEN;
51       } else
52         PWM->R = min(255, PWM->R + incr);
53       break;
54     case GREEN:
55       if (PWM->G == 255) {
56         PWM->G = 0;
57         phase = BLUE;
58       } else
59         PWM->G = min(255, PWM->G + incr);
````

## p. 3: 60         break;

![page 3](pages/p003.jpg)

````text
60         break;
61       case BLUE:
62         if (PWM->B == 255) {
63           PWM->B = 0;
64           phase = RED;
65         } else
66           PWM->B = min(255, PWM->B + incr);
67         break;
68       }
69   }
````
