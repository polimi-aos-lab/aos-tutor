# Part C — The kernel under GDB

Deck: Lab 1 — Kernel development and debugging (`lab-1.pdf`), pages 17-30.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 17: Part C — The kernel under GDB

![page 17](pages/p017.jpg)

````text
                                 Part C — The kernel under GDB
````

## p. 18: C · Where GDB attaches

![page 18](pages/p018.jpg)

````text
C · Where GDB attaches
KGDB: a debugger stub inside the kernel talks to GDB over a serial line.

JTAG: a hardware probe controls the CPU; the kernel needs no support.

QEMU (this lab): the emulator’s gdbstub plays the role of the probe.
````

## p. 19: C · Useful GDB commands

![page 19](pages/p019.jpg)

````text
C · Useful GDB commands
  C O MMAND                                                 E FF EC T
    target remote 127.0.0.1:1234                            attach to QEMU’s gdbstub; the whole VM stops
    hbreak <function> ,               hbreak *<address>     hardware breakpoint;   *   = exact entry address
    continue ,         finish                               resume; run until the selected function returns
    bt ,     frame N                                        backtrace; select frame    N
    p ,     p/x ,      p/d ,       x/s ,   x/4bx ,   x/i    value; memory as string, bytes, instruction
    lx-ps ,       lx-lsmod ,          p $lx_current()       kernel helpers: tasks, modules, current task
    lx-symbols <module dir>                                 load the symbols of a loaded module
    detach ,        quit                                    let the VM run again; leave GDB

The kernel is built with CONFIG_DEBUG_INFO (source lines and types) and booted with nokaslr (addresses match
 vmlinux ). Without the first, GDB shows no line numbers; without the second, frames show as ?? .
````

## p. 20: C1 · Task: stop the system call that loads your module

![page 20](pages/p020.jpg)

````text
C1 · Task: stop the system call that loads your module
Boot a fresh guest with your A2 module, not loaded. Use terminal GDB (the browser alternative is at the end of Part
C).
QEMU monitor: press Ctrl-] , then c .                            GDB

   gdbserver tcp:127.0.0.1:1234                                     set pagination off
                                                                    target remote 127.0.0.1:1234
                                                                    p sys_call_table[175]
Use the same keys to return to the guest console.                   hbreak __x64_sys_init_module
                                                                    hbreak do_init_module
Second host terminal: make dev-sh , then
                                                                    continue

   cd /sources/linux
   make scripts_gdb
                                                                 On x86-64, 175 is init_module .
   gdb -q \                                                      Now run in the QEMU guest
     -iex "add-auto-load-safe-path $PWD" \
     vmlinux
                                                                    insmod /modules/lab-1-work.ko num=7

                                                                 GDB stops before the syscall executes.
````

## p. 21: C1 · Task: inspect the caller and its arguments

![page 21](pages/p021.jpg)

````text
C1 · Task: inspect the caller and its arguments
At __x64_sys_init_module , print the current task, the syscall number, the three arguments of
 init_module(image, length, parameters) and the first four bytes of the image. regs points to the user
registers saved at syscall entry: di , si , dx hold the three arguments.

   p $lx_current()->pid
   p $lx_current()->comm
   p regs->orig_ax
   p/x regs->di
   p/d regs->si
   x/s regs->dx
   x/4bx regs->di
````

## p. 22: C1 · Checkpoint

![page 22](pages/p022.jpg)

````text
C1 · Checkpoint
Example from one run (PID, addresses and length vary):

   $2 = 75
   $3 = "insmod\000/0\000\000\000\000\000\000"
   $4 = 175
   $5 = 0x7f451fb89010
   $6 = 228608
   0x10c0c90:      " \"num=7\""
   0x7f451fb89010: 0x7f    0x45    0x4c    0x46

BusyBox adds the spaces and quotes around num=7 .
Questions.
     1. Which task executes this kernel code? Compare with the comm printed by hello_init in A1.

     2. What do the four bytes tell you about what insmod hands to the kernel?

     3. Why read regs->di rather than GDB’s $rdi at this point?
````

## p. 23: C2 · Task: from the syscall to your init and back

![page 23](pages/p023.jpg)

````text
C2 · Task: from the syscall to your init and back
Continue to do_init_module , check which module is being initialized, and return to the syscall entry code one
function at a time:

   continue
   p mod->name
   bt
   finish
   finish
   finish
   p/d $rax

On this build the three finish commands return from do_init_module , load_module and
 __do_sys_init_module ; check the frame GDB prints after each.

Then continue in GDB. In the guest run echo status=$? , cat /proc/modules and rmmod module ; load the
module again with num=-1 and repeat the same GDB steps. Finally detach , quit , and echo status=$? .
````

## p. 24: C2 · Checkpoint

![page 24](pages/p024.jpg)

````text
C2 · Checkpoint
Expected at do_init_module : mod->name is "module" . Selected frames:

   do_init_module
   load_module
   __do_sys_init_module
   do_syscall_x64
   do_syscall_64
   entry_SYSCALL_64

