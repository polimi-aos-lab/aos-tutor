# Memory protection without virtual mem

Deck: Embedded and real-time operating systems (`3_embedded_and_rt_os_v3.pdf`), pages 21-30.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 21: Memory protection without virtual mem

![page 21](pages/p021.jpg)

````text
Memory protection without virtual mem
 Modern microcontrollers provide hardware support
 •
     Memory Protection Unit (MPU)
     ➔
         Only perform memory protection, no virtual memory
     ➔
         Can specify a limited (usually up to 8) memory regions the
         currently running process is allowed to access
     ➔
         Often strict alignment requirements (bad)
     ➔
         Can specify permissions (read/write/execute) (good)
 •
     The Process Pool memory allocator in Miosix has been
     designed to meet the alignment requirements of MPUs
 •
     Miosix uses exactly 2 MPU regions (reconfigured at every
     context switch to map to the currently running process)
     ➔
         One for code and .rodata (read and execute permissions)
     ➔
         One for .data/.bss/stack/heap (read and write permissions)
````

## p. 22: Outline

![page 22](pages/p022.jpg)

````text
Outline
Introduction
Memory management and boot
•
    Linker script and startup code
•
    Memory management in Miosix
Device drivers
•
    Memory-mapped I/O
•
    Concurrency towards hardware
•
    Writing drivers: Polling, interrupt and DMA
Filesystem
•
    The Miosix virtual filesystem
````

## p. 23: Memory mapped I/O

![page 23](pages/p023.jpg)

````text
Memory mapped I/O
•
    Most microcontrollers have no legacy port mapped I/O
    ➔
        The ARM instruction set never had dedicated in/out instructions
    ➔
        All hardware peripherals accessed through memory mapped I/O
•
    Every hardware peripheral has a dedicated range of addresses
    ➔
        Internally organized as a number of peripheral registers
    ➔
        List of peripheral registers documented by the hardware
        manufacturer in the datasheet or programming manual
           Essential for understanding: looking at a device driver without
           reading the hardware manual looks like a bunch of read/write
           from funny named memory locations
•
    Each peripheral register
    ➔
        Can be thought as a “variable” shared between sw and hw
    ➔
        Has a defined address in the physical memory map
    ➔
        Has a size (8bit / 16bit / 32bit) just like unsigned char / short / int
````

## p. 24: Memory mapped I/O in C and C++

![page 24](pages/p024.jpg)

````text
Memory mapped I/O in C and C++
 How do I access memory mapped I/O from C/C++?
 •
     You’re in kernelspace → Have permission
 •
     No virtual memory → Any code that produces load/store will do
 Popular choice in modern microcontrollers
 •
     Group all registers of one peripheral in a struct that mimics
     the hardware memory layout, and define a pointer to it
Datasheet fragment           struct GpioRegs {
                                volatile unsigned int MODER;
GPIOD Registers                 volatile unsigned int OTYPER;
                                unsigned char gap1[14];
Register Address   Size         volatile unsigned short ODR;
_______________________         volatile unsigned int BSRR;
MODER   0x40020c00    4
OTYPER 0x40020c04     4
                             };
ODR     0x40020c16    2
BSRR    0x40020c18    4      #define GPIOD ((GpioRegs*)0x40020c00)
````

## p. 25: Memory mapped I/O in C and C++

![page 25](pages/p025.jpg)

````text
Memory mapped I/O in C and C++
                      void turnOnLed()
                      {
                         GPIOD->BSRR = 1<<14;
                      }
•
    Accessing peripheral registers can then be done just like with
    variables
•
    Often hardware manufacturers provide header files with the
    structs for all peripherals
    ➔
        No need to write the structs, just #include and use them
Once we can access peripheral registers, how to use them?
•
    Hardware manufacturers pack information to individual bits
    within register (for efficiency)
•
    Problem: minimum addressable unit is one byte, not bit
    ➔
        You need to learn bit manipulation techniques
````

## p. 26: Bit manipulation

![page 26](pages/p026.jpg)

````text
Bit manipulation
                                  REGEXAMPLE1
              Bit 7                                         Bit 0

                -     FlagC FlagB FlagA   -     CNF2 CNF1   EN      0xe0000004

                        r     r     r            rw   rw     rw
Typical documentation of an I/O register in a datasheet
•
    Name (REGEXAMPLE1) and address (0xe0000004)
•
    Name of all used bits and access permission
    ➔
        Not all bits are writable in software
    ➔
        Some bits may be unused
•
    Usually a textual description of the behavior of all bits follows
Three main bit manipulation operations are needed
•
    Setting a bit, clearing a bit and checking the value of one bit
````

## p. 27: Bit manipulation

![page 27](pages/p027.jpg)

````text
Bit manipulation
Bit manipulation done with logical operators and bitmasks
•
    Setting bit 0 (EN)
                               REGEXAMPLE1 |= 1<<0;
•
    Clearing bit 2 (CNF2)      REGEXAMPLE1 &= ~(1<<2);
                               if(REGEXAMPLE1 & (1<<4)) { … }
•
    Checking bit 4 (FlagA)
Use bitwise operators & | ~ , don’t use logical operators && || !
````

## p. 28: Numeric bit fields

![page 28](pages/p028.jpg)

````text
Numeric bit fields
                                REGEXAMPLE2
              Bit 7                                         Bit 0

                -     -   PRE3 PRE2 PRE1 PRE0         -     EN
                           rw     rw     rw    rw            rw
Some registers require binary-coded numbers to be input
•
     The PRE field in REGEXAMPLE2 is a 4 bit binary number (0..15)
How to write, for example, the number 9 to it?
•
     If setting all bits in the register is allowed (also clears EN to 0)
    REGEXAMPLE2 = 9<<2;
•
     If preserving the other bits is needed
    REGEXAMPLE2 &= ~(0xf<<2); //Clear eventual non-zero value
    REGEXAMPLE2 |= 9<<2;
````

## p. 29: Concurrency in memory mapped I/O

![page 29](pages/p029.jpg)

````text
    Concurrency in memory mapped I/O
•
     Peripheral registers are shared variables between sw and hw
•
     Bit manipulation instructions |= and &= are read-modify-write
Common situation leading to race condition
•
     A register has multiple bits that are set by hardware…
•
     … and need to be cleared in software
                  Bit 7                                Bit 0

                    -     -   -    -    -    -   FLAG2 FLAG1   REGEXAMPLE3
                                                  rw    rw
•
     How would you clear FLAG1?
                          REGEXAMPLE3 &= ~(1<<0);
•
     What if hardware sets FLAG2 during the read-modify-write?
     ➔
         Software also clears FLAG2 by mistake
     ➔
         No software solution and hardware even sidesteps atomic instructions
````

## p. 30: Concurrency in memory mapped I/O

![page 30](pages/p030.jpg)

````text
Concurrency in memory mapped I/O
Problem is solved by hw designers adding dedicated hw
logic to bits that may be subject to race conditions
Goal is to to avoid the need for read-modify-write operation
•
    rc_w1 bits: read and clear by writing 1
    ➔
        Bit can be read, writing 0 has no effect, writing 1 clears bit to 0
               Bit 7                                      Bit 0

                 -     -     -     -     -     -   FLAG2 FLAG1    REGEXAMPLE3
                                                   rc_w1 rc_w1
How to clear FLAG1?
•
    Don’t use read-modify-write, do write 1 to bit(s) you want to clear
                       REGEXAMPLE3 = 1<<0;
•
    rc_w0 bits: read and clear by writing 0
    ➔
        Alternative approach to same goal, this time writing 1 no effect
````
