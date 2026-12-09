# Even more mutex pitfalls

Deck: Multi-threaded programming in C++ (`2_threads.pdf`), pages 31-40.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 31: Even more mutex pitfalls

![page 31](pages/p031.jpg)

````text
Even more mutex pitfalls
 Concurrency loss
 •
     Now the critical section is short
     ➔
         Note the use of a scope {} to limit the lifetime of the unique_lock
         variable, unlocking the mutex when it goes out of scope
     ➔
         But the code is wrong! The cout does access the shared variable
         outside of the critical section
     ➔
         Do we really need to keep the (slow) cout in the critical section?
      …
      mutex myMutex;
      int sharedVariable = 0;

      void myFunction()
      {
          {
              unique_lock<mutex> lck(myMutex);
              sharedVariable++;
          }
          cout << “The current value is: ” << sharedVariable;
          this_thread::sleep_for(500ms);
      }
````

## p. 32: Even more mutex pitfalls

![page 32](pages/p032.jpg)

````text
Even more mutex pitfalls
 Concurrency loss
 •
     Unnecessary operations must be kept out of the critical section
     ➔
         General technique for slow operation that don’t need to be in a critical
         section but take shared values: create a local copy of the shared value
     ➔
         sharedVariable is shared, but temp is not (as long as you don’t pass a
         pointer to it to other threads!)
     ➔
         Perform the slow operation with the mutex unlocked on the copy
            mutex myMutex;
            int sharedVariable = 0;

            void myFunction()
            {
                int temp;
                {
                    unique_lock<mutex> lck(myMutex);
                    temp = ++sharedVariable;
                }
                cout << “The current value is: ” << temp;
                this_thread::sleep_for(500ms);
            }
````

## p. 33: Reader-writer locks

![page 33](pages/p033.jpg)

````text
Reader-writer locks
 Even less concurrency loss: the shared_mutex class (since C++17)
 •
   As long as critical sections only read shared data, they don’t
   interfere
    ➔
      Multiple readers allowed to read as long as no one is writing
    ➔
      A single writer at a time is allowed to access the resource
 •
   For this mutex we can specify two different access types
    ➔
      Shared – the ownership is shared among multiple threads
    ➔
      Exclusive – the ownership belongs to a single thread

 How to use shared_mutex
 •
   In critical sections that lock the shared_mutex for writing
    ➔
      Use unique_lock as before
 •
   In critical sections that lock the shared_mutex for reading
    ➔
      Use a new RAII class: shared_lock
````

## p. 34: Reader-writer lock example

![page 34](pages/p034.jpg)

````text
Reader-writer lock example
     Simple example
 •
      but could be better implemented with atomics, see next slide...
     #include <mutex>
     #include <shared_mutex>

     class ThreadSafeCounter {
     public:
         unsigned int get() const {
             std::shared_lock<std::shared_mutex> lock(mutex); // Shared ownership
             return value;
         }

         void increment() {
             std::unique_lock<std::shared_mutex> lock(mutex); // Unique ownership
             value++;
         }

         void reset() {
             std::unique_lock<std::shared_mutex> lock(mutex); // Unique ownership
             value = 0;
         }

     private:
         mutable std::shared_mutex mutex;
         unsigned int value = 0;
     };
````

## p. 35: Atomics

![page 35](pages/p035.jpg)

````text
Atomics
 •
     Provide access to the hardware atomic and fence instructions
 •
     Faster than mutex but hard to use beyond simple use cases
         ➔
             Only provided operations are atomic, read-modify-write is not!
         ➔
             Limited to primitive types (int, bool, pointers, …) and little more
         ➔
             compare_exchange operation provided → can be used to build
             lock-free algorithms in a portable way
     #include <atomic>
     atomic<int> i(0);

     void myFunction() {
         i.store(42);
         int j=i.load();
         //The individual operation provided by the type are atomic
         i++; //Correct
         //Doing read-modify-write is not atomic
         i = i + 1; //Wrong!

             int k = i.load();
             while(!i.compare_exchange_weak(k, k * 2)) ; //Lock-free algorithm
     }
````

## p. 36: Atomics

![page 36](pages/p036.jpg)

````text
Atomics
 •
     Fence instructions included in every operation
      ➔
          Default is sequential consistency (strongest guarantee)
      ➔
          Can specify acquire/release semantics for even more performance
 •
     Takeaway: atomic<> provides portable and language-standard
     way to develop lock-free algorithms on any platform and OS
      ➔
          https://www.youtube.com/watch?v=ZQFzMfHIxng
 •
     For the exam: just know atomic<> exists and provides
      ➔
          load() store() ++ and --
     #include <atomic>
     atomic<int> i(0);

     void thread1() {
         …
         i.store(42,memory_order_release);
     }

     void thread2() {
         int j=i.load(memory_order_acquire);
         …
     }
````

## p. 37: Condition variables

![page 37](pages/p037.jpg)

````text
Condition variables
 Condition variables
 •
     In multi-threaded programs we may have dependencies
     among threads

 •
     A dependency can come from the fact that a thread must wait
     for another one to complete its current operation
     ➔
       Different from a mutex use case, where waiting is undesirable but
       necessary to prevent race conditions
     ➔
       This waiting must be inexpensive, i.e., the waiting thread must
       consume no CPU time, since not performing any useful work

 •
     In such a case we need a mechanism to...
     ➔
       Explicitly block a thread
     ➔
       Put the thread into a waiting queue
     ➔
       Notify the thread when the condition leading to its block has
       changed
````

## p. 38: Condition variables

![page 38](pages/p038.jpg)

````text
Condition variables
 •
       C++ provides the class std::condition_variable
       ➔
           Definition: #include <condition_variable>

     Member function                     Description

                                         Blocks the thread until another thread wakes it up.
     wait(unique_lock<mutex> &)          The Lockable object is unlocked for the duration of
                                         the wait(...)

     wait_for(
                                         Blocks the thread until another thread wakes it up,
       unique_lock<mutex> &,
                                         or a time span has passed.
       const chrono::duration<..> t)

     notify_one()                        Wake up one of the waiting threads.

                                         Wake up all the waiting threads. If no thread is
     notify_all()
                                         waiting do nothing.
````

## p. 39: Condition variable example

![page 39](pages/p039.jpg)

````text
Condition variable example
 •
     Example: myThread is waiting for main to complete the read
     from standard input

                                      int main() {
                                          thread t(myThread);
                                          string s;

                                          cin >> s; //Read from stdin

                                          {
                                              unique_lock<mutex> lck(m);
                                              shared = s;
                                              cv.notify_one();
                                          }
                                          t.join();
                                      }
````

## p. 40: Outline

![page 40](pages/p040.jpg)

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
