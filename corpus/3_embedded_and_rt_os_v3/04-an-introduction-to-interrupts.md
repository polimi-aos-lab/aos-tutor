# An introduction to interrupts

Deck: Embedded and real-time operating systems (`3_embedded_and_rt_os_v3.pdf`), pages 31-40.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 31: An introduction to interrupts

![page 31](pages/p031.jpg)

````text
An introduction to interrupts
•
    Mechanism to call functions in response to hardware events
•
    When an interrupt occurs, CPU is executing some other
    (userspace or kernelspace) code that we’ll call “normal code”
•
    Interrupts can interrupt the CPU in between any two assembly
    instructions and begin execution of the Interrupt Service Routine
    (ISR) function
•
    When the ISR returns, CPU continues running normal code
    ➔
        Interrupts are always run to completion: an interrupt must NEVER
        block or enter an infinite loop
           Would deadlock the entire kernel
    ➔
        Interrupts should be as fast as possible to minimize time
        interference with normal code
•
    Some architectures allow interrupt nesting
    ➔
        Higher priority interrupts can interrupt lower priority interrupts
````

## p. 32: An introduction to interrupts

![page 32](pages/p032.jpg)

````text
An introduction to interrupts
Interrupts involve 3 hw components
•
    CPU
    ➔
        Provides privileged instructions to
        temporarily disable interrupts
    ➔
        Only serves interrupts if enabled
•
    Interrupt controller
    ➔
        Keeps track of interrupt requests from all
        peripherals
    ➔
        If multiple requests occur simultaneously,
        handles them based on priority
•
    Peripherals
    ➔
        Each peripheral has multiple events that
        can be enabled to generate interrupts
````

## p. 33: An introduction to interrupts

![page 33](pages/p033.jpg)

````text
An introduction to interrupts
                        Not pending             Not pending
                        Not active              Active

                        Pending                 Pending
                        Not active              Active
For each peripheral, the interrupt controller keeps track of its
status through a state machine
•
     If the event occurs while the CPU cannot run the ISR
      ➔
          Reason: CPU interrupts disabled, another (higher priority) ISR is being run
      ➔
          The interrupt for that peripheral becomes pending: ISR will be run later
•
     When the ISR for that peripheral is running
      ➔
          The interrupt is said to be active
      ➔
          Interrupts can be both pending and active if a second event for the same
          peripheral occurs while the ISR of that peripheral is running
````

## p. 34: Concurrency with interrupts

![page 34](pages/p034.jpg)

````text
Concurrency with interrupts
•
    ISRs can can modify variables shared with kernel code
Can cause race conditions, require locking
•
    However, interrupts cannot block → can’t use a mutex
•
    On single core architectures:
    ➔
        Normal code must disable interrupts in critical sections with ISRs
           If an interrupt occurs while interrupts are disabled, it becomes
           pending and the ISR will be run at the end of the critical
           section, ensuring mutual exclusion
    ➔
        The ISR itself requires no locking → can’t be interrupted by normal
        code
•
    On multicore architectures:
    ➔
        Normal code must disable interrupt and lock a spinlock
    ➔
        The ISR must lock a spinlock
````

## p. 35: Concurrency and the kernel

![page 35](pages/p035.jpg)

````text
Concurrency and the kernel
Every kernel provides its own API for
•
    Spawning kernel threads and handling concurrency between
    kernel threads
•
    Registering ISRs and handling concurrency with ISRs
•
    In these slides we’ll see the API of the Miosix kernel
Kernel threads and concurrency in Miosix
    ➔
        Miosix is POSIX-compilant and supports the C and C++ standard
        libraries also in kernelspace
    ➔
        By-product of being an unikernel and allowing application
        development in kernelspace
    ➔
        You can thus use the entire C++ threading API in kernelspace
           std::thread class to create kernel threads
           std::mutex, std::condition_variable, std::atomic for synchronization
````

## p. 36: Concurrency and the kernel

![page 36](pages/p036.jpg)

````text
Concurrency and the kernel
    Mutual exclusion with interrupts in Miosix
int sharedVariable;

void myIsrFunction() {
   FastGlobalLockFromIrq dLock; //Locking from ISR
   sharedVariable = 42;
}

int functionCalledFromNormalCode() {
   GlobalIrqLock dLock; //Locking from normal code
   return sharedVariable;
}
•
     Use RAII classes GlobalIrqLock and FastGlobalLockFromIrq
     ➔
         Similar to unique_lock in standard C++ but safe for interrupts
•
     Always used in the same way but the implementation differs:
     ➔
         On single core architectures they just disable interrupts
     ➔
         On multi-core architectures they disable interrupts and use hardware sleeplocks
````

## p. 37: Concurrency and the kernel

![page 37](pages/p037.jpg)

````text
Concurrency and the kernel
Registering ISRs in Miosix
        void myIsrFunction() { … }

        void somePeripheralInitializationFunction() {
           GlobalIrqLock dLock;
           …
           IRQregisterIrq(dLock, SPI3_IRQn, &myIsrFunction);
        }
•
    Every peripheral interrupt is identified by a unique number
    ➔
        Mnemonic constants provided such as SPI3_IRQn, USART1_IRQn,...
•
    Function IRQregisterIRQ() registers a function to be called
    when events for that peripheral occur
        IRQunregisterIrq(dLock, SPI3_IRQn, &myIsrFunction);
•
    Function IRQunregisterIrq() can be used to unregister an
    interrupt
````

## p. 38: Concurrency and the kernel

![page 38](pages/p038.jpg)

````text
Concurrency and the kernel
    Blocking normal code waiting for an interrupt in Miosix
Thread *waiting = nullptr;

void myIsrFunction() {
   FastGlobalLockFromIrq dLock;
   if(waiting) {
       waiting->IRQwakeup();
       waiting = nullptr;
   }
}

void waitForInterruptFromNormalCode() {
   GlobalIrqLock dLock;
   waiting = Thread::IRQgetCurrentThread();
   while(waiting) Thread::IRQglobalIrqUnlockAndWait(dLock);
}
•
     Equivalent of condition variable between normal code and ISR
     ➔
         A pointer to the waiting thread is used
````

## p. 39: Outline

![page 39](pages/p039.jpg)

````text
Outline
Introduction
Memory management and boot
•
    Linker script and startup code
•
    Memory management in Miosix
Device drivers
•
    Memory-mapped I/O
•
    Concurrency towards hardware
•
    Writing drivers: Polling, interrupt and DMA
Filesystem
•
    The Miosix virtual filesystem
````

## p. 40: Writing device drivers

![page 40](pages/p040.jpg)

````text
Writing device drivers
An example peripheral: Serial Peripheral Interface (SPI)
•
     Common communication interface between integrated circuits
      ➔
          Microcontrollers to displays, memories, MEMS, etc…
•
     Master-slave protocol → microcontroller usually master
•
     Three wire bus plus one additional wire per connected device
      ➔
          SCK: serial clock
      ➔
          MOSI: Master output/slave input
      ➔
          MISO: Master input/slave optput
      ➔
          CS: Chip select, one per connected device, usually handled in
          software through a General Purpose Input/Output (GPIO) pin
•
     Simultaneous “full duplex” data transfer → at every clock pulse
      ➔
          One bit sent by master to slave and one bit sent by slave to master
````
