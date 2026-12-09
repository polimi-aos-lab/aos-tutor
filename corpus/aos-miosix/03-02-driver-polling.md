# 02-driver-polling

Repository: https://github.com/polimi-aos-lab/aos-miosix.git, directory `02-driver-polling`.

## 02-driver-polling/main.cpp

````cpp

#include <iostream>
#include "miosix.h"
#include "spi3polling.h"

using namespace std;
using namespace miosix;

int main()
{
    SPI3DriverPolling spi;
    using cs = Gpio<PB,7>;
    cs::mode(Mode::OUTPUT); cs::high();
    for(;;)
    {
        cout << "Ready\n";
        string line;
        getline(cin,line);
        cs::low();
        spi.send(line.data(),line.size());
        cs::high();
    }
}
````

## 02-driver-polling/spi3polling.cpp

````cpp

#include "spi3polling.h"
#include <miosix.h>

using namespace std;
using namespace miosix;

SPI3DriverPolling::SPI3DriverPolling()
{
    using sck  = Gpio<PB,3>;
    using miso = Gpio<PB,4>;
    using mosi = Gpio<PB,5>;
    {
        GlobalIrqLock dLock;
        sck::mode(Mode::ALTERNATE);  sck::alternateFunction(6);
        miso::mode(Mode::ALTERNATE); miso::alternateFunction(6);
        mosi::mode(Mode::ALTERNATE); mosi::alternateFunction(6);
        RCC->APB1ENR |= RCC_APB1ENR_SPI3EN; //Turn on SPI3 (clock gating)
        RCC_SYNC();
    }
    SPI3->CR1 = SPI_CR1_SSM      //Handle CS in software
              | SPI_CR1_SSI      //Handle CS in software
              | SPI_CR1_SPE      //Enable peripheral
              | 4<<3             //42MHz / 32 = 1.3125MHz
              | SPI_CR1_MSTR;    //Master mode
}

void SPI3DriverPolling::send(const char *data, int size)
{
    unique_lock<mutex> l(m);
    for(int i = 0; i < size; i++)
    {
        SPI3->DR = data[i];
        while((SPI3->SR & SPI_SR_RXNE)==0) ; //Polling loop
        volatile int ignored = SPI3->DR; //"consume" received byte and ignore it
        (void)ignored;
    }
}
````

## 02-driver-polling/spi3polling.h

````cpp

#pragma once

#include <mutex>

class SPI3DriverPolling
{
public:
    SPI3DriverPolling();

    void send(const char *data, int size);

    SPI3DriverPolling(const SPI3DriverPolling&) = delete;
    SPI3DriverPolling& operator= (const SPI3DriverPolling&) = delete;
    
private:
    std::mutex m;
};
````
