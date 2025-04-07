As explicit threading comes with significant challenges in proving program correctness and debugging, implicit threading is growing in popularity. In this case, the creation and management of threads is done by compilers and run-time libraries rather than programmers.
# Thread Pools

In thread pools, a number of threads are created in a pool where they await for work to be assigned. When a new task arrives, it's assigned to an available thread in the pool. Once the task is complete, the thread returns to the pool to await new work.

Advantages:
- faster to service a request with an existing thread instead of creating a thread first
- number of threads is bound to the size of the pool
# Fork-Join

A programming model designed for divide-and-conquer algorithms. A task can *fork* into smaller subtasks that can be executed in parallel. These subtasks can further fork. Eventually, the results of the subtasks are *joined* back together to produce the final result.

While programmers might initiate the fork and join operations (often through library constructs), the underlying management of threads to execute these subtasks in parallel is often handled implicitly by a runtime system or library. The system decides how many threads to use and how to schedule the subtasks.

![[thread_fork_join.png]]
# OpenMP (Parallel Loops for Data Parallelism)

OpenMP provides compiler directives and an API for C, C++, and FORTRAN. It allows iterating over data structures (like arrays or lists) in parallel. The programmer specifies the loop and indicates that the iterations can be performed independently.

The compiler or runtime system analyzes the loop and automatically distributes the iterations across multiple threads. The programmer doesn't need to explicitly create threads or manage the distribution of work.

Example: `#pragma omp parallel for` in front of a for loop in C