# General idea

Deck: slides.mcs-intro (`slides.mcs-intro.pdf`), pages 51-54. Part: Isolation properties.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 51: Isolation properties

![page 51](pages/p051.jpg)

````text
                      Isolation properties
````

## p. 52: General idea

![page 52](pages/p052.jpg)

````text
VIRTUALISATION AND MCS > ISOLATION PROPERTIES

General idea
• Applications running on a virtual domain must have the illusion of being the only ones running on the physical
  machine.
• Two main types
  ‣ Temporal isolation
  ‣ Spatial isolation
• Both of them should provide fault isolation
````

## p. 53: Temporal isolation

![page 53](pages/p053.jpg)

````text
VIRTUALISATION AND MCS > ISOLATION PROPERTIES

Temporal isolation
• Ability to isolate or limit the impact of resource consumption (e.g. CPU, network, disk) of a virtual domain on the
  performance degradation of other virtual domains.
• Temporal isolation is crucial in mixed-criticality systems, where tasks that run in a critical domain must guarantee
  to meet certain deadlines
• All the common safety standard suggest static cyclic scheduling to achieve temporal isolation
````

## p. 54: “Cinque et al. - 2024 - Temporal assessment in virtualised safety critical systems, p.4”

![page 54](pages/p054.jpg)

````text
“Cinque et al. - 2024 - Temporal assessment in virtualised safety critical systems, p.4”
````
