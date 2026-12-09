# EEVDF

Deck: Processes (`slides.proc.pdf`), pages 27-30. Part: Task scheduling in Linux.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 27: EEVDF

![page 27](pages/p027.jpg)

````text
TASK SCHEDULING IN LINUX

                                               EEVDF
````

## p. 28: Introduction

![page 28](pages/p028.jpg)

````text
TASK SCHEDULING IN LINUX > EEVDF

Introduction
Basics
• Transition from CFS began in kernel 6.6.
• Based on 1995 paper by Ion Stoica and Hussein Abdel-Wahab.
• Divides CPU time fairly, like CFS.
Key Concepts
• Request duration: 𝜏̂𝑝 is the CPU time the task asks to run in its current turn (Linux se->slice : a default base
  slice or a custom one). Once consumed, a new request starts with a new deadline. Nice fixes the weight, hence the
  share 𝜏̂𝑝 fixes the granularity of service.
• Lag Calculation: Difference between expected and actual CPU time. Only nonnegative-lag processes get to be
  eligible to be scheduled.
• Virtual Deadlines: Among eligible tasks, choose the earliest virtual deadline. For the same request-start virtual
  runtime and weight, a shorter request gives an earlier deadline.
````

## p. 29: Virtual time and eligibility

![page 29](pages/p029.jpg)

````text
TASK SCHEDULING IN LINUX > EEVDF > INTRODUCTION

Virtual time and eligibility
Virtual runtime 𝜌𝑝 (the CFS vruntime): CPU time 𝑡𝑝
received by 𝑝, scaled by its weight:
                                           𝑡𝑝
                                𝜌𝑝 (𝑡) =
                                           𝜆𝑝

Global virtual time, for this fixed, continuously runnable
task set starting at zero:
                                            𝑡
                              𝜌(𝑡) =
                                        ∑𝑝 𝜆𝑝

Ideally 𝜌𝑝 (𝑡) = 𝜌(𝑡) for every 𝑝. Lag: CPU time owed to 𝑝,
i.e., its ideal share minus the CPU time received:
              𝛼𝑝 (𝑡) = 𝜆𝑝 (𝜌(𝑡) − 𝜌𝑝 (𝑡)) = 𝜆𝑝 𝜌(𝑡) − 𝑡𝑝

Task 𝑝 is eligible iff 𝛼𝑝 (𝑡) ≥ 0, i.e., 𝜌𝑝 (𝑡) ≤ 𝜌(𝑡).
````

## p. 30: Virtual deadline

![page 30](pages/p030.jpg)

````text
TASK SCHEDULING IN LINUX > EEVDF > INTRODUCTION

Virtual deadline
The virtual deadline measures the urgency with which to
schedule 𝑝 over the virtual time axis and corresponds to
                                                  𝜏̂𝑝
                        𝛿𝑝 = 𝜌𝑝,request start +
                                                  𝜆𝑝

• 𝜌𝑝,request start : 𝑝’s virtual runtime when the current
  request is assigned, not wall-clock or global virtual
  time.
• 𝛿𝑝 is the virtual-runtime endpoint of that request: fixed
  across preemption while 𝜌𝑝 (𝑡) advances.
• Among eligible processes, the smallest 𝛿𝑝 runs first.
• 𝜏̂𝑝 is the default or custom request duration: at equal
  request-start virtual runtime and weight, a shorter
  request gives an earlier deadline.
````
