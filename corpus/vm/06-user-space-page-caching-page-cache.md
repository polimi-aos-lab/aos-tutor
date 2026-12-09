# User space page caching (Page cache)

Deck: Memory virtualisation (`slides.vm.pdf`), pages 34-42. Part: Linux Memory Mechanics.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 34: User space page caching (Page cache)

![page 34](pages/p034.jpg)

````text
LINUX MEMORY MECHANICS > THE PHYSICAL ADDRESS SPACE

                                   User space page caching (Page cache)
````

## p. 35: Introduction

![page 35](pages/p035.jpg)

````text
LINUX MEMORY MECHANICS > THE PHYSICAL ADDRESS SPACE > USER SPACE PAGE CACHING (PAGE CACHE)

Introduction
• The page cache is the set of physical page descriptors ( struct page ) corresponding to pages that contain data
  read and written from regular filesystem files or associated with anonymous VMAs.
• It accessible through two maps:
  ‣ forward mapping: file descriptor + offset → struct page (useful to get to the physical page containing file’s
    data at offset), and
  ‣ inverse mapping: struct page → [VMA] (useful when we want to invalidate page tables entries of shared
    pages in different processes).
````

## p. 36: Forward mapping (file to page)

![page 36](pages/p036.jpg)

````text
LINUX MEMORY MECHANICS > THE PHYSICAL ADDRESS SPACE > USER SPACE PAGE CACHING (PAGE CACHE)

Forward mapping (file to page)

Since Linux 4.20, address_space.i_pages is an XArray (the swap cache uses one too); since 5.16 the page cache moves to folios, power-of-two blocks of
contiguous pages managed as one unit.
````

## p. 37: Reverse mapping (page to VMA)

![page 37](pages/p037.jpg)

````text
LINUX MEMORY MECHANICS > THE PHYSICAL ADDRESS SPACE > USER SPACE PAGE CACHING (PAGE CACHE)

Reverse mapping (page to VMA)
• Some physical pages can be shared between VMAs                                     struct page {
  e.g.:                                                                                atomic_t _mapcount;            ①
                                                                                       struct address_space *mapping; ②
  ‣ File-backed page of files shared between processes                                 pgoff_t index;                 ③
                                                                                       ...
                                                                                       unsigned long flags;           ④
  ‣ CoW pages (e.g., a child's page which is copied only                               atomic_t _refcount;            ⑤
    when written)                                                                      struct list_head lru;          ⑥
                                                                                     };

• In the case when a file-backed page is evicted, it is
                                                                                      1. Number of user space mappings: how many times the page is referenced in
  necessary to invalidate all VMAs containing it.                                        page table.
• Reverse mapping allows to answer the question                                       2. (if page is file-backed) indicates the file’s corresponding address_space ;
  “given a page, which VMAs contain it?” and it is                                         address_space.i_mmap is the container of VMAs that use this file.

  implemented by appropriate fields in the page                                       3. (if page is file-backed) indicates the offset of this page with respect to the
  descriptor struct page .                                                               beginning of the file.

                                                                                      4. Flags: identify the state of the page, for example: PageActive ,
                                                                                          PageInactive , etc..

                                                                                      5. and 6. Reference count: a freshly allocated page has a reference count of 1.
                                                                                         When the reference count reaches zero the page will be freed back to the
                                                                                         page allocator and the PFRA list to which this page belongs
````

## p. 38: When page reclaim is needed

![page 38](pages/p038.jpg)

````text
LINUX MEMORY MECHANICS > THE PHYSICAL ADDRESS SPACE > USER SPACE PAGE CACHING (PAGE CACHE) > PAGE FRAME RECLAIM

When page reclaim is needed

                                                                       Figure 9: Description
````

## p. 39: Basic idea (Corbato's clock)

![page 39](pages/p039.jpg)

````text
LINUX MEMORY MECHANICS > THE PHYSICAL ADDRESS SPACE > USER SPACE PAGE CACHING (PAGE CACHE) > PAGE FRAME RECLAIM

Basic idea (Corbato’s clock)
````

## p. 40: Algorithm

![page 40](pages/p040.jpg)

````text
LINUX MEMORY MECHANICS > THE PHYSICAL ADDRESS SPACE > USER SPACE PAGE CACHING (PAGE CACHE) > PAGE FRAME RECLAIM

Algorithm

                                                                     Figure 10: PFRA algorithm

Function names from Linux 2.6; today shrink_inactive_list() and shrink_active_list() . Since 6.1, Multi-Gen LRU is an optional alternative to the two lists.
````

## p. 41: Working set

![page 41](pages/p041.jpg)

````text
LINUX MEMORY MECHANICS > THE PHYSICAL ADDRESS SPACE > USER SPACE PAGE CACHING (PAGE CACHE) > PAGE FRAME RECLAIM

Working set
• The inactive list size determines the number of pages that can be held without being promoted.
• The ideal size of the inactive list is equal to the working set 𝑤(𝑡, 𝜏 ) which is the set of pages referenced in the time
  interval (𝑡 − 𝜏 , 𝑡).
• If the inactive list is too small, pages may not get promoted, leading to thrashing.
• Linux resolves issues with an undersized inactive list by carving out space in the active list. This amount of space
  is equal to the refault distance
````

## p. 42: Refault distance

![page 42](pages/p042.jpg)

````text
LINUX MEMORY MECHANICS > THE PHYSICAL ADDRESS SPACE > USER SPACE PAGE CACHING (PAGE CACHE) > PAGE FRAME RECLAIM

Refault distance

                                                                      Figure 11: Description

The refault distance of page 7 is Δ𝛼 = 𝛼(𝑡7,𝑖𝑛 ) − 𝛼(𝑡7,𝑜𝑢𝑡 ) where 𝛼(𝑡) is the activation/evictions counter (leftmost
column), 𝑡7,𝑜𝑢𝑡 is the time of first eviction of page 7, 𝑡7,𝑖𝑛 is the time when 7 is requested (refaulted) back into
memory.
````
