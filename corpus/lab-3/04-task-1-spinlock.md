# Task 1 — Spinlock

Deck: Lab 3 — Locking and lockless reads (`lab-3.pdf`), pages 15-17.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 15: Task 1 — Spinlock

![page 15](pages/p015.jpg)

````text
                                     Task 1 — Spinlock
````

## p. 16: T1 · Task: protect the list with one lock

![page 16](pages/p016.jpg)

````text
T1 · Task: protect the list with one lock
Modify modules/lab-3-th-list-work/module.c :
• define one global spinlock for the list;
•    inspect_list holds it for the whole traversal;

•    update_list holds it across the emptiness check and both stores; keep udelay(1) inside the critical section,
    so its cost stays visible;
•    cond_resched() in the reader loop and the writer’s usleep_range() stay outside the lock: code holding a
    spinlock must not sleep;
• change the label in the final pr_info to variant=spinlock .

    N E ED                                   A PI
    header                                    <linux/spinlock.h>
    static lock, initially unlocked           DEFINE_SPINLOCK(name)
    enter / leave the critical section        spin_lock(&name) ,              spin_unlock(&name)

No interrupt handler touches the list, so the plain spin_lock is enough.
````

## p. 17: T1 · Checkpoint

![page 17](pages/p017.jpg)

````text
T1 · Checkpoint
   # Guest
   insmod /modules/lab-3-th-list-work.ko \
     readers=1 duration_ms=1000 writer_pause_us=1000
   rmmod module
   insmod /modules/lab-3-th-list-work.ko \
     readers=3 duration_ms=1000 writer_pause_us=1000
   rmmod module
   dmesg | grep 'list_demo variant=spinlock' | tail -2

Expected: violations=0 in both lines; total traversals with three readers is lower than with one. Example:
941737 → 285492.
Questions.
     1. Readers never modify the list. Why do three readers complete fewer traversals in total than one?

     2. Name the calls of the scaffold that must stay outside the critical section, and say why.

     3. What would a reader observe if the writer released the lock between the two stores?
````
