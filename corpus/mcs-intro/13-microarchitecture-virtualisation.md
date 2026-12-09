# Microarchitecture virtualisation

Deck: slides.mcs-intro (`slides.mcs-intro.pdf`), pages 82-91. Part: Examples.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 82: Microarchitecture virtualisation

![page 82](pages/p082.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8

Microarchitecture virtualisation
````

## p. 83: Trap and emulate

![page 83](pages/p083.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8 > MICROARCHITECTURE VIRTUALISATION

Trap and emulate

Armv8-A virtualization - 2019, p.18
````

## p. 84: Generic interrupt controller

![page 84](pages/p084.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8 > MICROARCHITECTURE VIRTUALISATION

Generic interrupt controller
````

## p. 85: Conventional interrupt management

![page 85](pages/p085.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8 > MICROARCHITECTURE VIRTUALISATION > GENERIC INTERRUPT CONTROLLER

Conventional interrupt management
````

## p. 86: Virtual interrupts

![page 86](pages/p086.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8 > MICROARCHITECTURE VIRTUALISATION > GENERIC INTERRUPT CONTROLLER

Virtual interrupts
• A mechanism to decouple physical interrupts and interrupts seen by virtual machines.
  ‣ Allow the hypervisor to intercept interrupts meant for guests
  ‣ Allow hypervisor to inject such interrupts via software or route interrupts to the appropriate core
• Several reasons
  ‣ Resource management (e.g., two guests want to use the same peripheral by listening the same physical
    interrupt, or switch guests on wfi )
  ‣ Architectural abstraction (e.g., guest using a wired-in IRQ that does not correspond to the physical IRQ)
  ‣ Trap and emulate.
````

## p. 87: Simple delegation (one shot)

![page 87](pages/p087.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8 > MICROARCHITECTURE VIRTUALISATION > GENERIC INTERRUPT CONTROLLER > VIRTUAL INTERRUPTS

Simple delegation (one shot)
Can be done for both FIQs and IRQs:
• For private peripheral such as timers, you can configure whether to delegate into EL1 or EL2 when it finishes.
• When you enter into EL2, both PC and PSW ( CPSR ) are saved into hypervisor register ( ERET will restore such
  configuration)
• Hypervisor can trigger L1 virtual FIQ, IRQ by writing in appropriate trigger bits in HCR
````

## p. 88: “You cannot prioritize IRQs nor generate virtual interrupts out of the blue. For this, you should use GIC virtualisation (see next)”

![page 88](pages/p088.jpg)

````text
“You cannot prioritize IRQs nor generate virtual interrupts out of the blue. For this, you should use GIC virtualisation (see next)”
````

## p. 89: Interrupt injection

![page 89](pages/p089.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8 > MICROARCHITECTURE VIRTUALISATION > GENERIC INTERRUPT CONTROLLER > VIRTUAL INTERRUPTS

Interrupt injection
• When full virtualisation is enabled, physical IRQ and FIQ are captured by EL2 (via ICC).
• EL1 can receive only virtual interrupts produced by the hypervisor and controlled by registers ICV.
• EL1 sees actually ICV when accessing ICC when interrupts are virtualised.
````

## p. 90: 

![page 90](pages/p090.jpg)

## p. 91: Lifecycle

![page 91](pages/p091.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8 > MICROARCHITECTURE VIRTUALISATION > GENERIC INTERRUPT CONTROLLER > VIRTUAL INTERRUPTS

Lifecycle
````
