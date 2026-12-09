# Solution

Deck: 20230622b (`20230622b.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20230622b

![page 1](pages/p001.jpg)

````text
                             Advanced Operating Systems - Part A, June 22nd, 2023

                                       Exercises and solutions
Exercise 1 — Kernel programming (Points 8)

Unix-like operating systems provide access to random numbers through the a special device usually accessible
through /dev/random. This file only supports reading and allows to read an arbitrary amount of random bytes. A
hardware architecture includes a hardware random number generator peripheral accessible though the following
registers:

                                Offset        Identifier              Name
                           0xFE400000         HARDWARE_RNG_CFG        RNG Control Register
                           0xFE400004         HARDWARE_RNG_DATA       RNG Data Register

   • HARDWARE_RNG_CFG register

        – Absolute Address: 0xFE400000
        – Base Offset: 0xFE400000
        – Size: 0x1

                                       Bits     Identifier   Access    Reset   Name
                                          0     EN           rw          0x0   —
                                          1     BUSY         r           0x0   —

        – EN field. Peripheral enable bit. Writing 1 turns on the peripheral, writing 0 turns it off.
        – BUSY field. Set to 1 by the hardware after every time random data is read from the DATA register. It is
          cleared by hardware after a short time when a new random data is ready to be read.

   • HARDWARE_RNG_DATA register

        – Absolute Address: 0xFE400004
        – Base Offset: 0xFE400004
        – Size: 0x4

                                      Bits      Identifier   Access    Reset   Name
                                      31:0      RDATA        r           0x0   —

        – RDATA field. This read-only register is a 32 bit register where random data can be read as soon as the
          BUSY bit is 0. If the BUSY bit is 1 it is necessary to wait until it return to 0.

Question 1.1 (Points 4)
Write data structures and macros which could be used to access these peripheral registers, by a C/C++ coded
program, using a syntax similar to HARDWARE_RNG->CFG, etc.

Solution
Question 1.2 (Points 4)
Implement /dev/random in Miosix using the provided hardware random number generator using polling to handle
the BUSY bit. Efficient implementations that try to reduce the polling time to read a given number of random bytes
will be evaluated better.
````

## p. 2: Solution

![page 2](pages/p002.jpg)

````text
     Solution
1    struct RngRegs {
2       volatile unsigned int CFG;
3       unsigned char gap[3];
4       volatile unsigned int DATA;
5    };
6

7    #define HARDWARE_RNG ((RngRegs *)0xfe400000)
8

9    class RandomDriver {
10   public:
11     RandomDriver() { HARDWARE_RNG->CFG = 1 << 0; }
12

13     ssize_t readBlock(void *buffer, size_t size, off_t where) {
14       if (size < 1)
15         return 0;
16       unique_lock<mutex> l(m);
17       size_t remaining = size;
18

19       /* The following #ifdef is optional, see the note at the end */
20   #ifdef NO_UNALIGNED_ACCESSES
21       if (buffer & 0b11) //Unaligned pointer?
22       {
23          auto *firstbuf = reinterpret_cast<char *>(buffer);
24          while (HARDWARE_RNG->CFG & 1 << 1)
25            ;
26          unsigned int first = HARDWARE_RNG->DATA;
27          while (remaining > 0 && firstbuf & 0b11) {
28            *firstbuf++ = first & 0xff;
29            first >>= 8;
30            remaining--;
31          }
32          buffer = firstbuf;
33       }
34   #endif
35

36       auto *buf = reinterpret_cast<unsigned int *>(buffer);
37       for (; remaining >= 4; remaining -= 4) {
38         while (HARDWARE_RNG->CFG & 1 << 1)
39           ;
40         *buf++ = HARDWARE_RNG->DATA;
41       }
42       if (remaining > 0) {
43         //size not divisible by 4, we need up to 3 bytes
44         auto *lastbuf = reinterpret_cast<char *>(buf);
45         while (HARDWARE_RNG->CFG & 1 << 1)
46           ;
47         unsigned int last = HARDWARE_RNG->DATA;
48         while (remaining > 0) {
49           *lastbuf++ = last & 0xff;
50           last >>= 8;
51           remaining--;
52         }
53       }
54       return size;
````

## p. 3: 55     }

![page 3](pages/p003.jpg)

````text
55     }
56

57     ssize_t writeBlock(const void *buffer, size_t size, off_t where) {
58       return -EINVAL;
59     }
60

61   private:
62      mutex m;
63   };
64

65   devFs->addDevice("random", intrusive_ref_ptr<Device>(new RandomDriver));

       NOTE: the hardware RNG gives us an unsigned int at a time, so we actually get 4 bytes, but the the OS inter-
     face is character-oriented so there’s some work to do to get the best possible speed. Assuming the processor
     architecture supports unaligned memory accesses we can write 4 bytes at a time till either we completed the
     request or we need to read less than 4 bytes, then we handle the last bytes separately in a post-loop. If running
     on an architecture without unaligned memory accesses, then a pre-loop is required to align the pointer first. If
     you didn’t know about unaligned memory accesses, don’t worry, you probably just wrote the code without the
     pre-loop without thinking about it, and you will not be penalized, but today you learnt something new.
````
