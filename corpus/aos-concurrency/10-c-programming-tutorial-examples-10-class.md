# C++ programming tutorial examples/10-class

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `C++ programming tutorial examples/10-class`.

## C++ programming tutorial examples/10-class/main.cpp

````cpp
#include "point.h"

int main()
{
    Point point(10,15);//Good
    point.print();
}
````

## C++ programming tutorial examples/10-class/point.cpp

````cpp
#include <stdio.h>
#include "point.h"

void Point::print()
{
    printf("x=%d y=%d\n", this->x, this->y);
}
````

## C++ programming tutorial examples/10-class/point.h

````cpp
#pragma once

class Point {
public:
    Point(): x(0), y(0) {}
    Point(int x, int y): x(x), y(y) {}
    void setX(int x) { this->x = x; }
    void setY(int y) { this->y = y; }
    int getX() const { return x; }
    int getY() const { return y; }
    void print();

private:
    int x; int y;
};
````
