# Design patterns

Deck: Multi-threaded programming in C++ (`2_threads.pdf`), pages 41-50.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 41: Design patterns

![page 41](pages/p041.jpg)

````text
Design patterns
 Reusable solutions to common problems
 •
     Not libraries, problem and solution are more abstract
     ➔
         Patterns are reusable across platforms and programming
         languages
     ➔
         An implementation example helps understand how to implement
         the pattern correctly
 •
     Allow to avoid common pitfalls
     ➔
         Easily applicable to concurrent programming
````

## p. 42: Producer/consumer

![page 42](pages/p042.jpg)

````text
Producer/consumer

               Producer                                Consumer
                Thread                                  Thread

                                     Queue

 •
     A thread (consumer) needs data from another thread
     (producer)
 •
     To decouple the operations of the two threads we put a queue
     between them,
     ➔
         Data buffering if the producer is faster than consumer
 •
     The access to the queue needs to be synchronized
     ➔
         Not only by using a mutex – the consumer needs to wait if the
         queue is empty
     ➔
         Optionally, the producer may block if the queue is full
````

## p. 43: Producer/consumer

![page 43](pages/p043.jpg)

````text
Producer/consumer
 •
      synchronized_queue.h (1/2)

     #pragma once

     #include <list>
     #include <mutex>
     #include <condition_variable>

     template<typename T>
     class SynchronizedQueue {
     public:
         SynchronizedQueue() {}
         void put(const T& data);
         T get();
         size_t size() const;
     private:
         SynchronizedQueue(const SynchronizedQueue&) = delete;
         SynchronizedQueue& operator=(const SynchronizedQueue&) = delete;
         std::list<T> queue;
         mutable std::mutex myMutex;
         std::condition_variable myCv;
     };
     …
````

## p. 44: Producer/consumer

![page 44](pages/p044.jpg)

````text
Producer/consumer
 •
     synchronized_queue.h (2/2)
 template<typename T>
 void SynchronizedQueue<T>::put(const T& data) {
     std::unique_lock<std::mutex> lck(myMutex);
     queue.push_back(data);
     myCv.notify_one();
 }

 template<typename T>
 T SynchronizedQueue<T>::get() {
     std::unique_lock<std::mutex> lck(myMutex);
     while(queue.empty()) myCv.wait(lck);
     T result = queue.front();
     queue.pop_front();
     return result;
 }

 template<typename T>
 size_t SynchronizedQueue<T>::size() const {
     std::unique_lock<std::mutex> lck(myMutex);
     return queue.size();
 }
````

## p. 45: Producer/consumer

![page 45](pages/p045.jpg)

````text
Producer/consumer
 •
     main.cpp
 #include “synchronized_queue.h”
 #include <iostream>
 #include <thread>
 using namespace std;

 SynchronizedQueue<int> queue;

 void myThread() {
     for(;;) cout << queue.get() << “\n”;
 }

 int main() {
     thread t(myThread);
     for(int i=0;;i++) {
         queue.put(i);
         this_thread::sleep_for(1s);
     }
 }

 Notice how simpler application code is once concurrency is handled by the
 queue
````

## p. 46: Producer/consumer pitfalls

![page 46](pages/p046.jpg)

````text
Producer/consumer pitfalls
 •
     What if we do not use the condition variable?
 •
     synchronized_queue.h (1/2)

 #pragma once
 #include <list>
 #include <mutex>

 template<typename T>
 class SynchronizedQueue {
 public:
     SynchronizedQueue() {}
     void put(const T& data);
     T get();
 private:
     SynchronizedQueue(const SynchronizedQueue&) = delete;
     SynchronizedQueue& operator=(const SynchronizedQueue&) = delete;
     std::list<T> queue;
     std::mutex myMutex;
     std::condition_variable myCv;
 };
 …
````

## p. 47: Producer/consumer pitfalls

![page 47](pages/p047.jpg)

````text
Producer/consumer pitfalls
 •
      What if we do not use the condition variable?
 •
      synchronized_queue.h (2/2)

     template<typename T>
     void SynchronizedQueue<T>::put(const T& data)
     {
         std::unique_lock<std::mutex> lck(myMutex);
         queue.push_back(data);
         myCv.notify_one();
     }

     template<typename T>
     T SynchronizedQueue<T>::get() {
         for(;;) {
             std::unique_lock<std::mutex> lck(myMutex);
             if(queue.empty()) continue;
             T result = queue.front();
             queue.pop_front();
             return result;
         }
     }
````

## p. 48: Producer/consumer pitfalls

![page 48](pages/p048.jpg)

````text
Producer/consumer pitfalls
 •
     What if we do not use the condition variable?
 •
     The consumer is left “spinning” when the queue is empty
     ➔
         This takes up precious CPU cycles and slows down other threads
         in the system
     ➔
         Keeping the CPU busy increases power consumption
     ➔
         Adding a yield() only partially fixes the problem: the power
         consumption issue remains
 •
     Although the code is correct from a functional point of view
     this is a bad programming approach
     ➔
         When a thread has nothing to do it should block to free the CPU
         for other threads and reduce power consumption

 •
     Extension: Try to implement the version with a limited queue
     size
     ➔
         The producer shall block if the queue reaches the maximum size
````

## p. 49: Active object

![page 49](pages/p049.jpg)

````text
Active object
 •
     To instantiate “task objects”
 •
     A thread function has no explicit way for other threads to
     communicate with it
     ➔
         Often data is passed to thread by global variables
 •
     Conversely, this pattern allows us to wrap a thread into an
     object, thus having a “thread with methods you can call”
     ➔
         We may have member functions to pass data while the task is
         running, and collect results
 •
     In some programming languages (e.g., Smalltalk and Objective
     C) all objects are “active objects”
````

## p. 50: Active object

![page 50](pages/p050.jpg)

````text
Active object
 •
     The class includes a thread object and a member function
     run() implementing the task
 •
     active_object.h
     #pragma once

     #include <atomic>
     #include <thread>

     class ActiveObject {
     public:
         ActiveObject();
         virtual ~ActiveObject();
     private:
         virtual void run() = 0;
         ActiveObject(const ActiveObject &) = delete;
         ActiveObject& operator=(const ActiveObject &) = delete;
     protected:
         std::atomic<bool> quit;
         std::thread t;
     };
````
