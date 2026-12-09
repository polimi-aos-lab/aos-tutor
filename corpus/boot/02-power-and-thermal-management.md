# Power and thermal management

Deck: Platform configuration and Boot (`slides.boot.pdf`), pages 11-14. Part: ACPI.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 11: Power and thermal management

![page 11](pages/p011.jpg)

````text
PLATFORM CONFIGURATION > ACPI

                                  Power and thermal management
````

## p. 12: Background

![page 12](pages/p012.jpg)

````text
PLATFORM CONFIGURATION > ACPI > POWER AND THERMAL MANAGEMENT

Background
Power management definition: Tools and techniques to consume as little power as needed, given system state,
configuration and use case.
Goals:
• Improvement in reliability (temperature). Heat (a measure of the transfer of thermal energy between components)
  is proportional to 𝑃 and the operational time. Higher temperatures reduce the reliability of components.
• Improvement in battery lifetime (energy consumption). Energy is the integration of power over time:

                                                                       𝐸 = ∫ 𝑃 (𝑡)𝑑𝑡
                                                                                𝑡

• Ensure regulatory compliance (e.g., mandated cap on power consumption for a device to get a certain label†).
“† See for example EU requirements on mobile phones starting from 2025”

Let us focus on reliability and how power management can improve it.
````

## p. 13: Thermal design power

![page 13](pages/p013.jpg)

````text
PLATFORM CONFIGURATION > ACPI > POWER AND THERMAL MANAGEMENT > RELIABILITY

Thermal design power
Thermal design power is the (average†) value of physical power that a cooling system must be able to dissipate to
ensure sustained reliability.

“† Actual power can temporarily go higher (for a short time)”
````

## p. 14: Thermal design power

![page 14](pages/p014.jpg)

````text
PLATFORM CONFIGURATION > ACPI > POWER AND THERMAL MANAGEMENT > RELIABILITY

Thermal design power
````
