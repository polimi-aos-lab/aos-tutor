# 1. Linux Kernel API

Deck: 20260204b (`20260204b.pdf`), pages 1-3.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 1.1. Timer Jitter Measurement Module

![page 1](pages/p001.jpg)

````text
                         Advanced Operating Systems — February 4th, 2026 — part B
1. Linux Kernel API
1.1. Timer Jitter Measurement Module
In this exercise, you will implement a Linux kernel module that measures timer accuracy by tracking the difference between expected and
actual timer firing times (known as “jitter”). Your module must register a periodic timer using the kernel’s high-resolution timer API
(hrtimer) that fires at a configurable interval (e.g., 100ms), measure timing accuracy by recording when each timer event actually occurs
using ktime_get_real() and comparing it against when it was expected to occur, track statistics by accumulating the total jitter across
all timer events and maintaining a count of events, and expose these statistics through a character device that returns the average jitter in
nanoseconds in the format avg_jitter_ns: <value>. The jitter value represents the difference between actual and expected arrival time:
positive values indicate the timer fired late, negative values indicate it fired early.
Note on missing functions in the cheatsheet: The following kernel functions are useful for working with ktime_t values:
• ktime_add(ktime_t a, ktime_t b) – Returns the sum of two ktime_t values (a + b).
• ktime_sub(ktime_t a, ktime_t b) – Returns the difference of two ktime_t values (a - b).

1.2. Initialisation (points 3)
Declare the global variables needed to track timer state and statistics, then complete the module initialization function. You need to declare
variables for the character device major number, the high-resolution timer, the timer interval, and the statistics protected by a spinlock
(expected firing time, total accumulated jitter, and event count). Then initialize the spinlock and statistics, register the character device, and
configure and start the high-resolution timer.
Fill in the blanks in the code below.
Note: Some variables referenced in the code (e.g., stats_fops, timer_handler) are defined elsewhere and do not need to be created.

Solution.See last question

1.3. The timer handler (points 3)
Implement the high-resolution timer callback function. This function is called each time the timer fires and must get the actual arrival time,
calculate the jitter (difference between actual and expected time), update the statistics (total jitter and event count), set the next expected
firing time, and reschedule the timer for the next interval.
Complete the given timer_handler function.
Note: Use appropriate locking to protect shared statistics. Assume all the variables stats_lock, expected_time, total_jitter_ns,
event_count, and timer_interval are defined globally.

Solution.See last question

1.4. The device read (points 2)
Implement the character device read function that returns the average jitter to userspace. The function must check for EOF (return 0 if
*ppos > 0), safely read the statistics under the spinlock, format the output as avg_jitter_ns: <value>\n, copy the result to the user
buffer, and update the file position.
Fill in the blanks in the code below.
Note: The variables stats_lock, total_jitter_ns, and event_count are defined globally.

Solution.
/*
 * Timer Statistics Module
 *
 * Registers a high-resolution timer, measures time between events using
 * ktime_get_real(), and exposes timing statistics (expected vs actual
 * arrival time) through a character device.
 */

#include <linux/fs.h>
#include <linux/hrtimer.h>
#include <linux/init.h>
#include <linux/ktime.h>
#include <linux/module.h>
#include <linux/spinlock.h>
#include <linux/uaccess.h>

#define DEVICE_NAME "timer_stats"
````

## p. 2: static int major;

![page 2](pages/p002.jpg)

````text
static int major;
static struct hrtimer hr_timer;
static ktime_t timer_interval;

static spinlock_t stats_lock;
static ktime_t expected_time;
static s64 total_jitter_ns;
static u64 event_count;

static enum hrtimer_restart timer_handler(struct hrtimer *timer) {
  ktime_t now;
  s64 jitter_ns;
  unsigned long flags;

    now = ktime_get_real();

    spin_lock_irqsave(&stats_lock, flags);

    jitter_ns = ktime_to_ns(ktime_sub(now, expected_time));

    total_jitter_ns += jitter_ns;
    event_count++;

    expected_time = ktime_add(expected_time, timer_interval);

    spin_unlock_irqrestore(&stats_lock, flags);

    hrtimer_forward_now(timer, timer_interval);
    return HRTIMER_RESTART;
}

static ssize_t stats_read(struct file *file, char __user *buf,
                          size_t count, loff_t *ppos) {
  char stats_buf[128];
  int len;
  unsigned long flags;
  s64 total;
  u64 events;

    if (*ppos > 0)
      return 0;

    spin_lock_irqsave(&stats_lock, flags);
    total = total_jitter_ns;
    events = event_count;
    spin_unlock_irqrestore(&stats_lock, flags);

    if (events == 0) {
      len = snprintf(stats_buf, sizeof(stats_buf), "avg_jitter_ns: 0\n");
    } else {
      len = snprintf(stats_buf, sizeof(stats_buf), "avg_jitter_ns: %lld\n",
                     total / (s64)events);
    }

    if (len > count)
      len = count;

    if (copy_to_user(buf, stats_buf, len))
      return -EFAULT;

    *ppos += len;
    return len;
}

static const struct file_operations stats_fops = {
    .owner = THIS_MODULE,
    .read = stats_read,
};

static int __init timer_stats_init(void) {
  spin_lock_init(&stats_lock);

    total_jitter_ns = 0;
    event_count = 0;
````

## p. 3: major = register_chrdev(0, DEVICE_NAME, &stats_fops);

![page 3](pages/p003.jpg)

````text
    major = register_chrdev(0, DEVICE_NAME, &stats_fops);
    if (major < 0)
      return major;

    timer_interval = ktime_set(0, TIMER_INTERVAL_MS * 1000000ULL);

    hrtimer_init(&hr_timer, CLOCK_MONOTONIC, HRTIMER_MODE_REL);
    hr_timer.function = timer_handler;

    expected_time = ktime_add(ktime_get_real(), timer_interval);

    hrtimer_start(&hr_timer, timer_interval, HRTIMER_MODE_REL);

    return 0;
}

static void __exit timer_stats_exit(void) {
  hrtimer_cancel(&hr_timer);
  unregister_chrdev(major, DEVICE_NAME);
}

module_init(timer_stats_init);
module_exit(timer_stats_exit);

MODULE_LICENSE("GPL");
````
