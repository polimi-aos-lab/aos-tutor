# Isolation and protection

Deck: OS introduction (`slides.intro.pdf`), pages 19-21. Part: Definition, goals and techniques of an OS.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 19: Isolation and protection

![page 19](pages/p019.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES

                                                    Isolation and protection
````

## p. 20: Virtual address space

![page 20](pages/p020.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > ISOLATION AND PROTECTION > MEMORY MANAGEMENT

Virtual address space
The virtual address space is all memory locations a program can name. It is typically isolated from other processes
but might share common portions in a protected way.
Built up from virtual memory areas
• Some of them from the on-disk representation of the
  program
  ‣ code and read-only data
• Others built up dynamically
  ‣ stack, heap and bss
• Others are just non accessible (kernel space)

                                                                                          Figure 11: the process address space is divided in virtual memory areas
````

## p. 21: Virtual memory

![page 21](pages/p021.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > ISOLATION AND PROTECTION > MEMORY MANAGEMENT

Virtual memory
Virtual address space usage does not coincide with the actual physical memory usage but is chopped up to fit the
most recently used parts of it
• The remaining pages are stored in mass storage:
  ‣ Swap area is used for dynamically modified data of the
    process
  ‣ Read only data and text are taken from the original
    program on disk
• An indirection is then used to cheat over each process
  (paging)
• A side effect is that a limited physical resource
  (physical memory) can be turned into an abundant one
  from the point of view of the process itself

                                                                                     Figure 12: Virtual address space usage does not coincide with the actual physical
                                                                                         memory usage but is chopped up to fit the most recently used parts of it
````
