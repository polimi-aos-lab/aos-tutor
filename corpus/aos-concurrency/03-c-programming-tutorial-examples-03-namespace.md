# C++ programming tutorial examples/03-namespace

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `C++ programming tutorial examples/03-namespace`.

## C++ programming tutorial examples/03-namespace/main.cpp

````cpp
#include <iostream>

using namespace std;

void fun() { cout << "fun 1\n"; }

namespace n1 {
void fun() { cout << "fun 2\n"; }
}

int main()
{
    fun();
    n1::fun();
    return 0;
}
````
