# Read copy update

Deck: Concurrency (`slides.th.pdf`), pages 52-59. Part: Linux synchronization.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 52: Read copy update

![page 52](pages/p052.jpg)

````text
LINUX SYNCHRONIZATION > LOCK-FREE

                                          Read copy update
````

## p. 53: Introduction

![page 53](pages/p053.jpg)

````text
LINUX SYNCHRONIZATION > LOCK-FREE > READ COPY UPDATE

Introduction
• RCU is a synchronization mechanism that allows for lock-free read-side access to shared data while ensuring
  consistency with simultaneous writes.
• It is a deferred reclamation system just like hazard pointers except that it is for anything happening in a critical
  section.

   I MP OR TA NT — The goal of RCU is to provide the same low latency read performance to shared data that is frequently read and
   non-frequently written.
````

## p. 54: Idea

![page 54](pages/p054.jpg)

````text
LINUX SYNCHRONIZATION > LOCK-FREE > READ COPY UPDATE

Idea
• Readers:
  ‣ Avoid locks!
  ‣ Should tolerate concurrent writes (might see outdated versions of the data structure)
  ‣ Might see old version for a limited time
• Writers:
  ‣ Are essentially delayed
  ‣ Create a new version (copy) of data structure
  ‣ Publish new version with a single atomic instruction
````

## p. 55: List example

![page 55](pages/p055.jpg)

````text
LINUX SYNCHRONIZATION > LOCK-FREE > READ COPY UPDATE

List example
````

## p. 56: List example

![page 56](pages/p056.jpg)

````text
LINUX SYNCHRONIZATION > LOCK-FREE > READ COPY UPDATE

List example
````

## p. 57: List example

![page 57](pages/p057.jpg)

````text
LINUX SYNCHRONIZATION > LOCK-FREE > READ COPY UPDATE

List example
````

## p. 58: Mechanics

![page 58](pages/p058.jpg)

````text
LINUX SYNCHRONIZATION > LOCK-FREE > READ COPY UPDATE

Mechanics
• The period between the data removal and memory
  reclaim is called "grace period",
• Long enough that any readers have dropped their
  references (i.e., they entered a so called quiescent
  state)
• Since the read section cannot be preempred, a context
  switch is a quiescent state.
• Thus the kernel can infer that a grace period elapsed
  when all other CPUs have executed a context switch.
• The callback scheduled by the writer with call_rcu
                                                                                                      Figure 15: RCU mechanics and the grace period
  or synchronize_rcu is then invoked.
````

## p. 59: Examples

![page 59](pages/p059.jpg)

````text
LINUX SYNCHRONIZATION > LOCK-FREE > READ COPY UPDATE

Examples
Example reader (scans the process list) and writer (removes process from list)

   // READER
   void manipulate_task_list(...) {
     rcu_read_lock(); // enter the RCU read-side critical section
     // no blocking operations in this simplified example
     for_each_process(p) { /* do smthing */ }
     rcu_read_unlock();
   }

   // WRITER
   void release_task(struct task_struct *p) {
     spin_lock(&tasklist_lock);
     list_del_rcu(&p->tasks); // removal phase. Must allow concurrent read/write access
     spin_unlock(&tasklist_lock);
     synchronize_rcu(); // wait for a grace period to pass
     kfree(p);
   }
````
