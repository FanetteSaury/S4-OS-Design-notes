The aim of process scheduling is to maximize the CPU usage. In order to do so, the process scheduler selects the process to execute next and quickly switches it onto the core. As internal structure, the scheduler maintains queues of processes:
- **Ready queue**: set of processes in [[03_Processes/01_Concept#Process States|ready status]] residing in main memory
- **Wait queue**: set of processes waiting for an event (i.e. I/O or a signal of another process)

The processes usually switch between the queues depending on the task they execute.

![[process_queues.png]]

This could be a representation of process scheduling:
- time slice expired = too much time used for the process for now, will proceed with another process in the mean time
- if the process creates a child process, the child process gets into the ready queue and the parent process can wait until the child terminates (depending on the type of parent process)

![[process_scheduling.png]]
# Context Switch

A context switch occurs when the CPU switches from one process to another. The context of a process is represented in the PCB.

1. process $P_0$ is executing
2. an interrupt or system call is executed, so the OS has to handle it
3. the OS saves the current state (CPU context information, registers) into the respective PCB
4. the OS reloads the state from the PCB of the process that is starting
5. the process $P_1$ starts executing

![[process_context_switch.png]]

Switching a context takes some time and is considered as overhead, because the system does no useful work in this time. The complexity of the OS and PCB has great impact on the time required to perform a context switch.
# Process Creation

Normally, a process is created by a parent process, which in turn create other processes, forming a tree. A process identifier (pid) is assigned and managed to each process.

There are options to share resources between the parent and child process:
- share all resources
- children share subset of parent's resources
- share no resources

Additionally, a parent and child process can be executed either concurrently or the parent process waits until the child process terminates.

When a process creates a child, it uses the `fork()` system call, creating an identical copy of the parent. Afterwards, the `exec()` system call is used to replace the process' memory space with a new program. Depending on the execution option, the parent can wait for the child to terminate using the `wait()` system call.
The child of a process will get a $pid=0$, while the parent has a $pid>0$.

![[process_creation.png]]
# Process Termination

When a process executes its last statement, it asks the operating system to delete it using the `exit()` system call. The call returns the status of execution to the parent process (via `wait()`). The OS will deallocate all resources of the process.

A parent process is able to terminate the execution of a child process using the `abort()` system call. Reasons for this can be that a child has exceeded its allocated resources, that the task is no longer required or that the parent is exiting. Some OSes don't allow children to exist if its parent has terminated. Therefore, they have to be terminated, which is called cascading termination.

**Orphan Process**: An orphan process is a child process whose parent has terminated before the child process itself finishes execution. The orphan process is adopted by the init process (PID 1 in Unix/Linux), which becomes its new parent. The init process cleans up orphan processes to prevent resource leaks.

**Zombie Process**: A zombie process is a child process that has terminated, but its parent process has not read its exit status. The process remains in the system’s process table as a “defunct” process until the parent retrieves its termination status using ``wait()`` or ``waitpid()``. If the parent doesn’t handle the zombie process, it persists in the process table, potentially leading to resource exhaustion.