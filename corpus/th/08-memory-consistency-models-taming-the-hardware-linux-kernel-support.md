# Memory consistency models > Taming the hardware > Linux kernel support

Handout: Concurrency. Part: Linux synchronization.
Slide text only; open the images in img/ when a slide is a figure.

## Introduction

- The C compiler can introduce additional reordering of instructions that might appear as if the machine had a weaker memory model. This adds another layer of complexity to hardware memory models when programming in the kernel.
- The C compiler and existing kernel APIs must give to the programmer a way to enforce ordering happens-before relations at the C level just as it is done at the ISA level. This is called the **language memory model**.
    - These must work portably across SC/TSO/PSO hardware platforms and account for low level differences.
    - Also at this level, if you write a data-race-free program, you will get that it will behave like a sequentially consistent one, even exploiting **hardware and software** optimizations.

## Preventing fancy compiler optimizations

The primitives `READ_ONCE` and `WRITE_ONCE` force one explicit compiler access. They prevent that access from being omitted, merged, or split, but do not by themselves synchronize threads.

For example, this `while` can be compiled into an infinite loop if the compiler proves that `do_something()` does not change `a` (**omitted read** due to fusing). This is wrong if there is another thread changing it!

```c
/* wrong */
while(a>0)
  do_something();
```

```c
/* fixed */
while(READ_ONCE(a)>0)
  do_something();
```

The following code could have a new load `R=load(a)` inserted by the compiler due to register spilling and reload (**many reads**).

```c
r=load(a);
f(r);
/* might spill out reg and then redo load */
f(r);
```

```c
r=READ_ONCE(a);
f(r);
f(r);
```

## Synchronisation

The Linux Kernel Memory Model defines portable behavior across all supported compilers and CPU families. It combines kernel source-level rules with architecture-specific implementations; it is not simply identical to PSO.

For synchronization, the primitives `smp_store_release`  and `smp_load_acquire`  are used to create *happens-before* arcs between different threads.

However you can find also various types of fences/barriers.

## Synchronisation > Acquire/release

![Message passing pattern in the Linux kernel](img/handout.th-20231016.excalidraw.png)

## Synchronisation > Store release implementation

![](img/handout.th-20241010.excalidraw.png)
