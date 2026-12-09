# Process Address Space

Deck: Memory virtualisation (`slides.vm.pdf`), pages 5-16. Part: Linux Memory Mechanics.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 5: Process Address Space

![page 5](pages/p005.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE

                                                     Process Address Space
````

## p. 6: Motivation

![page 6](pages/p006.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > PROCESS ADDRESS SPACE

Motivation
• In theory, a page table is all the kernel needs to implement virtual memory.
• However, page tables represent only pages that are present in memory, not all the pages of a process.
• How do I
  ‣ understand if a VPN is valid but not mapped?
  ‣ how do I get the corresponding data (disk, other existing pages in memory)?
• For this, Linux uses Virtual memory areas / VMA i.e., virtual address ranges.
````

## p. 7: Virtual memory areas

![page 7](pages/p007.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > PROCESS ADDRESS SPACE

Virtual memory areas
````

## p. 8: Example process maps

![page 8](pages/p008.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > PROCESS ADDRESS SPACE

Example process maps
   root@974a95e58ea0:/scripts# cat /proc/1/maps
      start       end        prm   offset   dev    inode                                          backing store
   55a490c41000-55a490c6e000 r--p 00000000 fe:01 1465671                                          /usr/bin/bash
   55a490d63000-55a490d6d000 rw-p 00000000 00:00 0
   55a4917b9000-55a49181c000 rw-p 00000000 00:00 0                                                [heap]
   ...
   7fd3b1364000-7fd3b14d1000 r-xp 00026000 fe:01 1606905                                          /usr/.../libc-2.32.so
   7fff2fd79000-7fff2fd9a000 rw-p 00000000 00:00 0                                                [stack]
   ...
````

## p. 9: smem

![page 9](pages/p009.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > PROCESS ADDRESS SPACE > EXAMPLE PROCESS MAPS

smem
   primary% sudo smem -k --kernel -a -s pss -r | more
     PID User     Command                         Swap                                        USS            PSS     RSS
     673 root     /usr/lib/snapd/snapd                0                                     29.8M          29.8M   31.2M
     419 root     /sbin/multipathd -d -s              0                                     21.6M          22.2M   25.8M
    1323 ubuntu   /usr/libexec/goa-daemon             0                                     18.3M          21.7M   36.5M
    1029 ubuntu   /usr/libexec/tracker-miner-         0                                     14.3M          17.1M   30.4M
    ...

   primary% sudo smem -k --kernel ./vmlinux -a -R 4004832k -w -t
   Area                     Used   Cache Noncache
   firmware/hardware           0       0        0
   kernel image            44.5M       0    44.5M
   kernel dynamic memory    3.1G    2.9G   157.8M
   userspace memory       300.9M 125.4M    175.5M
   free memory            469.6M 469.6M         0
   -----------------------------------------------
                            3.9G    3.5G   377.8M
````

## p. 10: Page fault

![page 10](pages/p010.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > PROCESS ADDRESS SPACE > DEMAND PAGING

Page fault
• A page fault is produced by a mismatch of a load/store address and the access rights of the page table entries
  which in principle correspond to VMAs access rights.
• However, translation of VMA access rights to PTE’s ones is not trivial, particularly due to demand paging and
  copy-on-write mechanisms.
• Demand paging defers page frame allocation, reducing memory usage by allocating frames only upon access,
  addressing pages only as needed. Here, page faults trigger memory allocation for valid but non-resident pages,
  with specific initialization based on page type and access history.
• Copy-on-write optimizes memory usage by sharing page frames between processes until write attempts occur,
  prompting duplication and writable marking upon fault.
````

## p. 11: find_vma

![page 11](pages/p011.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > PROCESS ADDRESS SPACE > DEMAND PAGING > PAGE FAULT

find_vma

                                                                       Figure 1: Description
````

## p. 12: find_vma

![page 12](pages/p012.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > PROCESS ADDRESS SPACE > DEMAND PAGING > PAGE FAULT

find_vma

                                                                       Figure 2: Description

Since Linux 6.1, VMAs live in a maple tree (an RCU-safe B-tree for ranges); find_vma keeps the same semantics.
````

## p. 13: handle_mm_fault

![page 13](pages/p013.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > PROCESS ADDRESS SPACE > DEMAND PAGING > PAGE FAULT

handle_mm_fault

                                                                       Figure 3: Description
````

## p. 14: handle_pte_fault

![page 14](pages/p014.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > PROCESS ADDRESS SPACE > DEMAND PAGING > PAGE FAULT

handle_pte_fault

                                                                       Figure 4: Description
````

## p. 15: Example

![page 15](pages/p015.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > PROCESS ADDRESS SPACE > DEMAND PAGING

Example

                                                                  Figure 5: Demand paging example
````

## p. 16: Explicit mapping

![page 16](pages/p016.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > PROCESS ADDRESS SPACE

Explicit mapping
VMAs with a backing store can also be created explicitly mmap() with the backing store file descriptor:

   int fd;
   struct stat st;
   char *addr;

   // Open the file for reading
   fd = open("test.txt", O_RDONLY);

   // Get the size of the file
   fstat(fd, &st)

   // Map the file into memory, from here on, accessing
   // *addr will access file's content
   addr = mmap(NULL, st.st_size, PROT_READ, MAP_PRIVATE, fd, 0);
   ...

In this way, we are given direct access to the kernel internal page cache!
````
