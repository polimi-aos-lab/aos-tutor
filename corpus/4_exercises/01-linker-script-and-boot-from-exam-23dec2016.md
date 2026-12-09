# Linker script and boot (from exam 23dec2016)

Deck: Exercises (`4_exercises.pdf`), pages 1-5.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: Exercises

![page 1](pages/p001.jpg)

````text
 DIPARTIMENTO DI ELETTRONICA,
INFORMAZIONE E BIOINGEGNERIA

                                Advanced Operating Systems

                                 Exercises

                                      Federico Terraneo federico.terraneo@polimi.it
````

## p. 2: Linker script and boot (from exam 23dec2016)

![page 2](pages/p002.jpg)

````text
 Linker script and boot (from exam 23dec2016)
  Given the following ARM assembly                       cmp r4, r5
  boot code for an embedded OS                           beq noctor
                                               ctorloop: ldr r3, [r4], #4
             .syntax unified                             blx r3
             .cpu cortex-m4                              cmp r5, r4
             .thumb                                      bne ctorloop
                                               noctor:   ldr r0, =_bss_start
             .section .isr_vector                        ldr r1, =_bss_end
             .global __Vectors                           cmp r0, r1
__Vectors:                                               beq nobss
             .word _stack_top                            movs r3, #0
             .word Reset_Handler               bssloop: str r3, [r0], #4
                                                         cmp r1, r0
          .section .text                                 bne bssloop
          .global Reset_Handler                nobss:    bl kernel_boot
          .type Reset_Handler, %function                 .size Reset_Handler, .-Reset_Handler
Reset_Handler:
          ldr r0, =_data                   Assuming the corresponding linker
          ldr r1, =_edata
          ldr r2, =_etext                  script is as seen in the course slides
          cmp r0, r1
          beq nodata                       •
                                                Write a kernel_boot function that
dataloop: ldr r3, [r2], #4
          str r3, [r0], #4
                                                exposes the bug(s) in the provided
          cmp r1, r0                            boot code
          bne dataloop
nodata:   ldr r4, =__init_array_start      •
                                                Correct the error(s) in the boot code
          ldr r5, =__init_array_end
````

## p. 3: System-level concurrency (from exam 15jul2021)

![page 3](pages/p003.jpg)

````text
    System-level concurrency (from exam 15jul2021)
The following multithreaded state          class Fsm {
machine initial state is A. advance(),
                                           public:
                                              Fsm() : state(A) {}
advances the state machine to the             void advance(int input) {
                                                 if(input!=0 && input!=1) return;
next state, wait() blocks the calling            unique_lock<mutex> l(m);
thread if the state is not C. Both               switch(state) {
                                                    case A: if(input==0) state=B; break;
member functions shall be callable by               case B: if(input==0) state=A;
multiple threads, and all threads in                        else state=C;
                                                            break;
wait() should be woken up when the                  case C: if(input==0) state=A; break;
state machine reaches state C.                   }
                                                 wakeupThreads();
•
     Explain why the code does not            }
                                              void wait() {
     compile                                     while(state!=C) cv.wait();
                                              }
•
     List and fix all concurrency errors   private:
                                              void wakeupThreads() {
                                                 unique_lock<mutex> l(m);
                                                 if(state==C) cv.notify_one();
                                              }
                                              enum State { A, B, C };
                                              State state;
                                              mutex m;
                                              condition_variable cv;
                                           };
````

## p. 4: Miosix device drivers (from exam 18dec2015)

![page 4](pages/p004.jpg)

````text
    Miosix device drivers (from exam 18dec2015)

A PWM peripheral for RGB LEDs has These 3 registers 8 bit each set the duty
the following registers: PWM_CTRL: cycle (brightness) of the LEDs
•
    EN: set to 1 to enable              •
                                            Write struct and #define to expose
                                            those registers to C/C++ code
•
    IRQ set to 1 to trigger interrupt
    PWM_IRQn at end of every period • Write a function void blink(); that
•
    F4..0: 4 bit field to specify PWM       ➔
                                                Configures the peripheral
    period in kHz (0 not allowed)           ➔
                                                Through an interrupt every second
PWM_R: Address: 0xed0040008 (rw)                increases the brightness of one
PWM_G: Address: 0xed0040009 (rw)                color by one step and when the
                                                maximum is reached cycles to the
PWM_B: Address: 0xed004000a (rw)                next color
````

## p. 5: Linux device drivers (part B from exam 31aug2023)

![page 5](pages/p005.jpg)

````text
Linux device drivers (part B from exam 31aug2023)

Using Linux hrtimers write a kernel          The second function can write a
module to blink an LED on/off with           logic level value (either 0 or 1) to a
a period of 2 seconds and a 50%              pin of the GPIO port that has been
duty cycle.                                  previously configured as output.
The LED is connected to pin 0 of a
GPIO port, and is turned on by
configuring the pin as output and
writing a logic level 1.
Assume the following functions are
available to you
void set_gpio_direction(int pin, int dir);
void write_gpio_pin(int pin, int value);

 The first function can configure a
 pin of the GPIO port as input
 (dir=1) or output (dir=0)
````
