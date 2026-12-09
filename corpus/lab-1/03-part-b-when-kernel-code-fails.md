# Part B — When kernel code fails

Deck: Lab 1 — Kernel development and debugging (`lab-1.pdf`), pages 12-16.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 12: Part B — When kernel code fails

![page 12](pages/p012.jpg)

````text
                                Part B — When kernel code fails
````

## p. 13: B · An error return is not an oops

![page 13](pages/p013.jpg)

````text
B · An error return is not an oops
An expected failure is handled through normal control flow. A programming defect can instead make kernel
execution invalid.

                                                    handled failure          Caller checks the result,
                              Allocation fails:
                                                                                  cleans up and
                          kmalloc() returns NULL
                                                                                 returns an error

                               Code dereferences    execution error          CPU raises an exception
                                 a null pointer                               on the invalid access

A failed allocation leads to the second case if the caller dereferences the null result instead of checking it. Not every
invalid access is detected immediately: a write to mapped memory may silently corrupt another object.
````

## p. 14: B · Oops and panic

![page 14](pages/p014.jpg)

````text
B · Oops and panic
An oops is Linux’s handling of a kernel execution error it cannot recover from: it prints a report and abandons the
failing path. A panic stops the whole system.

                                                  task context permits containment
                                                   and policy permits continuation
                                                                                            Terminate the task;
                                                                                            attempt to continue
                                                                                           the rest of the system

                                                Oops:
                                       failing execution path
                                           cannot continue

                                                                                                   Panic:
                                                                                           stop normal execution
                                                          fatal context, or
                                                           panic on oops=1                  of the whole system

• The CPU exception is the hardware event; the oops is the kernel’s report.
• In an interrupt there is no calling task to terminate. Continuing after an oops does not guarantee consistent state.
• Some faults have recovery paths (e.g. user-memory copy helpers) and cause no oops.
````

## p. 15: B1 · Task: read an oops report

![page 15](pages/p015.jpg)

````text
B1 · Task: read an oops report
Learn where each part of a report is from this annotated excerpt, then answer the checkpoint from the full log.

                     REPORT EXCERPT                                                        INTERPRETATION
                     BUG: kernel NULL pointer dereference,                                 Error and address
                     address: 0000000000000000                                             A kernel-mode write to address zero.
                     #PF: supervisor write access in kernel mode                           #PF means page fault.
                     Oops: 0002 [#1] PREEMPT SMP NOPTI

                                                                                           Execution environment
                     CPU: 0 PID: 77 Comm: insmod
                                                                                           CPU, task, kernel version and taint.
                     Tainted: G O 5.16.0-rc1 #1
                                                                                           Failing instruction
                     RIP: 0010:oops demo init+0x5/0x1000                                   RIP: function + byte offset,
                     [oops demo]                                                           then the containing module.
                                                                                           Register state
                     RSP: 0018:ffffc900001d7cb0 EFLAGS: 00000246                           Stack pointer, flags and data registers.
                     RAX: 0000000000000000 RBX: 0000000000000000                           Decode the instruction before
                     RCX: 0000000000000000                                                 assigning a meaning to each value.

                     Call Trace:                                                           Call path
                     <TASK>                                                                Module initialization was reached
                     do one initcall+0x44/0x200                                            through the module loader.
                     [...]
                     load module+0x2381/0x26b0
                     [...]                                                                 Module state
                     Modules linked in: oops demo(O+)                                      O: out-of-tree; +: being loaded.
````

## p. 16: B1 · Checkpoint

![page 16](pages/p016.jpg)

````text
B1 · Checkpoint
diagnostics/oops-demo.log is the full report of a module oops_demo whose init writes through a null pointer (Linux
 5.16.0-rc1 , this QEMU). There are no guest commands: answer from the full log, not only from the excerpt.

Questions.
     1. Which instruction failed? Give the function, what +0x5/0x1000 means, and the kind of access ( #PF lines
        and error_code ).

     2. Inside the call trace there is a second register dump with RIP: 0033: and ORIG_RAX: 00000000000000af .
        Whose registers are these, and which system call do they identify?

     3. The log ends with Killed . What happened to insmod , and did the guest keep running? Would the outcome
        be the same if the faulting write ran in a timer callback?
````
