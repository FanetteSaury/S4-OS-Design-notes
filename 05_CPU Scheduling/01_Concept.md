The goal of CPU scheduling is to maximize the CPU utilization obtained with multiprogramming (multiple programs in memory, switching to keep CPU busy). A process is split up onto code for execution (computing) and for I/O operations. The code performing execution is called CPU burst cycle and the instructions for I/O is done in an I/O burst cycle. CPU Scheduling focuses on the optimization of CPU burst cycles.

![[scheduling_concept.png]]

Usually, there is a large number of short CPU bursts and a small number of longer burst. Therefore, the CPU becomes idle frequently unless the OS assigns a new process to run.

![[scheduling_cpu_burst.png]]
# CPU Scheduler

The **CPU scheduler** selects from among processes in the ready queue, and allocates a CPU core to one of them.

Scheduling can be preemptive or non-preemptive. In preemptive scheduling, a currently running process is suspended to run another process, while in non-preemptive scheduling the currently running process is not actively performing tasks.

CPU scheduling take place when a process:
- Non-preemptive
	- Switches from running to waiting state
	- Switches from running to ready state
	- Switches from waiting to ready
	- Terminates
- Preemptive
	- Consider access to shared data
	- Consider preemption while in kernel mode
	- Consider interrupts occurring during crucial OS activities
## Dispatcher

The dispatcher is a kernel module that handles the context switch and gives control of the CPU to the process selected by the scheduler:
1. Switch context (save state to PCB)
2. Switch to user mode
3. Jumping to the proper location in the user program to restart that program

During the dispatch latency, the time it takes for the dispatcher to stop one process and start another running, no other programs can run (=overhead).

![[scheduling_dispatcher.png]]


