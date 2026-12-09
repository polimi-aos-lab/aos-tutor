# Overview

Deck: slides.mcs-intro (`slides.mcs-intro.pdf`), pages 77-81. Part: Examples.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 77: Examples

![page 77](pages/p077.jpg)

````text
                      Examples
````

## p. 78: Overview

![page 78](pages/p078.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8

Overview
````

## p. 79: Exception levels

![page 79](pages/p079.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8 > OVERVIEW

Exception levels

Armv8-A virtualization - 2019, p.9
````

## p. 80: Privilege levels

![page 80](pages/p080.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8 > OVERVIEW

Privilege levels

Privilege levels are called also modes in ARM documentation. These are not exception levels.
````

## p. 81: Privilege levels

![page 81](pages/p081.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8 > OVERVIEW

Privilege levels
• Modes have banked registers for stack ( SP_* ) and
  link ( LR_* ) registers.
• For example, getting an IRQ in SVC does not have to
  save the state of SVC stack and program counter.
• Fast IRQs (FIQs) have a higher priority than standard
  IRQs, allowing them to preempt IRQ handling.
• They use banked registers† for faster context switch.

                                                                                                   Figure 9: w:500px

“†: When an FIQ is triggered, it can use specific registers (r8 to r14) that are separate from those used by IRQs.”
````
