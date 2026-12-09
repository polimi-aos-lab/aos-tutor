# Serial Peripheral Interface

Deck: Embedded and real-time operating systems (`3_embedded_and_rt_os_v3.pdf`), pages 41-50.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 41: Serial Peripheral Interface

![page 41](pages/p041.jpg)

````text
Serial Peripheral Interface
•
    Serial protocol → data is sent one bit at a time

Simplifications and design choices
•
    We don’t handle CS
•
    We’ll write a transmit-only driver, and ignore the received data
    ➔
        Thus we’ll only focus on the SCK and MOSI signals
•
    We’ll set the clock to ~1MHz

Roadmap
•
    First, we’ll need to get familiar with the SPI peripheral registers
•
    Then we’ll write 3 drivers for the same peripheral: using
    polling, interrupt, DMA
````

## p. 42: SPI datasheet

![page 42](pages/p042.jpg)

````text
SPI datasheet
                                Register: CR1

CR1: Configuration register #1 most important bits
•
    MSTR: set to 1 to configure peripheral for master mode
•
    BR: 3 bit binary field to specify clock speed
    ➔
        SPI input clock is 42MHz, BR field can only divide the input clock
           BR=0    Divide by 2 (21MHz)     BR=3    Divide by 16 (2.625MHz)
           BR=1    Divide by 4 (10.5MHz)   BR=4    Divide by 32 (1.3125MHz)
           BR=2    Divide by 8 (5.25MHz)   BR=5    ...
•
    SPE: set to 1 to enable peripheral
•
    SSM and SSI: set to 1 to enable CS management in software
````

## p. 43: SPI datasheet

![page 43](pages/p043.jpg)

````text
SPI datasheet
                               Register: CR2

CR2: Configuration register #2 most important bits
•
    RXNEIE: enable interrupt when transfer complete
    ➔
        To be precise, when the received data buffer is not empty
•
    TXDAMAEN: enable DMA mode for transmission
````

## p. 44: SPI datasheet

![page 44](pages/p044.jpg)

````text
SPI datasheet
                              Register: SR

SR: Status register most important bits
•
    RXNE: receive buffer not empty (event flag, can cause IRQ/DMA)
•
    TXE: transmit buffer not empty (event flag, can cause IRQ/DMA)
•
    BSY: peripheral busy transmitting
DR: Data register (bit-level breakdown not shown as trivial)
•
    Writing to this register causes the start of a transmission of the
    written data. Cannot write new data until previous transmission
    completed
•
    Reading this register returns the last received data and clears
    the RXNE flag
````

## p. 45: Polling driver

![page 45](pages/p045.jpg)

````text
 Polling driver
                                SpiDriver.h
                                #pragma once
  Our driver is a C++ class
                                #include <mutex>

  Constructor initializes hw    class SPI3Driver
                                {
                                public:
  Send method allows to             SPI3Driver();
  send a sequence of bytes          void send(const char *data, int size);

  Class is noncopyable              SPI3Driver(const SPI3Driver&) = delete;
                                    SPI3Driver& operator=(const SPI3Driver&) = delete;

We use a mutex to send data
                                private:
                                    std::mutex m;
in an orderly way if multiple   };
kernel threads or userspace
processes call send
concurrently
````

## p. 46: Polling driver

![page 46](pages/p046.jpg)

````text
    Polling driver
This part does the following:    SpiDriver.cpp (1/2)
                                 SPI3Driver::SPI3Driver() {
•
    Connect peripheral signals       using sck = Gpio<PB,3>;
    SCK, MISO, MOSI with             using miso = Gpio<PB,4>;
                                     using mosi = Gpio<PB,5>;
    external world
                                     GlobalIrqLock dLock;
•
    Enable clock to the              sck::mode(Mode::ALTERNATE);
    peripheral                       sck::alternateFunction(6);
                                     miso::mode(Mode::ALTERNATE);
To fully understand it need to
                                     miso::alternateFunction(6);
                                     mosi::mode(Mode::ALTERNATE);
read datasheet more in               mosi::alternateFunction(6);
depth...                             RCC->APB1ENR |= RCC_APB1ENR_SPI3EN;
                                     RCC_SYNC();

                                     SPI3->CR1 = SPI_CR1_SSM   //Handle CS in software
    Configure actual SPI                       | SPI_CR1_SSI   //Handle CS in software
                                               | SPI_CR1_SPE   //Enable peripheral
    peripheral.                                | 4<<3          //42MHz / 32 = 1.3125MHz
    NOTE: IRQ and DMA not        }
                                               | SPI_CR1_MSTR; //Master mode

    enabled
