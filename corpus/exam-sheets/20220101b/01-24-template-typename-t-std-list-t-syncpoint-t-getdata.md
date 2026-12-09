# 24   template <typename T> std::list<T> SyncPoint<T>::getData() {

Deck: 20220101b (`20220101b.pdf`), pages 1-2.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20220101b

![page 1](pages/p001.jpg)

````text
                                 Advanced Operating Systems - Part B, January 1st 2022

                                           Exercises and solutions
     Exercise 1 — Multithreaded programming (Points 8)

     You are asked to complete the following C++ template class named SyncPoint:

1    #include <list>
2

3    template <typename T> class SyncPoint {
4    public:
5       void addData(T data);
6       std::list<T> getData();
7       //Complete the rest of the class body and implementation
8    };

     such that both methods can be called by one or more threads. addData should put the data item in an ordered
     queue. getData shall return the first three data items that have been put in the queue. If the queue contains less
     than three data items, the function shall wait until this condition is satisfied.

     Question 1.1 (Points 3)
     List here the additional member fields required to make the class behave correctly in a multi-threaded scenario.

     Question 1.2 (Points 2)
     Implement the method addData:

     Question 1.3 (Points 3)
     Implement the method getData

     Solution
1    #include <list>
2    #include <mutex>
3    #include <condition_variable>
4    #include <thread>
5    #include <iostream>
6

7    template <typename T> class SyncPoint {
8    public:
9      void addData(T data);
10     std::list<T> getData();
11

12   private:
13      const int minFill = 3;
14      std::list<T> queue;
15      std::mutex m;
16      std::condition_variable cv;
17   };
18   template <typename T> void SyncPoint<T>::addData(T data) {
19      std::unique_lock<std::mutex> lock(m);
20      queue.push_back(data);
21      if (queue.size() >= minFill)
22        cv.notify_one();
23   }
````

## p. 2: 24   template <typename T> std::list<T> SyncPoint<T>::getData() {

![page 2](pages/p002.jpg)

````text
24   template <typename T> std::list<T> SyncPoint<T>::getData() {
25     std::unique_lock<std::mutex> lock(m);
26     while (queue.size() < minFill)
27       cv.wait(lock);
28     std::list<T> result;
29     for (int i = 0; i < minFill; i++) {
30       result.push_back(queue.front());
31       queue.pop_front();
32     }
33     return result;
34   }
35

36   // to test
37

38   int main() {
39     using namespace std;
40     SyncPoint<int> sp;
41     sp.addData(1);
42     sp.addData(2);
43     sp.addData(3);
44     sp.addData(4);
45     atomic<bool> quit(false);
46

47       thread t([&] {
48         while (!quit.load()) {
49           auto r = sp.getData();
50           cout << "size=" << r.size() << endl;
51           for (int i : r)
52             cout << " " << i << endl;
53         }
54       });
55

56       this_thread::sleep_for(chrono::seconds(1));
57       quit.store(true);
58       sp.addData(5);
59       sp.addData(6);
60       t.join();
61   }
````
