Scheduling algorithms are used to decide when and to which process the dispatcher should switch to. 
# Scheduling Criteria

The following criteria are considered during scheduling:

| higher is better                                                             | lower is better                                                                                                                   |
| ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| CPU utilization (amount of time the CPU is busy)                             | Turnaround time (amount of time until a process is terminated)                                                                    |
| Throughput (number of processes that complete their execution per time unit) | Waiting time (amount of time a process has been waiting in the ready queue)                                                       |
|                                                                              | Response time (amount of time it takes from when a request was submitted until the first response is produced, important for UIs) |
# First-Come, First-Served (FCFS)

In FCFS (FIFO) scheduling, the processes run in the order in which they arrive in the ready queue. The waiting time is strongly dependent on the order in which they arrive. If there are a lot of short processes behind long processes (regarding CPU burst cycles), the waiting time is increased (convoy effect).

![[scheduling_fcfs.png]]
# Shortest-Job-First (SJF)

In shortest-job-first scheduling, the process with the shortest burst time is scheduled, resulting in an optimum reduction of the convoy effect (minimum average waiting time). To achieve this, the length of a process' next CPU burst is estimated and associated with it.

![[scheduling_sjf.png]]
## CPU burst prediction

The length of a CPU burst can only be estimated based on the previous execution.
Calculation is done using the length of previous CPU bursts in combination with exponential averaging:

$$
\begin{align}
\tau_{n+1}=\alpha * t_n + (1-\alpha) * \tau_n
\end{align}
$$
where

$$
\begin{align}
t_n &= \text{actual length of n-th CPU burst} \\
\tau_n &= \text{guess of n-th CPU burst} \\
\tau_{n+1} &= \text{predicted value for the next CPU burst} \\
\alpha &= \text{hyperparameter to decide the wait of the parameters, commonly set to 0.5, } 0 \le \alpha \le 1
\end{align}
$$
- if $\alpha=0$, the recent history does not count ($\tau_{n+1}=\tau_n$) 
- if $\alpha=1$, only the actual last CPU burst counts ($\tau_{n+1}=t_n$)

Using exponential averaging, all execution times in the history are considered for prediction. However, the most recent execution time is weighted most.

![[scheduling_sjf_prediction.png]]
# Shortest-remaining-time-first

Including preemption and varying arrival times to [[#Shortest-Job-First (SJF)]], the shortest-remaining-time first algorithm is created. Similar to [[#Shortest-Job-First (SJF)]], the process with the least estimated CPU burst time is scheduled. However, already running processes can be preempted if a process arrives that has a lower amount of required burst time.

![[scheduling_srtf.png]]
# Round Robin (RR)

In round robin scheduling, each process gets a small unit of CPU time, called a time quantum q (usually 10ms to 100ms). During this time, the process can perform its computation, before being preempted and added to the end of the ready queue if it hasn't finished its operation. If a process requires less time than the time quantum, it is only scheduled as long as it needs.

This is implemented using timer interrupts every quantum to schedule the next process. The overall performance depends on the size of the time quantum value $q$.
- q large = [[#First-Come, First-Served (FCFS)|FCFS/FIFO]] (every process has enough time to finish, execution only depends on the order of arrival)
- q small = large overhead due to context switching

In this example, $q=4$ is used.
![[scheduling_rr.png]]
# Priority Scheduling

In priority scheduling, a priority number (an integer) is associated with each process. Scheduling is done using the process with the highest priority.

Starvation can be a consequence of priority scheduling, resulting in low priority processes that never execute. A solution to this problem is aging - increase the priority of the process as time progresses.

In case two processes have the same priority, [[#Round Robin (RR)]] is used.

![[scheduling_priority.png]]
# Multilevel Queue

A multilevel queue is a advancement of [[#Priority Scheduling]] having a separate queue for each priority. Scheduling is performed using the tasks of the highest available queue. Consequently, when all processes of priority $i$ have finished their operation, the queue with lower priority $i + 1$ is executed.

![[scheduling_multilevel.png]]

Often, these priorities are based upon process types:
- real-time processes: have a deadline, must be done before the deadline is reached
- batch processes: completion time does not matter much, no user interaction needed, only CPU instructions are running, lowest priority because ending is uncertain

![[scheduling_multilevel_type.png]]
## Multilevel Feedback Queue

In normal [[#Multilevel Queue]], a process can  never move to a different queue when it is scheduled once. In the multilevel feedback queue, a process can move between the queues, providing a way to implement aging to overcome starvation problems.

A multilevel feedback queue is defined by the following parameters:
- number of queues and their priority
- scheduling algorithms for each queue
- method used to determine when to upgrade a process (setting a higher priority, i.e. aging)
- method used to determine when to demote a process (setting a lower priority)
- method used to determine which queue a process will enter when that process needs service (how to divide the CPU time for each queue)

![[scheduling_multilevel_feedback.png]]