# Sequential vs. parallel programming

Deck: Multi-threaded programming in C++ (`2_threads.pdf`), pages 61-63.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 61: Sequential vs. parallel programming

![page 61](pages/p061.jpg)

````text
Sequential vs. parallel programming
 •
     Example: Fibonacci parallel implementation
 void parallelExecutor(const vector<function<void ()>>& tasks) {
     vector<thread>> threads;
     for(auto& f : tasks) threads.push_back(thread(f));
     for(auto& t : threads) t.join();
 }

 void fibImpl(int n, int& result) {
     if(n <= 1) {
         result = 1;
     } else {
         int a,b;
         parallelExecutor({ [&](){ fibImpl(n-1,a); }, [&](){ fibImpl(n-2,b); } });
         result = a + b;
     }
 }

 // Return the n'th Fibonacci number
 int parallelFibonacci(int n) {
     int result;
     fibImpl(n,result);
     return result;
 }
````

## p. 62: Sequential vs. parallel programming

![page 62](pages/p062.jpg)

````text
Sequential vs. parallel programming
 •
     Which Fibonacci version do you expect to run faster?
````

## p. 63: Sequential vs. parallel programming

![page 63](pages/p063.jpg)

````text
Sequential vs. parallel programming
 •
     Which Fibonacci version do you expect to run faster?
 •
     The presented parallel implementation is likely to be much worse
     than the sequential one, even on multi-core hardware due to
     overheads
 •
     For each iteration of the Fibonacci algorithm a thread is created,
     which is an expensive operation
     ➔
         System call to the OS, the allocation of a stack, new thread in the
         scheduler data structures, context switches
     ➔
         All these operations are justified only if threads perform significant work,
         while the fibonacci code only does a single addition operation

 •
     The sequential version would only...
     ➔
         Allocate a certain number of stack frames, in case of recursive
         implementation
     ➔
         Loop to execute an addition and an assignment operation
 •
     Sometimes it can be very difficult to exploit parallelism
````
