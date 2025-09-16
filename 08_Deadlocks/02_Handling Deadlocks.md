There are different approaches of handling deadlocks:
- To completely avoid deadlocks: deadlock prevention and avoidance
- Otherwise, allow the system to enter a deadlock state and then recover (deadlock detection and deadlock recovery)
- Ignore the problem and pretend that deadlocks will never occur
# Deadlock Prevention

The main goal of complete deadlock prevention is to invalidate one of the [[08_Deadlocks/01_Introduction#Characterization|four conditions that have to be fulfilled to create a deadlock]]. The following list provides insight into how to invalidate them:
- **Mutual Exclusion**: all resources are shared (i.e. only read-only files) and can be accessed by multiple processes simultaneously. This is unrealistic to be implemented especially for non-sharable resources.
- **Hold and Wait**: whenever a process requests a resource, it does not hold any other resources
	- process must request and allocate all its resources before it begins execution or it can only be done if the process has none allocated to it (strict two phase locking)
- **No Preemption**:
	- if a process that is holding some resources requests another resource that cannot be immediately allocated to it, all resources currently being held are released
	- preempted resources are added to the list of resource for which the process is waiting
	- process will be restarted only when it can regain its old resources as well as the new ones that it is requesting
- **Circular Wait**: total ordering of all resource types, each process has to request resources in an increasing order of enumeration (requests have to be done in order to the enumeration). This is the most common option. It assigns each resource a unique number. Then, resources must be acquired in this order.
# Deadlock Avoidance

The avoidance of deadlocks can only be achieved if the system has some additional information available. Each process must declare the **maximum number of resources of each type** that it may need (unrealistic). The algorithm dynamically examines the resource allocation state to ensure that there can never be a deadlock.

The resource allocation state is maintained based on:
- number of available and allocated resources
- maximum demands of the processes
## Safe State

The safe state refers to the state of the system that has to maintained in order to ensure that no deadlocks can occur (done by deadlock avoidance). So, when a process requests a resource, the system must decide if the allocation leaves the system in a safe state. A safe state will be held if there are **enough available resources** in combination with the **resources held by lower process numbers**.

If a system is in safe state = no deadlocks. If a system is in unsafe state = possibility of deadlocks.

![[deadlock_avoidance_safe_state.png]]
## Avoidance Algorithms

The choice of which avoidance algorithm to use depends on the fact whether there are only single instances of a resource type or not:
- Only one instance per resource type $\implies$ [[02_Handling Deadlocks#Resource Allocation Graph|Resource Allocation Graph]]
- Multiple instances per resource type $\implies$ [[#Banker's Algorithm]]
### Resource Allocation Graph

Additionally to the concepts described in the [[08_Deadlocks/01_Introduction#Resource Allocation Graph|introduction part]], there are **claim edges** $P_i \rightarrow R_j$, indicating that a process $P_i$ may request resource $R_j$. In this case, $P_i$ can request the resource but hasn't yet. It is represented using a dashed line.

- Claim Edge $\rightarrow$ Request Edge: when a process requests a resource, it will be converted to a request edge.
- Request Edge $\rightarrow$ Assignment Edge: when the resource is allocated to the process, the request edge is converted to an assignment. The direction will change $R_j \rightarrow P_i$.
- Assignment Edge $\rightarrow$ Claim Edge: when a resource is released by a process, the assignment edge is reconverted to a claim edge.

The resulting algorithm works according to the manner that if a request edge changes to an assignment edge and this does not result a cycle in the graph, no deadlock will occur. Therefore, requests for resources will only be granted if there is no cycle.
### Banker's Algorithm

In the Banker's algorithm:
- Each process must claim maximum use in the initialization phase (state how much resources it will request at maximum)
- When a process requests a resource, it may have to wait until the algorithm has finished to check whether no deadlock arises
- A process must return all assigned resources in a finite amount of time

**Data Structures**: n = # processes, m = # of resource types
- **Available**: vector of length m, 	available[j] = k, k instances of resource type $R_j$ available
- **Max**: n x m matrix, if $Max[i, j] = k$, then process $P_i$ may request at most $k$ instances of resource type $R_j$
- **Allocation**: n x m matrix, if $Allocation[i, j] = k$, then process $P_i$ is currently allocated to $k$ instances of $R_j$
- **Need**: n x m matrix, $Need[i, j] = k$, then $P_i$ needs $k$ more instances of $R_j$ to complete
	- Need is calculated using Max and Allocation: $Need = Max - Allocation$
>[!TODO] excellent video on the matter : https://www.youtube.com/watch?v=bYFVbzLLxfY
#### Safety Algorithm

The safety algorithm is used to check whether the current system is in [[#Safe State]]. A state is considered safe if it is possible for all processes to finish executing (terminate). Since the system cannot know when a process will terminate, or how many resources it will have requested by then, the system assumes that all processes will eventually attempt to acquire their stated maximum resources and terminate soon afterward.

Given that assumption, the algorithm determines if a state is **safe** by trying to find a hypothetical set of requests by the processes that would allow each to acquire its maximum resources and then terminate (returning its resources to the system). Any state where no such set exists is an **unsafe** state.

1. Let $Work$ and $Finish$ be vectors of length m and n:
$$
\begin{align}
Work &= Available \\
Finish[i] &= false for i=0, ..., n-1
\end{align}
$$
1. Find a process $i$ such that both:
	1. $Finish[i]==false$ (process hasn't already finished its tasks)
	2. $Need[i] \le Work$ (will look whether the required resources to finish the process are available - and can be allocated)
2. If such a combination can be found, the process will be able to finish and return its allocated resources: $Work = Work + Allocation[i]$ and $Finish[i] = true$
   go to step 2 again
3. If $Finish[i] == true$ for all i, that is every process can be finished, the system is in safe state

![[deadlock_avoidance_bankers_safety.png]]
#### Resource Request Algorithm

When the system receives a request for resources, it runs the Banker's algorithm to determine if it is safe to grant the request. The vector $Request_i$ represents the request vector for process $P_i$. If $Request_i[j]=k$, process $P_i$ wants $k$ instance of resource type $R_j$.

1. Doesn't the request exceed the mount of maximum needed resources for the process ($Request_i \le Need_i$)?
	- If not, raise error condition, since the process has exceeded its maximum claim
2. Can the request be granted based on the available resources ($Request_i \le Available$)?
    - If not, the request is impossible and must either be denied or put on a waiting list
3. Assume that the request is granted
	- $Available = Available - Request_i$
	- $Allocation_i += Request_i$
	- $Need_i -= Request_i$
4. Is the new state safe?
    - If so, grant the request
    - If not, either deny the request or put it on a waiting list, restoring the old state

Example also starting with $Available = [3,3,2]$ and $P_1$ requests $[1,0,2]$ additionally:
![[deadlock_avoidance_bankers_request.png]]
# Deadlock Detection

When using deadlock detection, a system is allowed to enter a deadlock state. However, it must be detected and recovered.
## Avoidance Algorithms

The choice of which avoidance algorithm to use depends on the fact whether there are only single instances of a resource type or not:
- Only one instance per resource type $\implies$ [[#Wait-For Graph]]
- Multiple instances per resource type $\implies$ [[#Modified Banker's Algorithm]]
### Wait-For Graph

The wait-for graph is a simplified version of the resource allocation graph where no resources are maintained. The resources are removed and the edges are set between the processes ($P_i \rightarrow P_j$ means that $P_i$ is waiting for $P_j$). Then, the graph is periodically checked if there is a cycle in the graph. If so, a deadlock exists.

![[deadlock_detection_wait_for.png]]

### Modified Banker's Algorithm

In case of deadlock detection, the banker's algorithm can be used with a slight change as it is not trying to avoid deadlocks but to detect their presence.

**Data Structures**: n = # processes, m = # of resource types
- **Available**: vector of length m, 	available[j] = k, k instances of resource type $R_j$ available
- **Allocation**: n x m matrix, if $Allocation[i, j] = k$, then process $P_i$ is currently allocated to $k$ instances of $R_j$
- **Request**: n x m matrix indicating the current request of each process, $Request[i, j] = k$, then $P_i$ is requesting $k$ more instances of $R_j$

1. Let $Work$ and $Finish$ be vectors of length m and n:
$$
\begin{align}
Work &= Available \\
Finish[i] &= false \text{ for } i=0, ..., n-1 \text{ if } Allocation_i \ne 0 \text{ else } Finish[i] = true
\end{align}
$$
2. Find a process $i$ such that both:
	1. $Finish[i]==false$ (process hasn't already finished its tasks)
	2. $Request[i] \le Work$ (will look whether the required resources to finish the process are available - and can be allocated)
3. If such a combination can be found, the process will be able to finish and return its allocated resources: $Work = Work + Allocation[i]$ and $Finish[i] = true$
   go to step 2 again
4. If $Finish[i] == false$, for some $i, 1 \le i \le n$, then the system is in deadlock state. Moreover, if $Finish[i]== false$, $P_i$ is deadlocked

Example:
![[deadlock_detection_example.png]]

- When and how often to invoke the detection algorithm?
	- has to be balanced between overhead and complete lockout/deadlock
	- there is no uniform way to answer this question
# Deadlock Recovery

The recovery from a deadlock can be done in two ways:
- Process Termination
- Resource Preemption
## Process Termination

Two possibilities:
- abort all deadlocked processes
- abort one process at a time until the deadlock cycle is eliminated. Then, the order to be terminated is important:
1. priority of process
2. how long process has computed (is it likely that it finished soon?)
3. resources the process has used (if it hasn't used a lot of resources there is no meaning in terminating it)
4. resources process needs to complete
5. How many processes will need to be terminated
6. Is process interactive or batch?
## Resource Preemption

Using this strategy, the allocated resources from one process are allocated to another.
- Take the process with a minimized cost and when a rollback is possible (process has safe state, cost of restarting is low)
- Consider starvation - not to always preempt the same process (consider aging - number of rollback in cost factor)