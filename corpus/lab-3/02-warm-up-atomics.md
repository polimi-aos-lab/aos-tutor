# Warm-up — atomics

Deck: Lab 3 — Locking and lockless reads (`lab-3.pdf`), pages 6-9.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 6: Warm-up — atomics

![page 6](pages/p006.jpg)

````text
                                     Warm-up — atomics
````

## p. 7: W · Task: run the counter demo

![page 7](pages/p007.jpg)

````text
W · Task: run the counter demo
The provided counter module starts two kthreads together. One adds +1 , the other -1 , the same number of
times: the expected result is 0.
•   variant=0 (racy): each iteration loads shared_value , calls cpu_relax() to widen the window, and stores
    value + delta . Loads and stores use READ_ONCE / WRITE_ONCE .

•   variant=1 (atomic): each iteration is one atomic64_add .

Read counter_thread and counter_demo_init , then run both variants:

    # Guest, four vCPUs
    insmod /modules/lab-3-th-atomics.ko variant=0
    rmmod module
    insmod /modules/lab-3-th-atomics.ko variant=1
    rmmod module
    dmesg | grep counter_demo
````

## p. 8: W · Checkpoint

![page 8](pages/p008.jpg)

````text
W · Checkpoint
Expected: variant=racy has a non-zero result that changes from run to run; variant=atomic always has
 result=0 . Example from one run:

   counter_demo variant=racy   cpus=4 ... result=1078378 expected=0 ...
   counter_demo variant=atomic cpus=4 ... result=0 expected=0 ...

Do not compare elapsed_ns : cpu_relax() slows the racy loop on purpose.
Questions.
     1. Every load and every store in the racy loop is a single instruction. How can the result still be wrong?

     2.    READ_ONCE / WRITE_ONCE do not fix the race. What do they do, and what happens to the generated loop if
          you remove them?

     3. Each list node in the next part has two fields, value and check , that must stay consistent. Why can an
        atomic operation not protect that?
````

## p. 9: W · Optional: look at the generated code

![page 9](pages/p009.jpg)

````text
W · Optional: look at the generated code
After make dev-build , disassemble the two loops on the host:

   # Host
   D='objdump -d --no-show-raw-insn /repo/modules/lab-3-th-atomics/module.o'
   F='/<counter_thread>:/,/^$/p'
   docker exec lkp-dev-amd64 sh -c "$D" | sed -n "$F" | grep -B3 -A5 pause
   docker exec lkp-dev-amd64 sh -c "$D" | sed -n "$F" | grep -B1 -A3 'lock add'

Browser frontend: run the same commands in the code-server terminal without docker exec lkp-dev-amd64 .
Find the load and the store of shared_value in the racy loop, and the single lock add of the atomic loop.
````
