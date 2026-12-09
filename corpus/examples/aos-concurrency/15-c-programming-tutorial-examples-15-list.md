# C++ programming tutorial examples/15-list

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `C++ programming tutorial examples/15-list`.

## C++ programming tutorial examples/15-list/main.cpp

````cpp
#include <list>
#include "point.h"

using namespace std;

int main()
{
    list<Point2D> pts;
    //Insertion
    pts.push_front(Point2D(1,2));
    pts.push_back(Point2D(3,4));
    //Iteration
	for(auto& p : pts) p.print();
    //Front/back access
    auto p1 = pts.front();
    auto p2 = pts.back();
    //Front/back removal
    pts.pop_front();
	pts.pop_back();
}
````

## C++ programming tutorial examples/15-list/point.cpp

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

## C++ programming tutorial examples/15-list/point.h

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
