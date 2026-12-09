# The power management problem

Deck: Platform configuration and Boot (`slides.boot.pdf`), pages 15-21. Part: ACPI.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 15: The power management problem

![page 15](pages/p015.jpg)

````text
PLATFORM CONFIGURATION > ACPI

                                  The power management problem
Consideration Today, the main source of consumption is the frequency and voltage of each system device
Problem:
• What voltage to use for each device (or even turn it off)?
• What frequency use for each device?
• What is the impact of the switching overhead on the system (how much time to turn it back on)?
This is a difficult problem to address mathematically in an industrial setting.
````

## p. 16: ACPI Power states

![page 16](pages/p016.jpg)

````text
PLATFORM CONFIGURATION > ACPI > THE POWER MANAGEMENT PROBLEM

ACPI Power states
ACPI took a pragmatic approach and simplified it through the use of providing:
• Mechanisms for putting the computer as a whole in and out of system sleeping states.
• Tables that describe attached devices and their power states, the power planes the devices are connected to, and
  controls for putting devices into different power states.
• The OS must reason on a simplified state machine. The policy is left to the OSPM
````

## p. 17: Global states

![page 17](pages/p017.jpg)

````text
PLATFORM CONFIGURATION > ACPI > THE POWER MANAGEMENT PROBLEM > ACPI POWER STATES

Global states

                                          Figure 1: Global states. The system might be in one or another of these states.
````

## p. 18: Sleep states

![page 18](pages/p018.jpg)

````text
PLATFORM CONFIGURATION > ACPI > THE POWER MANAGEMENT PROBLEM > ACPI POWER STATES

Sleep states

                                      Figure 2: Sleep states identify different possibilities for implementing global states.
````

## p. 19: CPU states & device states

![page 19](pages/p019.jpg)

````text
PLATFORM CONFIGURATION > ACPI > THE POWER MANAGEMENT PROBLEM > ACPI POWER STATES

CPU states & device states

                                           Figure 3: CPU and device states only describe possible implementations of S0.
````

## p. 20: DVFS states

![page 20](pages/p020.jpg)

````text
PLATFORM CONFIGURATION > ACPI > THE POWER MANAGEMENT PROBLEM > ACPI POWER STATES

DVFS states

                                                                      Figure 4: DFS is just a
````

## p. 21: PLATFORM CONFIGURATION

![page 21](pages/p021.jpg)

````text
PLATFORM CONFIGURATION
````
