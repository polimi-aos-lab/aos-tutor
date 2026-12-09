# C++ programming tutorial examples/01-splitcompilation

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `C++ programming tutorial examples/01-splitcompilation`.

## C++ programming tutorial examples/01-splitcompilation/singlesource/point.c

````c
#include <stdio.h>

struct Point { int x; int y; };

void print_point(struct Point p)
{
   printf("x=%d y=%d\n", p.x, p.y);
}

int main()
{
    struct Point point;
    point.x=10;
    point.y=15;
    print_point(point);
    return 0;
}
````

## C++ programming tutorial examples/01-splitcompilation/splitcompilation/main.c

````c
#include "point.h" //We need the definition of Point and print_point

int main()
{
    struct Point point;
    point.x=10;
    point.y=15;
    print_point(point);
    return 0;
}
````

## C++ programming tutorial examples/01-splitcompilation/splitcompilation/point.c

````c
#include <stdio.h> //Still needed, as we call printf
#include "point.h" //We need the definition of Point

void print_point(struct Point p)
{
   printf("x=%d y=%d\n", p.x, p.y);
}
````

## C++ programming tutorial examples/01-splitcompilation/splitcompilation/point.h

````cpp
#pragma once //This is needed to prevent multiple inclusion

struct Point { int x; int y; };

void print_point(struct Point p);
````
