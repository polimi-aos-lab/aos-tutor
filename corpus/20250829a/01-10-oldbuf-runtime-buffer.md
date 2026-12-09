# 10              oldbuf = runtime->buffer;

Deck: 20250829a (`20250829a.pdf`), pages 1-4.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20250829a

![page 1](pages/p001.jpg)

````text
                                     Advanced Operating Systems - Part A, August 29, 2025

                                              Exercises and solutions
     Exercise 1 — General purpose operating systems and the Linux kernel (Points 15)

     Question 1.1 (Points 5)
     Select the correct answer in the following quiz on general knowledge of operating systems. 0 correct answers will
     get you a D, up to two 2 correct answers will get you C, up to 4 you’ll get a B, above that you’ll get an A.

     Solution
       1. What is a primary concern when employing compare-and-swap operations?

                •  Avoiding the problem where old values are mistakenly seen as unchanged.

       2. In which context do work queues in the Linux kernel typically execute tasks?

                •  In process context to allow sleeping

       3. Linux Kernel-level threads are characterized by…

                •  Sharing the same address space with hardware interrupts

       4. Concerning ACPI, which of the following is true?

                •  There is a one to many relation between G states and S states

       5. A task running on CPU n gets preempted while it is modifying the per-cpu structures

                •  It is an error to have preemption enabled while modifying per-cpu structures

       6. In Total Store Order (TSO) memory consistency used by x86 processors, what mechanism is employed to
          manage memory writes?

                •  Writes are managed via a local write queue which temporarily holds the information before visibility.

     Question 1.2 (Points 5)
     Assume a global runtime variable in the kernel with the following structure

1    struct snd_rawmidi_runtime {
2        // [..]
3        unsigned char *buffer; /* buffer for MIDI data */
4        size_t buffer_size; /* size of buffer */
5        size_t appl_ptr;    /* application pointer */
6        size_t hw_ptr;      /* hardware pointer */
7        size_t avail_min;   /* min avail for wakeup */
8        size_t avail;       /* max used buffer for wakeup */
9        // [..]
10       spinlock_t lock;
11       // [..]
12   };

       And assume that the following two functions can be invoked concurrently by two threads:

1    int snd_rawmidi_output_params(struct snd_rawmidi_substream *substream,
2                      struct snd_rawmidi_params * params)
3    {
4        // [..]
5        if (params->buffer_size != runtime->buffer_size) {
6            newbuf = kmalloc(params->buffer_size, GFP_KERNEL); // [3]
7            if (!newbuf)
8                return -ENOMEM;
9            spin_lock_irq(&runtime->lock); // [1]
````

## p. 2: 10              oldbuf = runtime->buffer;

![page 2](pages/p002.jpg)

````text
10              oldbuf = runtime->buffer;
11              runtime->buffer = newbuf;
12              runtime->buffer_size = params->buffer_size;
13              runtime->avail = runtime->buffer_size;
14              runtime->appl_ptr = runtime->hw_ptr = 0;
15              spin_unlock_irq(&runtime->lock);
16              kfree(oldbuf); // [3]
17         }
18         // [..]
19   }
20

21   static long snd_rawmidi_kernel_write1(struct snd_rawmidi_substream *substream,
22     const unsigned char __user *userbuf, const unsigned char *kernelbuf, long count) {
23       // [..]
24               spin_unlock_irqrestore(&runtime->lock, flags); // [1]
25               if (copy_from_user(runtime->buffer + appl_ptr,
26                          userbuf + result, count1)) {
27                   spin_lock_irqsave(&runtime->lock, flags);
28                   result = result > 0 ? result : -EFAULT;
29                   goto __end;
30               }
31               spin_lock_irqsave(&runtime->lock, flags); // [2]
32       // [..]
33

34   }

       Describe any race condition that might arise (with an interleaving of the two threads that might cause it) and the
     effects that it might have. Note: the interleaving is mandatory, otherwise the answer will be considered as D; you
     don’t have to reproduce all the instructions, just the most relevant ones. For not relevant instructions use the three
     dots ....
       The following is an example:

     T1                                   T2
     spin_lock(lock)
     ...
     a = 1
     ...
     spin_unlock(lock)
                                 spin_lock(lock)
                                 ...
                                 local = a
                                 ...
                                 spin_unlock(lock)

     Solution
     T1                                                              T2
     spin_lock_irq(&runtime->lock);
     oldbuf = runtime->buffer
     ...                                                             spin_unlock_irqrestore(&runtime->lock, flags);
     spin_unlock_irq(&runtime->lock);
     kfree(oldbuf);
     ...                                                             if (copy_from_user(runtime->buffer...))
                                                                     ...

         Here you get a memory corruption as copy_from_user might be writing into a deleted buffer

     Question 1.3 (Points 3)
     Describe why shadow page tables are necessary in software-based virtualization
