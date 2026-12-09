# Part B — Function graph

Deck: Lab 2 — System-wide tracing (`lab-2.pdf`), pages 11-14.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 11: Part B — Function graph

![page 11](pages/p011.jpg)

````text
                              Part B — Function graph
````

## p. 12: B1 · Task: the call tree of do_sendfile

![page 12](pages/p012.jpg)

````text
B1 · Task: the call tree of do_sendfile
Trace the kernel functions called by do_sendfile while the workload runs: only the workload process, at most 3
levels deep.
• Use the top-level instance: on this kernel instances/lab2 has no set_graph_function and no
   max_graph_depth . Leave it clean first:

   # Guest
   T=/sys/kernel/tracing
   export T
   echo 0 > "$T/tracing_on"
   echo 0 > "$T/events/enable"
   echo > "$T/set_event_pid"
   echo nop > "$T/current_tracer"
   echo > "$T/set_ftrace_filter"

• Then: choose the root function, limit the depth, select the tracer, clear the buffer, run the workload with the A1
  launcher adapted to function tracing, stop recording, read the trace and the CPU 0 statistics.
````

## p. 13: B1 · Useful tracefs files

![page 13](pages/p013.jpg)

````text
B1 · Useful tracefs files
  F I LE                                                           E FF EC T
    current_tracer                                                  function_graph records call trees;     nop   disables
                                                                   function tracing
    set_graph_function                                             root functions of the graph; empty write clears
    max_graph_depth                                                maximum nesting depth shown;   0   means no limit
    set_ftrace_filter                                              restricts traced functions; empty write clears
    set_ftrace_pid                                                 PIDs for function tracing ( set_event_pid     is for
                                                                   events)
    tracing_on ,              trace ,   per_cpu/cpu0/stats         as in Part A

Reading the output: one line per call, indentation is nesting. f() { opens a call with children, } closes it with its
duration; f(); is a leaf. The duration column marks + above 10 µs, ! above 100 µs, # above 1 ms.
````

## p. 14: B1 · Checkpoint

![page 14](pages/p014.jpg)

````text
B1 · Checkpoint
Start of the first root, from one run (durations vary):

    0)                        |   do_sendfile() {
    0)                        |     __fdget() {
    0) + 48.168 us            |       __fget_light();
    0)   7.807 us             |       irq_enter_rcu();
    0) ! 167.037 us           |       __sysvec_apic_timer_interrupt();
    0) + 19.868 us            |       irq_exit_rcu();
    0) ! 595.580 us           |     }

Expected: two do_sendfile roots, at most three levels, overrun: 0 . The timer-interrupt lines may be absent in
your run.
Questions.
     1. Why two roots? Which steps does the second run, though it transfers nothing?

     2. Does __fdget call __sysvec_apic_timer_interrupt ? Why did the PID filter not remove those lines?

     3. Is a parent’s duration the sum of its children’s? Are these real-machine times?
````
