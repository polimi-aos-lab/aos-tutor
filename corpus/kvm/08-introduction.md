# Introduction

Deck: System virtualisation (`slides.kvm.pdf`), pages 33-35. Part: Containerization.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 33: Containerization

![page 33](pages/p033.jpg)

````text
                         Containerization
````

## p. 34: Introduction

![page 34](pages/p034.jpg)

````text
CONTAINERIZATION

Introduction
• Containers are a way to isolate a set of processes and make them think that they are the only ones running on the
  machine.
• The machine they see may feature only a subset of the resources actually available on the entire machine (e.g.,
  less memory, less disk space, less CPUs, less network bandwidth).
• Containers are not virtual machines
  ‣ Processes running inside a container are normal processes running on the host kernel.
  ‣ There is no guest kernel running inside the container
  ‣ You cannot run an arbitrary operating system in a container, since the kernel is shared with the host (Linux, in our
    case).

   I MP OR TA NT — Apart from cgroups, the mechanism that allows containers to work on Linux is namespaces.
````

## p. 35: Namespaces

![page 35](pages/p035.jpg)

````text
CONTAINERIZATION

Namespaces
A namespace changes and reduces the set of resources that processes belonging to it can access/manipulate. The
PID is one of these resources.
````
