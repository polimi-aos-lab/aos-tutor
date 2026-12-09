# Locking > Spinning locks > Cache aware spinlocks

Handout: Concurrency. Part: Linux synchronization.
Slide text only; open the images in img/ when a slide is a figure.

## The cache ping pong problem

![Cache ping pong](img/handout.th-20231013_4.excalidraw.png)

![Cache ping pong](img/handout.th-20231013_5.excalidraw.png)

![Cache ping pong](img/handout.th-20231013_6.excalidraw.png)

![Cache ping pong](img/handout.th-20231013_7.excalidraw.png)

## MCS locks > Basic Idea

![MCS idea](img/handout.th-20231013_8.excalidraw.png)

![MCS idea](img/handout.th-20231013_9.excalidraw.png)

![MCS idea](img/handout.th-20231013_10.excalidraw.png)

![MCS idea](img/handout.th-20231013_11.excalidraw.png)

![MCS idea](img/handout.th-20231013_12.excalidraw.png)

## MCS locks > Basic C data structures

![MCS Basic C structures](img/fig-th-25.png)

## ...

![](img/handout.th-20231013_13.excalidraw.png)

## MCS locks > Linux queued spinlocks (x86)

![](img/handout.th-20231025.excalidraw.png)

![](img/handout.th-20241005_1.excalidraw.png)

> [!important]
> Linux x86 spinlocks use a queued spinlock with an MCS-derived slow path.
