Multicore or multiprocessor systems come with some challenges to overcome:
- Dividing the activities or tasks of the whole process
- Balance: all tasks should have about the same size. Otherwise, one task needs to wait for others to complete
- Data splitting: data should be divided to the tasks, because of synchronization problems
- Data dependency: exists if data can't be processed if another data block isn't processed before (makes it harder to clearly split the tasks)
- Testing and Debugging = tracing the execution of parallel tasks is hard
# Terminology

**Concurrency**: occurs on a single processor or core, the CPU scheduler switches the CPU time so fast that more than one task/thread can make progress:
![[thread_concurrency.png]]

**Parallelism**: system can perform more than one task simultaneously (at the same time)
![[thread_parallelism.png]]
# Types of Parallelism

**Data Parallelism**: the system is performing the same operation (same code) on different subsets of the data
![[thread_data_parallelism.png]]

**Task Parallelism**: different tasks/threads are performed and distributed to the cores, all accessing the same data
![[thread_task_parallelism.png]]
# Amdahl's Law

Amdahl's law identifies the performance gains from adding additional cores to an application that has both serial (code execution that has to be performed sequentially) and parallel (code that can run in parallel) components.

- S ($0 \le S \le 1$) = ratio of the code that is serial
- N = number of processing cores
- 1 - S = parallel portion of the code

$$
\begin{align}
speedup \le \frac{1}{S+\frac{1-S}{N}}
\end{align}
$$

if S = 0 => the performance will be N times faster
if S = 1 => the performance will stay the same, independent of the amount of processing cores
As $N$ approaches infinity, speedup approaches $\frac{1}{S}$, which means that the speedup is only dependent on the amount of code that has to run sequentially.

![[thread_amdahls_law.png]]

