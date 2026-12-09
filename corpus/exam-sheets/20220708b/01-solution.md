# Solution

Deck: 20220708b (`20220708b.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20220708b

![page 1](pages/p001.jpg)

````text
                                  Advanced Operating Systems - Part B, July 8th 2022

                                           Exercises and solutions
     Exercise 1 — Kernel programming (Points 8)

     The company you work for is producing the Jellyfish product, an embedded system based on a microcontroller
     with 512KB on-chip RAM memory and 2MB FLASH memory. The required embedded operating system has
     already been ported to this board, and provides the following linker script:

1    ENTRY(Reset_Handler)
2    MEMORY {
3        flash(rx) : ORIGIN = 0x00000000, LENGTH =    2M
4        ram(wx)    : ORIGIN = 0x20000000, LENGTH = 512K
5    }
6    _stack_top = 0x20000000+512*1024;
7    SECTIONS {
8        . = 0;
9        .text : {
10            KEEP(*(.isr_vector))
11            *(.text)
12            . = ALIGN(4);
13            *(.rodata)
14       } > flash
15       .data : {
16            _data = .;
17            *(.data)
18            . = ALIGN(8);
19            _edata = .;
20       } > ram AT > flash
21       _etext = LOADADDR(.data);
22       _bss_start = .;
23       .bss : {
24            *(.bss)
25            . = ALIGN(8);
26       } > ram
27       _bss_end = .;
28       _end = .;
29   }

     Question 1.1 (Points 4)
     However, the new release of the product requires significantly more RAM, so the hardware designers prepared a
     new board revision with a new microcontroller providing the same FLASH size as the previous microcontroller,
     1MB internal RAM mapped at the same base address as the previous microcontroller, as well as 4MB external
     RAM, mapped at the base address 0x40000000 (call it xram). Modify the operating system linker script in order
     to move .data and .bss to the external RAM, leaving only the stack in the internal RAM.
     Given the above requirements, answer this additional question: will a firmware with the following features fit in
     the new board revision? Motivate the answer:

        • 600KB stack

        • 2.5MB initialized global variables

        • 1.2MB uninitialized global variables
````

## p. 2: Solution

![page 2](pages/p002.jpg)

````text
     Solution
1    ENTRY(Reset_Handler)
2    MEMORY {
3        flash(rx) : ORIGIN = 0x00000000, LENGTH = 2M
4        ram(wx)    : ORIGIN = 0x20000000, LENGTH = 1M /* upgrade internal RAM */
5        xram(wx) : ORIGIN = 0x40000000, LENGTH = 4M /* add external RAM       */
6    }
7    _stack_top = 0x20000000+1024*1024;                /* update stack top */
8    SECTIONS {
9        . = 0;
10       .text : {
11            KEEP(*(.isr_vector))
12            *(.text)
13            . = ALIGN(4);
14            *(.rodata)
15       } > flash
16       .data : {
17            _data = .;
18            *(.data)
19            . = ALIGN(8);
20            _edata = .;
21       } > xram AT > flash                           /* move to xram */
22       _etext = LOADADDR(.data);
23       _bss_start = .;
24       .bss : {
25            *(.bss)
26            . = ALIGN(8);
27       } > xram                                      /* move to xram */
28       _bss_end = .;
29       _end = .;
30   }

     The new firmware will not fit in the new board revision, because although 2.5+1.2=3.7MB of .data/.bss variables
     do fit in a 4MB RAM, the initialization values of all initialized variables need to be stored in the FLASH, and 2.5MB
     of initialization values would overflow the 2MB flash, let alone not leaving any room for the firmware code.

     Question 1.2 (Points 4)
     The Jellyfish product uses a class named LoggedVariable, that is used to log every time certain variables are
     modified. This is its implementation:

1    template<typename T>
2    class LoggedVariable {
3    public:
4        LoggedVariable(const string& name) : name(name) {}
5

6        void set(T newValue) {
7            var=newValue;
8            cout<<"variable "<<name<<"set to "<<var<<endl;
9        }
10

11       void increment() {
12           var++;
13           cout<<"variable "<<name<<"incremented to "<<var<<endl;
14       }
````

## p. 3: 16       T get() const { return var; }

![page 3](pages/p003.jpg)

````text
16       T get() const { return var; }
17

18   private:
19       string name;
20       T var;
21   };

     In the new product revision it is however requred to set and get logged variables concurrently from multiple
     threads. Rewrite the LoggedVariable class to be safe to use concurrently.

     Solution
1    template<typename T>
2    class LoggedVariable
3    {
4    public:
5        LoggedVariable(const string& name) : name(name) {}
6

7        void set(T newValue) {
8            {
9                unique_lock<mutex> l(m);
10               var=newValue;
11           }
12           //NOTE: not putting cout in the critical section for performance,
13           //had to use newValue as is not thread shared, using var would be wrong
14           cout<<"variable "<<name<<"set to "<<newValue<<endl;
15       }
16

17       void increment() {
18           T newValue;
19           {
20               unique_lock<mutex> l(m);
21               var++;
22               newValue=var;
23           }
24           //NOTE: not putting cout in the critical section for performance,
25           //had to use newValue as is not thread shared, using var would be wrong
26           cout<<"variable "<<name<<"incremented to "<<newValue<<endl;
27       }
28

29       T get() const {
30           unique_lock<mutex> l(m);
31           return var;
32       }
33

34   private:
35       string name;
36       T var;
37       mutex m;
38   };
````
