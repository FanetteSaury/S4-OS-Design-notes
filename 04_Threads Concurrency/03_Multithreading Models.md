Kernel threads and user threads are two distinct ways of managing concurrency within a process, differing primarily in how they are created, managed, and scheduled.

**Kernel threads:**
- Kernel threads are created and managed directly by the operating system's kernel. The kernel is aware of each individual kernel thread.
- The kernel's scheduler is responsible for scheduling kernel threads onto the CPU cores. This scheduling is preemptive, meaning the kernel can interrupt a running thread and switch to another one based on factors like priority and time quantum.
- When switching between two kernel threads (even within the same process), a full context switch occurs. This involves saving the state of the current thread (registers, program counter, stack pointer, etc.) and loading the state of the next thread. This is a relatively heavyweight operation.
- Multiple kernel threads from the same process can run in parallel on a multi-core processor, allowing for true parallelism within a single application

**User threads:**
- User threads are created and managed by a user-level thread library like POSIX Pthreads, Windows threads, or Java threads within the process. The kernel is generally unaware of the existence of these user threads.
- Scheduling of user threads is typically done by the thread library within the user space. Common approaches include cooperative scheduling (threads voluntarily yield control) or preemptive scheduling implemented by the library (often relying on signals or timers).
- Switching between user threads within the same process is much faster than kernel thread switching because it happens in user space and doesn't involve the kernel. It typically involves saving and restoring the thread's registers and stack pointer.
# Models

There are three primary multithreading models that describe how user-level threads are mapped to kernel-level threads.
## Many-to-One

- Many user-level threads are mapped to a single kernel-level thread. The thread management is done by a thread library in user space.
- The kernel is unaware of the existence of multiple user threads. Only one user thread can access the kernel at a time because there's only one kernel thread. This means that even on a multi-core processor, true parallelism cannot be achieved for the threads within the same process.
- If one user thread makes a blocking system call, the entire process will be blocked because the single kernel thread is blocked.

![[thread_models_mto.png]]
## One-to-One

- Each user-level thread is mapped to a dedicated kernel-level thread.
- The operating system manages the kernel threads. Creating a user thread typically involves creating a corresponding kernel thread.
- This model provides better concurrency. Multiple threads belonging to the same process can run in parallel on a multi-core processor because each user thread has its own kernel thread that can be scheduled independently by the kernel.
- If one user thread makes a blocking system call, only that thread is blocked, allowing other threads in the process to continue running.
- Overhead associated with creating and managing a kernel thread for each user thread. This can limit the number of threads that can be created due to resource constraints. Additionally, context switching between kernel threads can be more expensive than between user threads in the many-to-one model.

This model is often used in today's operating systems like Linux, Windows, and macOS.

![[thread_model_oto.png]]
## Many-to-Many

- Many user-level threads are mapped to a smaller or equal number of kernel-level threads.
- Thread management is done by a thread library in user space, and the kernel also manages the pool of kernel threads. The mapping between user and kernel threads can be dynamic.
- Provides a good degree of concurrency. Multiple user threads can potentially run in parallel if there are enough available kernel threads. The kernel can schedule different kernel threads onto different CPU cores.
- If a user thread makes a blocking system call, the associated kernel thread can be blocked, but the thread library can schedule another ready user thread onto another available kernel thread. This prevents the entire process from blocking.

![[thread_model_mtm.png]]

## Two-Level (Hybrid) Model

Some systems implement a hybrid approach, often referred to as a two-level model, which is a variation of the many-to-many model. In this model, there can be a pool of kernel threads available to be mapped to any number of user threads. Additionally, some user threads might be bound to a specific kernel thread (similar to the one-to-one model) for performance-critical tasks.

![[thread_model_hybrid.png]]
# Thread Libraries

A thread library provides an API for creating and managing threads. There are libraries that handle thread creation in user space and kernel-level libraries that are supported by the OS, i.e. Pthreads (can do both).