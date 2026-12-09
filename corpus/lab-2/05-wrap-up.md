# Wrap-up

Deck: Lab 2 — System-wide tracing (`lab-2.pdf`), pages 20-21.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 20: Wrap-up

![page 20](pages/p020.jpg)

````text
                              Wrap-up
````

## p. 21: Done when

![page 21](pages/p021.jpg)

````text
Done when
• Part A: the lab2 trace has six records of one PID: openat returning 3, then two sendfile64 returning
   0x248 and 0x0 ; no overruns, no dropped events.

• Part B: the graph has two do_sendfile roots, at most three levels deep.
• Part C: perf script shows the same six events; perf report shows 1, 1, 2, 2 samples and no lost samples.
• The tracing state is reset:

   cat /sys/kernel/tracing/current_tracer                # nop
   cat /sys/kernel/tracing/set_graph_function            # #### all functions enabled ####

• You can answer every checkpoint question: what each tool showed, and what it could not show.
Linux event tracing · Function tracing · Perf examples
````
