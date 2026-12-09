# Solution

Deck: 20250709a (`20250709a.pdf`), pages 1-4.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20250709a

![page 1](pages/p001.jpg)

````text
                                Advanced Operating Systems - Part A, July 9, 2025

                                       Exercises and solutions
Exercise 1 — General purpose operating systems and the Linux kernel (Points 15)

Question 1.1 (Points 5)
Select the correct answer in the following quiz on general knowledge of operating systems. 0 correct answers
will get you a D, up to two 2 correct answers will get you C, up to 4 you’ll get a B, above that you’ll get an A.

Solution
  1. On a Linux kernel with the (PREEMPT_RT) patch fully enabled, a process in process context attempts to
     acquire a spinlock already held by another task. What happens?

           •  The task sleeps (blocks) until the spinlock is released and then resumes execution

  2. In a multiprocessor Linux system, a task on CPU0 has acquired spinlock A with local interrupts disabled
     and is now waiting to acquire spinlock B which has been previously acquired by CPU1 without disabling
     interrupts. Everything is going to be ok, right?

           •  No, there are specific interrupts on CPU1 might cause a deadlock

  3. In a microkernel architecture, which component is typically run in user space?

           •  Device drivers

  4. What concept is used in Linux load balancing to ensure that work is evenly distributed across CPUs while
     respecting thread priorities?

           •  Balancing based on weights and CPU usage

  5. How does KSM reduce memory usage for virtual machines?

           •  By consolidating identical memory pages into a read-only page

  6. In a Linux kernel module, a global flag integer (request_status) signals whether a request has been fully
     received. An interrupt service routine (ISR) can asynchronously change (request_status) after having pre-
     pared the data of such request in appropriate variables. A kernel thread polls this variable in a loop such
     as the following one:

  1

  2   // Global: int request_status = 0;
  3   // ISR can set request_status = 1;
  4

  5   // Kernel thread polling loop:
  6

  7   while (!READ_ONCE(request_status));
  8

  9   // Access request data

      What is a common adverse behaviour that might occur?

           •  The request data might not be updated due to missing happens-before synchronisation

Question 1.2 (Points 5)
Complete the following code so that it becomes the litmus test of a partial store order machine. Provide the
expected results for such a machine
````

## p. 2: Solution

![page 2](pages/p002.jpg)

````text
     Solution
1    unsigned register r1;
2    unsigned register r2;
3    volatile unsigned v1 = 0;
4    volatile unsigned v2 = 0;
5

6    void t1() {
7      v1 = 1;
8      v2 = 1;
9    }
10

11   void t2() {
12     r1 = v1;
13     r2 = v2;
14   }

       On a partial store order machine, stores such as those in t1 can be reversed. So you might have the following
     execution (in memory order):

     v2 ← 1
                      r1 ← v1
                      r2 ← v2
     v1 ← 1

         So, the partial store order machine is the only consistency model where you could get, as a result, r1 = 0, r2 =
     1

     Question 1.3 (Points 3)
     Discuss the enabling technologies of containerisation.

     Solution
     See course notes.

     Question 1.4 (Points 2)
     Discuss the reason for which the PFRA algorithm uses the two lists ACTIVE_FILE and INACTIVE_FILE

     Solution
     See course notes.

     Exercise 2 — Embedded and RTOS programming (Points 7)

     Question 2.1 (Points 7)
     Consider the following ConcurrentArray class

1    template<typename T, unsigned int size>
2    class ConcurrentArray {
3    public:
4        /**
5          * \param index index of the element to retrieve
6          * \return the element a the index loction in the array */
7        T get(unsigned int index) {
8             m.lock();
9             if(index>=size) throw std::range_error("Index out of bounds");
10            return array[index];
11            m.unlock();
12       }
````

## p. 3: 13

![page 3](pages/p003.jpg)

````text
13

14       /**
15         * \param index index where to store the element
16         * \param value data to store in the array at the index location
17         */
18       void set(unsigned int index, const T& value) {
19            m.lock();
20            if(index>=size) throw std::range_error("Index out of bounds");
21            array[index]=value;
22            m.unlock();
23       }
24

25       /**
26         * Atomically fill the entire array with a default value
27         * \param value data to store in all elements of the array
28         */
29       void clear(const T& defaultValue) {
30            m.lock();
31            for(unsigned int i=0;i<size;i++) set(i, defaultValue);
32            m.unlock();
33       }
34

35   private:
36       std::mutex m;
37       T array[size];
38   };

       1. Unfortunately, the ConcurrentArray class has a concurrency bug; keeping in mind that all three methods
          can be invoked by any thread, annotate the changes to the class to make it work seamlessly.

       2. What the following program is going to print? if there are multiple plausible outputs, provide all of them.

1    using namespace std;
2

3    ConcurrentArray<string, 2> foo;
4

5    void printer()
6    {
7        for(unsigned int i=0;i<2;i++) cout<<foo.get(i);
8    }
9

10   int main()
11   {
12       foo.clear("0");
13       thread t(printer);
14       foo.set(0,"a");
15       foo.set(1,"b");
16       t.join();
17   }

     Solution
     There are two issues with the class:

       1. clear() calls set() which deadlocks on a plain mutex m. It either requires refactoring to avoid locking the
          mutex twice or simply make the mutex recursive. Of course, removing locks altogether is not correct as
          clear() must be atomic!

       2. the use of m.lock() / m.unlock() is unsafe, get() and set() may throw exceptions returning from the
          function leaving the mutex locked and causing a deadlock at the next call. One can use RAII to solve this:
````

## p. 4: 1    template<typename T, unsigned int size>

![page 4](pages/p004.jpg)

````text
1    template<typename T, unsigned int size>
2    class ConcurrentArray
3    {
4    public:
5        /**
6          * \param index index of the element to retrieve
7          * \return the element a the index loction in the array
8          */
9        T get(unsigned int index)
10       {
11            std::unique_lock<std::recursive_mutex> l(m);
12            if(index>=size) throw std::range_error("Index out of bounds");
13            return array[index];
14       }
15

16        /**
17          * \param index index where to store the element
18          * \param value data to store in the array at the index location
19          */
20        void set(unsigned int index, const T& value)
21        {
22             std::unique_lock<std::recursive_mutex> l(m);
23             if(index>=size) throw std::range_error("Index out of bounds");
24             array[index]=value;
25        }
26

27        /**
28          * Atomically fill the entire array with a default value
29          * \param value data to store in all elements of the array
30          */
31        void clear(const T& defaultValue)
32        {
33             std::unique_lock<std::recursive_mutex> l(m);
34             for(unsigned int i=0;i<size;i++) set(i, defaultValue);
35        }
36

37   private:
38       std::recursive_mutex m;
39       T array[size];
40   };

        The setting of the array values to a,b happens concurrently with the printing so the output is unpredictable and
     it could be one of these 4 outcomes:

     00
     0b
     a0
     ab
````
