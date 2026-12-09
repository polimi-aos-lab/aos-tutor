# Getter and setter methods

Deck: Introduction to C++ (`1_cpp.pdf`), pages 21-30.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 21: Getter and setter methods

![page 21](pages/p021.jpg)

````text
    Getter and setter methods
•
     The Point class is however incomplete:          #include “point.h”
     there’s no way to use it!
                                                     int main()
•
     Since we have declared our fields private,      {
     they can’t be accessed from outside                 Point point;
                                                         point.x=10; //Error!
Solution: setter/getter methods                          point.y=15; //Error!
                                                         point.print();
•
     Short methods can be defined in the                 return 0;
                                                     }
     header for convenience
•
     Methods that don’t modify the #pragma once
     object (getters) should be    class Point {
     declared const                public:
                                             void setX(int x) { this->x = x; }
•
     this can be omitted when                void setY(int y) { this->y = y; }
                                             int getX() const { return x; }
     unambiguous                             int getY() const { return y; }
                                             void print();
•
     Not all field need a set/get        private:
     ➔
         Encapsulation lets you choose       int x; int y;
                                         };
         what can be read/written
````

## p. 22: Constructors

![page 22](pages/p022.jpg)

````text
    Constructors
•
     Object fields are uninitialized until set        #include “point.h”
     ➔
         Programmers must remember to initialize int main()
                                                      {
     ➔
         This problem has no solution in C with           Point point;
         structs                                          point.setX(10);//Bad
                                                          point.setY(15);//Bad
C++ solution: constructors                                point.print();
                                                          return 0;
•
     Special method called by the compiler as }
     soon as an object is declared
                                    class Point {
•
     You declare a constructor by   public:
     adding a method with the           Point(int x, int y) {
     same name as the class                 this->x = x;
                                                  this->y = y;
•
     Classes can have multiple              }
                                            ... int main()
     constructors (overloading)                 {
     differing by type/number of                    Point point(10,15);//Good
     parameters                                     point.print();
                                                }
````

## p. 23: Default constructors and initializer lists

![page 23](pages/p023.jpg)

````text
Default constructors and initializer lists
•
    If an object can be reasonably initialized to a default state with
    no input, then the class should also have a default constructor
    ➔
        Constructor with no parameters → makes class easier to use
Initializing fields in the constructor can be done with a special
syntax: the initializer list     #pragma once
•
    After ) and before { place     class Point {
    a : and list all fields in the public:
    order they are declared and        Point(): x(0), y(0) {}
                                       Point(int x, int y): x(x), y(y) {}
    their initialization value         void setX(int x) { this->x = x; }
    between ()                         void setY(int y) { this->y = y; }
                                          int getX() const { return x; }
•
    Only constructors can have            int getY() const { return y; }
    an initializer list                   void print();

•
    In some cases it’s required        private:
    to use initializer lists, so get       int x; int y;
                                       };
    used to it
````

## p. 24: The other three: destructors

![page 24](pages/p024.jpg)

````text
The other three: destructors
•
    All classes you’ll write will need at least a constructor
    ➔
        Point class is complete and doesn’t need any further care
However let’s imagine we’re writing a class that contains a
pointer to heap-allocated memory
•
  As you know, we need to    #pragma once
  eventually delete the
                             class Foo {
  pointer                    public:
                                       Foo() {
•
    We can make a dealloc                  ptr = new int;
    method, but…                       }
                                       void dealloc() { //Bad idea!
    ➔
        We can forget to call it           delete ptr;
        (memory leak bug)              }
                                       //Other setter/getter and stuff
    ➔
        We could keep using the        //(omitted as not relevant)
                                   private:
        object after we call it        int *ptr;
        (dangling pointer bug)     };
````

## p. 25: The other three: destructors

![page 25](pages/p025.jpg)

````text
The other three: destructors
•
    Destructor is a method called automatically by the compiler
    when an object is deallocated
•
    Destructors have same name of the class prepended with ~
    ➔
        Can’t have parameters, can’t be overloaded
•
    Not all classes need one       #pragma once

    ➔
        Used only when there’s   class Foo {
                                 public:
        some finalization to be      Foo() { ptr = new int; }
        done (close files,           ~Foo() { delete ptr; }
        deallocate memory, etc.) private:
                                     int *ptr;
•
    For stack-allocated objects, };
    destructors are called when         int main()
                                        {
    the object goes out of                  Foo foo;
    scope (control flow reaches         } //Destructor called here
    the closing } where the
    object is declared)