With num=7 , each finish returns 0 and $rax is 0: status 0 , module Live . With num=-1 , each returns
−22: status 1 , no module.
Questions.
     1. Which function, called by do_init_module , finally calls hello_init ? (Compare with the call trace in B1.)

     2. What is -22 , and how does it become invalid parameter in the guest?

     3. Why does the guest console not respond while GDB is stopped?
````

## p. 25: C3 · Task: stop a timer callback before it runs

![page 25](pages/p025.jpg)

````text
C3 · Task: stop a timer callback before it runs
The demo module lab-1-list-manip builds a three-node list and arms an hrtimer : 3 s after loading, then every
second, my_timer_handler adds a node and removes the tail. Its traversal contains an intentional bug: stop at the
callback’s first instruction and never let it run. Use a fresh guest and a fresh GDB session.
Reuse the monitor and GDB startup commands from C1.           GDB at do_init_module , before the timer is armed:
In GDB:
                                                                 p mod->name
   set pagination off                                            p $lx_current()->comm
   target remote 127.0.0.1:1234                                  lx-symbols /repo/modules/lab-1-list-manip
   hbreak do_init_module                                         p/x &my_timer_handler
   continue                                                      hbreak *my_timer_handler
                                                                 continue

Guest
                                                              Install the breakpoint before continuing; the three-second
                                                              delay is not setup time.
   insmod /modules/lab-1-list-manip.ko
````

## p. 26: C3 · Checkpoint

![page 26](pages/p026.jpg)

````text
C3 · Checkpoint
At the callback entry                                      Selected frames

   bt                                                         my_timer_handler
   p $lx_current()->pid                                       __run_hrtimer
   p $lx_current()->comm                                      __hrtimer_run_queues
   x/i $pc                                                    hrtimer_interrupt
   p/x timer->function                                        __sysvec_apic_timer_interrupt
                                                              sysvec_apic_timer_interrupt

Example from one run: PID 0, name swapper/0
 timer->function equals the breakpoint address.            Questions.

End here: exit QEMU ( Ctrl-] , x ), then quit GDB.              1. Which task is current now? Did it ask for the
Do not continue , detach or rmmod .                                callback? Compare with C1.

                                                                2. Why hbreak *my_timer_handler , installed at
                                                                    do_init_module ?

                                                                3. Why does the callback allocate with GFP_ATOMIC ,
                                                                   and init with GFP_KERNEL ?
````

## p. 27: C4 · Optional task: find the list bug after the panic

![page 27](pages/p027.jpg)

````text
C4 · Optional task: find the list bug after the panic

In a fresh guest, without breakpoints, load lab-1-list-manip.ko and let the timer run. The guest stops with
 Kernel panic - not syncing: Fatal exception in interrupt . Then attach GDB and find the faulting
instruction, the register that held cur , and the values of cur->data and cur->next .
````

## p. 28: C4 · Post-fault GDB session

![page 28](pages/p028.jpg)

````text
C4 · Post-fault GDB session
GDB attaches at the panic path, not at the faulting instruction. The original registers are still available through the
 regs parameter of the page_fault_oops frame:

   target remote 127.0.0.1:1234
   lx-symbols /repo/modules/lab-1-list-manip
   bt
   frame N                    # select page_fault_oops; N varies
   set $fault = regs
   info line *$fault->ip
   x/8i $fault->ip-16
   p/x $fault->di
   p *(struct list_node *)$fault->bx
   p/x &head                  # address of the global variable
   p/x head                   # pointer to the first node
   p *head                    # first node

 lx-symbols gives GDB the name and type of the global head . Confirm from the disassembly which register holds
 cur before trusting a saved register. Exit QEMU from the monitor; do not continue .
````

## p. 29: C4 · Checkpoint

![page 29](pages/p029.jpg)

````text
C4 · Checkpoint
Excerpt from one run (condensed, comments added):

   mov    0x8(%rbx),%rdi
   cmpq   $0x0,0x8(%rdi)                   # faulting instruction
   $1 = 0x0                                # saved RDI
   $2 = {data = 1, next = 0x0}             # cur, from saved RBX

The oops report shows CR2: 0000000000000008 . On x86, CR2 holds the virtual address that caused the latest
page fault.
Questions.
     1. Why does this null dereference end in a panic, while the one in B1 only killed insmod ?

     2. Why is the faulting address 8 and not 0 ?

     3. In words, what is wrong with the traversal, and how would you fix it?
````

## p. 30: Browser frontend: graphical debugging

![page 30](pages/p030.jpg)

````text
Browser frontend: graphical debugging
With the browser frontend, first run the AOS: Build modules and initramfs task. Then:
     1. run the AOS: Debug QEMU (1 vCPU) task;

     2. open Run and Debug, select AOS: Attach to QEMU kernel , and press F5 ;

     3. GDB stops in start_kernel ; press F5 again to continue booting.
The GDB commands of C1–C4 work in the Debug Console. To stop in your module’s initialization, enter before
loading it:

   aos-module-symbols /repo/modules/lab-1-work
   break hello_init

Continue the kernel, then run insmod /modules/lab-1-work.ko in the guest. The helper loads the module’s
symbols at their runtime addresses before hello_init executes. GDB, QEMU and the sources all stay inside the
browser container.
````
