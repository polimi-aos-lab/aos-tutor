# Joining threads

Deck: Multi-threaded programming in C++ (`2_threads.pdf`), pages 11-20.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 11: Joining threads

![page 11](pages/p011.jpg)

````text
Joining threads
 •
     If the thread class destructor is called while the thread is still
     alive (and not detached), it terminates the entire process
      ➔
          Always join your threads, or alternatively, detach them

     #include <iostream>
     #include <thread>
     using namespace std;

     void fun(const string& s) {
         for(int i=0; i<10; i++) {
             cout << s << “\n”;
             this_thread::sleep_for(500ms);
         }
     }

     int main() {
         thread t(fun, “world”);
         fun(“hello”);
         t.join();
     }
````

## p. 12: Sharing variables

![page 12](pages/p012.jpg)

````text
Sharing variables
 Threads in a process share the same address space
 •
     What does this program print?
     #include <iostream>
     #include <thread>
     using namespace std;

     int sharedVariable=0;

     void fun() {
        for(int i=0; i<1000000; i++) sharedVariable++;
     }

     int main() {
        thread t(fun);
        for(int i=0; i<1000000; i++) sharedVariable--;
        t.join();
        cout << "sharedVariable=" << sharedVariable << "\n";
     }
````

## p. 13: Sharing variables

![page 13](pages/p013.jpg)

````text
Sharing variables
 •
     We expect sharedVariable to be equal 0, however...

     $$ ./thread_test
        ./thread_test
     sharedVariable=-313096
      sharedVariable=-313096
     $$ ./thread_test
        ./thread_test
     sharedVariable=-995577
      sharedVariable=-995577
     $$ ./thread_test
        ./thread_test
     sharedVariable=117047
      sharedVariable=117047
     $$ ./thread_test
        ./thread_test
     sharedVariable=116940
      sharedVariable=116940
     $$ ./thread_test
        ./thread_test
     sharedVariable=-647018
      sharedVariable=-647018

 •
     How is this possible? Each thread performed exactly one
     million ++/--, and yet the end result is not 0
````

## p. 14: Race conditions

![page 14](pages/p014.jpg)

````text
Race conditions
 •
     The scheduler can preempt a thread at any time
     ➔
         To be more precise, in between any two assembly instructions
 •
     Under-the-hood: assembly code of increment/decrement
     instructions
          //sharedVariable++
          //sharedVariable++
         movl
         movl sharedVariable(%rip),
                sharedVariable(%rip), %eax
                                      %eax
         addl
         addl $1,
                $1, %eax
                    %eax
         movl
         movl %eax,
                %eax, sharedVariable(%rip)
                      sharedVariable(%rip)
         //sharedVariable--
         //sharedVariable--
         movl
         movl sharedVariable(%rip),
                sharedVariable(%rip), %eax
                                      %eax
         subl
         subl $1,
                $1, %eax
                    %eax
         movl
         movl %eax,
                %eax, sharedVariable(%rip)
                      sharedVariable(%rip)

 •
     Increment (++) and decrement (--) are not atomic operations
 •
     ++ and -- is just an example of how subtle the issue can be
     ➔
         When threads execute entire algorithms on shared variables, the
         issue can only get worse
````

## p. 15: Possible executions

![page 15](pages/p015.jpg)

````text
Possible executions
 •
     Why could the state of a shared variable become inconsistent?
 Threads are subject to scheduling and concurrent
 executions
     ➔
         The scheduler can interrupt any thread at any moment to give the
         CPU to other threads or processes, reordering how threads
         execute
     ➔
         In multicore CPUs, multiple threads can execute in parallel
 •
     The effect is the same: the order of execution of instructions in
     different threads is unpredictable

 This leads to the concept of possible executions
 •
     Every time you run a concurrent software the instructions of
     different threads interleave in only one of the many possible ways
 •
     It is unpredictable which one, though
````

## p. 16: Possible executions

![page 16](pages/p016.jpg)

````text
Possible executions
 In general, we want concurrency:
 •
     To run as fast as possible we want our threads to be executed in parallel
     on multiple cores
 •
     Again, to run as fast as possible, we want to put as little constraints on
     the OS scheduler algorithm as possible
     ➔
         To schedule tasks as productively as possible

 But only when accessing shared variables, we want to limit
 all possible executions to only those that produce a correct
 output
 •
     We need mechanisms to protect critical sections
 •
     Only up to one thread should be allowed to enter the critical section at
     any give time
     ➔
         If a second thread wishes to enter, it shall wait until the thread currently in
         the the critical section exits the critical section
````

## p. 17: Mutex

![page 17](pages/p017.jpg)

````text
Mutex
 •
     The mutex is a widespread synchronization primitive provided
     to perform mutual exclusive access to data
 •
     C++ provides the class std::mutex
     ➔
         Definition: #include <mutex>

         Member function    Description

                            Locks the mutex. If already locked, the thread
         lock()
                            blocks.

         try_lock()         Try to lock the mutex. If already locked, returns.

         unlock()           Unlock the mutex.
````

## p. 18: Mutual exclusion

![page 18](pages/p018.jpg)

````text
Mutual exclusion
 •
     Example: simple protection of a critical section

     #include <iostream>
     #include <thread>                    int main() {
     #include <mutex>                         thread t(fun);
     using namespace std;
                                              for(int i=0; i<1000000; i++) {
     int sharedVariable=0;                        myMutex.lock();
     mutex myMutex;                               sharedVariable--;
                                                  myMutex.unlock();
     void fun() {                             }
         for(int i=0; i<1000000; i++) {       t.join();
             myMutex.lock();                  cout << "sharedVariable="
             sharedVariable++;                     << sharedVariable << "\n";
             myMutex.unlock();            }
         }
     }
````

## p. 19: How does a mutex work?

![page 19](pages/p019.jpg)

````text
How does a mutex work?
 Internally, a mutex uses
 •
     the architecture atomic instructions
     ➔
         to resolve the possibility of multiple threads attempting a lock
         concurrently on multiple cores
     ➔
         Only one thread will get the lock
 •
     The architecture fence instructions
     ➔
         to make sure the code after the mutex lock accesses the most up-
         to-date version of the shared variables even on architectures with
         relaxed memory models
 •
     A queue data structure
     ➔
         All threads attempting to lock an already locked mutex will queue
         up and will enter the critical section one after the other when the
         thread currently locking the mutex unlocks it
 •
     The kernel’s syscalls to block and wakeup threads
     ➔
         So threads waiting in the queue don’t consume CPU spinning
````

## p. 20: Mutual exclusion

![page 20](pages/p020.jpg)

````text
Mutual exclusion
 From a theoretical point of view, synchronization
 primitives such as mutexes solve the problem
 •
     However, they create another one: programmers must use
     them correctly

 Writing concurrent code is hard
 •
     Testing doesn’t help, some race conditions occur so rarely that
     can stay unnoticed for a long time
 •
     Modern threading API such as C++ threads do help
 •
     But it is important to learn how to write concurrent code
     ➔
         Requires developing a forma mentis of thinking about possible
         execution interleaving
     ➔
         In these slides we’ll see common pitfalls to watch out for
     ➔
         Is a fundamental skill also when writing kernel-space code
````
