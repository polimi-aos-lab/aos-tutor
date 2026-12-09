# Part A — Kernel pages and objects

Deck: Lab 4 — Kernel allocation and userspace (`lab-4.pdf`), pages 5-10.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 5: Part A — Kernel pages and objects

![page 5](pages/p005.jpg)

````text
                            Part A — Kernel pages and objects

LAB 4 — KERNEL ALLOCATION AND USERSPACE   POLITECNICO DI MILANO   5
ACCESS
````

## p. 6: A1 · Task: four pages, two allocators

![page 6](pages/p006.jpg)

````text
A1 · Task: four pages, two allocators

In the init function, allocate 4 * PAGE_SIZE bytes twice: once with kmalloc(..., GFP_KERNEL) and once with
 vmalloc . For each of the four pages of each buffer, print its virtual address and its PFN (page frame number:
physical address >> PAGE_SHIFT ):

   kmalloc[i] va=<address> pfn=<pfn>
   vmalloc[i] va=<address> pfn=<pfn>

LAB 4 — KERNEL ALLOCATION AND USERSPACE          POLITECNICO DI MILANO                                            6
ACCESS
````

## p. 7: A1 · Useful APIs

![page 7](pages/p007.jpg)

````text
A1 · Useful APIs
  N E ED                                   A PI
  physically contiguous buffer              kmalloc(size, GFP_KERNEL) ,         kfree
  virtually contiguous buffer               vmalloc(size) ,         vfree   ( <linux/vmalloc.h> )
  PFN of a        kmalloc        address    virt_to_phys(p) >> PAGE_SHIFT         ( <asm/io.h> )
  PFN of a        vmalloc        address    page_to_pfn(vmalloc_to_page(p))
  print a kernel pointer unchanged          %px   (plain      %p    prints a hash)

 virt_to_phys works only for the kernel’s direct mapping, where kmalloc memory lives. A vmalloc address
must go through its page table: vmalloc_to_page finds the struct page behind one virtual page.
Return -ENOMEM if an allocation fails. Free both buffers before init returns. Before running, predict the four
 kmalloc PFNs and the four vmalloc PFNs.

LAB 4 — KERNEL ALLOCATION AND USERSPACE            POLITECNICO DI MILANO                                         7
ACCESS
````

## p. 8: A1 · Checkpoint

![page 8](pages/p008.jpg)

````text
A1 · Checkpoint
   # Guest
   insmod /modules/lab-4-work.ko
   dmesg | grep -E 'kmalloc\[|vmalloc\['
   rmmod module

Example from one run (addresses and PFNs vary):

   kmalloc[0] va=ffff888006110000 pfn=6110
   kmalloc[1] va=ffff888006111000 pfn=6111
   vmalloc[0] va=ffffc90000228000 pfn=6103
   vmalloc[1] va=ffffc90000229000 pfn=6102

Questions.
     1. By how much do consecutive virtual addresses advance in each buffer?

     2. Which PFN sequence is consecutive? Is that guaranteed, or just what happened?

     3. Why does kmalloc become a poor choice for very large buffers?

LAB 4 — KERNEL ALLOCATION AND USERSPACE           POLITECNICO DI MILANO                 8
ACCESS
````

## p. 9: A2 · Task: a slab cache with a constructor

![page 9](pages/p009.jpg)

````text
A2 · Task: a slab cache with a constructor
Continue in the same init function, after A1:
     1. Define struct sample { u64 value; }; and a constructor void construct(void *object) that sets
         value to 0 and increments a global counter constructed .

     2. Create a cache: kmem_cache_create("lab4_objects", sizeof(struct sample), 0, 0, construct) .

     3. Allocate one object with kmem_cache_alloc(cache, GFP_KERNEL) .

     4. Print cache allocated=1 constructed=<counter> .

     5. Free the object with kmem_cache_free and destroy the cache with kmem_cache_destroy before init
        returns.
Handle a NULL cache or object with -ENOMEM , destroying what was already created.

LAB 4 — KERNEL ALLOCATION AND USERSPACE         POLITECNICO DI MILANO                                    9
ACCESS
````

## p. 10: A2 · Checkpoint

![page 10](pages/p010.jpg)

````text
A2 · Checkpoint
   # Guest
   insmod /modules/lab-4-work.ko
   dmesg | grep 'cache allocated'
   rmmod module

Example from one run:

   cache allocated=1 constructed=256

Questions.
     1. One object was allocated. Why was the constructor called many more times?

     2. What does the number depend on?

     3. A constructor runs when a slot is first prepared, not at every allocation. What must an object look like when it
        is freed back to the cache?

LAB 4 — KERNEL ALLOCATION AND USERSPACE              POLITECNICO DI MILANO                                                 10
ACCESS
````
