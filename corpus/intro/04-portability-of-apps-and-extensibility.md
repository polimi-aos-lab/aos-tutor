# Portability of apps and extensibility

Deck: OS introduction (`slides.intro.pdf`), pages 22-30. Part: Definition, goals and techniques of an OS.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 22: Portability of apps and extensibility

![page 22](pages/p022.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES

                                      Portability of apps and extensibility
````

## p. 23: Introduction

![page 23](pages/p023.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > PORTABILITY OF APPS AND EXTENSIBILITY > SOFTWARE DESIGN PATTERNS

Introduction
• A software design pattern is a typical solution to commonly occurring problems in software design.
• It is a pre-made blueprint that you can customize to solve a recurring design problem in your code.
• OS system design is heavily based on patterns. The most used ones in OSes are the facade and the bridge pattern
THE FACADE PATTERN                                                                  THE BRIDGE PATTERN

• A facade provides a simple interface to a complex                                 • The bridge pattern is an internal organisation principle
  subsystem which contains lots of moving parts.                                      where an abstraction and its implementation are
                                                                                      defined and extended independently of each other.
• A facade might provide limited functionality in
  comparison to working with the subsystem directly.                                • The abstraction typically is used for orchestrating
  However, it includes only those features that clients                               implementations.
  really care about.                                                                   ‣ VFS (A) vs File system implementation (I)
• For example, a system call to write to a file hides the                              ‣ IO scheduler (A) vs Block device driver (I)
  complexity of interacting with the appropriate device at
  the hardware level.                                                                  ‣ Memory management (A) vs low level API
                                                                                         implementation (I)
````

## p. 24: System calls

![page 24](pages/p024.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > PORTABILITY OF APPS AND EXTENSIBILITY > SOFTWARE DESIGN PATTERNS > FACADE

System calls
A syscall is a way to ask for a privileged service
• Applications can invoke kernel through system calls to
  do things it can’t do in unprivileged mode
• Special instruction produces an exception and transfers
  control to kernel which can then vet the request
• Like a library call, but into more privileged kernel
  code

                                                                                                                 Figure 13: Syscall management
````

## p. 25: System calls (Linux example)

![page 25](pages/p025.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > PORTABILITY OF APPS AND EXTENSIBILITY > SOFTWARE DESIGN PATTERNS > FACADE

System calls (Linux example)
• System call number and function parameters are set into expected CPU registers
• For example, to write() a string to terminal and exit() :

   # a0-a2 - parameters to syscall parameters
   # a7 - linux function number

   _start: addi a0, x0, 1      # 1 = Stdout
           la    a1, helloworld # load address of helloworld
           addi a2, x0, 13    # length of our string
           addi a7, x0, 64    # linux write system call
           ecall              # Call linux to output the string

   .data
   helloworld:                .ascii "Hello World!"
````

## p. 26: System calls (Linux example)

![page 26](pages/p026.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > PORTABILITY OF APPS AND EXTENSIBILITY > SOFTWARE DESIGN PATTERNS > FACADE

System calls (Linux example)
• System calls are numbered in a syscall table
• (E.g.) Taken directly from Linux v6.1.5 →
• Examples:
  ‣    write → 64
  ‣    exit → 93

                                                                                      Figure 14: The system call table definition in
                                                                                                        Linux 6.15
````

## p. 27: Bridge

![page 27](pages/p027.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > PORTABILITY OF APPS AND EXTENSIBILITY > SOFTWARE DESIGN PATTERNS

Bridge
It is an internal organisation principle where an abstraction and its implementation are defined and extended
independently of each other.
                                                                    • Used for dividing and organizing a monolithic code that has several
                                                                      variants of some functionality
                                                                    • Example: a direntry or inode is independent of the actual file
                                                                      system that it is mounted. Think about virtual classes in C++;

 Figure 15: Allows introducing variants of functionality without
                 incurring into 𝑋 × 𝑌 complexity
````

## p. 28: Path lookup

![page 28](pages/p028.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > PORTABILITY OF APPS AND EXTENSIBILITY > SOFTWARE DESIGN PATTERNS > BRIDGE

Path lookup
  direntry_c walk(path) {
    nd ← root
    for (c in path) { // components of an absolute path
      // ask fs impl for actual direntry
      next ← nd->inode->i_op->lookup(nd, c)
      nd ← next
    }
    return nd;
  }
````

## p. 29: File system

![page 29](pages/p029.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > PORTABILITY OF APPS AND EXTENSIBILITY > SOFTWARE DESIGN PATTERNS > BRIDGE

File system
Set of mechanisms and policies to regulate access to
persistent storage
• On multiple storage devices (HD, SSD, RAM, Network)
• In multiple ways (e.g., FAT32, NTFS, ext2, ext3, ext4)
• Across multiple processes
The goal is to provide:
• A uniform high-level abstraction (directories, files,
  permissions)
• regulated space usage
• protection
````

## p. 30: Other patterns

![page 30](pages/p030.jpg)

````text
DEFINITION, GOALS AND TECHNIQUES OF AN OS > TECHNIQUES > PORTABILITY OF APPS AND EXTENSIBILITY > SOFTWARE DESIGN PATTERNS

Other patterns
Other sub-patterns used in OSes; these are mainly behavioral ones
• Chain of responsibility: Lets you pass requests along a chain of handlers. Upon receiving a request, each handler
  decides either to process the request or to pass it to the next handler in the chain. Example: serving data for a file
  from a cache or from disk.
• Command pattern: Turns a request into a stand-alone object that contains all information about the request. This
  transformation lets you pass requests as a method arguments, delay or queue a request's execution, and support
  undo operations. Example: block IO requests.
````
