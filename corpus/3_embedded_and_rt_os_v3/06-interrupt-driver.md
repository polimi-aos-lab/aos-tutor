# Interrupt driver

Deck: Embedded and real-time operating systems (`3_embedded_and_rt_os_v3.pdf`), pages 51-60.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 51: Interrupt driver

![page 51](pages/p051.jpg)

````text
Interrupt driver
Need to store a pointer to       SpiDriver.cpp (2/2)
the buffer at class level to let voidif(size
                                      SPI3Driver::send(const char *data, int size) {
                                             <= 0) return;
the ISR access it                    unique_lock<mutex> l(m);
                                       GlobalIrqLock dLock;
Need to send first byte here           this->data = data;

otherwise the RXNE event
                                       this->size = size;
                                       this->index = 0;
will never occur                       SPI3->DR = data[index++];
                                       waiting = Thread::IRQgetCurrentThread();
Then, caller thread blocks             while(waiting)
                                             Thread::IRQglobalIrqUnlockAndWait(dLock);
waiting for interrupt              }

                                   void SPI3Driver::interruptHandler()
                                   {
Reading DR clears RXNE flag            FastGlobalLockFromIrq dLock;
                                       volatile int ignored = SPI3->DR;
deasserting interrupt                  if(index < size)
                                       {
If there are more bytes, send              SPI3->DR = data[index++];
                                       } else if(waiting) {
the next one, else wakeup                  waiting->IRQwakeup();
the blocked thread                         waiting = nullptr;
                                       }
                                   }
````

## p. 52: Interrupt driver

![page 52](pages/p052.jpg)

````text
Interrupt driver

•
    Example data capture with logic analyzer
•
    Interrupt latency is small but visible
    ➔
        Interrupts don’t make the task faster...
    ➔
        … rather, they free the CPU to do other tasks while the peripheral is
        working
    ➔
        Most of the 4096 CPU cycles it takes to send 4 bytes can be reused
````

## p. 53: DMA driver

![page 53](pages/p053.jpg)

````text
DMA driver
                                 SpiDriver.h
                                 #pragma once

                                 #include <mutex>
                                 #include <miosix.h>

                                 class SPI3Driver
                                 {
                                 public:
This part as before                  SPI3Driver();

                                      void send(const char *data, int size);

                                      SPI3Driver(const SPI3Driver&) = delete;
                                      SPI3Driver& operator=(const SPI3Driver&) = delete;

                                      ~SPI3Driver(){
                                          GlobalIrqLock dLock;
                                          IRQunregisterIrq(dLock, DMA1_Stream5_IRQn,
                                              &SPI3Driver::interruptHandler, this);
Only need the waiting                 }
thread pointer, the buffer       private:
and size will be stored in the       void interruptHandler();

DMA controller                        std::mutex m;
                                      miosix::Thread *waiting = nullptr;
                                 };
````

## p. 54: DMA driver

![page 54](pages/p054.jpg)

````text
DMA driver
Changes compaed to                SpiDriver.cpp (1/3)
previous version:                 SPI3Driver::SPI3Driver() {
                                      using sck = Gpio<PB,3>;
                                      using miso = Gpio<PB,4>;
                                      using mosi = Gpio<PB,5>;

Need to also enable clock to          GlobalIrqLock dLock;
DMA controller                        sck::mode(Mode::ALTERNATE);
                                      sck::alternateFunction(6);
                                      miso::mode(Mode::ALTERNATE);
                                      miso::alternateFunction(6);
                                      mosi::mode(Mode::ALTERNATE);
Enable DMA support in the             mosi::alternateFunction(6);
SPI peripheral                        RCC->AHB1ENR |= RCC_AHB1ENR_DMA1EN;
                                      RCC->APB1ENR |= RCC_APB1ENR_SPI3EN;
                                      RCC_SYNC();

                                      SPI3->CR2 = SPI_CR2_TXDMAEN; //Enable DMA
We don’t register the SPI             SPI3->CR1 = SPI_CR1_SSM   //Handle CS in software
interrupt, but rather a DMA                     | SPI_CR1_SSI
                                                | SPI_CR1_SPE
                                                                //Handle CS in software
                                                                //Enable peripheral
end of transfer interrupt (full                 | 4<<3          //42MHz / 32 = 1.3125MHz
details would require to read                   | SPI_CR1_MSTR; //Master mode
                                      IRQregisterIrq(dLock, DMA1_Stream5_IRQn,
the DMA chapter in the                    &SPI3Driver::interruptHandler, this);
datasheet...)                     }
````

