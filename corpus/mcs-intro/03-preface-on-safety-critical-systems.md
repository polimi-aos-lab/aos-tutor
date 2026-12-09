# Preface on safety critical systems

Deck: slides.mcs-intro (`slides.mcs-intro.pdf`), pages 19-24. Part: Overview.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 19: Overview

![page 19](pages/p019.jpg)

````text
                      Overview
````

## p. 20: Preface on safety critical systems

![page 20](pages/p020.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW

Preface on safety critical systems
(Just a few notions that will be deepened with Federico Reghenzani)
````

## p. 21: Safety vs security

![page 21](pages/p021.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > PREFACE ON SAFETY CRITICAL SYSTEMS

Safety vs security
• Safety refers to absence of catastrophic consequences on the user(s) and the environment (read: “Machines
  harming people or environment”)
• Security, on the other hand, involves protecting systems from deliberate attacks or unauthorized access, focusing
  on confidentiality, integrity, and availability (read: “People harming machines”).
The development of safety-critical systems that must comply with safety standards requires:
• an appropriate safety methodology to mitigate systematic errors and
• compliance with at least two fundamental safety technical requirements (reliability 𝜆 and diagnostic coverage
  DC) which aim to reduce the probability of dangerous failure per hour PFH(𝜆, DC).
• Elements and components of a system must also show temporal and spatial independence (see later).
````

## p. 22: Reliability

![page 22](pages/p022.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > PREFACE ON SAFETY CRITICAL SYSTEMS > SAFETY REQUIREMENTS

Reliability
• Device Reliability: Probability that a device operates correctly over [0, 𝑡]. The higher reliability, the lower the failure
  rate (below).
• Failure Rate (𝜆): Characterizes how often failures occur, measured in Failures In Time (FIT). One FIT denotes one
  failure in 109 hours of operation.
• Failure Effects: Each failure is classified as safe (not dangerous) or dangerous, affecting overall safety. Total device
  failure rate:
                                                                         𝜆 = 𝜆𝑠 + 𝜆𝑑 ,

• where 𝜆𝑠 is safe and 𝜆𝑑 is dangerous.
````

## p. 23: Diagnostic Coverage

![page 23](pages/p023.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > PREFACE ON SAFETY CRITICAL SYSTEMS > SAFETY REQUIREMENTS

Diagnostic Coverage
• Concept: DC quantifies the success rate of diagnostic methods in detecting dangerous errors.
                                                                                  𝜆dd
                                                                      DC =
                                                                               𝜆dd + 𝜆du

• 𝜆dd is the dangerous detected failure rate, and 𝜆du is the dangerous undetected failure rate.
• How to estimate diagnostic coverage
  ‣ FMEA: Analyzes failure modes and their effects to estimate 𝜆dd and 𝜆du .
  ‣ Fault Injection: Deliberately introduces faults to measure detection success.
````

## p. 24: PFH

![page 24](pages/p024.jpg)

````text
VIRTUALISATION AND MCS > OVERVIEW > PREFACE ON SAFETY CRITICAL SYSTEMS > SAFETY REQUIREMENTS

PFH
• PFH (Definition): Probability of dangerous failure per hour, indicating how often a dangerous undetected fault
  may occur.

                                                     PFH = ∑ 𝜆du = ∑((1 − DC) × ∑ 𝜆𝑑 )

• Safety Integrity Levels (SIL) are a measure of such PFH (e.g., high demand SIL4 has 1FIT < PFH < 10FIT).
````
