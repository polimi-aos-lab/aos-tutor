# If the (READ_ONCE(request_status)) macro is not used in the (while) loop condition, what is a common

Deck: 20250609a (`20250609a.pdf`), pages 1-4.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20250609a

![page 1](pages/p001.jpg)

````text
                                Advanced Operating Systems - Part A, June 9, 2025

                                        Exercises and solutions
Exercise 1 — General purpose operating systems and the Linux kernel (Points 15)

Question 1.1 (Points 5)
Select the correct answer in the following quiz on general knowledge of operating systems. 0 correct answers
will get you a D, up to two 2 correct answers will get you C, up to 4 you’ll get a B, above that you’ll get an A.

Solution
  1. Which of the following is true about zombie processes in Linux?

           •  They have completed execution but remain in the process table

  2. What happens when a process in Linux calls (fork) and then (exec)?

           •  The child process replaces its memory space with a new program, and the parent continues running

  3. A device driver in the Linux kernel uses a standard spinlock to protect a shared data structure. This spin-
     lock is acquired both in the process context (e.g., during a system call handling) and within an interrupt
     handler routine. What is a likely critical problem if the spinlock is acquired in the process context WITH-
     OUT disabling local interrupts, and an interrupt occurs that then attempts to acquire this same spinlock?

           •  The system may deadlock, as the interrupt handler will spin waiting for the lock held by the inter-
             rupted process, which cannot release it.

  4. An updater thread in the Linux kernel needs to modify an RCU-protected data structure. It first creates a new
     version of the data (or relevant part), copies necessary information from the old version, makes its mod-
     ifications to the new version, and then atomically updates the shared pointer to refer to this new version.
     What critical step must the updater typically perform /after/ this atomic pointer update, but /before/ it can
     safely deallocate the memory of the old version of the data structure?

           •  Wait for a grace period to elapse, ensuring all readers that might have seen the old data have finished
             their access.

  5. A virtual machine running on a KVM-based hypervisor is configured to use a VirtIO network device. The
     guest operating system has the corresponding VirtIO frontend driver installed. The guest application initi-
     ates a network send operation. How does the use of VirtIO likely impact the interaction between the guest
     OS driver and the hypervisor for this network send operation, compared to using a fully emulated traditional
     network interface card (NIC)?

           •  The VirtIO guest driver and the hypervisor’s backend driver communicate efficiently using shared
             memory regions (virtqueues) to transfer data and notifications, minimizing the number of VM-exits
             needed for I/O operations1.

  6. In a Linux kernel module, a global integer (request_status) is set to 0 initially. An interrupt service routine
     (ISR) can asynchronously change (request_status) to 1. A kernel thread polls this variable in a loop such
     as the following one:

  1

  2   // Global: int request_status = 0;
  3   // ISR can set request_status = 1;
  4

  5   // Kernel thread polling loop:
  6

  7   while (request_status == 0) {
  8      // Perform some other non-blocking work
  9   }
 10   // Continue after request_status becomes 1`
````

## p. 2: If the (READ_ONCE(request_status)) macro is not used in the (while) loop condition, what is a common

![page 2](pages/p002.jpg)

````text
          If the (READ_ONCE(request_status)) macro is not used in the (while) loop condition, what is a common
          adverse behavior that might occur due to compiler optimizations?

                •  The compiler might read (request_status) into a register before the loop starts and never re-read it
                  from memory within the loop, leading to an infinite loop even if the ISR changes (request_status) in
                  memory.

     Question 1.2 (Points 5)
     The following code is inspired by an excerpt from the Linux kernel which belongs to the io_uring subsystem:

1    enum {
2        IO_WORKER_F_UP      = 1,           /* up and active */
3        IO_WORKER_F_RUNNING = 2,           /* account as running */
4        IO_WORKER_F_FREE    = 4,           /* worker on free list */
5        IO_WORKER_F_BOUND   = 8,           /* is doing bounded work */
6    };
7

8    static void f(struct io_worker *worker) {
9        ...
10       worker->flags |= IO_WORKER_F_FREE;
11       ...
12       if(worker->flags & IO_WORKER_F_FREE) {
13         // perform some op.
14       }
15       ...
16   }
17

18   static int g(struct io_worker *worker) {
19       ...
20       worker->flags |= IO_WORKER_F_UP;
21       ...
22   }
23

       We know that f and g can be invoked concurrently by multiple threads on the same worker and we see that
     they work on different bits of the flags field; what is your opinion on correctness of the above program?

     Solution
     The program contains a race condition but can be fixed without using locks i.e. with atomic operations. The
     problem is that assignments such as

