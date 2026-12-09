# C++ programming tutorial examples/05-string

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `C++ programming tutorial examples/05-string`.

## C++ programming tutorial examples/05-string/main.cpp

````cpp
#include <iostream>
#include <string>
#include <cstdio>

int main()
{
    std::string s = "Hello";
    s += " world";
    s.at(6) = 'W';
    std::cout << s.length() << "\n";
    std::cout << s << "\n";
    printf("%s\n", s.c_str());
    return 0;
}
````
