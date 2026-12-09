# Part C — Use the driver

Deck: Lab 5 — Writing a UART driver for Linux (`lab-5.pdf`), pages 19-21.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 19: Part C — Use the driver

![page 19](pages/p019.jpg)

````text
                                          Part C — Use the driver
````

## p. 20: C · Task: profile the driver, export the profile

![page 20](pages/p020.jpg)

````text
C · Task: profile the driver, export the profile
Close terminal 2 (nobody connected: QEMU discards the bytes). With the module loaded and the node created:

   # Guest
   mknod /dev/zero c 1 5
   mkdir -p /tmp; export PERF_PAGER=cat
   perf record -e cpu-clock -F 999 -a -g -o /tmp/tx.data \
     -- dd if=/dev/zero of=/dev/serialaos bs=4k count=64
   perf script -i /tmp/tx.data > /tmp/tx.txt; cksum /tmp/tx.txt

Capture on the host without -t (a terminal would turn \n into \r\n ):

   # Host
   docker exec -i lkp-dev-amd64 /staging/initramfs/fs/bin/busybox \
     nc 127.0.0.1 6000 > tx.txt

Then cat /tmp/tx.txt > /dev/serialaos in the guest.
````

## p. 21: C · Checkpoint

![page 21](pages/p021.jpg)

````text
C · Checkpoint
When cksum tx.txt on the host matches the guest, stop the capture and draw (scripts from Brendan Gregg’s
Flame Graphs):

   # Host
   ./scripts/sc.pl tx.txt > tx.folded
   ./scripts/fg.pl tx.folded > tx.svg

Open tx.svg in a browser, or load tx.txt into speedscope. In our run 191 of 218 samples were in your write
function (ours is uart_write ).
Questions.
     1. Why use COM2 instead of printing the profile on the console?

     2.   dd reports about 1.3 MB/s. A real 115200-baud line carries about 11.5 KB/s. Why the difference?

     3. Where does the time in your write function go?
````
