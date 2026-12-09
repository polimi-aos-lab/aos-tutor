# More object-oriented programming: polymorphism

Deck: Introduction to C++ (`1_cpp.pdf`), pages 31-40.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 31: More object-oriented programming: polymorphism

![page 31](pages/p031.jpg)

````text
More object-oriented programming: polymorphism
Polymorphism allows derived classes to re-implement (override)
methods from the base class
    ➔
        The Point3D example needs it for the print method to print 3D
        points correctly
•
    In C++ only methods declared virtual can be overridden
    ➔
        Opposite of Java where all methods can be overridden unless
        declared final
    ➔
        Caveat: if a class has a destructor and it’s not declared virtual,
        then it is not meant to be derived from!
Abstract classes and pure virtual methods
•
    Some classes are meant only to be derived from (not instantiated)
    ➔
        Such classes have at least one pure virtual method, declared
        virtual and ending with = 0 (C++ unlike Java has no abstract
        keyword)
````

## p. 32: Inheritance and polymorphism

![page 32](pages/p032.jpg)

````text
  Inheritance and polymorphism
   Let’s restructure the Point class hierarchy for polymorphism
      ➔
          We’ll also make Point an abstract class and add Point2D
                 class Point {
                 public:
                     virtual void print() const = 0; //Pure virtual
                 };

class Point2D : public Point {{          class Point3D : public Point2D {
public:                                  public:
    Point2D(): x(0), y(0) {}                 Point3D(): z(0) {}
    Point2D(int x, int y): x(x), y(y) {}     Point3D(int x, int y, int z)
    void setX(int x) { this->x = x; }             : Point2D(x,y), z(z) {}
    void setY(int y) { this->y = y; }        void setZ(int z) { this->z = z; }
    int getX() const { return x; }           int getZ() const { return z; }
    int getY() const { return y; }           virtual void print() const {
    virtual void print() const {                 printf(“x=%d y=%d z=%d\n”,
        printf(“x=%d y=%d\n”,x,y);                      x,y,z);
    }                                        }
protected:                               private:
    int x; int y;                            int z;
};                                       };
````

## p. 33: Inheritance and polymorphism

![page 33](pages/p033.jpg)

````text
Inheritance and polymorphism
Thanks to all the hard work designing our Point class hierarchy
•
    We can write algorithms such as fun that interact with points
    in an abstract way, without caring if it’s Point2D or Point3D
    ➔
        For simple examples such as this it is overkill
    ➔
        For large software projects, well designed class hierarchies
        lead to easily extensible, understandable and maintainable
        code
                 #include “point.h”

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

## p. 34: Just because you can doesn’t mean you should

![page 34](pages/p034.jpg)

````text
Just because you can doesn’t mean you should
•
    Inheritance makes sense when it represents an is-a relation
    ➔
        A Point3D is a Point
•
    Just because a class you’re writing contains a point doesn’t
    mean it must inherit from Point
Composition is your solution
•
    Your class can just have a Point as a field
•
    Abusing inheritance can lead to unnecessarily complex code
•
    Most C++ classes are not meant     #include “point.h”
    to be inherited from
                                       class Circle {
    ➔
        Use inheritance only when it   public:
                                           //Omitted stuff for brevity
        makes sense                    private:
                                           Point2D center;
                                           int radius;
                                       }
````

## p. 35: Templates: introduction

![page 35](pages/p035.jpg)

````text
Templates: introduction

•
    Templates provide a way to implement functions and classes
    that are generic with respect to types
    ➔
        One implementation to cover several data type cases
    ➔
        Avoid code duplication
•
    Unlike Java, the type deduction is performed at compile-time
    ➔
        Compiler generates optimized code for the template type
    ➔
        Type not restricted to classes, can be primitive types such as int
•
    Both classes and functions can be made generic using
    templates

•
    We’ll begin by using some already defined templates from the
    C++ standard library, and then show how to make your own
    template code
````

## p. 36: The C++ standard template library (STL)

![page 36](pages/p036.jpg)

````text
The C++ standard template library (STL)

•
    The STL is an important part of the C++ standard library
•
    Composed of three parts
    ➔
        Containers: template classes implementing data structures
    ➔
        Iterators: provide a generic way to iterate on containers
    ➔
        Algorithms: generic algorithms that can operate on iterable data

•
    Worth having a look to avoid reinventing the wheel

•
    Documentation: https://en.cppreference.com/w/cpp/container
````

## p. 37: STL containers: list

![page 37](pages/p037.jpg)

````text
STL containers: list

•
     Double-linked list                    #include <list>
                                           using namespace std;
•
     Efficient insertion/removal
                                           int main()
      ➔
          at any position – O(1)           {
                                               list<Point2D> pts;
•
     Efficient access to first/last item       //Insertion
                                               pts.push_front(Point2D(1,2));
      ➔
          O(1)                                 pts.push_back(Point2D(3,4));
•
     Linear complexity random-access           //Iteration
                                               for(auto& p : pts) p.print();
      ➔
          O(n)                                 //Front/back access
                                               auto p1 = pts.front();
                                               auto p2 = pts.back();
                                               //Front/back removal
                                               pts.pop_front();
                                               pts.pop_back();
                                           }
````

## p. 38: STL containers: vector

![page 38](pages/p038.jpg)

````text
STL containers: vector

