# On virtualisation and mixed-criticality

Deck: slides.mcs-intro (`slides.mcs-intro.pdf`), pages 25-41. Part: Overview.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 25: On virtualisation and mixed-criticality

![page 25](pages/p025.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW

On virtualisation and mixed-criticality
````

## p. 26: Mixed safety critical system

![page 26](pages/p026.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > ON VIRTUALISATION AND MIXED-CRITICALITY

Mixed safety critical system
A mixed safety critical system runs components with varying levels of criticality, including both safety-critical and
non-critical elements.
• The challenge lies in the OS managing resources and ensuring reliability for all levels.
• An example can be a vehicle’s electronic control unit managing both engine control and entertainment systems.
````

## p. 27: Current challenges in industrial systems

![page 27](pages/p027.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > ON VIRTUALISATION AND MIXED-CRITICALITY

Current challenges in industrial systems
• Industrial domains are facing increasing challenges to reduce the size, weight, power consumption, and cost of
  hardware components.
• Mixed-criticality offers a way to consolidate multiple different safety and time-critical requirements onto a
  unified hardware platform
• System virtualization could be a key enabler and is increasingly adopted industrial sectors including automotive,
  avionics and the Internet of Things (IIoT).
````

## p. 28: Why

![page 28](pages/p028.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > ON VIRTUALISATION AND MIXED-CRITICALITY > MCS VIRTUALISATION

Why
The “Why” boils down to
     1. managing integration complexity

     2. improving development speed
````

## p. 29: Why

![page 29](pages/p029.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > ON VIRTUALISATION AND MIXED-CRITICALITY > MCS VIRTUALISATION

Why
Managing integration complexity is easier than with a simple RTOS:
• Easier to guarantee isolation between tasks as it keeps separated peripheral management (and thus interrupt
  management).
• Yes, you could do that within an RTOS by conflating different criticalities, but how much effort are you willing to
  apply to maintain it in the long term?
````

## p. 30: Why

![page 30](pages/p030.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > ON VIRTUALISATION AND MIXED-CRITICALITY > MCS VIRTUALISATION

Why
• Improving development speed by reusing existing low-level code improves time to market; system virtualization
  facilitates the porting of existing systems (not just task) on newer platforms, provided that the virtualisation layer
  virtualises the original hardware devices.
• If the platform has enough resources, this can accomodate the co-existence multiple operating systems running
  (almost) without any change.
• Example: integration of the infotainment and the classic automotive worlds, by providing an automotive OS (such
  as AUTOSAR) on the same ECU as one (or several) OSes (e.g. Linux)
• It also enables better integration mixed development skills: developers skilled in realtime programming and
  those skilled in non-realtime are typically not the same people. A hypervisor could easily be used to separate
  teams work.
````

## p. 31: Automotive

![page 31](pages/p031.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > ON VIRTUALISATION AND MIXED-CRITICALITY > MCS VIRTUALISATION > WHY

Automotive
• The shift from mechanical to electronic systems has
  revolutionised cars.
• Electronics now account for 35% of a car’s cost,
  projected to reach 50% by 2030.
• Hundreds of ECUs, kilometers of wire.
• Major shift taking place in vehicle architecture, from
  100s of ECUs, to several domains (chassis, powertrain,
  etc.), to 4 zones (front, back, right, left).
                       Flat → Domain → Zonal
• Zonal (ZCU) controllers will substitute domain
  subsystems; will run mixed criticality workloads.
````

## p. 32: Automotive

![page 32](pages/p032.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > ON VIRTUALISATION AND MIXED-CRITICALITY > MCS VIRTUALISATION > WHY

Automotive
• Consolidating 𝑛 classic Autosar applications into a
  single ZCU has a linear complexity 𝐶(𝑛) (might mean
  rewriting the BSW so as to manage mixed criticality
  and/or a different processor).
• Considering 𝑚 vehicle variants, 𝐶(𝑛, 𝑚) is bilinear at
  best.
• When using virtualisation, cost is just the port of the
  hypervisor (might be linear on ZCUs but most probably
  even less).
````

## p. 33: Federated architecture

![page 33](pages/p033.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > ON VIRTUALISATION AND MIXED-CRITICALITY > MCS VIRTUALISATION > WHY > AVIONICS/AEROSPACE

Federated architecture
Avionics has moved from a traditional federated
architecture to the integrated modular avionics (IMA)
architecture.
In the federated architecture:
• Each function as a black box with dedicated resources.
• Physically isolated, leading to duplication of resources
  and high costs.
• Lack of flexibility; adding functionality requires new
  hardware.
````

## p. 34: IMA

![page 34](pages/p034.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > ON VIRTUALISATION AND MIXED-CRITICALITY > MCS VIRTUALISATION > WHY > AVIONICS/AEROSPACE

IMA
Integrated modular avionics:
• Developed in the early 1990s.
• Pursues coexistence of avionics functions on a single
  platform without interference.
• Shares hardware resources (CPU, communications, I/
  O) and relies on robust partitioning mechanisms.
````

## p. 35: ARINC Overview

![page 35](pages/p035.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > ON VIRTUALISATION AND MIXED-CRITICALITY > MCS VIRTUALISATION > WHY > AVIONICS/AEROSPACE > IMA

ARINC Overview
• ARINC 653 is a software standard for time and space partitioning in safety-critical real-time systems.
• Released in 1996 with two supplements published, the latest in 2007.
• Specifies a software environment (OS) where multiple applications run in isolated partitions (virtual containers),
  ensuring no single partition’s failure affects others.
• Standardizes the interface between the hypervisor/OS and application layer, known as APEX (Application/
  Executive).
• The Federal Aviation Administration recognizes virtualization’s potential to streamline approval processes
  through spatial and temporal partitioning. By isolating critical flight software from non-essential systems within
  separate VMs, regulators can certify components independently rather than entire monolithic system
````

## p. 36: Medical/devices

![page 36](pages/p036.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > ON VIRTUALISATION AND MIXED-CRITICALITY > MCS VIRTUALISATION > WHY

Medical/devices
• Segregate different software applications into
  independent virtual machines
• E.g. Graphical GUIs/OSes and realtime control of
  imaging, surgical or otherwise medical motors and
  sensors.
````

## p. 37: Challenges (opportunities?)

![page 37](pages/p037.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > ON VIRTUALISATION AND MIXED-CRITICALITY > MCS VIRTUALISATION

Challenges (opportunities?)
• Temporal isolation must be maintained to limit the impact of shared resource use by tasks running on one virtual
  machine on the performance of tasks running on others.
  ‣ This happens when there are explicit resource shared (e.g., a device) or implicit ones (caches, buses etc..)
  ‣ Is exacerbated by having multiple criticality levels
  ‣ Worst-case execution time (WCET) modeling must account for hypervisor scheduling latencies
• Spatial isolation is somewhat a given, provided that the system has memory protection unit.
````

## p. 38: Challenges (opportunities?)

![page 38](pages/p038.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > ON VIRTUALISATION AND MIXED-CRITICALITY > MCS VIRTUALISATION

Challenges (opportunities?)
• Providing evidence of functional safety of a mixed-                              Each domain has its own safety standards for software:
  criticality system is not easy.
• Providing evidence of functional safety of a virtualised                            IEC 61508 +- ISO 26262 (Automotive)
  mixed-criticality system might be simpler.. if original                                       |
                                                                                                +- IEC 62279 (Rail)
  systems have been certified and the hypervisor is
                                                                                                |
  certified.                                                                                    +- IEC 61511 (Industrial processes
                                                                                      safety)
                                                                                                |
                                                                                                +- IEC 61513 (Power and nuclear
                                                                                      plants)

                                                                                      DO 178C      +- * (Aviation/Aerospace)

                                                                                      EN 50128 and EN 50657 - (Rail)

Big bet: compositionality of certification costs 𝜎. Given 𝑁 guests 𝑔𝑖 and one hypervisor ℎ:
````

## p. 39: 𝜎(∑ 𝑔𝑖 𝑜 + ℎ) ≥ ∑ 𝜎(𝑔𝑖 ) + 𝜎(ℎ)

![page 39](pages/p039.jpg)

````text
                      𝜎(∑ 𝑔𝑖 𝑜 + ℎ) ≥ ∑ 𝜎(𝑔𝑖 ) + 𝜎(ℎ)
                          𝑖             𝑖
````

## p. 40: Solutions

![page 40](pages/p040.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > ON VIRTUALISATION AND MIXED-CRITICALITY > MCS VIRTUALISATION

Solutions
• Separation kernels and microkernels.
• Enhancements to general-purpose hypervisors like Xen and KVM to support real-time properties
• Secure/trusted computing CPU hardware extensions, such as ARM TrustZone and Intel SGX
• Lightweight virtualization, including containerization.
````

## p. 41: VIRTUALISATION AND MCS

![page 41](pages/p041.jpg)

````text
VIRTUALISATION AND MCS
````
