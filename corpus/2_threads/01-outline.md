# Outline

Deck: Multi-threaded programming in C++ (`2_threads.pdf`), pages 1-10.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: Multi-threaded programming in C++

![page 1](pages/p001.jpg)

````text
 DIPARTIMENTO DI ELETTRONICA,
INFORMAZIONE E BIOINGEGNERIA

                                Advanced Operating Systems

       Multi-threaded programming in C++

                                      Federico Terraneo federico.terraneo@polimi.it
                                      With some slides from Giuseppe Massari
````

## p. 2: Outline

![page 2](pages/p002.jpg)

````text
Outline
 Introduction
 Multi-threaded programming in C++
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

## p. 3: Multi-threaded programming

![page 3](pages/p003.jpg)

````text
Multi-threaded programming
 •
     Key skill in general-purpose computing
     ➔
         Required to take advantage of multi-core architectures
 •
     Key skill in embedded computing
     ➔
         Isolate tasks from a temporal perspective in real-time systems
 •
     Concurrency is a key aspect in operating system development
 So far we have seen concurrency in the Linux kernel
     ➔
         The APIs we have seen only exist inside the Linux kernel
     ➔
         In any other environment, including Linux user-space can’t use
         them
 We’ll take a break from kernel-space development to see a
 portable concurrency API
     ➔
         Can use it in user-space everywhere, including Windows
     ➔
         We’ll focus on how to write parallel code (design patterns, pitfalls)
     ➔
         Later we’ll introduce a kernel that allows us to use this API also in
         embedded systems and also in kernel-space
````

## p. 4: Introducing threads

![page 4](pages/p004.jpg)

````text
Introducing threads
Modern OSes supports two multitasking concepts
•
    Processes                                                         Phisycal memory

•
    Threads                                                   Process Virtual Address Space

Threads are additional concurrently                                                                    Process

                                                           Thread                        Thread

executing tasks living inside a process                     Stack                         Stack

•
    Each thread has a separate                            Registers                     Registers

    ➔
        Stack                                          Program Counter               Program Counter

    ➔
        CPU registers and program counter
•
    Each thread is scheduled separately
                                                               Operating System Scheduler

•
    Everything else is shared
    ➔
        Open files, current working directory, etc.                      Processor

All threads in a process live in the same address space
•
    They can access the entire virtual address space of the process and share
    data structures
````

## p. 5: Threads

![page 5](pages/p005.jpg)

````text
Threads
 •   main can be seen as the first thread in the process
     ➔
         It can then proceed to create other threads

 •
     When the process terminates, all threads terminate
     ➔
       Regardless of what they were executing
     ➔
       Well-behaved applications should terminate all threads in an
       orderly way before terminating, to guarantee predictable behavior

 •   A process terminates when any thread calls exit
     ➔
         main is special, as returning from main is the same as calling exit,
         so you can’t terminate main while leaving the process alive
         running the other threads
     ➔
         All other threads have a way to terminate (returning from their
         function) while leaving the process running, or they can kill the
         entire process by calling exit (not recommended but possible)
````

## p. 6: Threads in C++

![page 6](pages/p006.jpg)

````text
Threads in C++
 •
     C++ provides the class std::thread
     ➔
         Definition: #include <thread>

     Member function             Return value   Description

     get_id()                    thread::id     Returns an unique identifier object

                                                Allows the thread to run independently
     detach()                    void
                                                from the others

                                                Blocks waiting for the thread to
     join()                      void
                                                complete

     joinable()                  bool           Check if the thread is joinable
                                                An hint on the HW thread contexts
     hardware_concurrency()      unsigned
                                                (often, number of CPU cores)
     operator=                                  Move assignment
````

## p. 7: Threads in C++

![page 7](pages/p007.jpg)

````text
Threads in C++
 The namespace this_thread
 •
     C++11 defines also the namespace std::this_thread to group a
     set of functions to access the current thread

     Function             Return value   Description
                                         Returns an unique identifier object for
     get_id()             thread::id
                                         the current thread
                                         Suspend the current thread, allowing
     yield()              void
                                         other threads to be scheduled to run

     sleep_for()          void           Sleep for a certain amount of time

     sleep_until()        void           Sleep until a given timepoint
````

## p. 8: Thread examples

![page 8](pages/p008.jpg)

````text
Thread examples
 •
     Example: Hello world

     #include <iostream>
     #include <thread>
     using namespace std;

     void myThread() {
         for(;;) {
             cout<<"world\n";
             this_thread::sleep_for(500ms);
         }
     }

     int main() {
         thread t(myThread); //Create thread

         for(;;) {
             cout<<"Hello\n";
             this_thread::sleep_for(500ms);
         }
     }
````

## p. 9: Thread examples

![page 9](pages/p009.jpg)

````text
Thread examples
 •
      Compiler line for GCC
     $ g++ thread_test.cpp -o thread_test

 •
      Execution
      ➔
          There is no guarantee on the threads execution order

     $$ ./thread_test
        ./thread_test
     helloworld
      helloworld

     helloworld
     helloworld

     hello
     hello
     world
     world
     helloworld
     helloworld

     hello
     hello
     world
     world
     helloworld
     helloworld
````

## p. 10: Thread examples

![page 10](pages/p010.jpg)

````text
Thread examples
 •
     Thread object constructor can take additional arguments to
     pass to the thread function
     ➔
         Any number of arguments, and of any type as long as it is
         copyable

     #include <iostream>
     #include <thread>
     using namespace std;

     void fun(const string& s) {
         for(;;) {
             cout << s << “\n”;
             this_thread::sleep_for(500ms);
         }
     }

     int main() {
         thread t(fun, “world”);
         fun(“hello”);
     }
````
