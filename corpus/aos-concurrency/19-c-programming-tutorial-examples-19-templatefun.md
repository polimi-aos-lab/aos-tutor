# C++ programming tutorial examples/19-templatefun

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `C++ programming tutorial examples/19-templatefun`.

## C++ programming tutorial examples/19-templatefun/main.cpp

````cpp

template<typename T>
T max(T a, T b) {
    if(a >= b) return a;
    else return b;
}

int main() {
    int i1, i2;
    //Let compiler deduce template type
    int i3 = max(i1, i2);
    //Explicitly specify template type
    int i4 = max<int>(i1, i2);
 
    float f1, f2;
    float f3 = max(f1, f2);
}
````