                          0    1   2   3      4   size     capacity
•
     Dynamically-resizable array
                                              #include <vector>
      ➔
          Has size and capacity, autoresize   using namespace std;
          when size would exceed capacity
                                              int main()
•
     Efficient random-access                  {
                                                  //Sequence initialization
      ➔
          at any position – O(1)                  vector<int> v={1,2,3};
                                                  //Add element to back
•
     Efficient add/remove to end                  v.push_back(4);
                                                  //Iteration
      ➔
          O(1)                                    for(auto& i : v) cout<<i<<”\n”;
                                                  //Random access
•
     Linear add/remove elsewhere                  int x = v.at(2);
      ➔
          O(n)                                    //Remove element from back
                                                  v.pop_back();
                                              }
````

## p. 39: STL containers: map

![page 39](pages/p039.jpg)

````text
STL containers: map

                            <4,...>             #include <map>
                                                using namespace std;

                                      int main()
                  <1,...>             <6,...>
                                      {
                                          map<string,int> m;
                                          //Add elements (two ways)
        <0,...>      <3,...>              m[“hello”] = 1;
                                          m.emplace(“world”,2);
                                          //Iteration (both key and value)
•
     Associative key – value pair         for(auto& e : m)
     ➔
        Implemented as red-black tree         cout<<e.first<<e.second<<”\n”;
                                          //Random access (if sure exists)
     ➔
        “Array indexable by any type”     int x = m[“world”];
                                          //Random access (if unsure)
•
     Efficient retrieval by key           auto it = m.find(“missing”);
                                          if(it == m.end())
     ➔
        at any position – O(log n)            cout << ”Not found\n”;
                                          else cout << it->second << ”\n”;
•
     Efficient add/remove                 //Remove by key
                                          m.erase(“hello”);
     ➔
        O(log n)                      }
````

## p. 40: STL containers: smart pointers

![page 40](pages/p040.jpg)

````text
    STL containers: smart pointers
•
    Three “smart pointer”          #include <memory>
    classes in C++                 using namespace std;

    ➔
        unique_ptr                int main()
                                  {
         Unique ownership,            //Construct shared_ptr (two ways)
         transfer ownership if        //1st is a shared_ptr<Point>
         assigned                     //2nd is a shared_ptr<Point2D>
                                      shared_ptr<Point> p(new Point2D(1,2));
    ➔
      shared_ptr                      auto p2=make_shared<Point2D>(1,2);
                                      //Use them like pointers
         Shared ownership,            p->print();
         reference counting           p2->print();
    ➔
      weak_ptr                        //Shared ownership of the
                                      //pointed-to object
         Cycle-breaking               shared_ptr<Point> p3;
                                      p3=p2;
•
    Support reference counting        p3=p;
    and automatically call delete     //Delete automatically called
                                      //when last shared_ptr out of scope
    ➔
      Useful if you miss having a }
        garbage collector
````