````

## p. 26: The other three: copy constructors and operator=

![page 26](pages/p026.jpg)

````text
The other three: copy constructors and operator=
•
    When you start having multiple objects in your program, you
    may want to assign an object to another one
                                                #include <string>
    ➔
        It makes sense with strings, right?
                                                using namespace std;

                                                int main()
•
    If you don’t do anything when declaring     {
    your class, the compiler will copy every        string s1(“hello”);

    field of the source object to the target        //Copy constructor
    object                                          //because s2 and s3
                                                    //did not exist before
    ➔
        For classes such as Point that’s what       string s2(s1);
                                                    string s3=s1;
        you want: your type supports copying
        without you needing to do anything!         string s4(“world”);
•
    If you declared a destructor, the default       //operator= because
    compiler behavior is almost certainly           //s2 existed before
                                                    s2=s4;
    undesired, though                           }
````

## p. 27: The other three: copy constructors and operator=

![page 27](pages/p027.jpg)

````text
The other three: copy constructors and operator=
•
    What happens if we copy-               int main()
    construct our pointer-containing       {
                                               Foo foo;
    class?                                     Foo foo2(foo); //Bad!
                                           } //Destructors called here
•
    The compiler will copy the pointer
    so both foo and foo2 point to the
                                       #pragma once
    same heap memory
                                           class Foo {
•
    When the destructors of the two        public:
    objects eventually get called, the         Foo() { ptr = new int; }
    same memory will be deleted                ~Foo() { delete ptr; }
                                           private:
    twice                                      int *ptr;
                                           };
    ➔
        That’s a bug, program will crash
•
    Practically every object that
    declares a destructor must also
    declare a copy constructor and
    operator=
````

## p. 28: The other three: copy constructors and operator=

![page 28](pages/p028.jpg)

````text
The other three: copy constructors and operator=
•
    You as a class designer have two options
Option #1: Make the class noncopyable
    ➔
        Maybe it does not make sense for your objects to be copied
    ➔
        Code attempting to copy will not compile instead of crashing
•
    Done by declaring the copy constructor and operator= ending
    with = delete
                                 #pragma once
•
    Copy constructor is
    declared as a normal         class Foo {
                                 public:
    constructor taking the           Foo() { ptr = new int; }
    same class type by const         ~Foo() { delete ptr; }
    reference
                                     //Make class noncopyable
•
    operator= takes same             Foo(const Foo&) = delete;
                                     Foo& operator=(const Foo&) = delete;
    class type as const          private:
    reference and returns            int *ptr;
    same type as reference       };
````

## p. 29: The other three: copy constructors and operator=

![page 29](pages/p029.jpg)

````text
The other three: copy constructors and operator=
Option #2: Implement the copy constructor and operator=
•
    Copy constructor: called         #pragma once
    when making a new object,        class Foo {
    need to allocate the int and     public:
    copy the value from the              Foo() { ptr = new int; }
                                         ~Foo() { delete ptr; }
    other object (deep copy)
                                        Foo(const Foo& rhs) {
•
    operator=: object already               ptr = new int;
    exists, so the int has already          *ptr = *rhs.ptr;
    been allocated, only need to        }
    do the deep copy                    Foo& operator=(const Foo& rhs) {
•
    Always end your operator=               *ptr = *rhs.ptr;
                                            return *this;
    with return *this;                  }
•
    There are even more            private:
    operators (==, +, etc.) but we     int *ptr;
    won’t see them in this course };
````

## p. 30: More object-oriented programming: inheritance

![page 30](pages/p030.jpg)

````text
More object-oriented programming: inheritance
Inheritance allows to create a class starting from another one
•
    A class can inherit (or derive) from an existing class
    ➔
        The class it derives from is called the base class
•
    The derived class inherits all class Point3D : public Point {
    methods and fields of the      public:
    base class                         //Base default constructor called
                                        //implicitly so x=0 y=0
•
    Derived class constructors          Point3D(): z(0) {}
    can call base class                 //Explicitly call base constructor
    constructors in the                 Point3D(int x, int y, int z)
    initializer list                        : Point(x,y), z(z) {}

    ➔
        If not done, default            void setZ(int z) { this->z = z; }
                                        int getZ() const { return z; }
        constructor is called
                                    private:
•
    Other than public and               int z;
    private there’s protected       };
````
