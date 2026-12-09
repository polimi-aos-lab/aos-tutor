# Userspace concurrency course examples/04-racecondition

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `Userspace concurrency course examples/04-racecondition`.

## Userspace concurrency course examples/04-racecondition/main.cpp

````cpp
//Don't write code like this

#include <iostream>
#include <thread>

using namespace std;

static volatile int sharedVariable=0;

void fun()
{
    for(int i=0;i<1000000;i++) sharedVariable++;
}

int main()
{
    thread t(fun);
    for(int i=0;i<1000000;i++) sharedVariable--;
    t.join();
    cout<<"sharedVariable="<<sharedVariable<<"\n";
}
````
