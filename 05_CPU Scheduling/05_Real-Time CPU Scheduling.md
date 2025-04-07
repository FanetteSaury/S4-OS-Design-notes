Real-Time tasks provide a deadline in which they have to be completed. If they do not finish their operation in the assigned time, the whole system could crash.

For real-time scheduling, a special Real Time Operating System is required.
- **Soft real-time systems**: critical real-time tasks have the highest priority, but it is not guaranteed as to when tasks will be scheduled
- **Hard real-time systems**: tasks must be serviced by its deadline, the deadline is guaranteed
# Latency

The **event latency** refers to the amount of time that elapses from when an event occurs to when it is serviced by the real-time system.

![[scheduling_realtime_latency.png]]

The interrupt latency is the time from arrival of an interrupt to the start of the interrupt service routine.

![[scheduling_realtime_interrupt_latency.png]]

The dispatch latency is the time it takes to replace the currently running process with another. It can also be described as time between an interrupt service routine handles the interrupt until the desired process is executed.
There can be conflicts during this phase:
- Preemption of processes running in kernel mode
- Release of resources that are currently acquired by low-priority processes but needed by higher-priority ones

![[scheduling_realtime_dispatch_latency.png]]
# Priority-based Scheduling

For real-time scheduling, the scheduler must support preemptive, priority-based scheduling. This requirement only addresses the soft real-time system. To meet the requirements for hard real-time systems, it must also provide the ability to meet deadlines.

Processes in real-time scheduling have new attributes:
- $t$: processing time, $0 \le t \le d \le p$
- $d$: deadline to meet
- $p$: periodic time that the process requires CPU resources

The rate of a periodic task is $\frac{1}{p}$

![[scheduling_realtime_priority.png]]
## Rate Monotonic Scheduling

The priority is assigned based on the inverse of its period, leading to higher priority for processes having shorter periods and lower priorities for longer periods.

![[scheduling_realtime_rate_monotonic.png]]
## Earliest Deadline First Scheduling (EDF)

Here, the priorities are assigned according to deadlines: the earlier the deadline, the higher the priority; the later the deadline, the lower the priority. This solves some issues of [[#Rate Monotonic Scheduling]] where deadlines can't be met.

![[scheduling_realtime_edf.png]]