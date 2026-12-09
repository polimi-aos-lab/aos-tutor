# Linux kernel support

Deck: Concurrency (`slides.th.pdf`), pages 76-81. Part: Linux synchronization.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 76: Linux kernel support

![page 76](pages/p076.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > TAMING THE HARDWARE

                                                        Linux kernel support
````

## p. 77: Introduction

![page 77](pages/p077.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > TAMING THE HARDWARE > LINUX KERNEL SUPPORT

Introduction
• The C compiler can introduce additional reordering of instructions that might appear as if the machine had a
  weaker memory model. This adds another layer of complexity to hardware memory models when programming in
  the kernel.
• The C compiler and existing kernel APIs must give to the programmer a way to enforce ordering happens-before
  relations at the C level just as it is done at the ISA level. This is called the language memory model.
  ‣ These must work portably across SC/TSO/PSO hardware platforms and account for low level differences.
  ‣ Also at this level, if you write a data-race-free program, you will get that it will behave like a sequentially
    consistent one, even exploiting hardware and software optimizations.
````

## p. 78: Preventing fancy compiler optimizations

![page 78](pages/p078.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > TAMING THE HARDWARE > LINUX KERNEL SUPPORT

Preventing fancy compiler optimizations
The primitives READ_ONCE and WRITE_ONCE force one explicit compiler access. They prevent that access from
being omitted, merged, or split, but do not by themselves synchronize threads.
For example, this while can be compiled into an infinite loop if the compiler proves that do_something() does
not change a (omitted read due to fusing). This is wrong if there is another thread changing it!

   /* wrong */                                                                        /* fixed */
   while(a>0)                                                                         while(READ_ONCE(a)>0)
     do_something();                                                                    do_something();

The following code could have a new load R=load(a) inserted by the compiler due to register spilling and reload
(many reads).

   r=load(a);                                                                         r=READ_ONCE(a);
   f(r);                                                                              f(r);
   /* might spill out reg and then redo load */                                       f(r);
   f(r);
````

## p. 79: Synchronisation

![page 79](pages/p079.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > TAMING THE HARDWARE > LINUX KERNEL SUPPORT

Synchronisation
The Linux Kernel Memory Model defines portable behavior across all supported compilers and CPU families. It
combines kernel source-level rules with architecture-specific implementations; it is not simply identical to PSO.
For synchronization, the primitives smp_store_release and smp_load_acquire are used to create happens-
before arcs between different threads.
However you can find also various types of fences/barriers.
````

## p. 80: Acquire/release

![page 80](pages/p080.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > TAMING THE HARDWARE > LINUX KERNEL SUPPORT > SYNCHRONISATION

Acquire/release

                                                      Figure 19: Message passing pattern in the Linux kernel
````

## p. 81: Store release implementation

![page 81](pages/p081.jpg)

````text
LINUX SYNCHRONIZATION > MEMORY CONSISTENCY MODELS > TAMING THE HARDWARE > LINUX KERNEL SUPPORT > SYNCHRONISATION

Store release implementation
````
