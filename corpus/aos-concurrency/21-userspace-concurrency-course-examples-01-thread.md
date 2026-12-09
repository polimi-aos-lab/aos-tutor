# Userspace concurrency course examples/01-thread

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `Userspace concurrency course examples/01-thread`.

## Userspace concurrency course examples/01-thread/main.cpp

````cpp
#include <iostream>
#include <thread>

using namespace std;

void myThread()
{
    for(;;)
    {
        cout<<"world \n";
        this_thread::sleep_for(500ms);
    }
}
int main()
{
    thread t(myThread);
    for(;;)
    {
        cout<<"Hello\n";
        this_thread::sleep_for(500ms);
    }
}
````
