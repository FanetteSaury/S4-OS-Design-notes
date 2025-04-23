The solutions described in [[03_Hardware Support]] are complicated and generally inaccessible to application programmers. This is the reason why OS designers built software tools to solve the CS problem.
# Mutex Locks

The simplest form of a solution is a mutual exclusive lock, abbreviated by mutex lock. Before entering a critical section, the process must ``acquire()`` a lock and ``release()`` it afterward processing it. The calls for acquiring and releasing the locks must be atomic so two threads can't execute them simultaneously. That's why they are usually implemented via [[03_Hardware Support#Hardware Instructions|hardware instructions]].

![[sync_software_mutex_lock.png]]

A disadvantage of mutex locks is that they require busy waiting.

The functions `acquire()` and `release()` could be implemented like this:

![[sync_software_mutex_lock_impl.png]]
# Semaphore

A semaphore provides more sophisticated ways than [[#Mutex Locks]] for processes to synchronize their activities. A semaphore contains an integer value that is mainly used to synchronize access.
- **Counting semaphore**: integer value can range over an unrestricted domain
- **Binary semaphore**: integer value can range only between 0 and 1 (mutex lock)

The semaphore can only be accessed using two operations `wait()` and `signal()`.  The implementation must guarantee that two processes can't execute the operations on the same semaphore at the same time. To solve this issue, a waiting queue containing the waiting processes/threads is associated with every semaphore. 
```C
typedef struct {
	int value;
	struct process *list;
} semaphore;

wait(semaphore *S)
{
	S->value--;
	if (S->value < 0)
	{
		add this process to S->list;
		block();
	}
}

signal(semaphore)
{
	S->value++;
	if (S->value <= 0) // at least one process is waiting
	{
		remove a process P from S->list;
		wakeup(P);
	}
}
```

Incorrect use of semaphores can have severe impact on the running of processes. Common mistakes include using ``wait(mutex)`` twice instead of `signal(mutex)` and omitting of one of them completely.
# Monitors

A monitor is an abstract data type that provides a convenient and effective mechanism for process synchronization. If a process enters the monitor (execute one of the member functions defined in the monitor object), then no other process can execute the member function at the same time.

Consequently, the monitor object is like a class, has variables and methods but once a process executes the code, no other process can access it.

Pseudocode-Example:
```C
monitor monitor-name
{
	constructor (...) {...}
	function P1 (...) {...}
	function P2 (...) {...}
	function Pn (...) {...}
}
```
The monitor also maintains an entry queue containing all processes that are waiting to run an operation of the monitor.

![[sync_monitors.png]]
## Condition Variables

A monitor can define so-called condition variables which will provide waiting and signaling functionalities for processes based on whether some conditions are fulfilled. They can only be executed inside the monitor.

Two operations are allowed on a condition variable:
- `x.wait():` a process that invokes the operation is suspended until `x.signal()` is executed and its his turn to resume based on the condition variables wait queue
- `x.signal()`: resumes one of the processes (if any) that invoked `x.wait()`

![[sync_monitors_cond_var.png]]

If a process P invokes `x.signal()` and process Q is suspended in `x.wait()`, what should happen next? Both Q and P cannot execute in parallel.
- **Signal and wait**: P waits until Q either leaves the monitor or it waits for another condition
- **Signal and continue**: Q waits until P either leaves the monitor or it waits for another condition

If several processes are queued on condition variable x, and `x.signal()` is called, which process should be resumed?
- conditional-wait construct of the form `x.wait(c)`, where `c` is a priority number. Then, the process with the highest priority is scheduled next.
# Liveness

Processes may have to wait indefinitely while trying to acquire a synchronization tool such as a mutex lock or semaphore. This violates the progress and bounded-waiting criteria. Liveness refers to a set of properties that a system must satisfy to ensure processes make progress.

There are some issues that violate the liveness property:
- Deadlocks: two or more processes are waiting indefinitely for an event that can be cause by only one of the waiting processes
- Starvation: indefinite blocking
- Priority Inversion: Scheduling problem when lower-priority process holds a lock needed by higher-priority process
## Priority Inheritance Protocol

The priority inversion problem is solved by the priority inheritance protocol, also known as priority donation.

Consider the scenario with three processes $P_1, P_2, P_3$. $P_1$ has the highest priority and $P_3$ has the lowest. Assume $P_3$ is assigned to a resource R that $P_1$ wants. Thus, $P_1$ must wait for $P_3$ to finish using the resource. However, $P_2$ becomes runnable and preempts $P_3$. In this case, $P_2$, a process with a lower priority than $P_1$, has indirectly prevented $P_1$ from gaining access to the resource.

To prevent this, the highest priority of the thread waiting to access a shared resource is assigned to the thread currently using the resource. Thus, the current owner of the resource will run first in order to release the resource.