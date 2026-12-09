# Userspace concurrency course examples/06-synchronizedqueue

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `Userspace concurrency course examples/06-synchronizedqueue`.

## Userspace concurrency course examples/06-synchronizedqueue/main.cpp

````cpp
#include "../common/synchronized_queue.h"
#include <iostream>
#include <thread>

using namespace std;

SynchronizedQueue<int> queue;

void myThread()
{
    for(;;) cout << queue.get() << "\n";
}

int main()
{
    thread t(myThread);
    for(int i=0;;i++)
    {
        queue.put(i);
        this_thread::sleep_for(1s);
    }
}
````
