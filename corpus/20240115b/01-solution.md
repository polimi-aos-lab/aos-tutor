# Solution

Deck: 20240115b (`20240115b.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20240115b

![page 1](pages/p001.jpg)

````text
                                    Advanced Operating Systems - Part B, Jan 15th, 2024

                                              Exercises and solutions
     Exercise 1 — Kernel programming (Points 8)

     A barrier is a design pattern that is utilized in the parallelization of algorithms. Its function is to facilitate synchro-
     nization between an orchestrator thread and several worker threads. This makes it easier for the orchestrator
     to prepare a batch job for all worker threads until they are all awaiting a job, then initiate them simultaneously.
     Once a worker has completed its assigned task, it can resume waiting for the next job.
     Out of the many possible barrier implementations, we will consider a barrier here that has a fixed number of
     workers, known at instantiation time. Such a barrier has two operations:

          • release(): called by the orchestrator when it has finished preparing the job. Waits until all worker threads
            are waiting for the current job. Then it wakes them up with a synchronisation primitive.

          • wait(): called by a worker thread. It is used by the workers to block until the orchestrator has finished
            preparing the current job.

     The following diagram shows a barrier with 3 workers, and the expected behavior for two jobs:

     †
     The barrier has the following API, which you must extend with appropriate fields to manage the synchronization
     correctly:

1    class Barrier {
2    public:
3        Barrier(int numWorkers);
4        void release();
5        void wait();
6        ~Barrier();
7    private:
8        // Additional fields space ↓ ↓ ↓
9

10

11

12

13        // Additional fields space ↑ ↑ ↑
14   };

     Question 1.1 (Points 4)
     Using the C++ threading and synchronization API, implement the wait() method
````

## p. 2: Solution

![page 2](pages/p002.jpg)

````text
     Solution
     See next question’s solution

     Question 1.2 (Points 4)
     Implement the release() method

     Solution
1    #include <mutex>
2    #include <condition_variable>
3

4    class Barrier {
5    public:
6      Barrier(int numWorkers) : numWorkers(numWorkers) {}
7      void release();
8      void wait();
9      ~Barrier() {}
10

11     //Make class noncopyable
12     Barrier(const Barrier &) = delete;
13     Barrier &operator=(const Barrier &) = delete;
14

15   private:
16      const int numWorkers;
17      int waiting = 0;
18      std::mutex m;
19      std::condition_variable cvWorkers, cvOrchestrator;
20   };
21

22   void Barrier::wait() {
23     std::unique_lock<std::mutex> l(m);
24     waiting++;
25     if (waiting >= numWorkers)
26       cvOrchestrator.notify_one();
27     cvWorkers.wait(l);
28   }
29

30   void Barrier::release() {
31     std::unique_lock<std::mutex> l(m);
32     while (waiting < numWorkers)
33       cvOrchestrator.wait(l);
34     cvWorkers.notify_all();
35     waiting = 0;
36   }

     This is simply a test of the barrier. It was not part of the requirements, of course, but if you wish to test your
     implementation, this is an good method:

1    #include <vector>
2    #include <thread>
3    #include <chrono>
4    #include <random>
5    #include "Barrier.h"
6    #include <iostream>
````

## p. 3: 8    void waitForRandomMilliseconds(int min, int max) {

![page 3](pages/p003.jpg)

````text
8    void waitForRandomMilliseconds(int min, int max) {
9      std::random_device rd;
10     std::mt19937 gen(rd());
11     std::uniform_int_distribution<> dis(min, max);
12     int milliseconds = dis(gen);
13     std::this_thread::sleep_for(std::chrono::milliseconds(milliseconds));
14   }
15

16   const int nRounds = 4;
17

18   void worker(Barrier &barrier, const int id) {
19     for (int round = 0; round < nRounds; ++round) {
20       std::cout << "tid " << id << " : WAIT" << std::endl;
21       // Wait on the barrier
22       barrier.wait();
23       std::cout << "tid " << id << " : START" << std::endl;
24       waitForRandomMilliseconds(10, 100);
25       std::cout << "tid " << id << " : END" << std::endl;
26     }
27   }
28

29   int main() {
30     const int numWorkers = 5;
31     Barrier barrier(numWorkers);
32     std::vector<std::thread> threads;
33

34       // Spawn worker threads
35       for (int i = 0; i < numWorkers; ++i) {
36         threads.emplace_back(worker, std::ref(barrier), i);
37       }
38

39       // Wait for all workers to reach the barrier, then release them
40       for (int round = 0; round < nRounds; ++round) {
41         waitForRandomMilliseconds(5000, 6000);
42         barrier.release();
43         std::cout << "orc: RELEASED" << std::endl;
44       }
45

46       // Wait for all threads to finish
47       for (auto &thread : threads) {
48         thread.join();
49       }
50

51       return 0;
52   }
````
