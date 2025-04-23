Processes can be executed concurrently and may be interrupted and preempted at any time, partially completing their execution. Accessing shared data concurrently may result in data inconsistency if there are no mechanisms that ensure the orderly execution of cooperating processes.

To provide a solution to the [[03_Interprocess Communication#Producer-Consumer Problem|producer-consumer problem]], a counter could be added to the processes to keep track of the items in the buffer. If the producer wants to produce an item but the buffer is full (`counter==BUFFER_SIZE`), it will wait in a while loop until there is space. Similarly, the consumer won't consume anything if the buffer is empty. When the producer produces an item, `counter` is incremented. After the consumer consumes an item, `counter` is decremented.

![[sync_counter_sol.png]]
# Race Conditions

Race Conditions are situations where the result is dependent on the sequence or timing of other uncontrollable events or the execution of the code on machine level, leading to unexpected or inconsistent outcomes.

The following example references the proposed solution to the [[03_Interprocess Communication#Producer-Consumer Problem|producer-consumer problem]].

Despite an increment or decrement of a counter (or variable in general) is done using one line of code (in a high-level programming language), it usually consists of multiple instructions on machine code level (assembly):

counter++ could be translated to three atomic instructions:
```
register1 = counter
register1 = register1 + 1
counter = register1
```

Because they aren't translated to a single instruction, errors can occur if they aren't executed in order. The following example shows the concurrent access of a producer and consumer process where the outcome differs depending on the order of execution:

![[sync_race_condition.png]]

The objective of synchronization is to have a system that is not vulnerable to race conditions and to synchronize access to shared data for cooperating processes.