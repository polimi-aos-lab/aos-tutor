# Kernel address space

Deck: Memory virtualisation (`slides.vm.pdf`), pages 17-25. Part: Linux Memory Mechanics.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 17: Kernel address space

![page 17](pages/p017.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE

                                                       Kernel address space
````

## p. 18: Kmalloc

![page 18](pages/p018.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > KERNEL ADDRESS SPACE

Kmalloc
   void *kmalloc(size_t size, int flags);

• The first argument to kmalloc is the size of the block to be allocated.
• The second argument, the allocation flags, is much more interesting, because it controls the behavior of kmalloc in
  a number of ways.
  ‣    GFP_KERNEL Normal allocation of kernel memory. May sleep.
  ‣    GFP_ATOMIC Used to allocate memory from interrupt handlers and other code outside of a process context.
      Never sleeps.
  ‣    GFP_USER Used to allocate memory for user-space pages; it may sleep.
````

## p. 19: Get free pages

![page 19](pages/p019.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > KERNEL ADDRESS SPACE

Get free pages
• If you need large chunks of contiguous pages. Three functions available for this include

   get_free_pages(unsigned int flags, unsigned int order);

• These functions can be used at any time, but they may fail due to lack of available memory. It’s also crucial to
  ensure that the same number of pages allocated are freed, or else the system memory map gets corrupted.
• Over-allocation can degrade system responsiveness as the kernel tries its best to fulfill allocation requests. This
  can potentially render the computer unusable or open new security vulnerabilities like denial-of-service.
````

## p. 20: Recall on NUMA architectures

![page 20](pages/p020.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > KERNEL ADDRESS SPACE > ALLOC PAGES

Recall on NUMA architectures

                                                                       Figure 6: Description
````

## p. 21: Alloc pages

![page 21](pages/p021.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > KERNEL ADDRESS SPACE

Alloc pages
If you want to have precise control down to the NUMA node level where you want to allocate, you must use a
function called alloc_pages_node :

   struct page *alloc_pages_node(int nid, unsigned int flags, unsigned int order);

It takes three arguments. nid is the NUMA node ID, whose memory should be allocated, flags is the
usual GFP_ allocation flags, and order is the size of the allocation.
````

## p. 22: Vmalloc

![page 22](pages/p022.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > KERNEL ADDRESS SPACE

Vmalloc
• The vmalloc function is a Linux memory allocation mechanism that allocates a contiguous memory region in the
  virtual address space, returning a pointer to a linear memory area of size at least size or 0 if an error occurs.
  Underlying physical pages are not contiguous however.
• The address range returned by vmalloc is synthetic, with each allocation setting up the page tables to build the
  virtual memory area.
• Functions within the kernel, like the create_module system call, do use vmalloc. Despite this, it’s important that
  it’s not used for small allocations due to its overhead and shouldn’t be used in atomic context because it could
  potentially sleep.
````

## p. 23: Rationale

![page 23](pages/p023.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > KERNEL ADDRESS SPACE > KERNEL SPACE OBJECT ALLOCATION

Rationale
• In general, within the kernel, fixed size data structures are very often allocated and released.
• Page-based allocation is not suitable when dealing with objects
  ‣ Difficult to manage internal fragmentation (one page for a single object is too much)
  ‣ Difficult to manage NUMA in an efficient way
• The kernel uses a NUMA-aware object based memory allocator called slab allocator
````

## p. 24: The Slab allocator

![page 24](pages/p024.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > KERNEL ADDRESS SPACE > KERNEL SPACE OBJECT ALLOCATION

The Slab allocator

   void *kmem_cache_alloc(struct kmem_cache *cachep, gfp_t flags)
````

## p. 25: The Slab allocator

![page 25](pages/p025.jpg)

````text
LINUX MEMORY MECHANICS > THE VIRTUAL ADDRESS SPACE > KERNEL ADDRESS SPACE > KERNEL SPACE OBJECT ALLOCATION

The Slab allocator
The slab allocator provides two main classes of caches:
• Dedicated: These are caches that are created in the kernel for commonly used objects (e.g., mm_struct ,
   vm_area_struct , etc…). Reinitialised at free.

• Generic (size-N and size-N(DMA)): These are general purpose caches, which in most cases are of sizes
  corresponding to powers of two.

   sudo cat /proc/slabinfo
   #                  active total                        obsize       ....
   mm_struct            213   225                         2112
   task_struct         1102  1125                         5952
   kmalloc-8192        ....  ....                         ....         # 8KB
   ...
   kmalloc-256         ....  ....                         ....         # 256B
   ...
   kmalloc-8          10149 10240                              8       # 8B
````
