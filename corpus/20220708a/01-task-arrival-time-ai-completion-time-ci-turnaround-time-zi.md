# Task    Arrival time (Ai )   Completion time (Ci )   Turnaround time (Zi )

Deck: 20220708a (`20220708a.pdf`), pages 1-2.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20220708a

![page 1](pages/p001.jpg)

````text
                              Advanced Operating Systems - Part A, July 8th, 2022

                                         Exercises and solutions
Exam finalization

Question 1.1
This is part A of the AOS’s exam and today you are finalising your entire grade. You must express now how you
have finalised part B. The answer is mandatory for the entire exam.

Exercise 2 — Open and closed questions (Points 15)

Question 2.1 (Points 5)
Describe the Completely Fair Scheduling algorithm

Question 2.2 (Points 5)
Describe the deadlock problem and provide a schematic overview of the possible solutions

Question 2.3 (Points 3)
Describe the goals and operating principles of the log-structured file system

Question 2.4 (Points 2)
Describe the main methods used by Linux for device discovery

Exercise 3 — Scheduling (Points 7)

Question 3.1 (Points 7)
Given task set in the following table,

   • draw the Gantt diagram of the schedule obtained by applying the Highest Response Ratio Next (HRRN)

   • fill the last column in table according to the above scheduling algorithm

   • consider a preemptive variant of HRRN where response ratios and scheduling decisions are taken at each
     time step t with the following additional rule:

           For a running task Ti , the waiting time Wi at time t is t − Ai

     when the first preemption would occur? Which task preempts which one? Justify the answer

Solution
                             1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2 2 2 3 3 3 3 3 3 3 3 3 3
````

## p. 2: Task    Arrival time (Ai )   Completion time (Ci )   Turnaround time (Zi )

![page 2](pages/p002.jpg)

````text
                    Task    Arrival time (Ai )   Completion time (Ci )   Turnaround time (Zi )
                    T1                     0                       5                       5
                    T2                     1                       4                      14
                    T3                     2                       3                       9
                    T4                     2                       2                       5
                    T5                     4                       1                       4

For the preemptive HRRN the first preemption occurs at time t=4, T4 preempts T1; in fact:

   • time t = 0: The first task to start is T1 because it is the only one ready at time t=0.

   • time t = 1: T2 arrives and:

        – RR1(t=1) = (1+5)/5 = 1.2
        – RR2(t=1) = (0+4)/4 = 1

   • time t = 2: T3 and T4 arrive and:

        – RR1(t=2) = (2+5)/5 = 1.4
        – RR2(t=2) = (1+4)/4 = 1.25
        – RR3(t=2) = (0+3)/3 = 1
        – RR4(t=2) = (0+2)/2 = 1

   • time t = 3:

        – RR1(t=3) = (3+5)/5 = 1.6
        – RR2(t=3) = (2+4)/4 = 1.5
        – RR3(t=3) = (1+3)/3 = 1.33
        – RR4(t=3) = (1+2)/1 = 1.5

   • time t = 4: T5 arrives and:

        – RR1(t=4) = (4+5)/5 = 1.8
        – RR2(t=4) = (3+4)/4 = 1.75
        – RR3(t=4) = (2+3)/3 = 1.67
        – RR4(t=4) = (2+2)/2 = 2
````
