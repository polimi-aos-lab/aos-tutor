# Question 1.1 (Points 4)

Deck: 20230112b (`20230112b.pdf`), pages 1-2.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20230112b

![page 1](pages/p001.jpg)

````text
                                 Advanced Operating Systems - Part B, January 12th, 2023

                                             Exercises and solutions
     Exercise 1 — Kernel programming (Points 8)

     Cyclic redundancy check (CRC) are a type of error detection codes that can be used to verify the integrity of
     data. Computing a CRC checksum of the running firmware can be used to verify the FLASH memory has not been
     corrupted and the firmware that is running is the intended one, a typical requirement in safety critical applications.
     An embedded operating system is running on a microcontroller architecture using the following linker script.

1    ENTRY(Reset_Handler)                                    16             _data = .;
2    MEMORY {                                                17             *(.data)
3        flash(rx) : ORIGIN = 0x00000000, LENGTH = 512K      18             . = ALIGN(8);
4        ram(wx)   : ORIGIN = 0x20000000, LENGTH = 32K       19             _edata = .;
5    }                                                       20         } > ram AT > flash
6    _stack_top = 0x20000000+32*1024;                        21         _etext = LOADADDR(.data);
7    SECTIONS {                                              22         _bss_start = .;
8        . = 0;                                              23         .bss : {
9        .text : {                                           24             *(.bss)
10           KEEP(*(.isr_vector))                            25             . = ALIGN(8);
11           *(.text)                                        26         } > ram
12           . = ALIGN(4);                                   27         _bss_end = .;
13           *(.rodata)                                      28         _end = .;
14       } > flash                                           29     }
15       .data : {

     The microcontroller architecture on which the OS is running provides a hardware peripheral to accelerate the
     computation of CRC checksums. What follows is a fragment of the datasheet describing the registers of the
     CRC peripheral.
     Bit access modes: u = undefined (writing has no effect, reading returns zero), rw (software reading and writing
     is allowed).

     CRC_CTL: Address: 0x70001000, Initial value upon reset: 0x00
1                                                                   BSY this bit is set to 1 by the hardware after setting FIN
2                7   6   5   4   3   2   1   0                      and is set to 0 by the hardware when the CRC checksum is
3              ┌───┬───┬───┬───┬───┬───┬───┬───┐                    available in the CRC_OUT register.
4              │   │   │   │BSY│FIN│RES│   │EN │
5              └───┴───┴───┴───┴───┴───┴───┴───┘                    EN peripheral enable bit. Writing 1 turns on the peripheral,
6                u   u   u   r   w   w   u rw                       writing 0 turns it of. When the peripheral is off the status
7                                                                   of an eventual CRC computation in progress is lost.
8
9    RES writing 1 to this bit clear the internal peripheral        FIN writing 1 to ths bit signals that all of the data bytes
10   state so that a new CRC block computation can begin. You       have been written. Immediately after this bit is written,
11   should always set this bit before computing the CRC of new     the BUSY bit goes to 1 and remains so until the CRC
12   data block. This bit always reads as 0, and writing 0 has no   computation is complete. This bit always reads as 0, and
13   effect. After setting this bit, the data bytes can be          writing 0 has no effect.
14   written one by one to the CRC_IN register.

     CRC_IN: Address: 0x70001004, Initial value upon reset: undefined
1    This write-only register is an 8 bit register where to write the data bytes whose CRC checksum is desired. Writing can only
2    be performed if the peripheral is enabled.

     CRC_OUT: Address: 0x70001008, Initial value upon reset: undefined
1    This read-only register is a 32 bit register where it is possible to read the CRC32 checksum of the last data block.
2    A data block begins when bit RES is set in CRC_CTL and ends when bit FIN in CRC_CTL is set.
3    There is no limit in the number of bytes of a data block. The value of this register is undefined until a data block
4    has been fully written through CRC_IN, the FIN bit has been set and the BUSY bit is 0.
````

## p. 2: Question 1.1 (Points 4)

![page 2](pages/p002.jpg)

````text
     Question 1.1 (Points 4)
     You are required to write a device driver whose purpose is that of computing the CRC checksum of the .text
     section of the embedded firmware (only .text excluding .rodata);

         • Modify the operating system linker script in order to make it possible for the driver to perform its function.

         • Write data structures and macros which could be used to access these peripheral registers, by a C/C++
           coded program, using a syntax similar to CRC->CTL, etc.

     Solution
     Modified linker script:

1

2    .text : {
3            KEEP(*(.isr_vector))
4            _text_start = .; /* Add variable to mark start of text */
5            *(.text)
6            _text_end = .;    /* Add variable to mark end of text */
7            . = ALIGN(4);
8            *(.rodata)
9        } > flash

     Driver source code:

1

2    struct CRC_Struct {
3        volatile unsigned char CTL;
4        unsigned char padding1[3];
5        volatile unsigned char IN;
6        unsigned char padding2[3];
7        volatile unsigned int OUT;
8    };
9

10   #define CRC ((struct CRC_Struct*)0x70001000)
11

12   // To be correct, to make variables declared in the linker script accessible from C/C++
13   // they need to be declared in the source file using them like this, but omitting this
14   // declaration in the exam solution or omitting the & when using them will not be counted
15   // as an error.
16   extern unsigned char _text_start asm("_text_start");
17   extern unsigned char _text_end asm("_text_end");

     Question 1.2 (Points 4)
     Write a function unsigned int compute_crc_of_text(); that computes and returns the CRC checksum of the
     .text section of the firmware.

     Solution
1    nsigned int compute_crc_of_text() {
2        CRC->CTL=(1<<0) | (1<<2);
3        for(unsigned char *ptr = &_text_start; ptr != &_text_end; ptr++) CRC->IN = *ptr;
4        CRC->CTL=(1<<0) | (1<<3);
5        while(CRC->CTL & (1<<4) ; // Polling loop
6        return CRC->OUT;
7    }
````
