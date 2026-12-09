# 06-driver-vfs-userspace

Repository: https://github.com/polimi-aos-lab/aos-miosix.git, directory `06-driver-vfs-userspace`.

## 06-driver-vfs-userspace/main.cpp

````cpp

#include <sys/wait.h>
#include <signal.h>
#include <spawn.h>
#include <miosix.h>
#include <filesystem/file_access.h>
#include <filesystem/devfs/devfs.h>
#include "spi3dma.h"

using namespace std;
using namespace miosix;

class SPIDevice : public Device
{
public:
    SPIDevice() : Device(Device::STREAM), cs(Gpio<PB,7>::getPin())
    {
        cs.mode(Mode::OUTPUT);
        cs.high();
    }

    virtual ssize_t writeBlock(const void *buffer, size_t size, off_t where)
    {
        cs.low();
        spi.send(reinterpret_cast<const char*>(buffer),size);
        cs.high();
        return size;
    }

private:
    SPI3DriverDma spi;
    GpioPin cs;
};

int main()
{
    FilesystemManager::instance().getDevFs()->addDevice("spiaos",intrusive_ref_ptr<Device>(new SPIDevice));
    
    // Kernel-side program to start a userspace process
    pid_t pid;
    const char *arg[] = { "/bin/aos_userspace", nullptr };
    const char *env[] = { nullptr };
    int ec=posix_spawn(&pid,arg[0],NULL,NULL,(char* const*)arg,(char* const*)env);
    if(ec!=0)
    {
        iprintf("spawn returned %d\n",ec);
        return 1;
    }
    pid=wait(&ec);
    iprintf("pid %d exited\n",pid);
    if(WIFEXITED(ec))
    {
        iprintf("Exit code is %d\n",WEXITSTATUS(ec));
    } else if(WIFSIGNALED(ec)) {
        if(WTERMSIG(ec)==SIGSEGV) iprintf("Process segfaulted\n");
        else iprintf("Process terminated due to an error\n");
    }
    return 0;
}
````

## 06-driver-vfs-userspace/spi3dma.cpp

````cpp

#include "spi3dma.h"

using namespace std;
using namespace miosix;

SPI3DriverDma::SPI3DriverDma()
{
    using sck  = Gpio<PB,3>;
    using miso = Gpio<PB,4>;
    using mosi = Gpio<PB,5>;
    {
        GlobalIrqLock dLock;
        sck::mode(Mode::ALTERNATE);  sck::alternateFunction(6);
        miso::mode(Mode::ALTERNATE); miso::alternateFunction(6);
        mosi::mode(Mode::ALTERNATE); mosi::alternateFunction(6);
        RCC->AHB1ENR |= RCC_AHB1ENR_DMA1EN; //Turn on DMA1 (clock gating)
        RCC->APB1ENR |= RCC_APB1ENR_SPI3EN; //Turn on SPI3 (clock gating)
        RCC_SYNC();
        IRQregisterIrq(dLock, DMA1_Stream5_IRQn, &SPI3DriverDma::interruptHandler, this);
    }
    SPI3->CR2 = SPI_CR2_TXDMAEN; //Enable DMA
    SPI3->CR1 = SPI_CR1_SSM      //Handle CS in software
              | SPI_CR1_SSI      //Handle CS in software
              | SPI_CR1_SPE      //Enable peripheral
              | 4<<3             //42MHz / 32 = 1.3125MHz
              | SPI_CR1_MSTR;    //Master mode
}

void SPI3DriverDma::send(const char *data, int size)
{
    if(size <= 0) return;
    unique_lock<mutex> l(m);
    {
        GlobalIrqLock dLock;
        DMA1_Stream5->CR = 0;
        DMA1_Stream5->PAR  = reinterpret_cast<unsigned int>(&SPI3->DR);
        DMA1_Stream5->M0AR = reinterpret_cast<unsigned int>(data);
        DMA1_Stream5->NDTR = size;
        DMA1_Stream5->CR = DMA_SxCR_MINC  //Increment memory pointer
                         | DMA_SxCR_DIR_0 //Memory to peripheral
                         | DMA_SxCR_TCIE  //Interrupt on transfer complete
                         | DMA_SxCR_TEIE  //Interrupt on transfer error
                         | DMA_SxCR_DMEIE //Interrupt on direct mode error
                         | DMA_SxCR_EN;   //Start DMA
        waiting = Thread::getCurrentThread();
        while(waiting) Thread::IRQglobalIrqUnlockAndWait(dLock);
    }
    //Hardware-specific quirk: the DMA end of transfer interrupt in the STM32
    //microcontroller is sent when the last byte is *beginning* to be sent, not
    //when it has *finished* sending. This quirk only occurs when enabling DMA
    //for send-only and would not happen if we were also receiving. To work
    //around this quirk we use polling to wait for the last byte to be sent.
    //When sending large buffers the impact is minimal.
    while(SPI3->SR & SPI_SR_BSY) ;
}

SPI3DriverDma::~SPI3DriverDma()
{
    GlobalIrqLock dLock;
    IRQunregisterIrq(dLock, DMA1_Stream5_IRQn, &SPI3DriverDma::interruptHandler, this);
}

void SPI3DriverDma::interruptHandler()
{
    FastGlobalLockFromIrq dLock;
    DMA1->HIFCR = DMA_HIFCR_CTCIF5
                | DMA_HIFCR_CTEIF5
                | DMA_HIFCR_CDMEIF5;
    if(waiting)
    {
        waiting->IRQwakeup();
        waiting = nullptr;
    }
}
````

## 06-driver-vfs-userspace/spi3dma.h

````cpp

#pragma once

#include <mutex>
#include <miosix.h>

class SPI3DriverDma
{
public:
    SPI3DriverDma();

    void send(const char *data, int size);
    
    ~SPI3DriverDma();

    SPI3DriverDma(const SPI3DriverDma&) = delete;
    SPI3DriverDma& operator= (const SPI3DriverDma&) = delete;

private:
    void interruptHandler();

    std::mutex m;
    miosix::Thread *waiting = nullptr;
};
````