1    worker->flags |= IO_WORKER_F_UP;

       are not atomic as they are equivalent to

1    worker->flags = worker->flags | IO_WORKER_F_UP;

       Assume the following sequence with initial worker->flags is 0:

                         ┌──────────┐                                       ┌──────────┐
                         │ Thread 1 │                                       │ Thread 2 │
                         └──────────┘                                       └──────────┘
                                                               r2 <- worker->flags | IO_WORKER_F_UP;
                                                               [r2 is 1 here]
                                                                                           preempt
     ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
       r1 <- worker->flags | IO_WORKER_F_FREE;
       r1 -> worker->flags
       [worker->flags is 4 here]
````

## p. 3: ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─

![page 3](pages/p003.jpg)

````text
     ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
                                                     r2 -> worker->flags
                                                     [worker->flags is 1 here]
     ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
       if(worker->flags | IO_WORKER_F_FREE)
       [worker->flags is 1 here]
       The 'then' branch is not executed

       Here the IO_WORKER_F_FREE flag value is lost and the if is never executed as it should have. Atomics such as
     set_bit can be used to enforce synchronization. I.e.:

1    #define IO_WORKER_F_UP_B 0
2    ...
3    #define IO_WORKER_F_FREE_B 2
4

5    static void f(struct io_worker *worker) {
6        ...
7        set_bit(IO_WORKER_F_FREE_B,&worker->flags);
8        ...
9        if(test_bit(IO_WORKER_F_FREE_B, &worker->flags) {
10         // perform some op.
11       }
12       ...
13   }

     Question 1.3 (Points 3)
     Discuss the cache “ping pong” problem and its solutions.

     Solution
     See course notes.

     Question 1.4 (Points 2)
     What is the Corbato’s clock? Where and how is it implemented in the Linux kernel?

     Solution
     See course notes.

     Exercise 2 — Embedded and RTOS programming (Points 7)

     Question 2.1 (Points 7)
     The embedded system you are developing software for includes one microcontroller running the Miosix OS and
     one separate network transceiver chip.
       The transceiver is wired to the microcontroller so that whenever a packet is received, it pulses a GPIO pin on
     the microcontroller. The microcontroller used in this exam is simplified, it has a pin change interrupt peripheral
     as shown below

1    struct PinChangeInterrupt
2    {
3        volatile unsigned char ENABLE;
4    };
5

6    #define PIN_CHANGE ((struct PinChangeInterrupt*)0x80001000)

       where you just have to write 1 to the enable register, and register the interrupt whose id is PIN_CHANGE_IRQn.
     After you do so, every time a packet is received, the interrupt will be fired.
       You are required to write a class TransceiverDriver that does the following:
````

## p. 4: • The constructor shall initialize the peripheral so as to receive interrupts whenever packets are received.

![page 4](pages/p004.jpg)

````text
        • The constructor shall initialize the peripheral so as to receive interrupts whenever packets are received.

        • A void run() member function shall enter an infinite loop waiting to be awakened by the interrupt service
          routine. Every time it is awakened by the interrupt, it shall call the function void processPacket() that you
          can assume is already present in the codebase.

        • A class member function interrupt service routine isr() should wake the main code blocked in the run()
          member function whenever an interrupt occurs.

       The function processPacket() must not be called from interrupt context, it must only be called from the con-
     text of the run() member function. Moreover, it should be called with interrupts enabled (i.e: not in the scope of
     a FastInterruptDisableLock)
       For simplicity you can omit the class destructor and assume that the time to process packets is faster than
     the minimum time between two consecutive interrupts.

     Solution
1    class TransceiverDriver
2    {
3    public:
4        TransceiverDriver()
5        {
6            PIN_CHANGE->ENABLE = 1;
7            {
8                FastInterruptDisableLock dLock;
9                IRQregisterIrq(PIN_CHANGE_IRQn, &TransceiverDriver::isr, this);
10           }
11       }
12

13       void isr()
14       {
15           if(waiting) {
16               waiting->IRQwakeup();
17               waiting = nullptr;
18           }
19       }
20

21       void run()
22       {
23           for(;;)
24           {
25               {
26                      FastInterruptDisableLock dLock;
27                      waiting = Thread::IRQgetCurrentThread();
28                      while(waiting) Thread::IRQenableIrqAndWait(dLock);
29                  }
30                  processPacket();
31              }
32       }
33

34   private:
35       Thread *waiting = nullptr;
36   }
````
