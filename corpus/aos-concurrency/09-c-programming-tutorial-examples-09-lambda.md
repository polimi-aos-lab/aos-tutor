# C++ programming tutorial examples/09-lambda

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `C++ programming tutorial examples/09-lambda`.

## C++ programming tutorial examples/09-lambda/main.cpp

````cpp
#include <iostream>

using namespace std;

int main() {
    int i = 0;
    
    //Capture by value (copy)
    auto myLambda1 = [=](int j) {
        cout << i << j << "\n";
    };

    //Call lambda function
    myLambda1(10);
}
````
