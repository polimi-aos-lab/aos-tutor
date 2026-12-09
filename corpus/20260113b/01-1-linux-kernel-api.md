# 1. Linux Kernel API

Deck: 20260113b (`20260113b.pdf`), pages 1-2.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 1: 1.1. Initialisation (points 3)

![page 1](pages/p001.jpg)

````text
                          Advanced Operating Systems — January 13, 2026 — part B
1. Linux Kernel API
You are tasked with implementing a character device driver that behaves as a FIFO (First-In-First-Out) queue. The driver should allow
multiple user-space processes to communicate through the queue:
• Write operations enqueue data at the tail of the queue
• Read operations dequeue data from the head of the queue
• If the queue is empty, readers must BLOCK until data becomes available
• All operations must be thread-safe and handle concurrent access correctly
REQUIREMENTS:
• Use the kernel’s intrusive linked list API (struct list_head)
• Each queue node should store up to 256 bytes of data
• Use a waitqueue to implement blocking reads and strive to use atomic condition checking

1.1. Initialisation (points 3)
Define all necessary data structures and implement the module initialization function that registers the character device by completing the
following code.

Solution.
#define BUFFER_SIZE 256
static int major_number;
static LIST_HEAD(queue_head);
static DEFINE_SPINLOCK(queue_lock);
static DECLARE_WAIT_QUEUE_HEAD(queue_wait);

/* Node structure with embedded list_head */
struct queue_node {
   char data[BUFFER_SIZE];
   size_t len;
   struct list_head list;
};

static struct file_operations fops = {
    .owner = THIS_MODULE,
    .read = dev_read,
    .write = dev_write,
    .open = dev_open,
    .release = dev_release,
};

/* Node structure with embedded list_head */
static int __init listqueue_init(void) {
  major_number = register_chrdev(0, DEVICE_NAME, &fops);
  if (major_number < 0) {
    pr_err("listqueue: Failed to register device\n");
    return major_number;
  }

    pr_info("listqueue: Registered with major number %d\n", major_number);
    pr_info("listqueue: Create device with: mknod /dev/%s c %d 0\n", DEVICE_NAME,
            major_number);
    return 0;
}

1.2. Device write (points 3)
Complete the device write according to the given specs.

Solution.
/* Write operation: add to tail and wake readers */
static ssize_t dev_write(struct file *filp, const char __user *buf,
                         size_t count, loff_t *f_pos) {
  struct queue_node *node;
  unsigned long flags;
  size_t to_copy;

    /* Allocate new node */
````

## p. 2: 1.3. Device read (points 2)

![page 2](pages/p002.jpg)

````text
    node = kmalloc(sizeof(*node), GFP_KERNEL);
    if (!node)
      return -ENOMEM;

    /* Copy data from userspace */
    to_copy = min(count, sizeof(node->data));
    if (copy_from_user(node->data, buf, to_copy)) {
      kfree(node);
      return -EFAULT;
    }

    node->len = to_copy;
    INIT_LIST_HEAD(&node->list);

    /* Add to tail with lock protection */
    spin_lock_irqsave(&queue_lock, flags);
    list_add_tail(&node->list, &queue_head);
    spin_unlock_irqrestore(&queue_lock, flags);

    /* Wake up any waiting readers */
    wake_up_interruptible(&queue_wait);

    pr_info("listqueue: Added %zu bytes to queue\n", to_copy);
    return to_copy;
}

1.3. Device read (points 2)
Complete the device read according to the given specs.

Solution.

/* Read operation: block if empty using wait_event_interruptible_lock_irq */
static ssize_t dev_read(struct file *filp, char __user *buf, size_t count,
                        loff_t *f_pos) {
  struct queue_node *node;
  unsigned long flags;
  ssize_t ret;
  /* Acquire lock before calling wait_event_interruptible_lock_irq */
  spin_lock_irqsave(&queue_lock, flags);

    /*
     * Wait until queue is not empty. This checks the condition
     * atomically under the lock. The lock is released before sleeping
     * and reacquired when waking up. Returns with lock held.
     */
    ret = wait_event_interruptible_lock_irq(queue_wait, !list_empty(&queue_head),
                                            queue_lock);
    if (ret) {
      /* Signal interrupted - return with lock released */
      spin_unlock_irqrestore(&queue_lock, flags);
      return -ERESTARTSYS;
    }

    /* At this point, lock is held and queue is not empty */
    node = list_first_entry(&queue_head, struct queue_node, list);
    list_del(&node->list);
    spin_unlock_irqrestore(&queue_lock, flags);
    /* Copy data to userspace (without lock) */
    ret = min(count, node->len);
    if (copy_to_user(buf, node->data, ret)) {
      kfree(node);
      return -EFAULT;
    }
    pr_info("listqueue: Removed %zd bytes from queue\n", ret);
    kfree(node);
    return ret;
}
````
