# Overview

Deck: Course introduction (`slides.admin.pdf`), pages 1-15. Part: Course intro.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: Course introduction

![page 1](pages/p001.jpg)

````text
                                                AO$
                                                SLIDES·001

                                  ADVANCED OPERATING SYSTEMS

                        Course introduction
                                          Vittorio Zaccaria
                      Systems Architecture Group | DEIB | Politecnico di Milano
````

## p. 2: Course intro

![page 2](pages/p002.jpg)

````text
                              Course intro
````

## p. 3: Overview

![page 3](pages/p003.jpg)

````text
COURSE INTRO

                                      Overview
````

## p. 4: Goals

![page 4](pages/p004.jpg)

````text
COURSE INTRO > OVERVIEW

Goals
• Foster a deeper understanding of fundamental operating systems topics
• Expose to modern, advanced operating systems design solutions
• Provide practical experience with the design and development of OS components and/or system-level programs
  (practical project) proposed by the instructors
````

## p. 5: Bird's eye view

![page 5](pages/p005.jpg)

````text
COURSE INTRO > OVERVIEW > TOPICS

Bird's eye view
Multiplexing the CPU and address translation
• Threads, processes and scheduling, concurrency
• Memory virtualisation
• System virtualisation
Interfacing and persistence
• I/O, Disks
• Booting
System-level programming
• 80% CPU Linux kernel programming (C)
• 20% MCU OS programming (C++)
````

## p. 6: Why Linux?

![page 6](pages/p006.jpg)

````text
COURSE INTRO > OVERVIEW > TOPICS

Why Linux?
OS of choice in several domains
• Yes, Windows still dominates desktops and laptops
• But, a great amount of mobile phones use Linux Android (2e9 users)
• Linux is also prevalent in servers, supercomputers, embedded systems, and development environments
  (civilisation mostly runs on Linux †)
• Linux is open source
“†: Infrastructure we all count on, including that dealing with transportation, power generation, and more, is Linux based. If those
systems fail, we will have serious problems. Jonathan Corbet, 2018”
````

## p. 7: Comparison with ACSO course

![page 7](pages/p007.jpg)

````text
COURSE INTRO > OVERVIEW > TOPICS

Comparison with ACSO course
     1. Deeper and more generalistic analysis of some topics
         • Scheduling policies (EEVDF, CFS)
         • Virtual machines (hypervisors)
         • Memory management (e.g., segmentation, buddy algorithm, Linux PFRA)
         • Advanced kernel synchronization primitives (Linux's RCU and MCS)
         • Modern C/C++ concurrency and design patterns
         • Memory consistency models
         • Booting and configuring a system (UEFI, UBoot, PCI, ACPI)

     2. Practical development project (if you choose) on an actual board

     3. Seminars (tbd)
````

## p. 8: Reference architectures

![page 8](pages/p008.jpg)

````text
COURSE INTRO > OVERVIEW > TOPICS

Reference architectures
• Assembly examples will target the following architectures
  ‣    intel and risc-v (examples on segmentation, interrupt management and locking schemes)
  ‣    arm (hands-on with STM boards and OS programming with F. Terraneo)

• You will be provided with explaination on what code examples do
````

## p. 9: Timeline

![page 9](pages/p009.jpg)

````text
COURSE INTRO > OVERVIEW > TOPICS

Timeline

                                               Figure 1: Timeline of the course
````

## p. 10: Rooms

![page 10](pages/p010.jpg)

````text
COURSE INTRO > OVERVIEW > LOGISTICS

Rooms
Key weekdays
• Monday, 12:15 → 14:15
• Friday, 12:15 → 14:15
Note on attendance
• As requested by institutional authorities attendance will be in presence
• Lecture recordings will be shared on the course website, but will no longer be made available if in-room attendance
  falls below 50% of registered students for two consecutive lectures. Days affected by public transport strikes are
  excluded from this count.
• There are some hands-on labs where you can bring your computer and follow along
````

## p. 11: Preparing for the labs

![page 11](pages/p011.jpg)

````text
COURSE INTRO > OVERVIEW > LOGISTICS

Preparing for the labs
Lab environment and setup instructions
github.com/polimi-aos-lab/course-labs-2627
• Follow the repository instructions to prepare your machine before the first lab next week.
• No need to do it today: leave yourself time to resolve any setup issues.
• Bring your laptop to the lab so you can follow along.
````

## p. 12: Material and Webpage

![page 12](pages/p012.jpg)

````text
COURSE INTRO > OVERVIEW

Material and Webpage
Webpage: Advanced Operating Systems course website
• Contains a detailed course syllabus, a study guide and a schedule. The schedule is best effort. Some topics
  might be treated a bit sooner or later depending on the lecture rhythm.
• Contains also resources for getting up to speed with the course content (videos/tutorials and slides)
• Provides slides and links to available recordings; the course syllabus defines recording availability
• Speaker notes are for the instructor’s use and are not distributed; slides and recordings do not replace the required
  readings in the study guide
````

## p. 13: Written exam and optional activities

![page 13](pages/p013.jpg)

````text
COURSE INTRO > OVERVIEW > GRADING

Written exam and optional activities
The overall course grade is computed from:
• A mandatory written exam, held on the official exam date (appello), with open and closed questions and
  exercises:
  ‣ minimum passing score: 18
  ‣ maximum score: 33
• An optional development project, worth up to 3 additional points
• Optional seminar attendance, worth 0.5 additional points per seminar, unless otherwise specified
Project and seminar points cannot turn an insufficient written-exam score into a sufficient one. A final score greater
than 30 is required for 30 e lode.
````

## p. 14: Development projects

![page 14](pages/p014.jpg)

````text
COURSE INTRO > OVERVIEW > GRADING > WRITTEN EXAM AND OPTIONAL ACTIVITIES

Development projects
The development project is completely optional and offers practical experience with one-to-one mentoring, rather
than simply extra points.
For project procedures, deadlines, submission requirements, the viva, and the use of AI tools, refer to the course
syllabus.
````

## p. 15: Seminars (TBD)

![page 15](pages/p015.jpg)

````text
COURSE INTRO > OVERVIEW > GRADING

Seminars (TBD)
• Participation in the seminars is automatically verified through the institutional Webex account.
• Attendance at each seminar is awarded 0.5 points.
• The points earned through seminar attendance do not contribute to passing; they are added only if the written-
  exam score is sufficient.
````
