# Deferring work

Deck: I/O and peripherals (`slides.io.pdf`), pages 23-30. Part: Linux Low-Level Programming Mechanics.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 23: Deferring work

![page 23](pages/p023.jpg)

````text
LINUX LOW-LEVEL PROGRAMMING MECHANICS > INTERRUPT MANAGEMENT

                                                               Deferring work
````

## p. 24: Idea

![page 24](pages/p024.jpg)

````text
LINUX LOW-LEVEL PROGRAMMING MECHANICS > INTERRUPT MANAGEMENT > DEFERRING WORK

Idea
Move the non-critical management of interrupts to a later time to
• Improve responsiveness
• Benefit from aggregation (many small operations merged into a single one)
Implemented by splitting interrupts into two parts:
• Top half: the hard-IRQ handler does the urgent, non-sleeping work, such as acknowledging the device and
  recording the event.
• Deferred work: processing that need not run in hard-IRQ context can be scheduled through softirqs, an ordinary
  workqueue, or a threaded IRQ handler, depending on whether it must sleep and how closely it belongs to that IRQ.
````

## p. 25: SoftIRQs

![page 25](pages/p025.jpg)

````text
LINUX LOW-LEVEL PROGRAMMING MECHANICS > INTERRUPT MANAGEMENT > DEFERRING WORK

SoftIRQs

                                               Figure 5: Softirq processing after nested interrupts and in ksoftirqd
````

## p. 26: Tasklets

![page 26](pages/p026.jpg)

````text
LINUX LOW-LEVEL PROGRAMMING MECHANICS > INTERRUPT MANAGEMENT > DEFERRING WORK

Tasklets
• A tasklet is a dynamically scheduled callback processed through the tasklet softirq.
• One tasklet instance cannot run concurrently on two CPUs different tasklets can.
• Its callback runs in atomic context: it must be short and cannot sleep.
• Scheduling an already-pending tasklet does not queue one callback per event; record events separately if none
  may be lost.

                                           Figure 6: Concurrent NET_RX softirqs versus a non-reentrant tasklet instance
````

## p. 27: Workqueues

![page 27](pages/p027.jpg)

````text
LINUX LOW-LEVEL PROGRAMMING MECHANICS > INTERRUPT MANAGEMENT > DEFERRING WORK

Workqueues
• An ordinary workqueue runs callbacks in process context on kernel worker threads: callbacks may sleep.
• Use it for asynchronous work that may block, such as waiting on a mutex or performing blocking I/O.
• The IRQ handler queues a work item and returns promptly; it does not wait for the work to finish.
To define work for the system workqueue:

   static void my_work_fn(struct work_struct *work)
   {
       /* deferred work; may sleep */
   }
   static DECLARE_WORK(my_work, my_work_fn);

To enqueue it:

   schedule_work(&my_work);
````

## p. 28: Repeated events

![page 28](pages/p028.jpg)

````text
LINUX LOW-LEVEL PROGRAMMING MECHANICS > INTERRUPT MANAGEMENT > DEFERRING WORK > WORKQUEUES

Repeated events
 schedule_work() on pending work adds nothing and returns false : your work function must assume the events
merge and drain them all. Once the my_work_fn has started, the item is queued again.

   static DEFINE_SPINLOCK(evq_lock);
   static DEFINE_KFIFO(evq, struct my_event, 64);
   static irqreturn_t handler(int irq, void *dev) {
       struct my_event ev = read_event(dev);
       kfifo_in_spinlocked(&evq, &ev, 1, &evq_lock);                                              /* record */
       schedule_work(&my_work);
       return IRQ_HANDLED;
   }

   static void my_work_fn(struct work_struct *work) {
       struct my_event ev;
       while (kfifo_out_spinlocked(&evq, &ev, 1, &evq_lock))                                      /* drain all */
           process(&ev);                                                                           /* may sleep */
   }
````

## p. 29: Threaded IRQs

![page 29](pages/p029.jpg)

````text
LINUX LOW-LEVEL PROGRAMMING MECHANICS > INTERRUPT MANAGEMENT > DEFERRING WORK

Threaded IRQs
•   request_threaded_irq() registers a short primary handler and a thread function for the same IRQ.

• The primary handler identifies the device event and returns IRQ_WAKE_THREAD ; the kernel then runs the thread
  function in schedulable context.
• Choose this when the sleepable operation is directly part of servicing that interrupt; use a workqueue for more
  general asynchronous jobs.

    ret = request_threaded_irq(irq, primary_handler, thread_fn,
                               IRQF_ONESHOT, "mydevice", dev);
    /* primary_handler: return IRQ_WAKE_THREAD for an event from this device. */
    /* thread_fn: finish servicing the event; it may sleep. */
````

## p. 30: Timers

![page 30](pages/p030.jpg)

````text
LINUX LOW-LEVEL PROGRAMMING MECHANICS > INTERRUPT MANAGEMENT > DEFERRING WORK

Timers
The hrtimer subsystem provides precise, high-resolution software timers for kernel use. It enables sub-
millisecond timing, suitable for real-time tasks.

    struct hrtimer my_timer;
    static enum hrtimer_restart my_timer_callback(struct hrtimer *timer) {
      // Optional if you want to repeat it
      hrtimer_forward_now(timer, ms_to_ktime(100));
      return HRTIMER_RESTART;
      // otherwise
      // return HRTIMER_NORESTART;
    }
    hrtimer_init(&my_timer, CLOCK_MONOTONIC, HRTIMER_MODE_REL);
    my_timer.function = my_timer_callback; // set after init: hrtimer_init clears the struct
    hrtimer_start(&my_timer, ms_to_ktime(50), HRTIMER_MODE_REL);

Flags:
•   HRTIMER_MODE_REL/ABS Timer expires after a relative interval from the moment it’s started or at an absolute time

•   CLOCK_REALTIME / CLOCK_MONOTONIC Choose between wallclock time or a monotonic time reference.
````
