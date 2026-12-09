# Question 1.2 (Points 5)

Deck: 20250113a (`20250113a.pdf`), pages 1-7.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20250113a

![page 1](pages/p001.jpg)

````text
                                Advanced Operating Systems - Part A, Jan 13, 2025

                                        Exercises and solutions
Exercise 1 — General purpose operating systems and the Linux kernel (Points 15)

Question 1.1 (Points 5)
Select the correct answer in the following quiz on general knowledge of operating systems. 0 correct answers
will get you a D, up to two 2 correct answers will get you C, up to 4 you’ll get a B, above that you’ll get an A.

Solution
  1. In a microkernel architecture, which component is typically run in user space?

           •  Kernel scheduler
           •  Memory management
           •  Device drivers
           •  CPU dispatcher

  2. What concept is used in Linux load balancing to ensure that work is evenly distributed across CPUs while
     respecting thread priorities?

           •  Balancing based on thread count
           •  Balancing based on total weighted load
           •  Balancing based on CPU temperatures
           •  Balancing based on scheduling latency

  3. In the Linux scheduling system, what determines the static priority of a non-realtime process?

           •  Nice value
           •  rt_priority
           •  Scheduling class
           •  CPU core frequency

  4. In the context of the Linux kernel, which of the following best defines an atomic context?

           •  A context where interrupt handlers do not run.
           •  A context that cannot be preempted during execution.
           •  A context where only read operations are allowed.
           •  A context that processes only high-priority tasks.

  5. When using lock-free algorithms in the Linux kernel, what is a primary concern when employing compare-
     and-swap operations?

           •  Ensuring operations are executed in a single thread.
           •  Managing high CPU utilization.
           •  Avoiding the problem where old values are mistakenly seen as unchanged.
           •  Reducing the size of atomic data types to improve performance.

  6. What is a key characteristic of tasklets in Linux kernel interrupt handling?

           •  Tasklets can be configured to run concurrently on multiple processors.
           •  Tasklets offer a fully preemptive scheduling mechanism in the kernel.
           •  Tasklets provide a simple non-reentrant interface for handling deferred functions.
           •  Tasklets are preferred over SoftIRQs for handling network packet processing.
````

## p. 2: Question 1.2 (Points 5)

![page 2](pages/p002.jpg)

````text
    Question 1.2 (Points 5)
    Consider the following two threads (client and worker), each running on a different CPU. This kind of synchro-
    nization pattern is called sleep, wakeup synchronisation and is used in several places in the Linux kernel; it is a
    way to keep the worker thread around (i.e., not send it to sleep) if there is the possibility that a client will soon
    need its services:

    bool dont_sleep=0;
    bool gone_to_sleep=0;

    // Thead 1 (client)
    dont_sleep=1;     // (A) ← label
    barrier();
    if(gone_to_sleep) // (B)
      wake(...);      // (W)
    ...               // (.)

    // Thread 2 (worker)
    gone_to_sleep=1; // (Q)
    barrier()
    if(!dont_sleep)   // (R)
      sleep();        // (S)
    ...               // (.)

      Assume:

       • barrier() is a full read/write memory fence which enforces program order into memory order.

       • the compiler cannot move assignments when generating code (there are implicit READ_ONCE, WRITE_ONCE
         that we omitted for verbosity), and

       • the client’s wake() invocations are never lost by the worker, even if they happen when the worker is be-
         tweeen gone_to_sleep=1 and sleep().

      Each instruction is commented with a label which you are going to use to answer the following question:

         Identify and draw the possible execution traces considering the interleaving of reads (B) and (R) and
         writes (A) and (Q). You can omit to draw barriers as they enforce only intra-thread ordering but you
         must indicate whether, for each trace, (W) or (S) are executed depending on the value of the flags.
         We are going to help you providing the first two traces, you complete the rest of the diagram:

    Solution
    The amount of traces in which the worker thread sleeps is 1 among 6.

      Compare it with a simpler synchronisation where the client cannot signal to the worker that it is preparing work
    for it:

1   bool gone_to_sleep=0;
2

3   // Thread 1 (client)
````

## p. 3: 4   if(gone_to_sleep) wake(...); // wake up worker

![page 3](pages/p003.jpg)

````text
4   if(gone_to_sleep) wake(...); // wake up worker
5

6   // Thread 2 (worker)
7   gone_to_sleep=1;
8   barrier()
9   sleep();

      Here, the worker will not wait for any pending work to be submitted and will go to sleep on 1 trace among 2
    (50%).

    Question 1.3 (Points 3)
    Consider the following proposal for a new instruction to the RISC-V ISA.
         Name and description: check_mie: retrieves the status of the Machine Interrupt Enable (MIE) flag
         (bit 3 of privileged CSR machine_status).
         Assembly Syntax:

         check_mie rd

         Operation Semantics:

         if (current_privilege_mode == USER) {
           rd = 0; // no trap generated
         } else { // SUPERVISOR or MACHINE mode
           rd = read current MIE flag from machine_status;
         }

         Examples
         In User Mode:

         check_mie x5
         // After execution: x5 = 0, no trap generated

         In Supervisor Mode:

         check_mie x5
         // If MIE is enabled: x5 = 1 otherwise x5=0

      Motivate if and how this instruction is virtualisable in the sense of the Popek and Goldberg theorem.

    Solution
    Answer: It depends. Let’s recap the P&G theorem on software virtualisation directly from its source:

      The instruction check_mie is behavior-sensitive but not privileged (as it does not trap in user mode) so the
    hypothesis of the theorem does not apply. Thus, according to the P&G theorem as it was stated in 1974, we can’t
    say yes and we can’t say no.
      As of 2025, however, we know that software virtualisation can be done in essentially two ways:
      1. pure trap-and-emulate (without modifying the original binary) and
      2. by (static/dynamic) binary translation.
      We can for sure say that pure trap-and-emulate cannot be applied because the instruction does not trap.
      However, the second option might be viable if the instruction is substituted with a jump to the VMM.
