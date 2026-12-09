# Writing a linker script for C++

Deck: Embedded and real-time operating systems (`3_embedded_and_rt_os_v3.pdf`), pages 11-20.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 11: Writing a linker script for C++

![page 11](pages/p011.jpg)

````text
Writing a linker script for C++
ENTRY tells the linker the first
                                         ENTRY(Reset_Handler)
function that will be called at boot
 MEMORY section specifies the            MEMORY
                                         {
 hardware memory layout                      flash(rx) : ORIGIN = 0x08000000, LENGTH =   1M
                                             ram(wx)   : ORIGIN = 0x20000000, LENGTH = 128K
 Can declare variables such as           }
 _stack_top (top of kernel stack)
                                         _stack_top = 0x20000000+128*1024;
 SECTIONS block tells the linker
 how to map the program sections         SECTIONS
                                         {
 into memory regions                         . = 0;
 “.” is a special variable called            .text :
 “location counter” that is                  {
 incremented, after each section                 /* Startup code must go first */
 mapping, by the section size                    KEEP(*(.isr_vector))
                                                 *(.text)
 This block maps                                 . = ALIGN(4);
                                                 *(.rodata)
 the .isr_vector, .text and .rodata
 sections to the Flash memory                    . = ALIGN(4);
                                                 __init_array_start = .;
 .init_array is a section specific for           KEEP (*(.init_array))
 C++: compilers place here pointers              __init_array_end = .;
 to global constructors                      } > flash
                                         …
````

## p. 12: Writing a linker script for C++

![page 12](pages/p012.jpg)

````text
Writing a linker script for C++
                                                  …

This block maps the .data section to RAM,             .data :
but places also a copy of it in the Flash (to         {
initialize it at boot)                                    _data = .;
                                                          *(.data)
                                                          . = ALIGN(8);
                                                          _edata = .;
This block maps the .bss , section to RAM             } > ram AT > flash
                                                       _etext = LOADADDR(.data);

The linker script defines many variables:             _bss_start = .;
                                                      .bss :
_stack_top, _init_array_start,                        {
_init_array_end, _data, _edata, _etext,                   *(.bss)
_bss_start, _bss_end, _end                                . = ALIGN(8);
                                                      } > ram
these will be used for initializing sections in       _bss_end = .;

RAM at run-time.                                      _end = .;
                                                  }
ALIGN commands are used to satisfy the
alignment requirements of the processor
ABI (Application Binary Interface)
````

## p. 13: Booting an embedded OS

![page 13](pages/p013.jpg)

````text
Booting an embedded OS
The linker script is also related to the boot process
•
    Microcontroller kernels can boot from hardware with no bootloader
•
    RAM is volatile, thus contains random data when the hardware is
    powered on → .data / .bss must be initialized at run-time
•
    In the general case not just RAM but also the CPU registers will be
    in an undefined state at power on
•
    Usually only the program counter is guaranteed to point to a valid
    address
    ➔
        Either the program counter always points to a fixed address such as the
        first word of the Flash, or
    ➔
        Or the CPU fetches one memory location at a fixed address (such as the
        first word of the Flash) and interprets it as the address of the first
        instruction
•
    This does not (yet) meet the requirements for high-level languages
    → first part of boot code is done in assembly
````

## p. 14: Booting a kernel written in C/C++

![page 14](pages/p014.jpg)

````text
Booting a kernel written in C/C++
What are the requirements for executing C/C++ code?
•
    The stack pointer register must be initialized
    ➔
        The compiler implicitly uses the stack to allocate local variables
    ➔
        Until the stack pointer is initialized only assemby code is allowed
•
    Global/static initialized variables must set to their initial value
    ➔
        Since they are placed in RAM, and after power on the content of
        RAM is random, they must be explicitly initialized
•
    Global and static uninitialized variables must be set to 0
•
    Constructors of global objects must be called (C++ only)
•
    There are additional requirements for exceptions and the
    heap, but we won’t cover them here
•
    We are going to see a simplified but functional boot code in
    RISC-V assembly
````

## p. 15: Assembly boot code for C++

![page 15](pages/p015.jpg)

````text
 Assembly boot code for C++
                                                      .section .isr_vector
Section guaranteed to be placed at start of           .global __Vectors
flash memory (.isr_vector section), as the CPU        .option push
begins boot by fetching the first instruction         .option norvc
in flash                                              j Reset_Handler
 Assembler option to temporarily disable              .option pop
 RISC-V instruction compression
                                                      .section .text
 We place here a jump instruction to our              .global Reset_Handler
 boot code                                            .type Reset_Handler, %function
                                                 Reset_Handler:
 Reset_Handler function declaration                   .option push
                                                      .option norelax
 Assembler option to temporarily disable              la   gp, __global_pointer$
 RISC-V global pointer relaxation while we            .option pop
 set the global pointer itself                        la   sp, _stack_top
                                                 /* Copy .data from FLASH to RAM */
                                                      la   t0, _data
                                                                               defined in
                                                      la   t1, _edata
                                                                               the linker
                                                      la   a0, _etext
                                                                               script
                                                 dataloop:
 This code is a loop to copy .data section            beq t0, t1, dataout
 from Flash to RAM                                    lw   a1, 0(a0)
                                                      addi a0, a0, 4
                                                      sw   a1, 0(t0)
                                                      addi t0, t0, 4
                                                      j    dataloop
                                                 dataout:
                                                 …
