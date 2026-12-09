# Mutex pitfalls: deadlocks

Deck: Multi-threaded programming in C++ (`2_threads.pdf`), pages 21-30.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 21: Mutex pitfalls: deadlocks

![page 21](pages/p021.jpg)

````text
Mutex pitfalls: deadlocks
 •
     Improper use of mutex may lead to deadlocks, a time
     unbounded blocking of one or more threads, effectively halting
     parts of the program
 •
     Let’s focus on some possible causes…
 Cause 1: Forget to unlock a mutex
     …
     mutex myMutex;
     int sharedVariable;               A function returns
     void fun(int value) {
                                       without unlocking the
         myMutex.lock();               previously locked
         if(value < 0) {               mutex
             cout << "Error\n";
             return;
         }                             Next function call will
         sharedVariable += value;
         myMutex.unlock();             result in a deadlock
     }
````

## p. 22: Mutex pitfalls: deadlocks

![page 22](pages/p022.jpg)

````text
Mutex pitfalls: deadlocks
 Cause 2: Unexpected function termination

     …
     mutex myMutex;                       Code throwing
     int sharedVariable;                  exceptions
     void fun(int value) {                (as new could do)
         myMutex.lock();                  may lead to exit
          int *var = new int;             the function leaving
          ...                             the mutex locked
          SharedVariable += value;
          myMutex.unlock();
     }

 •
         How we can get this one right?
````

## p. 23: RAII approach to mutex locking

![page 23](pages/p023.jpg)

````text
RAII approach to mutex locking
 RAII (Resource Acquisition Is Initialization) paradigm
 •
     Key idea: use objects to manage resources
 •
     C++ guarantees that when an object goes out of scope,
     destructor is called
     ➔
         Can make an object that locks mutex in constructor and unlocks it
         in destructor

 •
     Paradigm is generic and can be applied to any resource
     ➔
         Memory: shared_ptr class and other smart pointers
     ➔
         Files: fstream class
     ➔
         Mutexes: C++ standard library provides class unique_lock

 •
     Explicitly calling lock()/ unlock() in a C++ program is almost
     always a mistake
````

## p. 24: unique_lock example

![page 24](pages/p024.jpg)

````text
unique_lock example
 •
     Using unique_lock the mutex is always unlocked at the end of
     the critical section, programmers are protected against
     ➔
         Return statements in the middle
     ➔
         Exception-throwing code
 •
     Note the use of a scope { } to delimit the critical section
     …
     mutex myMutex;
     int sharedVariable;

     void fun(int value) {
         {
            unique_lock<mutex> lck(myMutex);
            if(value < 0)
            {
                cout << "Error\n";
                return;
            }                                  Mutex automatically
            SharedVariable += value;           unlocked in both points
         }
     }
````

## p. 25: Mutex pitfalls: more deadlocks

![page 25](pages/p025.jpg)

````text
Mutex pitfalls: more deadlocks
 Deadlocks and indefinitely blocking
   Cause 3: Nested function calls locking the same mutex
  …
  mutex myMutex;
  int sharedVariable;

  void func2() {
     unique_lock<mutex> lck(myMutex);
                                         Indefinitely block if
     doSomething2();                     called by func1()
  }

  void func1() {
     unique_lock<mutex> lck(myMutex);
     doSomething1();
     func2();
                                        Called with the mutex
  }                                     already locked
````

## p. 26: Recursive mutexes

![page 26](pages/p026.jpg)

````text
Recursive mutexes
 •
     Solution: Recursive mutex → special mutex allowing multiple locks by
     the same thread
           …
           recursive_mutex myMutex;
           int sharedVariable;

           void func2() {
               unique_lock<recursive_mutex> lck(myMutex);
               doSomething2();
           }

           void func1() {
               unique_lock<recursive_mutex> lck(myMutex);
               doSomething1();
               func2();
           }

 •
     From a correctness prespective, all mutex should be recursive
 •
     From a performance perspective recursive mutex add higher overhead
     ➔
         Sometimes refactoring the code can be enough
````

## p. 27: Mutex pitfalls: even more deadlocks

![page 27](pages/p027.jpg)

````text
Mutex pitfalls: even more deadlocks
 Deadlocks and indefinitely blocking
 •
      Cause 4: Order of locking of multiple mutexes
     …
     mutex myMutex1;
     mutex myMutex2;

     void func2() {
         unique_lock<mutex> lck1(myMutex1);
         unique_lock<mutex> lck2(myMutex2);
         doSomething2();
     }

     void func1() {
         unique_lock<mutex> lck1(myMutex2);
         unique_lock<mutex> lck2(myMutex1);
         doSomething1();
     }

 •
      Thread1 runs func1(), locks myMutex2 and blocks on myMutex1
 •
      Thread2 runs func2(), locks myMutex1 and blocks on myMutex2
````

## p. 28: Deadlock-avoidance algorithms

![page 28](pages/p028.jpg)

````text
Deadlock-avoidance algorithms
 Introduced since C++17 with the scoped_lock class
 •
      Defined in the <mutex> header
      ➔
          Constructor takes the ownership and locks the mutexes (not just
          one) in an unspecified order that is however does not depend on
          the order in which the user passes the mutexes to the constructor
            Basically you can’t get it wrong
      ➔
          Destructor unlocks the mutexes in reverse order
     #include <mutex>
     mutex myMutex1;
     mutex myMutex2;

     void func2() {
         scoped_lock<mutex> lck(myMutex1, myMutex2);
         doSomething2();
     }
     void func1(){
         scoped_lock<mutex> lck(myMutex2, myMutex1); //Not a bug :)
         doSomething1();
     }
````

## p. 29: Even more mutex pitfalls

![page 29](pages/p029.jpg)

````text
Even more mutex pitfalls
 Only protecting some critical sections
 •
     When a shared variable is subject to concurrent accesses, all
     accesses must be protected by a critical section
     ➔
         Even a single code path accessing the shared variable without the
         mutex causes race condition
     ➔
         Watch out! C++ provides no language-based protection against
         this pitfall …
                       mutex myMutex;
                       int sharedVariable;

                       void fun(int value) {
                           myMutex.lock();
                           sharedVariable += value;
                           myMutex.unlock();
                       }

                       int main() {
                           thread t(fun);
                           sharedVariable += someFunction();
                           …
                       }
````

## p. 30: Even more mutex pitfalls

![page 30](pages/p030.jpg)

````text
Even more mutex pitfalls
 Concurrency loss
 •
     The longer a mutex is locked the higher is the loss of
     concurrency in the execution of the program
     ➔
         We accept that loss as the price to pay for correct execution...
     ➔
         … but critical sections should be kept as short as possible not to
         unduly limit concurrency
     ➔
         Watch out! C++ provides no language-based protection against
         this pitfall
      …
      mutex myMutex;
      int sharedVariable = 0;

      void myFunction()
      {
          unique_lock<mutex> lck(myMutex);
          sharedVariable++;
          cout << “The current value is: ” << sharedVariable; //Bad
          this_thread::sleep_for(500ms); //Worse!
      }
````
