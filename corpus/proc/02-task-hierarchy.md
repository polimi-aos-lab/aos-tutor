# Task hierarchy

Deck: Processes (`slides.proc.pdf`), pages 9-13. Part: Tasks in Linux.
Each page shows the page image, then its extracted text: open the image when the text
is not enough (figures, diagrams, timelines, tables).

## p. 9: Task hierarchy

![page 9](pages/p009.jpg)

````text
TASKS IN LINUX

                           Task hierarchy
````

## p. 10: Task creation

![page 10](pages/p010.jpg)

````text
TASKS IN LINUX > TASK HIERARCHY

Task creation
Cloning
•    fork() uses the kernel cloning machinery to create the child task and its task_struct

• The copy differs from the parent only in terms of
    ‣ PID (which is unique) and PPID (parent’s PID, which is set to the original process),
    ‣ certain resources, such as pending signals, which are not inherited.
Copy on write
• Rather than duplicate the process address space, the parent and the child can share a single copy;
• if data is written to, a duplicate is made and each process receives a unique copy
````

## p. 11: The init task

![page 11](pages/p011.jpg)

````text
TASKS IN LINUX > TASK HIERARCHY

The init task

   I MP OR TA NT —      kernel_execve starts the user-space init program with PID 1.
````

## p. 12: System V

![page 12](pages/p012.jpg)

````text
TASKS IN LINUX > TASK HIERARCHY

System V
````

## p. 13: System D

![page 13](pages/p013.jpg)

````text
TASKS IN LINUX > TASK HIERARCHY

System D
Systemd is an advanced system and service manager for Linux operating systems, providing a more efficient and
parallelizable alternative to System V init process.

                                                                      [Unit]
                                                                      Description=Docker Application Container
                                                                      Engine
                                                                      Documentation=https://docs.docker.com
                                                                      After=network-online.target firewalld.service
                                                                      containerd.service
                                                                      Wants=network-online.target
                                                                      Requires=docker.socket containerd.service

                                                                      [Service]
                                                                      Type=notify
                                                                      ExecStart=/usr/bin/dockerd -H ...
                                                                      ExecReload=/bin/kill -s HUP $MAINPID
                                                                      TimeoutSec=0
                                                                      RestartSec=2
                                                                      Restart=always
````
