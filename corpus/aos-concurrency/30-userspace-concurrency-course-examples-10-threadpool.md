# Userspace concurrency course examples/10-threadpool

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `Userspace concurrency course examples/10-threadpool`.

## Userspace concurrency course examples/10-threadpool/main.cpp

````cpp
#include <iostream>
#include <chrono>
#include "../common/thread_pool.h"

using namespace std;

void printAdd(int a, int b)
{
    this_thread::sleep_for(5s);
    cout << a << '+' << b << '=' << a + b << "\n";
}

int main()
{
    ThreadPool reac;
    int a,b;
    while(cin >> a >> b) reac.pushTask([=](){ printAdd(a,b); });
}
````
