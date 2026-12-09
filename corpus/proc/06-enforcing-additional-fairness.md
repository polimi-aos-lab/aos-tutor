# Enforcing additional fairness

Deck: Processes (`slides.proc.pdf`), pages 31-37. Part: Task scheduling in Linux.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 31: Enforcing additional fairness

![page 31](pages/p031.jpg)

````text
TASK SCHEDULING IN LINUX

                           Enforcing additional fairness
````

## p. 32: CGroups

![page 32](pages/p032.jpg)

````text
TASK SCHEDULING IN LINUX > ENFORCING ADDITIONAL FAIRNESS

CGroups
• Problem: Per-task fairness may not provide the desired shares for users or services. Control groups support
  group-level CPU shares, limits, and accounting.
• Example: assume user 𝐴 with 2 threads and user 𝐵 with 98 equally weighted, continuously runnable threads. Per-
  thread sharing gives 𝐴 only 2% of CPU time. If the policy is equal shares per user, give the two groups equal
  weights and divide each group’s share among its threads.
                                                                                   IDEA

                                                                                   • Have both users 𝐴 and 𝐵 treated as single entities in
                                                                                     the root run-queue (task groups)
                                                                                   • Each group 𝑈 ∈ {𝑎, 𝑏} has a “local runqueue” and a
                                                                                     time slice 𝜏𝑈 computed from its weight 𝜆𝑈 in the root
                                                                                     runqueue.
                                                                                   • Tasks 𝜆𝑎,* will compete to share 𝜏𝑎 according to their
                                                                                     weights. Same for 𝜆𝑏,*
````

## p. 33: CGroups

![page 33](pages/p033.jpg)

````text
TASK SCHEDULING IN LINUX > ENFORCING ADDITIONAL FAIRNESS

CGroups
Practical uses Isolating core workload from background
resource needs, Web server vs. system processes (eg.
Chef, metric collection, etc), Time critical work vs. long-
term asynchronous jobs.
To create them
• With the relevant controllers enabled, create a
  directory /sys/fs/cgroup/<group name>
• Add tasks PID to the cgroup.procs file
````

## p. 34: Load balancing

![page 34](pages/p034.jpg)

````text
TASK SCHEDULING IN LINUX > ENFORCING ADDITIONAL FAIRNESS

Load balancing
When you have 𝑛 > 1 CPUs, making all CPUs do equal
work (i.e., load balance) while respecting relative
weights can get tricky:
• Can't balance on the the same number of threads
• Can't balance on total load Λ𝑞 = ∑𝑖 𝜆𝑖,𝑞 of each run
  queue 𝑞.
Simplified model of weighted demand
• Define 𝛾𝑖,𝑞 as the estimated CPU usage of process 𝑖 on
  run-queue 𝑞
• Balance on total weighted load Ω𝑞 = ∑𝑖 𝜆𝑖,𝑞 × 𝛾𝑖,𝑞
````

## p. 35: Compute topology

![page 35](pages/p035.jpg)

````text
TASK SCHEDULING IN LINUX > ENFORCING ADDITIONAL FAIRNESS > LOAD BALANCING

Compute topology

                                   Figure 5: Example hardware hierarchy: SMT processing units, shared caches, and NUMA locality.
````

## p. 36: Scheduling domains

![page 36](pages/p036.jpg)

````text
TASK SCHEDULING IN LINUX > ENFORCING ADDITIONAL FAIRNESS > LOAD BALANCING

Scheduling domains
At boot, the Linux kernel gathers hardware information such as which cores share caches and the NUMA
interconnect topology. This data helps build a model of the system’s topology represented by scheduling domains.
                                                                                   DEFINITIONS

                                                                                   • Scheduling domain: Collects PUs into groups based on
                                                                                     lower-level domains. The level numbering shown is
                                                                                     illustrative; a balancing pass progresses from the CPU’s
                                                                                     base domain toward wider parent domains.
                                                                                   • Designated CPU: The CPU performing the illustrated
                                                                                     balancing pass. Its domain hierarchy determines which
                                                                                     groups it examines.
````

## p. 37: Algorithm

![page 37](pages/p037.jpg)

````text
TASK SCHEDULING IN LINUX > ENFORCING ADDITIONAL FAIRNESS > LOAD BALANCING

Algorithm

                                                      Figure 6: Example of task migration to designated core.

• Periodic balancing is triggered from the scheduler tick; balancing also has idle-entry paths.
• Walks the scheduling-domain hierarchy from the base domain toward wider parent domains.
• May pull eligible tasks from busier queues to reduce imbalance while accounting for locality.
````
