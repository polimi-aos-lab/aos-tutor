# C++ programming tutorial examples/13-inheritance

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `C++ programming tutorial examples/13-inheritance`.

## C++ programming tutorial examples/13-inheritance/main.cpp

````cpp
#include <iostream>
#include "point.h"

using namespace std;

int main()
{
    Point3D point(10,15,7);
    //point.print(); //Need polymorphism to be able to print z too
    cout << "x=" << point.getX()
         << " y=" << point.getY()
         << " z=" << point.getZ() << "\n";
}
````

## C++ programming tutorial examples/13-inheritance/point.cpp

````cpp
#include <stdio.h>
#include "point.h"

void Point::print() const
{
    printf("x=%d y=%d\n", this->x, this->y);
}
````

## C++ programming tutorial examples/13-inheritance/point.h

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
    void print() const;

private:
    int x; int y;
};

class Point3D : public Point {
public:
    //Base default constructor called
    //implicitly so x=0 y=0
    Point3D(): z(0) {}

    //Explicitly call base constructor
    Point3D(int x, int y, int z): Point(x,y), z(z) {}

    void setZ(int z) { this->z = z; }
    int getZ() const { return z; }

private:
    int z;
};
````
