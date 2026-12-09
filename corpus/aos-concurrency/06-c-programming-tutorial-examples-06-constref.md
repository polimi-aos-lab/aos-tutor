# C++ programming tutorial examples/06-constref

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `C++ programming tutorial examples/06-constref`.

## C++ programming tutorial examples/06-constref/main.cpp

````cpp
#include <iostream>
#include <string>

using namespace std;

void fun(const string& s) {
	cout << s << "\n";
}

int main() {
	fun("Hello world");
    return 0;
}
````
