# C++ programming tutorial examples/04-overload

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `C++ programming tutorial examples/04-overload`.

## C++ programming tutorial examples/04-overload/main.cpp

````cpp
#include <iostream>

using namespace std;

void fun(int i) { cout << i << "I\n"; }

void fun(double d) { cout << d << "D\n"; }

int main()
{
    fun(42);
    fun(42.5);
    return 0;
}
````