````

## p. 47: Polling driver

![page 47](pages/p047.jpg)

````text
Polling driver
Since we need to send an      SpiDriver.cpp (2/2)
entire array of bytes we need void SPI3Driver::send(const char *data, int size) {
a loop.                           unique_lock<mutex> l(m);
                                      for(int i = 0; i < size; i++) {
Every byte to send is written             SPI3->DR = data[i];
                                          while((SPI3->SR & SPI_SR_RXNE)==0) ; //Polling
to the data register, causing             volatile int ignored = SPI3->DR;
the peripheral to start the           }
                                }
transmission.
After sending a byte we have HW-specific detail: we chose to poll the
to wait until it is sent before   RXNE instead of TXE flag so we are notified
we can send the next one.         when the byte send has completed (TXE
                                  goes high at the start of a transmission).
The polling loop just keeps
reading the hardware status       However, we need to read the received byte
flag RXNE until becomes 1.        even if we don’t care as this action clears
                                  RXNE.
Note that the body of the
polling loop is empty as it’s     How long do we stay in the polling loop?
the hardware that will            CPU speed 168MHz, SPI clock 1.3125MHz, so
change the flag.                  168e6/1.3125e6*8 = 1024 CPU cycles per byte
````

## p. 48: Polling driver

![page 48](pages/p048.jpg)

````text
Polling driver

•
    Example data capture with logic analyzer
    ➔
        Sending the string “Hello” we can see the ASCII coded data being
        sent one bit at a time
````

## p. 49: Interrupt driver SpiDriver.h

![page 49](pages/p049.jpg)

````text
Interrupt driver SpiDriver.h
                            #pragma once
Need some #include
                            #include <mutex>
                            #include <miosix.h>

                            class SPI3Driver {
                            public:
                                SPI3Driver();

                                 void send(const char *data, int size);
This part as before
                                 SPI3Driver(const SPI3Driver&) = delete;
                                 SPI3Driver& operator=(const SPI3Driver&) = delete;

Class destructor added to        ~SPI3Driver() {
                                     GlobalIrqLock dLock;
unregister interrupt                 IRQunregisterIrq(dLock, SPI3_IRQn,
                                         &SPI3Driver::interruptHandler, this);
                                 }

Interrupt handler method    private:
                                void interruptHandler();

                                 std::mutex m;
                                 miosix::Thread *waiting = nullptr;
Need some data fields            const char *data;
                                 int size;
                                 int index;
                            };
````

## p. 50: Interrupt driver

![page 50](pages/p050.jpg)

````text
Interrupt driver
                               SpiDriver.cpp (1/2)
                               SPI3Driver::SPI3Driver() {
                                   using sck = Gpio<PB,3>;
                                   using miso = Gpio<PB,4>;
                                   using mosi = Gpio<PB,5>;

This part as before                GlobalIrqLock dLock;
                                   sck::mode(Mode::ALTERNATE);
                                   sck::alternateFunction(6);
                                   miso::mode(Mode::ALTERNATE);
                                   miso::alternateFunction(6);
                                   mosi::mode(Mode::ALTERNATE);
                                   mosi::alternateFunction(6);
                                   RCC->APB1ENR |= RCC_APB1ENR_SPI3EN;
                                   RCC_SYNC();
Here we enable interrupt on        SPI3->CR2 = SPI_CR2_RXNEIE; //Enable interrupt
RXNE event in CR2 register         SPI3->CR1 = SPI_CR1_SSM   //Handle CS in software
                                             | SPI_CR1_SSI   //Handle CS in software
We also need to register the                 | SPI_CR1_SPE
                                             | 4<<3
                                                             //Enable peripheral
                                                             //42MHz / 32 = 1.3125MHz
interrupt handler function                   | SPI_CR1_MSTR; //Master mode
                                   IRQregisterIrq(dLock, SPI3_IRQn,
                                         &SPI3Driver::interruptHandler, this);
                               }
````
