A system consists of resources of different types ($R_1, R_2, ..., R_m$). Each resource type $R_i$ has $W_i$ instances (same amount of instances as the resource type number).

Each process utilizes a resource in this order:
1. request
2. use
3. release
# Deadlock in a Multithreaded Application

To achieve a deadlock situation, two mutex locks are created and initialized:

![[deadlock_code_multithreaded.png]]

Then, the deadlock can be achieved if both threads run at the same time (first thread has lock on first_mutex, second thread has lock on second_mutex and both wait for the other mutex):

![[deadlock_code_multithreaded_2.png]]

The deadlock can be illustrated with a resource allocation graph. If a cycle occurs in this graph, we encounter a deadlock situation.

![[deadlock_code_multithreaded_3.png]]

# Characterization

A deadlock can only occur if the following four conditions hold simultaneously:
- **Mutual exclusion**: only one process at a time can use a resource
- **Hold and wait**: process holds at least one resource and waits to acquire additional resources held by other processes (it will wait and still owns a resource)
- **No preemption**: resource can be released only voluntarily by the process holding it
- **Circular wait**: there is a cycle in the resource allocation graph, every process is waiting on another process
# Resource Allocation Graph

A graph consists of a set of vertices V and a set of edges E
- V is partitioned into:
	- $P = {P_1, ..., P_n}$ = processes in the system
	- $R = {R_1, ..., R_m}$ = resource types in the system
-  Instances of resource types are written with black dots in the resource type
- E is partitioned into:
	- directed edge $P_i \rightarrow R_j$ = request edge (process requesting a resource type)
	- directed edge $R_j \rightarrow P_i$ = assignment edge (process currently holding an instance of a resource type)

Example of a resource allocation graph:
![[deadlock_rac_example.png]]

Cycles can exist without creating a deadlock based on the amount of instances in the resource type:
- If a graph contains no cycles $\implies$ no deadlock
- If a graph contains a cycle $\implies$
	- if only one instance per resource type, then a deadlock has occurred
	- if several instances per resource type, then a deadlock could arise but it has to be checked first
