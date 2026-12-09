# Part A — A module and its parameters

Deck: Lab 1 — Kernel development and debugging (`lab-1.pdf`), pages 6-11.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 6: Part A — A module and its parameters

![page 6](pages/p006.jpg)

````text
                      Part A — A module and its parameters
````

## p. 7: A1 · Task: build, load and remove the starter

![page 7](pages/p007.jpg)

````text
A1 · Task: build, load and remove the starter
Read the starter (now also in modules/lab-1-work/module.c ) and find:
• the function that runs at insmod and the one that runs at rmmod , and how they are registered;
• the parameter num : its default value and its permissions;
• the three lines printed by init and the two printed by exit.
Build, boot and load the module with num=7 . Before running, predict which process name init and exit will print:
loading a module creates no process.
````

## p. 8: A1 · Useful APIs

![page 8](pages/p008.jpg)

````text
A1 · Useful APIs
  N E ED                                         A PI
  run code at load / unload                       module_init(fn) ,        module_exit(fn) ; init returns 0 or     -errno
  a load-time parameter                           module_param(name, type, perm) ; set with
                                                  insmod file.ko name=value
  log a line (read with                dmesg )    pr_info(fmt, ...) ; also        pr_err ,   pr_warn , …
  the task executing this code                    current : name      current->comm , PID    task_pid_nr(current)
  print a pointer                                 %p hashed; %px          raw address (only in a test VM);   %pK    per
                                                  kptr_restrict

A parameter with non-zero permissions appears as /sys/module/<module>/parameters/<name> . Format
specifiers: printk formats.
````

## p. 9: A1 · Checkpoint

![page 9](pages/p009.jpg)

````text
A1 · Checkpoint
   # Guest
   insmod /modules/lab-1-work.ko num=7
   echo status=$?                                 # status=0
   cat /sys/module/module/parameters/num          # 7
   rmmod module
   dmesg | grep hello_

Example from one run (PIDs and addresses vary):

   hello_init: comm=insmod pid=76
   Address of hello_init = (____ptrval____) (ffffffffc0005000)!
   hello_cleanup: comm=rmmod pid=81

Questions.
     1. Which task ran hello_init , and which ran hello_cleanup ? Did any task run the module’s code between
        the two?

     2. Why does %p print (____ptrval____) and not the address?
````

## p. 10: A2 · Task: validate and update the parameter

![page 10](pages/p010.jpg)

````text
A2 · Task: validate and update the parameter
Change modules/lab-1-work/module.c :
     1. Make num readable by everyone and writable by root: permissions 0644 .

     2. At the start of the init function, before any other line: if num is negative, log
         hello_init: invalid num=<num> and return -EINVAL .

     3. In the exit function, also log hello_cleanup: num=<num> , with the value num has when the module is
        removed.
Keep everything else from A1. Rebuild, boot a new guest and run:

   # Guest
   insmod /modules/lab-1-work.ko num=-1
   echo status=$?
   cat /proc/modules
   insmod /modules/lab-1-work.ko num=7
   echo 9 > /sys/module/module/parameters/num
   rmmod module
   dmesg | grep -E 'hello_(init|cleanup):'
````

## p. 11: A2 · Checkpoint

![page 11](pages/p011.jpg)

````text
A2 · Checkpoint
Expected: the first insmod fails with

   insmod: can't insert '/modules/lab-1-work.ko': invalid parameter

then status=1 and an empty /proc/modules . The log (PIDs vary):

   hello_init: invalid num=-1
   hello_init: comm=insmod pid=77
   hello_cleanup: comm=rmmod pid=79
   hello_cleanup: num=9

When init returns a negative error, the load fails: the module is freed and its exit function never runs.
Questions.
     1. Was the failed load a kernel failure? Which code decided what insmod printed?

     2.   num became 9 without any call into your module. Which task wrote it?
````
