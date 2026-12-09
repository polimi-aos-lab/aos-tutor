# C++ programming tutorial examples/18-smartpointer

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `C++ programming tutorial examples/18-smartpointer`.

## C++ programming tutorial examples/18-smartpointer/main.cpp

````cpp
#include <memory>
#include "point.h"

using namespace std;

int main()
{
    //Construct shared_ptr (two ways)
    //1st is a shared_ptr<Point>
    //2nd is a shared_ptr<Point2D>
    shared_ptr<Point> p(new Point2D(1,2));
    auto p2=make_shared<Point2D>(1,2);
    //Use them like pointers
	p->print();
    p2->print();
    //Shared ownership of the
    //pointed-to object
    shared_ptr<Point> p3;
    p3=p2;
    p3=p;
    //Delete automatically called
    //when last shared_ptr out of scope 
}
````

## C++ programming tutorial examples/18-smartpointer/point.cpp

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

## C++ programming tutorial examples/18-smartpointer/point.h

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
