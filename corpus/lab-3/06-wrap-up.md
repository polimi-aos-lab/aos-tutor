# Wrap-up

Deck: Lab 3 — Locking and lockless reads (`lab-3.pdf`), pages 26-28.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 26: Wrap-up

![page 26](pages/p026.jpg)

````text
                                     Wrap-up
````

## p. 27: Compare the variants

![page 27](pages/p027.jpg)

````text
Compare the variants
Example from one verified one-second run on four QEMU vCPUs:

  V A RIANT         REA DERS         TRA VER SA LS   U PD AT ES     V IO LA TI O NS
  unsafe            3                2,908,844       748            25,402
  spinlock          1                941,737         753            0
  spinlock          3                285,492         671            0
  RCU               1                895,864         803            0
  RCU               3                2,538,763       797            0

Your numbers will differ; the trends should not. Unsafe is fast but wrong; spinlock is correct but readers serialize;
RCU is correct and reads scale, paying with an allocation and a deferred free per update.
Optional: rerun the RCU version with writer_pause_us=0 (a write-heavy workload) and compare updates and
 traversals with your previous run.
````

## p. 28: Done when

![page 28](pages/p028.jpg)

````text
Done when
• the unsafe scaffold reports violations greater than 0;
•    variant=spinlock reports violations=0 with one and three readers, and fewer total traversals with three;

•    variant=rcu reports violations=0 with one and three readers, and more total traversals with three; the
    module contains no lock;
•    modules/lab-3-th-rcu-scaffold is unchanged;

• after the last rmmod module , cat /proc/modules lists no module , and
   dmesg | grep -E 'BUG:|WARNING:|Oops:' prints nothing.

Exit QEMU, then stop the container: T=amd64 E=full make dev-down (host terminal) or make vscode-down
(browser).
````
