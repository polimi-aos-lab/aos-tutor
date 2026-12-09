# Userspace concurrency course examples/common

Repository: https://github.com/polimi-aos-lab/aos-concurrency.git, directory `Userspace concurrency course examples/common`.

## Userspace concurrency course examples/common/active_object.cpp

````cpp

#include "active_object.h"

using namespace std;

ActiveObject::ActiveObject() : quit(false), t(&ActiveObject::run, this) {}

ActiveObject::~ActiveObject()
{
    if(quit.load()) return; //For derived classes
    quit.store(true);
    t.join();
}
````

## Userspace concurrency course examples/common/active_object.h

````cpp
#pragma once

#include <atomic>
#include <thread>

class ActiveObject
{
public:
    ActiveObject();
    
    virtual ~ActiveObject();
    
private:
    virtual void run()=0;
    
    ActiveObject(const ActiveObject &)=delete;
    ActiveObject& operator=(const ActiveObject &)=delete;
protected:
    std::atomic<bool> quit;
    std::thread t;
};
````

## Userspace concurrency course examples/common/reactor.cpp

````cpp

#include "reactor.h"

using namespace std;

static void doNothing() {}

void Reactor::pushTask(function<void ()> func)
{
    tasks.put(func);
}

Reactor::~Reactor()
{
    quit.store(true);
    pushTask(&doNothing);
    t.join(); // Variable t of type thread derived from ActiveObject
}

void Reactor::run()
{
    while(!quit.load()) tasks.get()(); // Get a function and call it
}
````

## Userspace concurrency course examples/common/reactor.h

````cpp
#pragma once

#include <functional>
#include "synchronized_queue.h"
#include "active_object.h"

class Reactor: public ActiveObject
{
public:
    void pushTask(std::function<void ()> func);

    virtual ~Reactor();

private:
    virtual void run();

    SynchronizedQueue<std::function<void ()>> tasks;
};
````

## Userspace concurrency course examples/common/synchronized_queue.h

````cpp
#pragma once

#include <list>
#include <mutex>
#include <condition_variable>

template<typename T>
class SynchronizedQueue
{
public:
    SynchronizedQueue() {}
    
    void put(const T & data);
    
    T get();
    
    size_t size() const;

private:
    SynchronizedQueue(const SynchronizedQueue &)=delete;
    SynchronizedQueue & operator=(const SynchronizedQueue &)=delete;
    
    std::list<T> queue;
    mutable std::mutex myMutex;
    std::condition_variable myCv;
};

template<typename T>
void SynchronizedQueue<T>::put(const T& data)
{
    std::unique_lock<std::mutex> lck(myMutex);
    queue.push_back(data);
    myCv.notify_one();
}
template<typename T>
T SynchronizedQueue<T>::get()
{
    std::unique_lock<std::mutex> lck(myMutex);
    while(queue.empty()) myCv.wait(lck);
    T result=queue.front();
    queue.pop_front();
    return result;
}

template<typename T>
size_t SynchronizedQueue<T>::size() const
{
    std::unique_lock<std::mutex> lck(myMutex);
    return queue.size();
}
````

## Userspace concurrency course examples/common/thread_pool.cpp

````cpp

#include "thread_pool.h"

static void doNothing() {}

ThreadPool::ThreadPool(int nr_threads) : done(false)
{
    if(nr_threads <= 0) thread_count = std::thread::hardware_concurrency();
    else thread_count = nr_threads;
    for(unsigned int i=0; i < thread_count; ++i)
        threads.push_back(std::thread(&ThreadPool::worker_thread, this));
}

ThreadPool::~ThreadPool()
{
    done.store(true);
    for(unsigned int i=0; i < thread_count; ++i) pushTask(&doNothing);
    for(auto& th: threads) th.join();
}

void ThreadPool::worker_thread()
{
    while(!done) work_queue.get()(); //Get a function and call it   
}
````

## Userspace concurrency course examples/common/thread_pool.h

````cpp
#pragma once

#include <atomic>
#include <functional>
#include <mutex>
#include <thread>
#include <vector>
#include "synchronized_queue.h"

class ThreadPool
{
public:
    ThreadPool(int nr_threads = 0);

    virtual ~ThreadPool();

    void pushTask(std::function<void ()> func)
    {
        work_queue.put(func);
    }

    int getWorkQueueLength()
    {
        return work_queue.size();
    }

private:
    ThreadPool(const ThreadPool&)=delete;
    ThreadPool& operator=(const ThreadPool&)=delete;

    void worker_thread();

    std::atomic<bool> done;              // Thread pool status
    unsigned int thread_count;           // Thread pool size
    SynchronizedQueue<std::function<void()>> work_queue;
    std::vector<std::thread> threads;    // Worker threads
};
````
