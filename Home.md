# Welcome to the QEMU-Adventures wiki!

This wiki combines a number of tutorials and instructional materials related to QEMU to serve as a one-stop shop for understanding QEMU software architecture.  It is by no means complete, but should have enough information to at least discover what to search for.

## The Big Picture
QEMU runs locally (natively) as the host and emulates just about anything as a guest.  The qemu program itself runs in a single process per instance (qemu-kvm or kvm).  The guest can be rebooted or shut down without killing the parent process.  In general, the host kernel schedules qemu just as it would any other process.  Multiple guests may be run in the same qemu process with no knowledge of one another.

This task is enabled by the Kernel Virtual Machine (KVM), which allows guest code to safely execute on the local architecture.  The qemu process executes guest code via ioctl() system calls defined in /dev/kvm as KVM_RUN.  The KVM kernel module uses the HW virtualization extensions present in modern CPUs to directly execute guest code.

If the guest should require any sort of elevated action, KVM terminates and returns control to the qemu process.  This includes access to a hardware device register, system halts (guest-side), or any other special operations.  The qemu process can then either service the desired operation, or do nothing if the guest halts and other guests are still running.

Example code for guest CPU flow:
```
open("/dev/kvm")
ioctl(KVM_CREATE_VM)
ioctl(KVM_CREATE_VCPU)
for(;;){
    ioctrl(KVM_RUN)
    switch(exit_flag){
        case KVM_EXIT_IO:   /* Do stuff here */ break;
        case KVM_EXIT_HALT: /* Do stuff here */ break;
    }
}
```

There are two mechanisms by which the guest code is run: the Tiny Code Generator (TCG) and the KVM.  The TCG is similar to JIT compilation, where the binary of the guest ISA is directly translated to the host ISA at runtime.  KVM uses built-in HW features to run code from other ISAs directly.

## Understanding Isolation, Events, and Execution Threads
Since qemu runs the full virtual machine in its process, it doesn't necessarily have access to the finer details of what guest processes are active and what they are doing (beyond managing its RAM and passing through instructions to the KVM).  The qemu process provides its guests a slab of RAM, the ability to execute instructions, and emulation of hardware devices.  Beyond this, it is not easy to peek inside a particular guest and see what's going on.

[[https://github.com/SLongofono/QEMU-Adventures/blob/master/assets/images/qemuthreads.png|alt=Hosts can't spy on guests]]

QEMU uses a hybrid architecture to manage the asynchronous, often concurrent operations to run its guests; an **event-driven** approach handles the asynchronous nature of responding to various guest requests, and a **threaded** approach allows multiple guests to be serviced simultaneously.

### The Event-Driven Architecture
A main event loop allows QEMU to take advantage of multi-core processors since each event is handled independently.  Each event is farmed out to event handler functions.  The main loop is called ... **main_loop_wait()**.  It is responsible for the following:
* Wait for file descriptors to become readable/writeable.  Since everything is a file in Linux, this is a natural way to represent sockets, pipes, devices, etc.  A file descriptor is added/registered by calling **qemu_set_fd_handler()**.
* Monitoring timers, and executing their callbacks when they expire.  Timers are added/registered using **qemu_mod_timer()**.
* Executing "bottom-halves," which effectively act as timers that expire immediately.  These can be used to handle longer running tasks, but are more often used to prevent re-entrancy (in the sense that interrupts are handled with shared global state) or to manage the size of the call stack.  BHs are scheduled with **qemu_bh_schedule()**.

_**Aside: top-half versus bottom half** -- Whenever you have interrupts with longer service routines, it is prudent to separate the service into parts (top and bottom).  Interrupt handlers need to execute quickly and allow interrupt servicing to continue, so one way of meeting this goal is to separate the extraction of information and setup to a top half task, and the servicing of an interrupt (which needs that setup information) to a bottom half task.  The idea is that the bottom half can be run at a "safer time," defined as a time when all other interrupts are enabled.  Both halves are still an interrupt servicing, so all the restrictions are still in place (can't sleep/block, can't access user space, can't invoke the scheduler), but allowing the top half to return to servicing interrupts is arguably a more stable state.  So the top half would disable interrupts, save the device-specific data to a buffer, schedules the bottom half task, acknowledge the receipt of the interrupt, and re-enables interrupts on exit. The point of a bottom half is not to do work at some specific time in the future, but instead to defer work until the system is less busy handling other interrupts and critical actions. See [this overview](https://www.oreilly.com/library/view/linux-device-drivers/0596000081/ch09s05.html) and [this overview](https://notes.shichao.io/lkd/ch8/) for more Linux-specific details._

When a file descriptor is ready, a timer expires, or a BH is scheduled, the event loop fires a callback that responds to the event.  The context of the callback has a couple rules: No other code is executing, all callbacks execute sequentially and atomically with respect to other code on the same core.  No blocking or long computations should be performed, since the guest must pause while the callback is executing.

### Offloading Tasks to Worker Threads
The latter can be difficult to honor for inherently block tasks.  For these tasks/system calls, qemu can offload tasks to the host OS in worker threads.  Most of the QEMU codebase is **not** thread safe, with the exception of a few utilities like **qemu_malloc()**.  This means that managing worker threads must be done carefully and deliberately.

Worker threads are often managed with a request queue; the qemu process pushes work requests (e.g. posix-aio-compat.c, ui/vnc-jobs-async.c), which are later popped by idle worker threads.  Those worker threads can communicate with the core QEMU process if a pipe is registered via **qemu_eventfd()**.  This exposes the file descriptor events to the worker threads, and they are handled as usual by the main loop, handling the callback with the provided payload data.  This requires the use of a special signal to ensure that the event loop can always make progress.

### Playing Nice with Others
Any execution of guest code (during callbacks) assumes control of execution and so while guest code is running, the event loop is not.  More often than not, device accesses and interrupts will elevate back to the event loop, but this is not necessarily the case.  There is the potential for guest code to run unbounded, effectively hanging the event loop and blocking other guests from running.

To resolve this problem, UNIX signals are used.  Recall that signals interrupt a control flow and can be used to invoke a signal handling routine.  In the case of QEMU, the routine takes steps to back out of guest code in a stable manner and returns control to the qemu event loop.  A side effect of this is that new events may not be detected immediately if qemu is running guest code when the event arrives.  To preserve their behavior, timers, I/O completion events, and notifications from workers all use signals to ensure they are seen and handled ASAP.

### The _iothread_ Architecture
The original and default architecture of QEMU employs a single  thread for the main event loop and all its actions.  This is denoted as _non-iothread_.  The main qemu thread executes guest code until it encounters an exception or a signal returns control, and repeats until the qemu process is ended.  This is problematic when guests are invoked with multiple virtual cpus (e.g. ```-smp 2```).  There is still only a single thread running the event loop, so the thread muxes between the two vcpus executing guest code.  Since they end up actually running on a single physical core, this fails to capture multicore performance.  Worker threads are not appropriate as a solution here; they handle specialized tasks and do not run general guest code.  Worker threads are not vcpu threads are not the qemu thread.

The _iothread_ architecture resolves this issue by running one thread dedicated to the main event loop, and one thread for each vcpu.  This is specified when building QEMU via ```./configure --enable-io-thread```.  Each vcpu thread is used to execute guest code in parallel, allowing the qemu process to take advantage of multicore architectures and more faithfully emulate manycore or streaming-multiprocessor architectures.  However, since TCG is not thread safe, it will fall back on muxing even if iothread is used.

Recall that most of the core QEMU code is not thread safe, so it is necessary to use a global mutex to protect all vcpu calls to core qemu components.