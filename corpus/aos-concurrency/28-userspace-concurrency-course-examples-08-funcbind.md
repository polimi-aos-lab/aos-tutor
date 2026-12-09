# Userspace concurrency course examples/08-funcbind

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `Userspace concurrency course examples/08-funcbind`.

## Userspace concurrency course examples/08-funcbind/main.cpp

````cpp
#include <iostream>
#include <functional>

using namespace std;
using namespace std::placeholders;

void printAdd(int a, int b)
{
    cout << a << '+' << b << '=' << a + b << "\n";
}

int main()
{
    function<void ()> func;
    func = bind(&printAdd, 2, 3);
    func();
}
````
