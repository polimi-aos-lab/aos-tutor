# Part C — Recording with perf

Deck: Lab 2 — System-wide tracing (`lab-2.pdf`), pages 15-19.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 15: Part C — Recording with perf

![page 15](pages/p015.jpg)

````text
                              Part C — Recording with perf
````

## p. 16: Record now, inspect afterwards

![page 16](pages/p016.jpg)

````text
Record now, inspect afterwards
Tracefs let you read its buffer directly. Perf records selected events into a file, perf.data , through the perf event
interface and its own buffers; you inspect the file afterwards.

                                                                                          perf script
                                                                                      individual records
                     Selected events
                                                        perf.data
                    recorded by perf
                                                                                         perf report
                                                                                         aggregation

The guest already provides perf        5.16.0-rc1 . Syscall events need neither hardware performance counters nor a
BPF program.
````

## p. 17: C1 · Task: record, list, aggregate

![page 17](pages/p017.jpg)

````text
C1 · Task: record, list, aggregate
First reset Part B (the top-level instance, T=/sys/kernel/tracing ), then prepare the shell:

   # Guest
   echo nop > "$T/current_tracer"
   echo > "$T/set_ftrace_pid"
   echo > "$T/set_graph_function"
   echo 0 > "$T/max_graph_depth"
   mkdir -p /tmp
   export PERF_PAGER=cat
   perf --version

     1. Record into /tmp/lab2-perf.data entry and exit of the syscalls that did fire in Part A, one sample per
        occurrence, only for the launched workload (not system-wide).

     2. Write the individual records to /tmp/lab2-perf-script.txt and print it.

     3. Write an aggregation by command name, with sample counts and no percentage cut-off, to
         /tmp/lab2-perf-report.txt and print it.

Write to files and cat them: this avoids paging and truncation to the terminal width.
````

## p. 18: C1 · Useful perf options

![page 18](pages/p018.jpg)

````text
C1 · Useful perf options
  C O MMAND / OP TI O N                   E FF EC T
    perf list '<glob>'                    list matching events, e.g.             'syscalls:*sendfile*'
    perf record ... -- <command>          run   <command>        and record its events
    -e <event>                            select one event (repeatable); names as
                                           syscalls:sys_enter_openat
    -c 1                                  one sample every occurrence of the event
    -a                                    all CPUs and tasks, system-wide: do not use here
    -o <file>         /       -i <file>   output file of         record       / input file of   script ,   report
    perf script                           print every recorded sample
    perf report --stdio                   text aggregation instead of the interactive browser
    --sort comm                           group samples by command name
    --show-nr-samples                     add a column with the number of samples
    --percent-limit 0                     do not hide entries with a small percentage
````

## p. 19: C1 · Checkpoint

![page 19](pages/p019.jpg)

````text
C1 · Checkpoint
Expected: perf record ends with Captured and wrote 0.002 MB /tmp/lab2-perf.data (6 samples) . The
script lists, for one cat PID, the same sequence as Part A:

   syscalls:sys_enter_openat
   syscalls:sys_exit_openat            0x3
   syscalls:sys_enter_sendfile64
   syscalls:sys_exit_sendfile64        0x248
   syscalls:sys_enter_sendfile64
   syscalls:sys_exit_sendfile64        0x0

The report has one block per event, with 1, 1, 2, 2 samples, each 100.00%   cat , and Total Lost Samples: 0 .

Questions.
     1.   100.00% of what? Is it CPU time?

     2. Six samples: how many system calls did cat make?

     3. Where did the records live in Part A, and where in Part C? What can you do with perf.data that you cannot
        do with the tracefs buffer?
````
