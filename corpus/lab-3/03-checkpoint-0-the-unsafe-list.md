# Checkpoint 0 — The unsafe list

Deck: Lab 3 — Locking and lockless reads (`lab-3.pdf`), pages 10-14.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 10: Checkpoint 0 — The unsafe list

![page 10](pages/p010.jpg)

````text
                                     Checkpoint 0 — The unsafe list
````

## p. 11: C0 · The shared list

![page 11](pages/p011.jpg)

````text
C0 · The shared list
Each node embeds its struct list_head and must satisfy the invariant node->check == ~node->value :

   struct benchmark_node {
      u64 value;
      u64 check;
     struct list_head link;
   };
````

## p. 12: C0 · Read the scaffold

![page 12](pages/p012.jpg)

````text
C0 · Read the scaffold
Open modules/lab-3-th-list-work/module.c and find:

  F U NCTION                         WHA T IT D O ES
    initialize_list                  builds   list_nodes     nodes with        value=i ,   check=~i
    inspect_list                     one traversal; counts nodes that break the invariant
    reader_thread                    calls    inspect_list    until the deadline, counts        traversals
    update_list                      the writer’s step: first node,           value ,   udelay(1) ,   check
    writer_thread                    calls    update_list , counts        updates , sleeps     writer_pause_us
    list_demo_init                   creates the threads, starts them, waits, prints one line
    list_demo_exit                   frees the list

Two completion patterns order the threads: start_gate (one complete_all releases every thread at once) and
each context->done (one complete per thread, one wait_for_completion in init). insmod returns only after
every thread has finished.
````

## p. 13: C0 · Parameters and output

![page 13](pages/p013.jpg)

````text
C0 · Parameters and output
   readers=1..8                      reader kthreads (default 3)
   duration_ms=3000                  measurement interval
   writer_pause_us=1000              pause between updates
   list_nodes=64                     list length

 list_demo_init prints one line, after all threads have exited:

   list_demo variant=<label> cpus=<n> readers=<r> duration_ms=<d>
             writer_pause_us=<p> traversals=<t> updates=<u> violations=<v>

(one line in dmesg , wrapped here). The scaffold prints variant=unsafe . Your two versions must keep this format
and change only the label.
````

## p. 14: C0 · Checkpoint

![page 14](pages/p014.jpg)

````text
C0 · Checkpoint
   # Guest, four vCPUs
   insmod /modules/lab-3-th-list-work.ko \
     readers=3 duration_ms=1000 writer_pause_us=1000
   rmmod module
   dmesg | grep 'list_demo variant=unsafe' | tail -1

Expected: violations greater than 0 (one run: violations=25402 ).
Questions.
     1. Between which two statements of update_list is the first node inconsistent? Why is a run with
         violations=0 not a proof of correctness?

     2. Readers and writer update their counters with plain ++ , and init sums them with plain reads. Why is that
        safe?

     3. Why are reader_context and writer_context marked ____cacheline_aligned_in_smp ?
````