````

## p. 16: Assembly boot code for C++

![page 16](pages/p016.jpg)

````text
Assembly boot code for C++
                                             …
                                                  /* Zero .bss */
                                                                              defined in
                                                  la   t0, _bss_start
                                                                              the linker
                                                  la   t1, _bss_end
                                                                              script
 This code is a loop to set every bss        bssloop:
                                                  beq t0,    t1, bssout
 variable to zero                                 sw   zero, 0(t0)
                                                  addi t0,   t0, 4
                                                  j    bssloop
                                             bssout:
                                                  /* Call global contructors for C++ */
                                                  la   s0, __init_array_start    defined in
After .data and .bss are initialized, call        la   s1, __init_array_end      the linker
all function pointers the C++ compiler       ctorloop:                           script
                                                  beq s0, s1, ctorout
placed in the .init_array section (jalr is        lw   t0, 0(s0)
the instruction in RISC-V to call a               addi s0, s0, 4
function pointer)                                 jalr t0
                                                  j    ctorloop
                                             ctorout:
Once all requirements for high-level              /* Continue the boot process in C++ */
languages are satisfied, call the kernel          j    kernel_boot
                                                  .size Reset_Handler, .-Reset_Handler
entry point function in C++
````

## p. 17: Memory management in Miosix

![page 17](pages/p017.jpg)

````text
Memory management in Miosix
•
    What we discussed so far is valid for all embedded unikernels
    ➔
        The same linker script syntax can be used
    ➔
        A similar assembly code, with minor differences, can be used to
        boot any embedded unikernel
•
    Some embedded operating systems (monolithic kernels,
    microkernels and fluid kernels), however, support loading
    userspace processes
    ➔
        Miosix can be compiled with userspace support
    ➔
        Even though it’s running on hardware with no virtual memory!

•
    We’ll discuss how does Miosix perform memory management
    ➔
        Building atop what we’ve seen so far
````

## p. 18: Miosix without userspace (unikernel)

![page 18](pages/p018.jpg)

````text
 Miosix without userspace (unikernel)
                          •
                              Flash memory contains the kernel and
                              applications code/read-only data
                              ➔
                                  XIP via linker script as seen before
     HEAP                 •
                              RAM divided in 4 regions
                  RAM         ➔
                                  A stack dedicated for interrupt handling
Kthread stack
                              ➔
                                  .data and .bss via linker script as explained before
Kthread stack
                              ➔
                                  The rest of RAM used as heap (malloc / new)
     .bss
     .data
                                     Doug Lea’s dlmalloc algorithm
Interrupt stack                      https://gee.cs.oswego.edu/dl/html/malloc.html
                          •
                              Stack-in-heap approach
    .rodata                   ➔
                                  The kernel needs multiple stacks
                  Flash
     .text
                                     One for each thread (kernel and applications)
                              ➔
                                  The kernel allocates stacks inside the heap
````

## p. 19: Miosix with userspace (fluid kernel)

![page 19](pages/p019.jpg)

````text
Miosix with userspace (fluid kernel)
                •
                    Kernel Flash/RAM used as before
                    ➔
                        But don’t occupy entire Flash/RAM
                •
                    Rest of Flash used to store FlashFs
                    ➔
                        Dedicated fs for userspace XIP
                    ➔
                        Mounted to /bin
                    ➔
                        Contain userspace program ELF files
                •
                    Rest of RAM used for Process Pool
                    ➔
                        Dedicated allocator for processes
                    ➔
                        Bitmap or Buddy allocator algorithm
                    ➔
                        Only used for .data/.bss/stack and heap
                        (unless running program from non-XIP
                        filesystem such as removable disk)
                    ➔
                        With XIP filseystem processes execute
                        code directly from Flash
````

## p. 20: Processes without virtual memory

![page 20](pages/p020.jpg)

````text
Processes without virtual memory
Running processes without virtual memory is challenging
•
    Load address of code/.rodata not known at compile-time
    ➔
        The exact code/.rodata load address depends on where the
        program ends up in the FlashFs
    ➔
        Solution: compile processes as Position Independent Code (PIC)
           Compiler calls function using Program Counter (PC)-relative
           addresses
•
    Gap between code and .data/.bss not known until run-time
    ➔
        The process RAM load address depends on the state of the Process
        Pool when the process is spawned
           The PC-relative approach doesn’t work to access .data/.bss
    ➔
        Solution: Global Offset Table (GOT)
           Reserve one CPU register in processes for the GOT address
           Store in the GOT the addresses of all global variables
````
