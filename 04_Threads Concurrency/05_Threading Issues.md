There are some issues to overcome when using threading.
# Semantics of fork() and exec() system calls

The `fork()` system call creates a child process by cloning the current process. What happens if the parent process has multiple threads? Are they all cloned? Usually, UNIX has to different versions of fork - one that provides the child process with one thread and one that copies all threads of the parent process.

`exec()` usually works as normal and replaces the running process including all threads.
# Signal Handling

**Signals** are used to notify a process that an event has occurred. A **signal handler** is used to process signals. Signal handlers can be customized to implement reactions to certain signals. Otherwise, the kernel runs a default handler to process common signals.

For single-threaded processes, the signal is delivered to the process. The question is, to which thread(s) a signal should be delivered if there are multiple. There are several possibilities:
- Deliver the signal to the thread to which the signal applies
- Deliver the signal to every thread in the process
- Deliver the signal to certain threads in the process
- Assign a specific thread to receive all signals for the process
# Thread Cancellation

Thread cancellation refers to terminating a thread before it has finished its operation. The thread to be canceled is called the *target thread*. Usually, the cancelling is done by another thread.

There are two types:
- Asynchronous cancellation: terminates the target thread immediately
- Deferred cancellation: the target thread checks if a destroy signal is sent from another thread and deletes itself using a cleanup handler if so

Thread cancellation can also be disabled. If this is done, a cancellation remains pending until the thread enables cancellation.

![[thread_issues_cancellation.png]]
# Thread-Local Storage

Thread-Local Storage (TLS) is a mechanism that provides each thread in a multithreaded program with its own independent copy of certain variables. This means that even though multiple threads might be executing within the same process and have access to the same global memory space, variables declared as thread-local will have a unique value for each individual thread. They are visible across function invocations (so not stack-based) and similar to static data.
