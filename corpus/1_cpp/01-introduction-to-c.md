# Introduction to C++

Deck: Introduction to C++ (`1_cpp.pdf`), pages 1-10.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: Introduction to C++

![page 1](pages/p001.jpg)

````text
 DIPARTIMENTO DI ELETTRONICA,
INFORMAZIONE E BIOINGEGNERIA

                                   Advanced Operating Systems

                                Introduction to C++

                                         Federico Terraneo federico.terraneo@polimi.it
                                         With some slides from Giuseppe Massari
````

## p. 2: Introduction to C++

![page 2](pages/p002.jpg)

````text
Introduction to C++

The last part of the AOS course is done using C++
•
    These slides are an introduction to the topic
•
    Do not cover the entire C++ language
    ➔
        Only the basics, but that’s (mostly) enough for this course
    ➔
        We’ll cover additional specific topics (such as bind/function) later
        on as needed
•
    Assumption: everyone in the room knows C
    ➔
        Thus we’ll explain C++ by showing what features it adds to C
•
    It is beneficial to also know Java but not necessary
    ➔
        Both C++ and Java support object-oriented programming
    ➔
        But are very different, so I’ll explicitly note the differences when
        relevant
````

## p. 3: Before we begin: large software projects in C/C++

![page 3](pages/p003.jpg)

````text
Before we begin: large software projects in C/C++

At least some of you may have never written a C program with
more than one source file
•
    That’s not how large software projects are built
    ➔
        The Linux kernel is not a single linux.c file with million lines of code
•
    This part is the same for C and C++, so we’ll quickly cover it first
````

## p. 4: Large software projects in C/C++

![page 4](pages/p004.jpg)

````text
Large software projects in C/C++

•
    To understand how this is done, let’s start with a simple
    program written in a single file application.c
    #include <stdio.h>

    struct Point { int x; int y; };

    void print_point(struct Point p)
    {
       printf(“x=%d y=%d\n”, p.x, p.y);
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

## p. 5: Large software projects in C/C++

![page 5](pages/p005.jpg)

````text
Large software projects in C/C++

•
    We now want to split this code in two files
    ➔
        One called point.c that contains our function print_point
    ➔
        One called main.c that contains our application main
•
    However, just splitting the code in two files would not work
    ➔
        Try it, and the compiler will complain in main.c that it doesn’t
        know about the Point struct, nor the print_point function
•
    To make it work, we need to introduce a third file called a
    header file: point.h
•
    Header files contain
    ➔
        Function declarations (such as print_point)
    ➔
        Type declarations (such as the Point struct)
    ➔
        When we’ll discuss C++ classes, we’ll see they’re split between
        header and source files
````

## p. 6: Large software projects in C/C++

![page 6](pages/p006.jpg)

````text
Large software projects in C/C++

•
    Here’s the content of the header file point.h
#pragma once //This is needed to prevent multiple inclusion

struct Point { int x; int y; };

void print_point(struct Point p);

•
    Here’s the content of the source file point.c
#include <stdio.h> //Still needed, as we call printf
#include “point.h” //The header is included both in point.c and main.c

void print_point(struct Point p)
{
   printf(“x=%d y=%d\n”, p.x, p.y);
}
````

## p. 7: Large software projects in C/C++

![page 7](pages/p007.jpg)

````text
Large software projects in C/C++

•
    Here’s the content of the source file main.c
    #include “point.h”

    int main()
    {
        struct Point point;
        point.x=10;
        point.y=15;
        print_point(point);
        return 0;
    }
•
    It is common, but not mandatory, to call the C file that
    contains the main function main.c (main.cpp for C++)
````

## p. 8: Large software projects in C/C++

![page 8](pages/p008.jpg)

````text
Large software projects in C/C++
•
    To build an application split into multiple files you need to
    type
              $ gcc -c point.c
              $ gcc -c main.c
              $ gcc -o program main.o point.o

•
    When you call gcc with the -c option, it compiles the source
    file and produces the corresponding object file that ends
    with .o
•
    When you call gcc with the -o option it performs the linking
    operation, producing an executable file from the passed files

•
    Although we won’t see them in this course, there are build
    system utility programs to automate the compilation of large
    programs with hundreds of files: example build systems are
    make and cmake
````

## p. 9: Hello world in C++

![page 9](pages/p009.jpg)

````text
Hello world in C++

                 #include <iostream>

                 int main()
                 {
                     std::cout << ”Hello world\n”;
                     return 0;
                 }

•
    Just like with C, you can write functions also in C++
     ➔
         Functions work the same way
     ➔
         And code execution starts at the main() function
•
    To compile you use the g++ compiler instead of gcc
    $ g++ main.cpp -o hello
•
    The native way to print is cout, but you can also use printf
    (#include <stdio.h> or even better #include <cstdio>)
````

## p. 10: Namespaces

![page 10](pages/p010.jpg)

````text
Namespaces

•
    Namespaces address the problem of accidentally reusing the
    same name in large projects
•
    Two functions/classes... can have the same name as long as they
    are in different namespaces      #include <iostream>
•
    Functions/classes not declared
                                     using namespace std;
    in any namespace are in the
    “global namespace”               void fun() { cout << “fun 1\n”; }
•
    You can use :: to call into a    namespace n1 {
    namespace, or add names to       void fun() { cout << “fun 2\n”; }
    the global namespace with an     }

    using namespace declaration      int main()
                                     {
•
    The C++ standard library lives       fun();
    in the std namespace                 n1::fun();
                                         return 0;
                                     }
````
