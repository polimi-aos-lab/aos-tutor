# Xen Paravirtualization

Deck: System virtualisation (`slides.kvm.pdf`), pages 30-32. Part: Virtualization.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 30: Xen Paravirtualization

![page 30](pages/p030.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION

                                                  Xen Paravirtualization
````

## p. 31: Introduction

![page 31](pages/p031.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION > XEN PARAVIRTUALIZATION

Introduction
Main idea What if we could change the target guest and replace the difficult-to-virtualize instructions with something
else?
How to do it
• Rewriting all the target software from scratch is out of the question
• However, porting a well designed kernel to a new architecture is a matter of replacing the system-specific routines
  and recompiling the rest.
  ‣ E.g., instead of accessing the MMU the paravirtual kernel could call the VMM for write access to page tables
• This technique was first introduced in the XEN hypervisor but nowadays it is mostly used within drivers in the
  guest;
````

## p. 32: The Xen hypervisor

![page 32](pages/p032.jpg)

````text
VIRTUALIZATION > HARDWARE-BASED VIRTUALISATION > XEN PARAVIRTUALIZATION

The Xen hypervisor

Xen is a Type I hypervisor and requires guest OSes (User domains - DomU) to be modified to ① execute in ring 1 and
② substitute sensitive instructions with calls to the Xen kernel (hypercalls); user space code runs unmodified. A
special privileged guest (called Dom0) runs Linux with all its drivers and allows Xen to manage device access from
DomUs.
````
