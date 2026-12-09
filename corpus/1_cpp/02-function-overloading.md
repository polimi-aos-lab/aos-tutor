# Function overloading

Deck: Introduction to C++ (`1_cpp.pdf`), pages 11-20.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 11: Function overloading

![page 11](pages/p011.jpg)

````text
Function overloading

•
    Even within the same namespace, C++ allows two functions to
    reuse the same name if they differ in their parameters
    ➔
        Either the number of parameters is different, or their type
•
    Functions that differ     #include <iostream>
    in their return type
                              using namespace std;
    are not eligible for
    overloading               void fun(int i) { cout << i << “I\n”; }

                              void fun(double d) { cout << d << “D\n”; }

                              int main()
                              {
                                  fun(42);
                                  fun(42.5);
                                  return 0;
                              }
````

## p. 12: String type

![page 12](pages/p012.jpg)

````text
String type

•
    Unlike C that uses arrays of characters, C++ has the string type
    ➔
        It’s a class declared as part of the C++ standard library
•
    No need to specify a
    maximum size when using            #include <iostream>
    strings                            #include <string>
•
    Strings concatenate with +         #include <cstdio>
    and compare with ==
                                    int main()
•
    You can modify individual       {
    characters with .at()               std::string s = ”Hello”;
                                        s += ” world”;
•
    You can compute the string          s.at(6) = ‘W’;
    length with .length()               std::cout << s.length() << “\n”;
•
    If you need to pass a C++           std::cout << s << “\n”;
    string to a C function taking a     printf(“%s\n”, s.c_str());
                                        return 0;
    const char* you can
                                    }
    use .c_str()
````

## p. 13: References

![page 13](pages/p013.jpg)

````text
References
C++ introduces pass-by-reference in functions
•
    By value (possible both in C and C++)
    ➔
        Passed variables/objects are COPIED into the called function stack
void
void func(int
      func(int var);
               var);                         func(var);
                                              func(var); //// call
                                                              call
•
    By address (possible both in C and C++)
    ➔
        Caller passes the address of the object/var to the callee (NO COPY)
    ➔
        Callee can modify the content of the object/variable
void
void func(int
      func(int ** var);
                  var);                      func(&var);
                                              func(&var); //// call
                                                               call

•
    By reference (only possible in C++)
    ➔
        Same effect of passing by address (NO COPY)
    ➔
        However references are guaranteed to never be nullptr and can’t
        be reassigned
void
void func(int
      func(int &
               & var);
                 var);                      func(var);
                                             func(var); //// call
                                                             call
````

## p. 14: References

![page 14](pages/p014.jpg)

````text
References
Pass by const reference
•
    An important idiom in C++
•
    Used to efficiently pass objects (such as strings) to functions
    ➔
        Pass by value makes a copy of the object (expensive!)
    ➔
        Pass by reference alone would allow the callee to modify the object
           Often undesired          #include <iostream>
                                    #include <string>
    ➔
        Pass by const reference
                                    using namespace std;
           Best of both worlds
                                    void fun(const string& s) {
                                        cout << s << “\n”;
                                    }

                                    int main() {
                                        fun(“Hello world”);
                                        return 0;
                                    }
````

## p. 15: Heap memory allocation

![page 15](pages/p015.jpg)

````text
Heap memory allocation

•
    C++ provides the new and delete operators for heap allocation
    ➔
        They return a pointer to the desired type like malloc in C
•
    Unlike Java, C++ does not restrict objects to being heap allocated
                                    #include <iostream>
•
    Unlike Java, C++ does not       #include <string>
    have a garbage collector
    ➔
        Memory allocated with new using namespace std;
        must be deallocated with
        delete                    int main()
                                    {
•
    The C malloc/free                    string onStack(”a”);
    functions exist also in C++          string *onHeap = new string(”b”);
    but you cannot allocate              auto *s2 = new string(“c”);
    objects with them (only              cout << onStack << *onHeap << *s2;
                                         delete onHeap;
    C-style structs)                     delete s2;
•
    You can use auto to avoid            return 0;
    repeating type names            }
````

## p. 16: Exceptions

![page 16](pages/p016.jpg)

````text
    Exceptions

•
     C++ provides the throw and try/catch operators to signal errors
     ➔
         Alternative to returning error codes from functions
     ➔
         No ne need to check error codes every time you call a function
                                      void foo(int i) {
     ➔
         Exceptions can propagate         if(i < 0) throw logic_error(“i<0”);
         through multiple function    }
         call level
                                      void bar(int i) {
     ➔
         Exceptions cannot be             foo(i);
         ignored                      }
•
     Unlike Java, in C++ exceptions int main()
     are not mandatory              {
                                          try {
     ➔
         Lets the programmer                  bar(-2);
         choose the preferred style       } catch(exception& e) {
     ➔
         Legacy C functions keep              cout << e.what() << “\n”;
                                          }
         returning error codes
                                      }
````

## p. 17: Lambda functions

![page 17](pages/p017.jpg)

````text
Lambda functions
•
     C++ allows to declare functions inside other functions/methods
     ➔
         Inner functions are called lambda functions
•
     Lambda function can access “capture” variables from the
     enclosing function
     ➔
         This can be done by copy or by reference
     ➔
         Capture by reference may be dangerous as causes dangling
         references if the enclosing function returns!
 int main() {                            int main() {
     int i = 0;                              int i = 0;

         //Capture by value (copy)           //Capture by reference
         auto myLambda1 = [=](int j) {       auto myLambda1 = [&](int j) {
            cout << i << j << “\n”;              cout << i << j << “\n”;
         };                                  };

         //Call lambda function              //Call lambda function
         myLambda1(10);                      myLambda1(10);
 }                                       }
````

## p. 18: Object-oriented programming

![page 18](pages/p018.jpg)

````text
Object-oriented programming

In procedural languages such as C code is organized as
•
    Functions → algorithms
•
    Structs → data structures
Object-oriented languages introduce classes
•
    Combine both algorithms and data structures in a single entity
    ➔
        The “functions” of a class are called member functions or methods
    ➔
        The variables inside a class are called data members or fields
    ➔
        Encapulation → class fields can only be modified by methods
•
    A class is a type, to use it you need to make instances (objects)
    ➔
        Code using classes is usually easier to understand and write (think
        C++’s std::string vs. C strings, or even think about Arduino...)
    ➔
        However, writing classes means designing new types, can be hard
````

## p. 19: Towards classes

![page 19](pages/p019.jpg)

````text
Towards classes
•
     Let’s take our point abstraction in C and turn it into a C++ class
•
     Header file point.h
    #pragma once

    struct Point { int x; int y; };

    void print_point(struct Point p);

•
     Source file point.c
    #include <stdio.h>
    #include “point.h”

    void print_point(struct Point p)
    {
       printf(“x=%d y=%d\n”, p.x, p.y);
    }
````

## p. 20: Classes

![page 20](pages/p020.jpg)

````text
Classes
•
     Let’s take our point abstraction in C and turn it into a C++ class
•
     Header file point.h                          •
                                                      The header file
    #pragma once
                                                      contains the class
    class Point {                                     declaration
    public:
        void print();
                                                  •
                                                      Methods are usually
                                                      public, fields private
    private:
        int x; int y;                             •
                                                      Methods definitions
    };
                                                      (usually) go in the
•
     Source file point.cpp                            source file
    #include <stdio.h>                            •
                                                      The :: operator is used
    #include “point.h”
                                                      to define methods of a
    void Point::print()                               class (the . to call them)
    {
       printf(“x=%d y=%d\n”, this->x, this->y);   •
                                                      Objects access their
    }                                                 fields through this
````
