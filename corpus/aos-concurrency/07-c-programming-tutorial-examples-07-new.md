# C++ programming tutorial examples/07-new

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `C++ programming tutorial examples/07-new`.

## C++ programming tutorial examples/07-new/main.cpp

````cpp
#include <iostream>
#include <string>

using namespace std;

int main()
{
    string onStack("a");
    string *onHeap = new string("b");
    auto *s2 = new string("c");
    cout << onStack << *onHeap << *s2;
    delete onHeap;
    delete s2;
    return 0;
}
````
