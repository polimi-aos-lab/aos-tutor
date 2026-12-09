# 9    static struct timer_list custom_timer;

Deck: 20240722b (`20240722b.pdf`), pages 1-4.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 20240722b

![page 1](pages/p001.jpg)

````text
                                  Advanced Operating Systems - Part B, August 31st, 2023

                                              Exercises and solutions
    Exercise 1 — Kernel programming (Points 8)

    A Linux embedded system has one led connected to PIN n. 0 of a 8-port GPIO (general purpose input/output)
    peripheral. The GPIO peripheral has the following memory mapped registers:

          • GPIOA_DIR, at address 0x50001000 is an 8 bit register that controls the direction of each of the 8 GPIO pins.
            Writing 1 configures GPIO pin as input, allowing software to read the logic level of whatever is attached to
            the GPIO, while writing 0 configures the GPIO pin as output, allowing the software to impose a logic level
            on the corresponding pin.

          • GPIOA_PORT, at address 0x50001001 is an 8 bit register reading/controlling the actual values of the GPIO
            pins (one bit for each pin). If the corresponding GPIO direction bit is configured as input, reading a bit
            allows to query the logic level of the pin, and writing has no effect. If the direction bit is configured as
            output, writing to this register drives the pin with the desired logic level and reading just reads back the last
            set value.

    To turn on the led, a logic level 1 is asserted on the corresponding GPIO port, while to turn it off the corresponding
    value is 0.
    You are asked to write a Linux module driver that flashes the led every second.

    Question 1.1 (Points 4)
    For managing timer events you are going to use the Linux kernel timer API; Note that these timers are not periodic
    by default. The API is the following:

          • Each timer has type timer_list and the callback invoked when it elapses is set up by using a setup_timer()
            function:

      1     void setup_timer(struct timer_list *timer,
      2                     void (*func)(struct timer_list *), int flags); // use flags = 0

          • To modify and/or set the absolute expiration time in jiffies of the timer you must use

      1     extern int mod_timer(struct timer_list *timer, unsigned long expires);

          • You can convert milliseconds to jiffies with “msecs_to_jiffies(period_in_ms)”

    Now the actual question: complete the following functions (and appropriate definitions to make them work):

          • a function static void set_gpio_direction(int pin, int is_input) to set the direction of the corre-
            sponding bit of the port

          • a function static int write_gpio_pin(int pin, int value) to write the least significant bit of value
            into pin.

          • the timer function callback that is periodically invoked (timer_callback) and that must print the message
            as indicated above.

1

2   #define GPIOA_BASE_ADDRESS 0x50001000
3   #define GPIOA_DIR_OFFSET   0x00
4   #define GPIOA_PORT_OFFSET 0x01
5

6   #define TIMER_INTERVAL_MS 1000 // 1 second
7

8   static void __iomem *gpioa_base;
````

## p. 2: 9    static struct timer_list custom_timer;

![page 2](pages/p002.jpg)

````text
9    static struct timer_list custom_timer;
10

11   static void set_gpio_direction(int pin, int is_input) {
12

13

14

15

16   }
17

18   // use the least significant bit of value for writing into the pin
19   static int write_gpio_pin(int pin, int value) {
20

21

22

23   }
24

25   static void timer_callback(struct timer_list *timer) {
26

27

28

29

30

31

32   }

     Solution
     See next question’s solution

     Question 1.2 (Points 4)
     Complete the initialisation function of the driver

1    static int __init my_module_init(void) {
2

3

4

5

6

7

8

9

10   }

     Solution
1    #include "asm-generic/iomap.h"
2    #include <linux/init.h>
3    #include <linux/io.h>
4    #include <linux/ioport.h>
5    #include <linux/kernel.h>
6    #include <linux/module.h>
7    #include <linux/timer.h>
8

9    #define GPIOA_BASE_ADDRESS 0x50001000
10   #define GPIOA_DIR_OFFSET 0x00
````

## p. 3: 12

![page 3](pages/p003.jpg)

````text
12

13   #define TIMER_INTERVAL_MS 1000 // 1000 ms = 1 second
14

15   static void __iomem *gpioa_base;
16   static struct timer_list custom_timer;
17

18   static void set_gpio_direction(int pin, int is_input) {
19     u8 dir = ioread8(gpioa_base + GPIOA_DIR_OFFSET);
20     if (is_input)
21       dir |= (1 << pin);
22     else
23       dir &= ~(1 << pin);
24     iowrite8(dir, gpioa_base + GPIOA_DIR_OFFSET);
25   }
26

27   static void write_gpio_pin(int pin, int value) {
28     u8 cur;
29     value = value & 1;
30     cur = ioread8(gpioa_base + GPIOA_PORT_OFFSET);
31     if (value)
32       cur |= (1 << pin);
33     else
34       cur &= ~(1 << pin);
35     iowrite8(cur, gpioa_base + GPIOA_PORT_OFFSET);
36   }
37

38   static void timer_callback(struct timer_list *timer) {
39     static unsigned int last_led_value = 0;
40     last_led_value++;
41     write_gpio_pin(0, last_led_value);
42     mod_timer(&custom_timer, jiffies + msecs_to_jiffies(TIMER_INTERVAL_MS));
43   }
44

45   static int __init my_module_init(void) {
46     // Request and map GPIOA registers
47     if (!request_mem_region(GPIOA_BASE_ADDRESS, 2, "my_module")) {
48       printk("Failed to request GPIOA memory region.\n");
49       return -EBUSY;
50     }
51

52       gpioa_base = ioremap(GPIOA_BASE_ADDRESS, 2);
53

54       // Set GPIO pin 0 as output
55       set_gpio_direction(0, 0);
56

57       // Initialize and start the timer
58       timer_setup(&custom_timer, timer_callback, 0);
59       mod_timer(&custom_timer, jiffies + msecs_to_jiffies(TIMER_INTERVAL_MS));
60

61       printk("Module initialized.\n");
62       return 0;
63   }
64

65   static void __exit my_module_exit(void) {
66     // Unmap and release GPIOA registers
````

## p. 4: 67       iounmap(gpioa_base);

![page 4](pages/p004.jpg)

````text
67       iounmap(gpioa_base);
68       release_mem_region(GPIOA_BASE_ADDRESS, 2);
69

70       // Delete the timer
71       del_timer(&custom_timer);
72

73       printk("Module exited.\n");
74   }
75

76   module_init(my_module_init);
77   module_exit(my_module_exit);
78

79   MODULE_LICENSE("GPL");
80   MODULE_AUTHOR("Vittorio Zaccaria");
81   MODULE_DESCRIPTION("Custom GPIO Timer Module");
````
