Kernel synchronization refers to the set of techniques and mechanisms used within the operating system kernel to manage and control concurrent access to shared resources
# Windows

- On uniprocessor systems, Windows uses interrupt masks (which disables interrupts, so no preemption is possible - mutual exclusion guaranteed) to protect access to global resources.   
- On multiprocessor systems, it uses spinlocks (while loop that is checked until a condition is met), where the spinning thread will not be preempted.

Windows also provides dispatcher objects for user threads, which can act as mutexes, semaphores, events, and timers. Dispatcher objects exist in two states: signaled (available) or non-signaled (thread will block). Events function similarly to condition variables. Timers notify threads when a specified time expires.

![[sync_windows.png]]
# Linux

Before kernel version 2.6, Linux disabled interrupts (no preemption) to implement short critical sections. At this time, a lot of uniprocessor systems were used. That's why this was a sufficient solution.

Version 2.6 and later kernels are fully preemptive. Linux provides several synchronization tools:
- Semaphores
- Spinlocks (and reader-writer spinlocks, `while(test_and_test(&mutex)!=0`)
- Atomic integers (atomic_t type) with atomic operations like atomic_set, atomic_add, atomic_inc, etc. (assignment and retrieval of variables is atomic)

![[sync_linux_atomic_variables.png]]

On single-CPU systems, spinlocks are generally replaced by enabling/disabling kernel preemption instead.
# POSIX

The POSIX API (commonly used on UNIX, Linux, and macOS) provides:
- Mutex Locks: For basic mutual exclusion when entering the critical section (semaphore with initial value of 1)
```C
#include <pthread.h>
pthread_mutex_t mutex; // shared variable across cooperating processes

// create and initialize the mutex lock
pthread_mutex_init (&mutex, NULL);

// acquire the mutex lock
pthread_mutex_lock(&mutex); // = wait(mutex)

// critical section

// release the mutex lock
pthread_mutex_unlock(&mutex); // = signal(mutex)
```
- Semaphores: for various things, comes in two versions:
	- named (usable by unrelated processes by providing the name)
```C
#include <semaphore.h>
sem_t *sem;

// create and initialize the semaphore to 1
//             name    create    mode  initial value
sem = sem_open ("SEM", O_CREATE, 0666, 1);

// acquire the semaphore
sem_wait(sem); // = wait(sem)

// critical section

// release the semaphore
sem_post(sem); // = signal(sem)
```
	- unnamed
```C
#include <semaphore.h>
sem_t sem;

// create and initialize the semaphore to 1
sem = sem_init (&sem, 0, 1);

// acquire the semaphore
sem_wait(&sem); // = wait(sem)

// critical section

// release the semaphore
sem_post(&sem); // = signal(sem)
```
- Condition Variables: Used in conjunction with a POSIX mutex lock to wait for specific conditions to become true (not only monitors, also on mutex locks).
```C
#include <pthread.h>
pthread_mutex_t mutex;
pthread_cond_t cond_var;

pthread_mutex_init(&mutex, NULL);
pthread_cond_init(&cond_var, NULL);

// Thread waiting for the condition a==b to become true:
pthread_mutex_lock(&mutex);
while (a != b)
	pthread_cond_wait(&cond_var, &mutex); // this will also unlock the mutex

pthread_mutex_unlock(&mutex);

// Thread signaling another thread waiting on the condition variable
pthread_mutex_lock(&mutex);
a = b;
pthread_cond_signal(&cond_var);
pthread_mutex_unlock(&mutex);
```
