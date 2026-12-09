# R Profile

Deck: slides.mcs-intro (`slides.mcs-intro.pdf`), pages 92-98. Part: Examples.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 92: R Profile

![page 92](pages/p092.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8

R Profile
• One of the largest target markets of the Cortex-R profile is the automotive industry.
• The Cortex-R cores provide real-time, deterministic responses. If a response is deterministic, the time between
  an event occurring and the processor response is guaranteed to be within a specified timeframe.
• Supporting virtualisation in automotive means consolidating ECU. processing. This in turn reduces manufacturing
  costs, saves space, and reduces the weight of the vehicle.
````

## p. 93: Cortex-R in the wild

![page 93](pages/p093.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8 > R PROFILE

Cortex-R in the wild
• [NXP S32Z and S32E SoCs](https://www.nxp.com/products/processors-and-microcontrollers/s32-automotive-
  platform/s32z-and-s32e-real-time-processors:S32Z-E-REAL-TIME-PROCESSORS)
  ‣ GreenBox 3 Real-Time Development Platform
  ‣ S32Z/E Vehicle Integration Platform (GreenVIP)
• [Renesas RZ/T2M SoC](https://www.renesas.com/en/products/microcontrollers-microprocessors/rz-mpus/rzt2
  m-high-performance-multi-function-mpu-realizing-high-speed-processing-and-high-precision-control#overview)
  ‣ R-Car S4 Whitebox SDK (Board)
• [STMicroelectronics Stellar P/G](https://www.st.com/en/automotive-microcontrollers/stellar-p-motion-control.
  html)
````

## p. 94: Functional block diagram

![page 94](pages/p094.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8 > R PROFILE

Functional block diagram
A Cortex-R52 can be composed of
• Several processors
• Each processor has
  ‣ multiple cores (here two →)
  ‣ 1 interrupt controller (GIC distributor)
  ‣ A processor can be also called a “Cluster”
• Each core has
  ‣ One tightly coupled memory (TCM)
  ‣ L1 I/D cache
  ‣ A flash memory
````

## p. 95: Safety Critical Configurations

![page 95](pages/p095.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8 > R PROFILE

Safety Critical Configurations

ARM provides a way to increase DC by running a shadow copy of the core in lockstep and signaling an error. You can
choose either at design time or at run-time whether to turn on such feature. Note, this does not mean that the
reliability is higher†
````

## p. 96: “†: It is not triple core redundancy.”

![page 96](pages/p096.jpg)

````text
“†: It is not triple core redundancy.”
````

## p. 97: Safety Critical Configurations

![page 97](pages/p097.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8 > R PROFILE

Safety Critical Configurations
• TCM (also called Software programmable memories) are small, high-speed SRAM memories managed by
  software rather than hardware-based caches.
• Provide explicit control of memory contents for users and compilers but this reduces software portability, affecting
  reuse of legacy code.
• Each Cortex-R52 can be configured with TCM private to each core, allowing localized control of program and data
  for each processor.
• They enable temporal independence, by eliminating fluctuations from cache hits or misses. TCMs exhibit stable,
  predictable access times.
````

## p. 98: 2 stage MPU

![page 98](pages/p098.jpg)

````text
VIRTUALISATION AND MCS > HARDWARE SUPPORT > EXAMPLES > ARM V8 > R PROFILE

2 stage MPU
Almost all Cortex-R processors do not have virtual to physical translation. Instead, they can use a two stage memory
protection unit.
````