````

## p. 4: Question 1.4 (Points 2)

![page 4](pages/p004.jpg)

````text
Question 1.4 (Points 2)
What is the purpose of the virtual run-time (vruntime) in Linux’s CFS scheduling? DO NOT WRITE BELOW, USE
THE BOX ON THE NEXT PAGE!

Solution
The vruntime (ρ) is an absolute measure of how much time the process has consumed, adjusted for its weight.
Processes with the same ρ have received their fair share of time, independently of their weights. For each process
p, ρp depends on the time p of process p has consumed and is inversely proportional to its weight λp . All
processes, at the end of the schedule latency, must have the same ρ:

                                                   τp     τ̄ λp τ̄
                                       ∀p, ∆ρp =      =     P =P
                                                   λp   λp λi     λi

Exercise 2 — Embedded and RTOS programming (Points 7)

Question 2.1 (Points 7)
Consider the following linker script meant to be used to produce code for a microcontroller with 1MByte Flash
memory starting at address 0x08000000 and 128KByte starting at address 0x20000000:

ENTRY(Reset_Handler)

MEMORY {
    flash(rx) : ORIGIN = 0x08000000, LENGTH =   1M
    ram(wx)   : ORIGIN = 0x20000000, LENGTH = 128K
}

_stack_top = 0x20000000+128*1024;

SECTIONS {
    . = 0;

    .text : {
        KEEP(*(.isr_vector))
        *(.text)
        . = ALIGN(4);
        *(.rodata)
        . = ALIGN(4);
        __init_array_start = .;
        KEEP (*(.init_array))
        __init_array_end = .;
    } > flash

    .data : {
        _data = .;
        *(.data)
        . = ALIGN(8);
        _edata = .;
    } > ram

    _bss_start = .;
    .bss : {
        *(.bss)
        . = ALIGN(8);
    } > ram AT > flash
    _bss_end = .;

    _etext = LOADADDR(.bss);
````

## p. 5: _end = .;

![page 5](pages/p005.jpg)

````text
      _end = .;
}

    Assume that:

     • the linker zeroes out any uninitialised section.

     • the assembly startup script is the one seen in the lectures. In particular, among other things, the assembly
       script 1) copies data from _etext to the range _data → _edata, and 2) zeroes out the region _bss_start
       → _bss_end.

     • the startup script invokes the following kernel_boot():

int a;
int b=1;

int kernel_boot() {
    int c=2;
    print_number(a);
    print_number(b);
    print_number(c);
    for(;;) ;
}

  Here, in particular, print_number() prints a number using only stack-local variables (thus there are no other
global variables in the entire firmware except for the ones in the above program).
  Here are the two subquestions you must answer:

     • Q1: The linker script provided presents a subtle bug; what does the program print when compiled with
       it? Briefly motivate your answer and say UNPREDICTABLE for any value for which there is not enough
       information to know.

     • Q2: Correct the linker script to make it work as it should.

Solution
The current (wrong memory layout) is represented in the left of this picture, while the correct one should be the
one on the right (see next page)
````

## p. 6: Current (wrong)                                                         Fixed

![page 6](pages/p006.jpg)

````text
                    Current (wrong)                                                         Fixed

               ┌──────────────┐ ram                                                ┌──────────────┐ram
               │              │                                                    │              │
 _bss_end ────▶│              │                                     _bss_end ────▶│               │
               │(2) bss zeroed│                                                    │(2) bss zeroed│
               │              │                                                    │              │
_bss_start ───▶│              │                                    _bss_start ───▶│               │
    _edata────▶├──────────────┤                                        _edata────▶├──────────────┤
               │              │                                                    │              │
               │    .data     │                                                    │    .data     │
     _data ───▶└───────▲──────┘ 0x20000000                               _data ───▶└───────▲──────┘ 0x20000000
                       │                                                                   │
                       │                                                                   │
                       │(1) as .bss is empty,                                              │(1) copy from _etext
                       │.data is emptied as well.                                          │starting from _data and
                       │                                                                   │ending to _edata
                       │                                                                   │
               ┌───────┼──────┐ flash                                              ┌───────┼──────┐
               │       │      │                                                    │       │      │
               │       │      │                                                    │       │      │
               │       │      │                                                    │       │      │
               │       │      │                                                    │       │      │
               ├───────┴──────┤                                                    ├───────┴──────┤
               │ .bss (zeroed │                                    _etext =        │              │
               │   region)    │                                    LOADADDR(.      │    .data     │
     _etext───▶├──────────────┤                                    data)      ─────▶──────────────┤
               │              │                                                    │              │
               │    .text     │                                                    │    .text     │
               │              │                                                    │              │
               └──────────────┘ 0x08000000                                         └──────────────┘ 0x08000000

  In particular, the .bss region (which should not be allocated in the executable) is in fact present and zeroed out
just after _etext. The startup script will copy such a zeroed out region to .data, so all global initialised variables
will be 0. The program will thus print (note that c is stack allocated)

0
0
2

    To fix the script, .data must be put in flash and .bss in ram only after data (see the following image):
````

## p. 7: ^

![page 7](pages/p007.jpg)

````text
^
````
