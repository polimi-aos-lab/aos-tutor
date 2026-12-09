# Userspace concurrency course examples/02-thread

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `Userspace concurrency course examples/02-thread`.

## Userspace concurrency course examples/02-thread/main.cpp

````cpp
#include <iostream>
#include <thread>

using namespace std;

void fun(const string& s)
{
    for(;;)
    {
        cout << s << "\n";
        this_thread::sleep_for(500ms);
    }
}
int main()
{
    thread t(fun, "world");
    fun("hello");
}
````
