# Completely Fair Scheduling

Deck: Processes (`slides.proc.pdf`), pages 21-26. Part: Task scheduling in Linux.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 21: Completely Fair Scheduling

![page 21](pages/p021.jpg)

````text
TASK SCHEDULING IN LINUX

                           Completely Fair Scheduling
````

## p. 22: Idea

![page 22](pages/p022.jpg)

````text
TASK SCHEDULING IN LINUX > COMPLETELY FAIR SCHEDULING

Idea
• Born from frustration about original O(1) scheduler which forced drastic choices around timeslice and priority
• CFS assigns the timeslice depending on the load of the system
• In this way, it can dynamically minimize context switch overhead for cpu bound processes but can also account
  nicely for I/O bound processes.
````

## p. 23: Timeslice

![page 23](pages/p023.jpg)

````text
TASK SCHEDULING IN LINUX > COMPLETELY FAIR SCHEDULING

Timeslice
For each process 𝑝, a didactic approximation of its time-slice is:
                                                                                                        𝜆𝑝 𝜏 ̄
                                                 𝜏𝑝 = 𝑓(𝜈0 , …, 𝜈𝑝 , …, 𝜈𝑛−1 , 𝜏 ̄, 𝜇) ∼ 𝑚𝑎𝑥(                  , 𝜇)
                                                                                                        ∑ 𝜆𝑖

• 𝜏 ̄ is called schedule latency. Configurable; 6ms in this model.
• 𝜇 is called minimum granularity. Configurable; 0.75ms in this model.
• 𝜆𝑖 (𝜈𝑖 ) is the weight associated with a process, a sort of priority. It is approximately exponential: 𝜆𝑖 ≈ 𝑘 × 𝑏−𝜈𝑖 (k =
  1024, b = 1.25); the kernel uses a weight table.
    𝜆
• ∑ 𝑝𝜆 is the process share of time.
        𝑖
````

## p. 24: Virtual run-time

![page 24](pages/p024.jpg)

````text
TASK SCHEDULING IN LINUX > COMPLETELY FAIR SCHEDULING

Virtual run-time
• CFS introduces the vruntime variable 𝜌 as a measure of weight-normalized CPU service. Processes with lower
  𝜌 are given priority.
• 𝜌𝑝 depends on the time 𝜖𝑝 of process 𝑝 has consumed and is inversely proportional to its weight 𝜆𝑝 . Higher-
  weighted task have typically lower 𝜌
• In the proportional model, when minimum granularity does not bind, why use 𝜌? all processes have consumed
  their share 𝜏𝑝 only if they have reached the same amount of 𝜌 so it is a nice way to compare processes’ CPU
  usage when they have different priorities:
                                                                             𝜏𝑝     𝜏 ̄𝜆𝑝    𝜏̄
                                                             ∀𝑝, Δ𝜌𝑝 =          =         =
                                                                             𝜆𝑝   𝜆𝑝 ∑ 𝜆𝑖   ∑ 𝜆𝑖
````

## p. 25: Time accounting

![page 25](pages/p025.jpg)

````text
TASK SCHEDULING IN LINUX > COMPLETELY FAIR SCHEDULING

Time accounting
````

## p. 26: Problems

![page 26](pages/p026.jpg)

````text
TASK SCHEDULING IN LINUX > COMPLETELY FAIR SCHEDULING

Problems
Purpose
• Ensures fair CPU time allocation for processes.
• Uses “nice” priority to scale process run time.
Limitations
• Does not handle latency requirements well. Some processes need quick access to the CPU but don’t require much
  time.
• Does not have real alternatives. For example, realtime scheduling classes are privileged and can disrupt other
  processes.
````
