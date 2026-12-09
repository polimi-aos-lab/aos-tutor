# 1. General purpose operating systems and the Linux kernel

Deck: 20260113a (`20260113a.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 1.1. Selected topics in operating systems (points 5)

![page 1](pages/p001.jpg)

````text
                           Advanced Operating Systems — January 13, 2026 — part A
1. General purpose operating systems and the Linux kernel
1.1. Selected topics in operating systems (points 5)
Select the correct answer in the following quiz on general knowledge of operating systems. 0 correct answers will get you a D, up to two 2
correct answers will get you C, up to 4 you’ll get a B, above that you’ll get an A.
Q1 (Software Design Patterns): In the context of kernel extensibility, why is the 'Bridge' pattern preferred over the 'Facade' pattern for
implementing the Virtual File System (VFS)?
□ a) Because the Facade pattern is only used to hide complexity from the hardware, while the Bridge pattern is used to hide complexity from
  user applications.
□ b) Because a Facade would require a system reboot every time a new file system is mounted, whereas a Bridge does not.
□ c) Because the Facade pattern only works for 32-bit compatibility layers, while the Bridge pattern is required for 64-bit architectures.
□ d) Because the Bridge pattern allows the kernel's abstract file operations and their specific hardware implementations (e.g., SSD vs. HDD)
  to be defined and extended independently.
Answer: d
Q2 (System Virtualization): In software-based virtualization, why are unprivileged 'behavior-sensitive' instructions more difficult to handle
than privileged ones according to the Popek and Goldberg theorem?
□ a) They execute too slowly for the Virtual Machine Monitor (VMM) to intercept them efficiently.
□ b) They require the use of a Type 1 hypervisor, whereas privileged instructions only require a Type 2 hypervisor.
□ c) They do not produce a trap when executed in unprivileged mode, preventing the VMM from intercepting and emulating them to
   maintain fidelity.
□ d) They can only be executed by the host kernel, making them invisible to the guest operating system's shadow page tables.
Answer: c
Q3 (Memory Consistency Models): Modern CPUs use relaxed memory models like Total Store Order (TSO) rather than Sequential Consis­
tency (SC) primarily because:
□ a) TSO ensures that all instructions are executed in the exact order they appear in the source code, reducing the need for fences.
□ b) SC prohibits the use of performance-boosting optimizations like write buffers and speculative execution that TSO allows.
□ c) TSO is a 'strong' model that eliminates the possibility of data races entirely, unlike the 'weak' SC model.
□ d) SC requires a global hardware lock (L) for every single memory access, which is only supported on RISC-V architectures.
Answer: b
Q4 (Kernel Memory Management): Beyond minimizing internal fragmentation, what is the primary architectural advantage of the Slab
allocator’s use of per-CPU caches (kmem_cache_cpu) in a NUMA system?
□ a) It allows CPUs to allocate and free common objects without the performance bottleneck of acquiring global spinlocks.
□ b) It ensures that the Buddy allocator never has to split large blocks into smaller buddies.
□ c) It forces the vmalloc function to return physically contiguous memory pages for DMA access.
□ d) It prevents the Page Frame Reclaim Algorithm (PFRA) from evicting anonymous pages during low-memory states.
Answer: a
Q5 (Task Scheduling): A system has User A with 2 threads and User B with 98 threads. If the kernel uses standard Completely Fair Scheduling
(CFS) without CGroups, why is this considered a failure in 'Fairness'?
□ a) User A's threads will have a higher 'vruntime' and will be ignored by the scheduler entirely.
□ b) The scheduler will spend more time performing context switches for User A than for User B.
□ c) CFS distributes time based on the number of runnable threads, giving User B 98% of the CPU and effectively starving User A's
  application.
□ d) The scheduling latency (bar-tau) will be set to a value too small for User A's threads to complete their work.
Answer: c
Q6 (I/O and Interrupts): Why does the Linux kernel divide interrupt management into 'Top Half ' and 'Bottom Half ' instead of processing
the entire request immediately within the Interrupt Service Routine (ISR)?
□ a) Because the Top Half runs in process context and can sleep, while the Bottom Half runs in interrupt context and cannot.
□ b) To keep the hardware interrupt duration minimal, allowing the CPU to remain responsive to other interrupts while deferring non-
   critical work.
□ c) Because the hardware DMA controller can only communicate with the Bottom Half, while the CPU handles the Top Half.
□ d) To ensure that the major device number is verified in the Top Half before the minor device number is used in the Bottom Half.
Answer: b

1.2. Concurrency (points 5)
A line discipline is a set of kernel methods that decide how raw bytes sent/received by a process to/from a serial/tty device are pre-processed.
It typically sits between the VFS and the low-level serial/tty device driver (e.g., a UART).
````

## p. 2: Some serial devices expect raw data to be packaged in some form. In particular, HDLC (High-Level Data Link Control) devices expect the

![page 2](pages/p002.jpg)

````text
Some serial devices expect raw data to be packaged in some form. In particular, HDLC (High-Level Data Link Control) devices expect the
bit stream to be split up in frames, with headers and payloads. This might be useful in particular scenarios (e.g., telecom gear or industrial
controllers) where sending data must be done reliably.
The Linux kernel supports these serial devices by implementing a special line discipline (n_hdlc), that is triggered when tasks send data,
cancel operations or close the device. The basic unit that is sent/received to/from the device is the n_hdlc_buf, which encodes a frame as
a sequence of bytes.
To send data, a task writing to the tty device triggers the n_hdlc_send_frames() method, which receives a pointer to a general, per-device
n_hdlc structure (shown below), and the tty_struct device to which data must be sent:

struct n_hdlc {
   // tbuf is the current buffer sent over the line
   struct n_hdlc_buf *tbuf;
   // tx_buf_list is a list of buffers to be sent
   struct n_hdlc_buf_list tx_buf_list;
   // tx_free_buf_list is a list of consumed buffers that are not needed anymore
   struct n_hdlc_buf_list tx_free_buf_list;
};

static void n_hdlc_send_frames(struct n_hdlc *n_hdlc, struct tty_struct *tty) {
  register int actual;
  struct n_hdlc_buf *tbuf;
  ...
  tbuf = n_hdlc->tbuf;
  if (!tbuf)
    tbuf = n_hdlc_buf_get(&n_hdlc->tx_buf_list);
  while (tbuf) {
    ...
    actual = tty->ops->write(tty, tbuf->buf, tbuf->count);
    ...
    if (actual == tbuf->count) {
      n_hdlc_buf_put(&n_hdlc->tx_free_buf_list, tbuf);
      n_hdlc->tbuf = NULL;
      tbuf = n_hdlc_buf_get(&n_hdlc->tx_buf_list);
    } else {
      n_hdlc->tbuf = tbuf;
      break;
    }
  }
}

The above snippet works as follows: n_hdlc->tbuf is the current buffer to be sent to the tty device; if there is no such current buffer, it gets
a new one from the pending list (tx_buf_list). After the data has been written to the device, if data has been sent completely (actual ==
tbuf->count), put the buffer into tx_free_buf_list for later deallocation; if not, keep/store it in n_hdlc->tbuf.

A task can also issue a flush_tx_queue, whose important code is the following:
static void flush_tx_queue(struct tty_struct *tty) {
  ...
  if (n_hdlc->tbuf) {
    n_hdlc_buf_put(&n_hdlc->tx_free_buf_list, n_hdlc->tbuf);
    n_hdlc->tbuf = NULL;
  }
  ...
}

Essentially, it puts the current tbuf into the to-be-freed buffer list. Finally, a task can invoke n_hdlc_release, which frees up the memory
from buffer lists:
static void n_hdlc_release(struct n_hdlc *n_hdlc) {
  ...
  for(;;) {
    buf = n_hdlc_buf_get(&n_hdlc->tx_free_buf_list);
    if (buf) {
      kfree(buf);
    } else
      break;
  }
  ...
} /* end of n_hdlc_release() */

Now, assume two kernel tasks that do the following:
// Task 1
while(/* ARBITRARY NUMBER OF TIMES */) {
````

## p. 3: 1.3. Virtualisation (points 3)

![page 3](pages/p003.jpg)

````text
  n_hdlc_send_frames(...);
}
n_hdlc_release(...)

// Task 2
while(/* ARBITRARY NUMBER OF TIMES */) {
  flush_tx_queue(...);
}
...

At a certain time and under certain conditions, Task 1 n_hdlc_release crashes. Hint, note that the write operation can write only a
subsequence of bytes of the original sequence.

Solution.
1. Where do you think it crashes and what is the reason?
   The release function crashes when kfreeing tbuf. It essentially frees a non-null tbuf twice.
2. Under which conditions?
   This happens when send_frames discards a tbuf after failed write has been resolved. Both send_frames and flush_tx_queue can insert
   the same tbuf in the free list.
3. What is the task interleaving that brings to the crash? Complete the following diagram.

  T1:                                                    T2:

  actual = tty->ops->write(); // fails
  if (actual == tbuf->count) {
    n_hdlc->tbuf = tbuf;
                                                             if (n_hdlc->tbuf) {
                                                               n_hdlc_buf_put(..., n_hdlc->tbuf);

  actual = tty->ops->write(); // completes
  if (actual == tbuf->count) {
    n_hdlc_buf_put(..., tbuf);

  /* At this point, tbuf has been inserted twice in the to be freed list */

For the curious, this is a real world CVE (2017-2636, double free) that lasted for 10 years in the kernel. Note that n_hdlc_release does NOT
crash when a null pointer is added to the list because it checks for a buf != NULL in the code (... if(buf) kfree(buf) ...)

1.3. Virtualisation (points 3)
Consider a hypothetical RISC‑V-like ISA variant that adds the following instruction, intended to help software “probe” system capabilities
without taking exceptions:
GSRD rd, csr        ; Guest System Register Direct read

Semantics:
GSRD rd, csr attempts to read CSR number csr and writes the value into rd. If the current privilege mode is not allowed to read that CSR, the
instruction does not trap; instead it writes 0 into rd and continues execution.
Assume a system running a type‑1 hypervisor with a guest OS executing at supervisor level (virtualized). Answer the following questions.

Solution.
1. Can this instruction be virtualised in a pure trap-and-emulate context? In both cases, justify your answer.
   This is an example of behavior sensitive instruction, i.e., it has a behavior or results that depend on the configuration of system resources,
   such as the processor’s mode, relocation registers, or accessible memory.
   As this is not privileged, it turns out that it is not true that all sensitive instructions are a subset of privileged instructions which is the
   main premise of the Popek and Goldberg theorem.
   By consequence, they cannot be virtualised in a pure trap-and-emulate environment that relies on direct execution of non-privileged
   instructions.
2. Can this instruction be virtualised in a software virtualisation context? In both cases, justify your answer.
   The Popek and Goldberg theorem is just a sufficient condition, not a necessary one. This means that it does not rule out other means of
   software virtualisation that are not based on direct execution. For example, one can have an assembly code interpreter which translates
   on the fly the instructions. Being on the same architecture, most of them will be directly executed, except for the virtualisation sensitive
   ones that are translated by the interpreter into “hypervisor” calls. Additionally, the interpreter can improve performance through binary
   translation, achieving performance not far from direct execution.
````
