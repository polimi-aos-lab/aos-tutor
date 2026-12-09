# Cache aware spinlocks

Deck: Concurrency (`slides.th.pdf`), pages 31-44. Part: Linux synchronization.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 31: Cache aware spinlocks

![page 31](pages/p031.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS

                                                   Cache aware spinlocks
````

## p. 32: The cache ping pong problem

![page 32](pages/p032.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > CACHE AWARE SPINLOCKS

The cache ping pong problem

                                                                     Figure 4: Cache ping pong
````

## p. 33: The cache ping pong problem

![page 33](pages/p033.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > CACHE AWARE SPINLOCKS

The cache ping pong problem

                                                                     Figure 5: Cache ping pong
````

## p. 34: The cache ping pong problem

![page 34](pages/p034.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > CACHE AWARE SPINLOCKS

The cache ping pong problem

                                                                     Figure 6: Cache ping pong
````

## p. 35: The cache ping pong problem

![page 35](pages/p035.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > CACHE AWARE SPINLOCKS

The cache ping pong problem

                                                                     Figure 7: Cache ping pong
````

## p. 36: Basic Idea

![page 36](pages/p036.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > CACHE AWARE SPINLOCKS > MCS LOCKS

Basic Idea

                                                                        Figure 8: MCS idea
````

## p. 37: Basic Idea

![page 37](pages/p037.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > CACHE AWARE SPINLOCKS > MCS LOCKS

Basic Idea

                                                                        Figure 9: MCS idea
````

## p. 38: Basic Idea

![page 38](pages/p038.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > CACHE AWARE SPINLOCKS > MCS LOCKS

Basic Idea

                                                                        Figure 10: MCS idea
````

## p. 39: Basic Idea

![page 39](pages/p039.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > CACHE AWARE SPINLOCKS > MCS LOCKS

Basic Idea

                                                                        Figure 11: MCS idea
````

## p. 40: Basic Idea

![page 40](pages/p040.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > CACHE AWARE SPINLOCKS > MCS LOCKS

Basic Idea

                                                                        Figure 12: MCS idea
````

## p. 41: Basic C data structures

![page 41](pages/p041.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > CACHE AWARE SPINLOCKS > MCS LOCKS

Basic C data structures

                                                                 Figure 13: MCS Basic C structures
````

## p. 42: …

![page 42](pages/p042.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > CACHE AWARE SPINLOCKS

…
````

## p. 43: Linux queued spinlocks (x86)

![page 43](pages/p043.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > CACHE AWARE SPINLOCKS > MCS LOCKS

Linux queued spinlocks (x86)
````

## p. 44: Linux queued spinlocks (x86)

![page 44](pages/p044.jpg)

````text
LINUX SYNCHRONIZATION > LOCKING > SPINNING LOCKS > CACHE AWARE SPINLOCKS > MCS LOCKS

Linux queued spinlocks (x86)

   I MP OR TA NT — Linux x86 spinlocks use a queued spinlock with an MCS-derived slow path.
````
