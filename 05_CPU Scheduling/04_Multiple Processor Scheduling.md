CPU scheduling is more complex when multiple CPUs are available, which is nowadays very common. Multiprocessor may be one of the following architectures:
- Multicore CPUs
- Multithreaded cores
- NUMA systems

In symmetric multiprocessing (SMP), each processor is self scheduling and active. There are two approaches to perform the scheduling:
- all threads are in a common ready queue (a) and all cores take threads of this queue. In this case, race conditions must be resolved to make sure two cores can't access the queue at the same time.
- each core has it's own queue. in this case, the initial placement of a threat is questionable and also maybe some queues are full while others are almost empty

![[scheduling_multiple_processor.png]]
# Multicore Processors

A recent trend shows placing multiple processor cores on the same physical chip results in faster performance and lower power consumption. Depending on the caching architecture, some cores usually share cache which is connected to the memory.

## Chip-Multithreading

In **multithreaded** multicore systems, each core has more than 1 hardware threads. If one thread has a memory stall (occurs when a processor has to wait for data to be fetched from memory, causing a delay in execution), another thread is executed.

C = compute cycle / CPU burst cycle
M = memory stall cycle

![[scheduling_multiple_processor_multicore.png]]

Chip-multithreading (CMT) assigns each core multiple hardware threads, performing the before mentioned switching in case of memory stalls (Intel refers to this as hyperthreading). From the view of the OS, there is one CPU core per available thread.

![[scheduling_multiple_processor_multithreading.png]]

In this case, scheduling is done on two levels:
1. The OS decides which software thread (kernel thread) to run on a logical CPU
2. each core decides which hardware thread to run on the physical core

![[scheduling_multiple_processor_multithreading_2.png]]
# Load Balancing

If symmetric multiprocessing is used, the goal is to keep all CPUs loaded for efficiency. Load balancing tries to keep the workload evenly distributed. There are two approaches:
- **Push migration**: a periodic task of the OS checks the load on each CPU and pushes tasks from an overloaded CPU to other CPUs
- **Pull migration**: if a CPU is idle, it pulls a waiting task from a busy processor
# Processor Affinity

A thread has affinity for a processor when the cache contains the memory accessed by that thread. This will lead to increased performance of the thread.

[[#Load Balancing]] may affect processor affinity if a thread is moved from one processor to another to balance loads. The thread loses the contents of what it had in the cache of the processor it was moved off of.

- Soft affinity: the OS attempts to keep a thread running on the same processor, but is not guaranteed
- Hard affinity: allows a process to specify a set of processors it may run on