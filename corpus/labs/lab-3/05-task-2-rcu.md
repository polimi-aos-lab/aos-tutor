# Task 2 — RCU

Deck: Lab 3 — Locking and lockless reads (`lab-3.pdf`), pages 18-25.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 18: Task 2 — RCU

![page 18](pages/p018.jpg)

````text
                                     Task 2 — RCU
````

## p. 19: T2 · Idea: copy, publish, reclaim

![page 19](pages/p019.jpg)

````text
T2 · Idea: copy, publish, reclaim
RCU readers take no lock. A read-side critical section ( rcu_read_lock … rcu_read_unlock ) does not exclude the
writer: it only guarantees that a node the reader can reach is not freed before it leaves.
So the writer never modifies a node that readers can see:
     1. copy: allocate a new node and fill it completely while it is private;

     2. publish: link it into the list in place of the old one, with one pointer store that readers observe all at once;

     3. reclaim: free the old node only after a grace period, when every reader that might still stand on it has left its
        critical section.
RCU requires that updaters never overlap. Here there is exactly one writer thread, so the update side needs no lock.
With several writers, a lock among writers would still be needed; readers would still take none.
````

## p. 20: T2 · Task: lockless readers, copy-publish-reclaim writer

![page 20](pages/p020.jpg)

````text
T2 · Task: lockless readers, copy-publish-reclaim writer
Starting from your spinlock version:
• remove the spinlock completely and add a struct rcu_head rcu; member to struct benchmark_node ;
• write a callback void free_node_rcu(struct rcu_head *head) that frees the node containing head ;
•   inspect_list : traverse inside one read-side critical section with the RCU list iterator;

•   update_list becomes bool update_list(void) :

       1. return false if the list is empty or the allocation fails;

       2. allocate a replacement for the first node and set value = old value + 1 , check = ~value ; keep
           udelay(1) before publishing;

       3. replace the old node with it in the list;

       4. hand the old node to RCU with your callback; return true ;
•   writer_thread increments updates only when update_list returns true ;

•   list_demo_init calls rcu_barrier() after waiting for the writer, before printing and returning;
````

## p. 21: • change the label to variant=rcu .

![page 21](pages/p021.jpg)

````text
• change the label to variant=rcu .
````

## p. 22: T2 · Useful APIs

![page 22](pages/p022.jpg)

````text
T2 · Useful APIs
  N E ED                                           A PI
  headers                                           <linux/rculist.h> ,      <linux/rcupdate.h>
  read-side critical section                        rcu_read_lock() ,     rcu_read_unlock()
  traverse an RCU-protected list                    list_for_each_entry_rcu(pos, head, member)
  first node                                        list_first_entry(head, type, member)
  allocate the replacement                          kmalloc(size, GFP_KERNEL)
  publish a replacement                             list_replace_rcu(&old->link, &new->link)
  free after a grace period                         call_rcu(&old->rcu, free_node_rcu)
  node from its           rcu_head                  container_of(head, struct benchmark_node, rcu)
  wait for the RCU callbacks queued so far          rcu_barrier()

 call_rcu returns immediately; RCU runs the callback after a grace period, in softirq context: the callback must not
sleep ( kfree is fine). kmalloc with GFP_KERNEL may sleep: the writer is not inside a read-side critical section,
so it may call it.
````

## p. 23: The callback is module code. rcu_barrier() returns after every RCU callback queued so far has run: without it, a

![page 23](pages/p023.jpg)

````text
The callback is module code. rcu_barrier() returns after every RCU callback queued so far has run: without it, a
callback could run after rmmod .
````

## p. 24: T2 · Inside list_replace_rcu

![page 24](pages/p024.jpg)

````text
T2 · Inside list_replace_rcu
    include/linux/rculist.h replaces old with new in five pointer assignments:

     new->next = old->next;                                         /* private      */
     new->prev = old->prev;                                         /* private      */
     rcu_assign_pointer(list_next_rcu(new->prev), new);             /* publication */
     new->next->prev = new;                                         /* plain store */
     old->prev = LIST_POISON2;                                      /* catch misuse */

•    rcu_assign_pointer stores prev->next = new with release semantics: a reader that follows the new pointer
    also sees value , check and next . list_for_each_entry_rcu reads each next with rcu_dereference .
• RCU readers only move forward, so prev needs no ordering.
•    old->next stays valid: a reader standing on old continues normally.
````

## p. 25: T2 · Checkpoint

![page 25](pages/p025.jpg)

````text
T2 · Checkpoint
   # Guest
   insmod /modules/lab-3-th-list-work.ko \
     readers=1 duration_ms=1000 writer_pause_us=1000
   rmmod module
   insmod /modules/lab-3-th-list-work.ko \
     readers=3 duration_ms=1000 writer_pause_us=1000
   rmmod module
   dmesg | grep 'list_demo variant=rcu' | tail -2

Expected: violations=0 in both lines; total traversals with three readers is higher than with one. Example:
895864 → 2538763.
Questions.
     1. Why does the writer publish a new node instead of updating value and check of the old one?

     2. Why can the old node not be freed with kfree right after list_replace_rcu ? Why is rcu_barrier()
        mandatory before the module can be unloaded?

     3. Why is no lock needed on the update side here? When would you need one?
````
