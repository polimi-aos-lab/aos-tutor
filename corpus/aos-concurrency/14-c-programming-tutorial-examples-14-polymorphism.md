# C++ programming tutorial examples/14-polymorphism

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `C++ programming tutorial examples/14-polymorphism`.

## C++ programming tutorial examples/14-polymorphism/main.cpp

````cpp
#include <iostream>
#include "point.h"

using namespace std;

void fun(const Point& p) { 
    p.print();
}

int main() {
    Point2D p1(10,20);
    Point3D p2(10,20,30);
    fun(p1);
    fun(p2);
}
````

## C++ programming tutorial examples/14-polymorphism/point.cpp

````cpp
#include <stdio.h>
#include "point.h"

void Point2D::print() const
{
    printf("x=%d y=%d\n", x, y);
}

void Point3D::print() const
{
    printf("x=%d y=%d z=%d\n", x, y, z);
}
````

## C++ programming tutorial examples/14-polymorphism/point.h

````cpp
#pragma once

class Point {
public:
    virtual void print() const = 0; //Pure virtual
};

class Point2D : public Point {
public:
    Point2D(): x(0), y(0) {}
    Point2D(int x, int y): x(x), y(y) {}
    void setX(int x) { this->x = x; }
    void setY(int y) { this->y = y; }
    int getX() const { return x; }
    int getY() const { return y; }
    virtual void print() const;
protected:
    int x; int y;
};

class Point3D : public Point2D {
public:
    Point3D(): z(0) {}
    Point3D(int x, int y, int z)
	    : Point2D(x,y), z(z) {}
    void setZ(int z) { this->z = z; }
    int getZ() const { return z; }
    virtual void print() const;
private:
    int z;
};
````
