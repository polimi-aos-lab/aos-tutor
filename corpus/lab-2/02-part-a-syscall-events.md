# Part A — Syscall events

Deck: Lab 2 — System-wide tracing (`lab-2.pdf`), pages 6-10.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 6: Part A — Syscall events

![page 6](pages/p006.jpg)

````text
                              Part A — Syscall events
````

## p. 7: A1 · Task: trace the file syscalls of cat

![page 7](pages/p007.jpg)

````text
A1 · Task: trace the file syscalls of cat
Record entry and exit of openat , read and sendfile64 for one run of the workload, and nothing else.
• Work in a private instance lab2 . Create it and start from a clean state:

   # Guest
   mkdir -p /sys/kernel/tracing/instances/lab2
   T=/sys/kernel/tracing/instances/lab2
   export T
   echo 0 > "$T/tracing_on"
   echo nop > "$T/current_tracer"
   echo 0 > "$T/events/enable"
   echo > "$T/trace"

• Enable the six events one by one. Enable both read and sendfile64 : do not assume how this cat copies the
  file.
• Before the run, print the format of sys_enter_sendfile64 and note its fields.
• Record only the workload process, only while it runs; stop recording before reading the buffer and its statistics for
  CPU 0.
````

## p. 8: A1 · Useful tracefs files

![page 8](pages/p008.jpg)

````text
A1 · Useful tracefs files
Paths are relative to the instance $T :

  F I LE                                  E FF EC T
    events/syscalls/<event>/enable         1   enables one event,             0   disables it
    events/enable                          0   disables every event of the instance
    events/syscalls/<event>/format        field names and print format of the event
    set_event_pid                         record events only for the listed PIDs; empty write clears
    tracing_on                             1   starts,         0    stops recording into the buffer
    trace                                 read: buffer content; empty write: clear the buffer
    per_cpu/cpu0/stats                    entries, overruns and dropped events on CPU 0
````

## p. 9: A1 · Record only the workload

![page 9](pages/p009.jpg)

````text
A1 · Record only the workload
The PID of cat does not exist before cat starts, so it cannot be written in set_event_pid in advance. Use this
launcher:

    sh -c '
      echo $$ > "$T/set_event_pid"
      echo 1 > "$T/tracing_on"
      exec cat /init
    ' > /dev/null

• the child shell writes its own PID ( $$ ) in the filter;
• it starts recording;
•   exec replaces the shell with cat with the same PID, so only cat is recorded;

• the redirection to /dev/null is opened by the parent shell, before recording starts.
Set tracing_on back to 0 as soon as the launcher returns.
````

## p. 10: A1 · Checkpoint

![page 10](pages/p010.jpg)

````text
A1 · Checkpoint
Example from one run (selected fields; PID and timestamps vary):

   cat-81       [000] ...1.   18.756466: sys_openat(dfd: ffffff9c, filename: 7ffc168c6fa4, ...)
   cat-81       [000] ...1.   18.757142: sys_openat -> 0x3
   cat-81       [000] ...1.   18.757785: sys_sendfile64(out_fd: 1, in_fd: 3, offset: 0, count: 1000000)
   cat-81       [000] ...1.   18.758815: sys_sendfile64 -> 0x248
   cat-81       [000] ...1.   18.758835: sys_sendfile64(out_fd: 1, in_fd: 3, offset: 0, count: 1000000)
   cat-81       [000] ...1.   18.758847: sys_sendfile64 -> 0x0

All records come from one PID; stats show entries: 6 , overrun: 0 , dropped events: 0 . Then reset the
instance: echo 0 > "$T/events/enable" and echo > "$T/set_event_pid" .
Questions.
     1. Why is there no read event? What do descriptors 3 and 1 refer to?

     2. The first sendfile64 asks for 0x1000000 bytes and returns 0x248 : why is that not an error? Why does
         cat call it a second time, and what does that call transfer?

     3. Why does openat show a number instead of the path /init ?
````
