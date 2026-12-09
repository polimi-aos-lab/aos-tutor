# C++ programming tutorial examples/12-copy

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `C++ programming tutorial examples/12-copy`.

## C++ programming tutorial examples/12-copy/main.cpp

````cpp
#include "foo.h"

int main()
{
    Foo foo;
    Foo foo2(foo);
    foo=foo2;
} //Destructor called here
````
