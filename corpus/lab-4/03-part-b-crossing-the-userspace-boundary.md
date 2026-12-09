# Part B — Crossing the userspace boundary

Deck: Lab 4 — Kernel allocation and userspace (`lab-4.pdf`), pages 11-17.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 11: Part B — Crossing the userspace boundary

![page 11](pages/p011.jpg)

````text
               Part B — Crossing the userspace boundary

LAB 4 — KERNEL ALLOCATION AND USERSPACE   POLITECNICO DI MILANO   11
ACCESS
````

## p. 12: B1 · Task: a procfs endpoint

![page 12](pages/p012.jpg)

````text
B1 · Task: a procfs endpoint
Extend the same module ( <linux/proc_fs.h> , <linux/uaccess.h> ). procfs is only a door: the shortest way to
make a read(2) or write(2) reach your code.
• At the end of init, create the file with proc_create("lab4", 0600, NULL, &ops) (root only, no parent directory).
  Return -ENOMEM if it fails.
• In exit, remove it with proc_remove .
• Connect the system calls to two callbacks:

   static const struct proc_ops ops = {
       .proc_read = send,     /* read(2): the kernel sends to the process     */
       .proc_write = receive, /* write(2): the kernel receives from the process */
   };

Both callbacks get a __user pointer: an address in the calling process. Never dereference it. Use
 copy_from_user / copy_to_user , which return the number of bytes not copied.

LAB 4 — KERNEL ALLOCATION AND USERSPACE           POLITECNICO DI MILANO                                          12
ACCESS
````

## p. 13: B1 · Specification of receive and send

![page 13](pages/p013.jpg)

````text
B1 · Specification of receive and send
   ssize_t receive(struct file *file, const char __user *user,
                   size_t count, loff_t *offset);
   ssize_t send(struct file *file, char __user *user,
                size_t count, loff_t *offset);

 receive (write):

• more than 16 bytes: return -E2BIG ; zero bytes: return 0;
• copy into a 16-byte buffer on the stack and log from_user requested=<count> uncopied=<n> ;
• if any byte was not copied, return -EFAULT ; otherwise log received=<text> and return count . The text has
  no final \0 : print it with %.*s .
 send (read). The file content is the fixed string kernel!\n :

• if *offset is at or past its end, return 0 (end of file);
• copy at most the bytes left after *offset and log to_user requested=<n> uncopied=<m> ;
• on a partial copy return -EFAULT and leave *offset unchanged; otherwise advance *offset and return the
  number of bytes copied.

LAB 4 — KERNEL ALLOCATION AND USERSPACE               POLITECNICO DI MILANO                                    13
ACCESS
````

## p. 14: B1 · Checkpoint

![page 14](pages/p014.jpg)

````text
B1 · Checkpoint
   # Guest
   insmod /modules/lab-4-work.ko
   printf ciao > /proc/lab4
   cat /proc/lab4
   dmesg | grep -E 'from_user|to_user|received='

Expected: cat prints kernel! , and the log shows

   from_user requested=4 uncopied=0
   received=ciao
   to_user requested=8 uncopied=0

Questions.
     1. Why does cat stop after one line? What would happen if send ignored *offset ?

     2. Why must the length check in receive come before the copy?
Exit QEMU before B2: the next step rebuilds the initramfs.

LAB 4 — KERNEL ALLOCATION AND USERSPACE            POLITECNICO DI MILANO                14
ACCESS
````

## p. 15: B2 · Task: a copy that runs into an inaccessible page

![page 15](pages/p015.jpg)

````text
B2 · Task: a copy that runs into an inaccessible page
Write modules/lab-4-work/user-demo.c , a userspace program that:
     1. maps two anonymous read-write pages with mmap ;

     2. makes the second page inaccessible with mprotect(..., PROT_NONE) ;

     3. writes ABCD in the last 4 bytes of the first page;

     4. opens /proc/lab4 and, with p pointing 4 bytes before the page boundary, calls write(fd, p, 8) and
        then read(fd, p, 8) ;

     5. prints write=<result> errno=<errno>; read=<result> errno=<errno> ;

     6. exits 0 only if both calls returned −1 with errno == EFAULT .

             first page (read-write) | second page (PROT_NONE)
        . . . . . . . . . . . A B C D|. . . . . . . . . . .
                              ^ p    ^ page boundary
                              <-4 ok><-- 4 not accessible -->

LAB 4 — KERNEL ALLOCATION AND USERSPACE              POLITECNICO DI MILANO                                  15
ACCESS
````

## p. 16: B2 · Build and run

![page 16](pages/p016.jpg)

````text
B2 · Build and run
The program runs in the guest, so it is compiled statically into the initramfs:

   # Host, after make dev-build
   docker exec lkp-dev-amd64 gcc -static -O2 -Wall -Wextra -Werror \
     /repo/modules/lab-4-work/user-demo.c \
     -o /staging/initramfs/fs/lab4-user-demo
   docker exec -e __BUILD_ARCH=amd64 lkp-dev-amd64 /sources/mini-bootstrap.sh
   T=amd64 E=full make dev-run

Browser frontend: run the same gcc command with sudo in the code-server terminal, then
 sudo env __BUILD_ARCH=amd64 /sources/mini-bootstrap.sh , then the QEMU task.

   # Guest
   insmod /modules/lab-4-work.ko
   /lab4-user-demo; echo status=$?
   dmesg | grep -E 'from_user|to_user'
   rmmod module

LAB 4 — KERNEL ALLOCATION AND USERSPACE              POLITECNICO DI MILANO               16
ACCESS
````

## p. 17: B2 · Checkpoint

![page 17](pages/p017.jpg)

````text
B2 · Checkpoint
Expected:

   from_user requested=8 uncopied=4
   to_user requested=8 uncopied=4
   write=-1 errno=14; read=-1 errno=14
   status=0

 errno=14 is EFAULT on Linux.

Questions.
     1. Why exactly 4 uncopied bytes? What would you expect with p two bytes before the boundary?

     2. The kernel took a page fault inside copy_from_user . Why did it not oops, as the null-pointer module did in
        Lab 1?

     3. After the failed read , can the first 4 bytes at p have changed?

LAB 4 — KERNEL ALLOCATION AND USERSPACE             POLITECNICO DI MILANO                                             17
ACCESS
````