## p. 55: DMA driver

![page 55](pages/p055.jpg)

````text
DMA driver
Starting a DMA transfer           SpiDriver.cpp (2/3)
requires:                         void SPI3Driver::send(const char *data, int size) {
                                      if(size <= 0) return;
      Address where the DMA
•
                                      unique_lock<mutex> l(m);
                                      {
      will write to (SPI3->DR)            GlobalIrqLock dLock;
                                          DMA1_Stream5->CR = 0;
•
      Address where DMA will              DMA1_Stream5->PAR = &SPI3->DR;
                                          DMA1_Stream5->M0AR = data;
      read from (data buffer)             DMA1_Stream5->NDTR = size;
                                          DMA1_Stream5->CR = DMA_SxCR_MINC
•
      Number of transfers                                   | DMA_SxCR_DIR_0
                                                            | DMA_SxCR_TCIE
      (buffer size)                                         | DMA_SxCR_TEIE
                                                            | DMA_SxCR_DMEIE
•
      Configuration bits (full                              | DMA_SxCR_EN;
      details in DMA chapter in           waiting = Thread::getCurrentThread();
                                          while(waiting)
      datasheet…)                             Thread::IRQglobalIrqUnlockAndWait(dLock);
                                      }
•
      After DMA transfer          }

      started, block thread
      waiting for DMA end of
      transfer interrupt
````

## p. 56: DMA driver

![page 56](pages/p056.jpg)

````text
DMA driver
The DMA end of tranfer             SpiDriver.cpp (3/3)
interrupt needs to:                void SPI3DriverDma::interruptHandler()
                                   {
      Clear DMA-related flags to
•
                                       FastGlobalLockFromIrq dLock;
                                       DMA1->HIFCR = DMA_HIFCR_CTCIF5
      deassert interrupt (as                       | DMA_HIFCR_CTEIF5

      described in DMA chapter
                                                   | DMA_HIFCR_CDMEIF5;
                                       if(waiting)
      of datasheet…)                   {
                                           waiting->IRQwakeup();
•
      Wakeup waiting thread            }
                                           waiting = nullptr;

                                   }
````

## p. 57: DMA

![page 57](pages/p057.jpg)

````text
DMA

•
    DMA transfer speed is as fast as polling
    ➔
        No interrupt latency between each byte
•
    DMA keeps the CPU free for the entire transfer
````

## p. 58: Outline

![page 58](pages/p058.jpg)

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

## p. 59: Drivers and the virtual filesystem

![page 59](pages/p059.jpg)

````text
Drivers and the virtual filesystem
•
    The drivers we wrote so far are only accessible in kernelspace
    ➔
        They write directly to MMIO registers, which is a privileged
        operation
•
    To make our driver available to userspace we need to
    ➔
        Instantiate in kernelspace
    ➔
        Provide a way for user code to call into it via syscalls
•
    In unix-based operating systems, this is done through the VFS
    ➔
        Device files are grouped in the /dev filesystem

We’ll briefly discuss the Miosix VFS API
•
    Miosix is written in C++, so the VFS is object-oriented
    ➔
        Creating a new device done by creating a derived class of Device
````

## p. 60: The Miosix virtual filesystem

![page 60](pages/p060.jpg)

````text
The Miosix virtual filesystem
       class Device
       {
       public:
           virtual ssize_t readBlock(void *buffer, size_t size, off_t where);
           virtual ssize_t writeBlock(const void *buffer, size_t size, off_t where);
           virtual int ioctl(int cmd, void *arg);
       };

•
     Three virtual methods to implement
      ➔
          readBlock (for reading), writeBlock (for writing) and ioctl (for
          everything else)
      ➔
          Only override methods that make sense for your driver
Once the device class is made, need to register it to /dev
    FilesystemManager::instance().getDevFs()->
         addDevice("mydevice",intrusive_ref_ptr<Device>(new MyDevice));

•
     The addDevice method of DevFs is used
      ➔
          A device with name “mydevice” it will be available as /dev/mydevice
````
