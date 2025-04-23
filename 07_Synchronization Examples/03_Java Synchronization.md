Java provides a rich set of synchronization features.
# Monitors

Every Java object has an implicit lock. Methods declared ***synchronized*** require acquiring this lock before execution. If the lock is held, threads wait in the **object's entry set**. The lock is released upon exiting the method.

![[sync_java_object_lock.png]]

Example using a bounded buffer:
```java
public class BoundedBuffer<E> {
    private static final int BUFFER_SIZE = 5;
    private int count, in, out;
    private E[] buffer;

    public BoundedBuffer() {
        count = 0;
        in = 0;
        out = 0;
        buffer = (E[]) new Object[BUFFER_SIZE];
    }

    // Producers call this method - Implementation likely uses wait/notify
    public synchronized void insert(E item) {}

    // Consumers call this method - Implementation likely uses wait/notify
    public synchronized E remove() {}
}
```

Each object also has a **wait set**. Threads can voluntarily release the lock and wait for a condition in the wait set by calling ``wait()``.

![[sync_java_object_lock_wait.png]]

``notify()`` moves one waiting thread back to the entry set to compete for the lock again. Codewise, the thread is still at the position where it called ``wait()`` to check whether the condition is true. If the condition still isn't met, it can call ``wait()`` again.
# Reentrant Locks

Reentrant locks are explicit locks similar to mutex locks.

```java
Lock lock = new ReentrantLock();
// ...
lock.lock();
try {
    // access shared data
} finally {
    lock.unlock();
}
```
# Semaphores

Java provides standard counting semaphores.

```java
Semaphore sem = new Semaphore(1); // Example: Initial permits = 1

try {
    sem.acquire();
    // critical section
} catch (InterruptedException e) { }
finally {
    sem.release();
}
```

# Condition Variables

Condition variables are associated with an ReentrantLock. Created using ``lock.newCondition()``. Threads wait using ``await()`` (releasing the lock) and are signaled using ``signal()`` (requires holding the lock).

```java
Lock key = new ReentrantLock();
Condition condVar = key.newCondition();
```

Example:
5 threads share a `turn` variable. A `ReentrantLock` and a `Condition` array are used.
```java
Lock lock = new ReentrantLock();
Condition[] condVars = new Condition[5];

for (int i = 0; i < 5; i++) {
	condVars[i] = lock.newCondition()
}
```

The `doWork()` method structure involves acquiring the lock, waiting (`while (turn != threadId) condition[threadId].await();`), performing work, updating the turn, signaling the next thread (`condition[(turn + 1) % 5].signal();`), and finally releasing the lock.

```java
public void doWork(int threadId) {
    lock.lock();
    try {
	    /* if it's not my turn, then wait until I'm signaled.
	    */
        if (turn != threadId) {
            // Wait for its turn
            condition[threadId].await();
        }

        // Do work for a while...

        // Update turn and signal next thread
        turn = (turn + 1) % 5;
        condition[turn].signal();

    } catch (InterruptedException e) { // Handle exception
    } finally {
        lock.unlock();
    }
}
```