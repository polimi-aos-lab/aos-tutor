# Overview

Deck: Lab 2 — System-wide tracing (`lab-2.pdf`), pages 1-5.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: Lab 2 — System-wide tracing

![page 1](pages/p001.jpg)

````text
                                              AO$
                                              SLIDES·001

                                     ADVANCED OPERATING SYSTEMS

                              Lab 2 — System-wide tracing
                                          Vittorio Zaccaria
                                          Politecnico di Milano
````

## p. 2: Overview

![page 2](pages/p002.jpg)

````text
                              Overview
````

## p. 3: What you will build

![page 3](pages/p003.jpg)

````text
What you will build
No module this time: three captures of the same workload, taken while the kernel keeps running.

   cat /init > /dev/null

• Part A — syscall events. Record which system calls cat makes and what they return, with tracepoints in a
  tracefs instance.
• Part B — function graph. Record the kernel functions called inside one of those system calls, do_sendfile .
• Part C — perf. Record the same events into a file with perf , then list and aggregate them.
Each part ends with a checkpoint: compare your capture with the expected result and answer the questions before
moving on. Reset the tracing state between parts: a forgotten setting changes the next capture.
The three parts answer one question: how does BusyBox cat really copy a file, and how much of that can each tool
show?
````

## p. 4: Set up the guest

![page 4](pages/p004.jpg)

````text
Set up the guest
Lab 2 adds no module: dev-build is needed only if kernel and initramfs were never built.

   # Host
   T=amd64 E=full make dev-up         # once
   T=amd64 E=full make dev-build      # only if never built
   T=amd64 E=full make dev-run

With the browser frontend, run the AOS: Run QEMU (1 vCPU) task. Then, in the guest:

   # Guest
   [ -e /dev/null ] || mknod /dev/null c 1 3
   [ -d /sys/kernel/tracing/events ] || mount -t tracefs nodev /sys/kernel/tracing
   uname -r
   wc -c /init

Expected: 5.16.0-rc1 and 584 /init . Keep the same guest shell for the whole lab; ignore console lines
 ... used greatest stack depth ... . Exit QEMU with Ctrl-] , then x .
````

## p. 5: Tracepoints, events and buffers

![page 5](pages/p005.jpg)

````text
Tracepoints, events and buffers
A tracepoint is a predefined instrumentation site. Enabling a syscall tracing event records its fields in a per-CPU
tracing buffer.

                        Syscall entry               Enabled event                      Per-CPU buffer
                           or exit                 records its fields                read through tracefs

Tracefs exposes configuration, filters and captured data as files under /sys/kernel/tracing . A directory under
 instances/ is a separate tracing instance with its own buffer and event settings.
````
