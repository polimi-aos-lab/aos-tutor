# C++ programming tutorial examples/11-destructor

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `C++ programming tutorial examples/11-destructor`.

## C++ programming tutorial examples/11-destructor/foo.h

````cpp
#pragma once

#include <iostream>

class Foo {
public:
    Foo()
    {
        ptr = new int;
        std::cout << "Constructor called\n";
    }
    
    ~Foo()
    {
        delete ptr;
        std::cout << "Destructor called\n";
    }
    
    //Make class noncopyable
    Foo(const Foo&) = delete;
    Foo& operator=(const Foo&) = delete;

private:
    int *ptr;
};
````

## C++ programming tutorial examples/11-destructor/main.cpp

````cpp
#include "foo.h"

int main()
{
    Foo foo;
} //Destructor called here
````
