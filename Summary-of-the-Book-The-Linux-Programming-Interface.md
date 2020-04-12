# 2.1 Linux kernel
## what is linux kernel
Linux kernel is a central software layer that manages and allocates computer resources (i.e., the CPU, RAM, and devices).
Linux kernel executable resides at the pathname /boot/vmlinuz, e.g. vmlinuz-4.15.0-88-generic

## kernel performs the following tasks
### Process scheduling
Linux is a preemptive multitasking(抢占式多任务) operating system, Multitasking means that
multiple processes (i.e., running programs) can simultaneously reside in memory and each may receive use of the CPU(s). Preemptive means that the rules governing which processes receive use of the CPU and for how long are determined by the kernel process scheduler.

### Memory management
* Processes are isolated from one another and from the kernel.
* Only part of a process needs to be kept in memory.
### Provision of a file system
### Creation and termination of processes
### Access to devices
### Networking
### Provision of a system call application programming interface (API)*
Processes can request the kernel to perform various tasks using kernel entry points known as
system calls

## Kernel mode and user mode
Areas of virtual memory can be marked as being part of user space or
kernel space.
## Process versus kernel views of the system
Difference between Process and kernel:a process can request that the kernel create another process.
a Process can not create another process and can not finish itself.
Kernel controlls everything about processes.
# 2.4 Single Directory Hierarchy, Directories, Links, and Files

