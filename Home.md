**Welcome to the Kernel-Internals wiki!**
The Linux kernel is monolithic. Kernel threading. Some modern Unix kernels, like Solaris 2.x and SVR4.2/MP, are
organized as a set of kernel threads. A kernel thread is an execution context that can be independently scheduled; it may be associated with a user program, or it may run only some kernel functions. Context switches between kernel threads are usually much less expensive than context switches between ordinary processes, since the former usually operate on a common address space. Linux uses kernel threads in a very limited way to execute a few kernel functions periodically; since Linux kernel threads cannot execute user programs, they do not represent the basic execution context abstraction. (That's the topic of the next item.)

A multithreaded user application could be composed of
many lightweight processes (LWP), or processes that can operate on a common
Understanding the Linux Kernel
8
address space, common physical memory pages, common opened files, and so on.
Linux defines its own version of lightweight processes, which is different from the
types used on other systems such as SVR4 and Solaris. While all the commercial Unix
variants of LWP are based on kernel threads, Linux regards lightweight processes as
the basic execution context and handles them via the nonstandard clone( ) system
call.
Linux is a nonpreemptive kernel. This means that Linux cannot arbitrarily interleave
execution flows while they are in privileged mode. Several sections of kernel code
assume they can run and modify data structures without fear of being interrupted and
having another thread alter those data structures. Usually, fully preemptive kernels are
associated with special real-time operating systems. Currently, among conventional,
general-purpose Unix systems, only Solaris 2.x and Mach 3.0 are fully preemptive
kernels.

Multiprocessor support. Several Unix kernel variants take advantage of multiprocessor
systems. Linux 2.2 offers an evolving kind of support for symmetric multiprocessing
(SMP), which means not only that the system can use multiple processors but also that
any processor can handle any task; there is no discrimination among them.

**1.3 Linux Versions**
As shown in Figure 1-1, if the second number is even, it denotes a stable kernel; otherwise, it
denotes a development kernel. At the time of this writing, the current stable version of the
Linux kernel is 2.2.14, and the current development version is 2.3.51.
**1.2 Hardware Dependency**
Linux tries to maintain a neat distinction between hardware-dependent and hardwareindependent
source code. To that end, both the arch and the include directories include nine
subdirectories corresponding to the nine hardware platforms supported. The standard names
of the platforms are:
arm
Acorn personal computers
alpha
Compaq Alpha workstations
i386
IBM-compatible personal computers based on Intel 80x86 or Intel 80x86-compatible
microprocessors

In particular, the hardware introduces at least two different execution modes for the CPU: a nonprivileged mode for user
programs and a privileged mode for the kernel. Unix calls these User Mode and Kernel Mode, respectively.

**File Object:**
A file descriptor represents an interaction between a process and an opened file, while
an open file object contains data related to that interaction. The same open file object
may be identified by several file descriptors.
• Several processes may concurrently open the same file. In this case, the filesystem
assigns a separate file descriptor to each file, along with a separate open file object.
When this occurs, the Unix filesystem does not provide any kind of synchronization
among the I/O operations issued by the processes on the same file. However, several
system calls such as flock( ) are available to allow processes to synchronize
themselves on the entire file or on portions of it.

**Kernel Information**

Besides user processes, Unix systems include a few privileged processes called kernel threads
with the following characteristics:
• They run in Kernel Mode in the kernel address space.
• They do not interact with users, and thus do not require terminal devices.
• They are usually created during system startup and remain alive until the system is
shut down.

Unix kernels do much more than handle system calls; in fact, kernel routines can be activated
in several ways:
• A process invokes a system call.
• The CPU executing the process signals an exception,
• A peripheral device issues an interrupt signal to the CPU to notify it of an event such
as a request for attention, a status change, or the completion of an I/O operation. Each
interrupt signal is dealt by a kernel program called an interrupt handler.
• A kernel thread is executed; since it runs in Kernel Mode

**1.6.2 Process Implementation**
To let the kernel manage processes, each process is represented by a process descriptor,
When the kernel stops the execution of a process, it saves the current contents of several
processor registers in the process descriptor. These include:
• The program counter (PC) and stack pointer (SP) registers
• The general-purpose registers
• The floating point registers
• The processor control registers (Processor Status Word) containing information about
the CPU state
• The memory management registers used to keep track of the RAM accessed by the
process

**1.6.3 Reentrant Kernels**
All Unix kernels are reentrant : this means that several processes may be executing in Kernel
Mode at the same time. Of course, on uniprocessor systems only one process can progress,
but many of them can be blocked in Kernel Mode waiting for the CPU or the completion of
some I/O operation. For instance, after issuing a read to a disk on behalf of some process, the
kernel will let the disk controller handle it and will resume executing other processes.
An interrupt notifies the kernel when the device has satisfied the read, so the former process
can resume the execution.
One way to provide reentrancy is to write functions so that they modify only local variables
and do not alter global data structures. Such functions are called reentrant functions. But
a reentrant kernel is not limited just to such reentrant functions (although that is how some
real-time kernels are implemented). Instead, the kernel can include nonreentrant functions and
use locking mechanisms to ensure that only one process can execute a nonreentrant function
at a time. Every process in Kernel Mode acts on its own set of memory locations and cannot
interfere with the others.
If a hardware interrupt occurs, a reentrant kernel is able to suspend the current running
process even if that process is in Kernel Mode. This capability is very important, since it
improves the throughput of the device controllers that issue interrupts. Once a device has
issued an interrupt, it waits until the CPU acknowledges it. If the kernel is able to answer
quickly, the device controller will be able to perform other tasks while the CPU handles
the interrupt.


