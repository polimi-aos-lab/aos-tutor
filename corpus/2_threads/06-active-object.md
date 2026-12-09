# Active object

Deck: Multi-threaded programming in C++ (`2_threads.pdf`), pages 51-60.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 51: Active object

![page 51](pages/p051.jpg)

````text
Active object
 •
     active_object.cpp
 #include "active_object.h"

 using namespace std;

 ActiveObject::ActiveObject()
     : quit(false), t(&ActiveObject::run, this)
 {
     //Nothing else to do
 }

 ActiveObject::~ActiveObject() {
     if(quit.load()) return; //For derived classes
     quit.store(true);
     t.join();
 }
````

## p. 52: Active object

![page 52](pages/p052.jpg)

````text
Active object
 •
     The constructor creates the thread object
     ➔
         While the destructor takes care of joining it

 •
     The run() member function acts as a “main” concurrently
     executing

 •
     We can use it to implement threads communicating through a
     producer/consumer approach

 •
     In the provided implementation we used the “atomic” variable
     quit to terminate the run() function when the object is
     destroyed
     ➔
         A normal boolean variable with a mutex would work as well
````

## p. 53: Reactor

![page 53](pages/p053.jpg)

````text
Reactor
 •
     The goal is to decouple the task creation from the execution
     ➔
         Creating and joining a thread are expensive operations
     ➔
         The kernel needs to create a new TCB and a stack...
 •
     When needing to run many small tasks in parallel it makes
     sense to create the thread upfront once and have it wait on a
     task queue
 •
     Any other part of the program can push tasks into the queue
 •
     Tasks are executed sequentially
     ➔
         The simplest solution is usually in a FIFO order
     ➔
         Other scheduling options possible

 •
     We’ll use the C++ template class function<>,a generalized
     function pointer to hold tasks
````

## p. 54: Reactor

![page 54](pages/p054.jpg)

````text
Reactor
 •
     The class derives from ActiveObject to implement the executor
     thread and uses the SynchronizedQueue for the task queue
 •
     reactor.h
      #pragma once

      #include <functional>
      #include “synchronized_queue.h”
      #include “active_object.h”

      class Reactor: public ActiveObject {
      public:
          void pushTask(std::function<void ()> func);
          virtual ~Reactor();

      private:
          virtual void run();
          SynchronizedQueue<std::function<void ()>> tasks;
      };
````

## p. 55: Reactor

![page 55](pages/p055.jpg)

````text
Reactor
 •
     reactor.cpp
     #include "reactor.h"

     using namespace std;

     void doNothing() {}

     void Reactor::pushTask(function<void ()> func) {
         tasks.put(func);
     }

     Reactor::~Reactor() {
         quit.store(true);
         pushTask(&doNothing);
         t.join(); // Thread derived from ActiveObject
     }

     void Reactor::run() {
         while(!quit.load())
             tasks.get()(); // Get a function and call it
     }
````

## p. 56: Reactor

![page 56](pages/p056.jpg)

````text
Reactor
 •
     In the example we are pushing calls to printAdd() function
 •
     main.cpp (example on how to use it)
 #include <iostream>
 #include “reactor.h”

 using namespace std;

 void printAdd(int a, int b) {
    this_thread::sleep_for(5s); //Simulate long task
    cout << a << '+' << b << '=' << a + b << “\n”;
 }

 int main()
 {
    Reactor reac;
    int a,b;
    while(cin >> a >> b) reac.pushTask([=](){ printAdd(a,b); });
 }
````

## p. 57: Reactor

![page 57](pages/p057.jpg)

````text
Reactor
 •
     Limitations
     ➔
         Tasks are processed sequentially
     ➔
         The latency of the task execution is dependent on the length of
         the task queue
     ➔
         To reduce latency and exploit multi-core processors we can have
         multiple executor threads picking tasks from the same queue
           We need a different pattern for this
````

## p. 58: Thread pool

![page 58](pages/p058.jpg)

````text
Thread pool
 •
     One (or more) queue(s) of tasks/jobs and a fixed set of worker
     threads
 •
     Better control over thread creation overhead
 •
     Some design issues to consider...
     ➔
         How many worker threads to use?
           A number somehow related to the number of available CPU
           cores
     ➔
         How to allocate tasks to threads?
````

## p. 59: Outline

![page 59](pages/p059.jpg)

````text
Outline
 Introduction
 Modern C++ threading support
 •
     Threads
 •
     Mutual exclusion and pitfalls
 •
     Condition variables
 Design patterns
 •
     Producer/Consumer
 •
     Active Object
 •
     Reactor
 •
     ThreadPool
 Final remarks
````

## p. 60: Sequential vs. parallel programming

![page 60](pages/p060.jpg)

````text
Sequential vs. parallel programming
 •
     Example: Fibonacci sequential implementation
 // Return the n'th Fibonacci number
 int sequentialFibonacci(int n) {
     if(n <= 1) return 1;

      return sequentialFibonacci(n-1)
           + sequentialFibonacci(n-2);
 }
````
