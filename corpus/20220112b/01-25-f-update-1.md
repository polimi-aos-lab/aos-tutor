# 25       f.update(-1);

Deck: 20220112b (`20220112b.pdf`), pages 1-2.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20220112b

![page 1](pages/p001.jpg)

````text
                               Advanced Operating Systems - Part B, January 1st 2022

                                        Exercises and solutions
     Exercise 1 — Multithreaded programming (Points 8)

     Consider the following C++ class Foo that includes member functions update() and get() meant to be concur-
     rently called by multiple threads, as well as an associated main() test program.

1    #ifndef FOO_H
2    #define FOO_H
3

4    #include <mutex>
5

6    class Foo {
7    public:
8      Foo() {}
9      void update(int increment);
10     int get() {
11       std::lock_guard<std::mutex> l(m);
12       return data;
13     }
14

15   private:
16      Foo(const Foo &) = delete;
17      Foo &operator=(const Foo &) = delete;
18      std::mutex m;
19      int data;
20   };
21

22   #endif //FOO_H

1    #include "foo.h"
2    #include <thread>
3    #include <iostream>
4    using namespace std;
5

6    void Foo::update(int increment) {
7      int nonsharedData;
8      {
9        lock_guard<mutex> l(m);
10       nonsharedData = data;
11     }
12     cout << "before=" << nonsharedData << endl;
13     nonsharedData += increment;
14     {
15       lock_guard<mutex> l(m);
16       data = nonsharedData;
17     }
18     cout << "after=" << nonsharedData << endl;
19   }
20

21   Foo f;
22

23   void th() {
24     for (int i = 0; i < 1000000; i++)
````

## p. 2: 25       f.update(-1);

![page 2](pages/p002.jpg)

````text
25       f.update(-1);
26   }
27   int main() {
28     thread t(th);
29     for (int i = 0; i < 1000000; i++)
30       f.update(1);
31     t.join();
32     cout << "final=" << f.get() << endl;
33   }

     Question 1.1 (Points 8)
     State whether the class Foo is correct, or could cause race conditions; if the class is correct, state what does
     the test program print otherwise provide an example interleaving of thread preemptions that would cause a race
     condition, as well as provide a correct version of the class.

     Solution
     Despite all shared variable accesses are protected by the mutex, the actual critical section in the update() mem-
     ber function is split in two, opening the possibility for race conditions. The program is not correct, the final print
     will thus be a random unpredictable value
     A possible interleaving is as follows:

       1. Initial value of data is 0

       2. Thread 1 calls update(1), arrives as far as executing the nonsharedData+=increment; instruction and gets
          preempted

       3. Thread 2 calls update(-1) and completes the call, writing -1 to data

       4. Thread 1 is resumed and writes 1 to data

     Despite two calls update(1) and update(-1) have been completed, they did not cancel out.
     A correct version requires to not break the critical section while at the same time avoiding to put heavy unrelated
     operations such as cout inside the critical section, to prevent performance issues. This is possible by caching
     in nonshared variables the value of the data before and after, that is afterwards only used for printing and thus
     cannot create race conditions:

1    void Foo::update(int increment) {
2      int before, after;
3      {
4        lock_guard<mutex> l(m);
5        before = data;
6        data += increment;
7        after = data;
8      }
9      cout << "before=" << before << endl;
10     cout << "after=" << after << endl;
11   }
````