````

## p. 3: Solution

![page 3](pages/p003.jpg)

````text
Solution
See course notes.

Question 1.4 (Points 2)
Describe why memory-mapped I/O has gained importance over port-based I/O

Solution
See course notes.

Exercise 2 — Embedded and RTOS programming (Points 7)

Question 2.1 (Points 7)
You are trying to optimize the following program which takes 3.4 seconds to complete. Every function called from
main() has been annotated with execution times:

list<int> readFromFile(const string& fileName);
void writeToFile(const string& fileName,
                 const list<int>& data1,
                 const list<int>& data2,
                 const list<int>& data3);
list<int> processing1(const list<int>& data);
list<int> processing2(const list<int>& data);
list<int> processing3(const list<int>& data);

int main(int argc, char *argv[]) {
    if(argc != 3) return 1;
    auto inputData = readFromFile(argv[1]);       //Takes 0.2 second
    auto output1 = processing1(inputData);        //Takes 1   second
    auto output2 = processing2(inputData);        //Takes 1   second
    auto output3 = processing3(inputData);        //Takes 1   second
    writeToFile(argv[2],output1,output2,output3); //Takes 0.2 second
    return 0;
}

  Given the following assumptions:

   • the overhead of creating threads and passing data to threads is negligible

   • the only limit to parallelization are explicit data dependencies. In particular, note that functions (processing*())
     do not share any data in their body

   Is it possible to rewrite the program so that it takes less than 1.5 seconds to complete? Motivate your answer by
listing all the assumptions you make, and if needed, rewrite the program so that it achieves the desired execution
time.

Solution
  1. Yes. By executing in parallel the three processing tasks:

      (a) After data is read from the file (t=0.2s)
      (b) the three processing tasks can execute in parallel on three cores since the only data they depend on is
          the data read from the file (note that each processing task is guaranteed not to modify the input list as it
          is passed by const reference!), (t=1.2s),
      (c) an then the output data can be written to the file (t=1.4s), thus meeting the goal with 0.1s slack.

  2. At least three available cores are needed as each processing tasks takes 1s thus it’s not possible to meet the
     1.5s goal unless all three run in parallel.
````

## p. 4: 1    int main(int argc, char *argv[]) {

![page 4](pages/p004.jpg)

````text
1    int main(int argc, char *argv[]) {
2        if(argc != 3) return 1;
3        auto inputData = readFromFile(argv[1]);
4        list<int> output1, output2, output3;
5        thread t1([&](){ output1 = processing1(inputData); });
6        thread t2([&](){ output2 = processing2(inputData); });
7        thread t3([&](){ output3 = processing3(inputData); });
8        t1.join();
9        t2.join();
10       t3.join();
11       writeToFile(argv[2],output1,output2,output3);
12       return 0;
13   }
14

15   void run1(list<int>* out, const list<int>& in) { *out = processing1(in); }
16   void run2(list<int>* out, const list<int>& in) { *out = processing2(in); }
17   void run3(list<int>* out, const list<int>& in) { *out = processing3(in); }
18

19   int main(int argc, char *argv[]) {
20       if(argc != 3) return 1;
21       auto inputData = readFromFile(argv[1]);
22       list<int> output1, output2, output3;
23       thread t1(run1, &output1, inputData);
24       thread t2(run2, &output2, inputData);
25       thread t3(run3, &output3, inputData);
26       t1.join();
27       t2.join();
28       t3.join();
29       writeToFile(argv[2],output1,output2,output3);
30       return 0;
31   }
````
