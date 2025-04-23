# Critical Section Problem

Each process has a critical section (CS) segment of code where the execution should not be interrupted. When one process is in its critical section, no other may be in its critical section. This completely resolves the possibility that race conditions occur. The critical section problem is to design a protocol to solve this.

Generally, this issue can only arise if the kernel is preemptive, allowing the preemption of a process when running in kernel mode. Otherwise, the critical section will never be interrupted and the system will be free of race conditions in kernel mode.

A general approach is that each process must ask permission to enter its critical section in a so-called entry section, may have an exit section after the CS and finally a remainder section.
# Solution

There are three main requirements for the solution of the CS problem:
- **Mutual Exclusion**: If a process is executing its CS, no other processes can execute their CS
- **Progress**: The selection of the processes that will enter the CS next cannot be postponed indefinitely
- **Bounded Waiting**: any process should be guaranteed to enter the critical section based on a (finite) number/limit of other processes entering their critical sections
# Peterson's Solution

Peterson's algorithm is a theoretical approach to solve the problem but it won't work on modern architectures.

Two processes share two variables:
- **int turn**: indicates whose turn it is to enter the critical section (i or j)
- **boolean flag[2]**: indicates if a process is ready to enter the critical section (`flag[i]=true` implies that process $P_i$ is ready).

![[sync_petersons_solution.png]]

> What happens if `flag[]` is not used?
> only the turn value controls the entering of the critical section. progress requirement is not guaranteed in this case.

> What happens if turn is not used?
> both can wait in the while statement indefinitely. the bounded waiting and progress requirements aren't met.

All of the three requirements mentioned in [[#Solution]] are met.

However, as already mentioned before, the algorithm is not applicable on modern architectures. To improve performance, processors and/or compilers may reorder operations that have no dependencies. This can lead to inconsistent or unexpected results in multithreaded environments. Using Peterson's solution, this could lead to two processes being in their CS at the same time.

![[sync_petersons_solution_problem.png]]