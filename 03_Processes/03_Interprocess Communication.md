Processes within a system may be independent (not sharing any information) or cooperating (can affect or  be affected by other processes and share data).

Reasons for cooperating processes:
- Information sharing
- Computation speedup
- Modularity
- Convenience

If processes want to cooperate, they need inter-process communication (IPC). There are two models of IPC: shared memory and message passing.
# Producer-Consumer Problem

The producer-consumer problem is a paradigm for cooperating processes which should be fulfilled by the IPC. The producer process produces information that is consumed by a consumer process. There is a buffer between the producer and the consumer used to store information that is exchanged. The buffer can either be *unbounded*, placing no limit on the size of the buffer (unlimited amount of information exchanged), or bounded, providing a fixed buffer size.

![[process_ipc_producer_consumer.png]]
# Shared Memory

In the shared memory IPC model, an area of memory is shared among the processes that wish to communicate.

![[process_ipc_shared_memory.png]]

In this case, the communication is under the control of the user processes and not the OS. Consequently, the user processes have to **synchronize their actions** when they access shared memory.
# Message Passing

Message passing is provided by the OS. So, the OS maintains the queue of messages, providing an easy mechanism for synchronization. When a process wants to send a message, the message is sent to the kernel memory space and then copied into the message queue.

The IPC facility provides two system calls for interaction: `send(message)` and `receive(message)`
The message size is either fixed or variable.

If processes $P$ and $Q$ wish to communicate, they must establish a common communication link between them and exchange messages via send/receive system calls.

## Implementation of Communication Links

The physical implementation can be done using shared memory, a dedicated hardware bus or the network. Logically, it can be direct or indirect, synchronous or asynchronous, and automatic or explicitly buffered.

Afterwards, the logical aspects are described closely.
### Communication Direction

The direction of the communication decides how processes interact with each other.
#### Direct Communication

In direct communication, the processes must name each other explicitly:
- `send(P, message)` - send a message to process P
- `receive(Q, message)` - receive a message from process Q

There is always only one link between exactly one pair of processes. The link may be unidirectional, but is usually bidirectional.
#### Indirect Communication

In indirect communication, the messages are sent to and received from a common mailbox (ports). Each mailbox is associated to a unique id. 

Communication and a link can only succeed if processes share a common mailbox. However, the link may be associated to many processes and may eb unidirectional or bidirectional.

Operations that can be performed:
- create a new mailbox/port
- send (`send(A, message)` - send a message to mailbox A) and receive (`receive(A, message)` receive a message from mailbox A) messages through a mailbox
- destroy a mailbox

There are several challenges associated if a mailbox is shared between multiple processes. It can be unclear, which process receives the message. Solution approaches:
- Allow a mailbox to be associated with at most two processes. In this case, this setting is not allowed.
- Use synchronization to only allow one process to execute a receive operation at a time.
- Allow the producer to select the receiver. In this case, the producer decides which process will have to receive it.
### Synchronization

Message passing is either blocking (wait until operation is done) or non-blocking (do not wait). Blocking is considered synchronous, non-blocking is considered asynchronous:

- **Blocking (synchronous)**:
	- **blocking send**: the sender sends its message and waits until someone receives the message
	- **blocking receive**: the receiver waits until a message is available to be processed
- **Non-blocking (asynchronous)**: processes don't know when they have to access the mailbox
	- non-blocking send: the sender sends the message and continues its processing
	- non-blocking receive: the receiver checks the mailbox and either receives a valid message which he will process or a null/invalid message
### Buffering

A queue of messages is maintained to store information that are transferred between processes. There are different ways to implement a buffer:

- **Zero capacity**: no messages are queued at all. Here, a sender must wait for the receiver (only works in synchronous settings)
- **Bounded capacity**: finite length of $n$ messages. The sender must wait if the link is full
- **Unbounded capacity**: infinite length, the sender never waits (only works in asynchronous settings)
# Example of IPC Systems
## Pipes

Pipes are a fundamental mechanism for **interprocess communication (IPC)**, allowing two or more processes to exchange data. Pipes are usually a **unidirectional channel** connecting the output of one process to the input of another. However, it could also be used as a bidirectional channel.
### Ordinary (Anonymous) Pipes

These are temporary and exist only as long as the related processes are running. They are typically used for communication between a parent process and its child processes (or between sibling processes created by the same parent). They don't have a name in the file system.

Producers write to one end (write-end) of the pipe, consumers read from the other end (read-end)
### Named Pipes

These are more persistent and can be used for communication between unrelated processes. They have a name in the file system (they appear as special files). Any process with the appropriate permissions can open and use a named pipe for communication, even if they don't have a direct parent-child relationship. Named pipes need to be explicitly created (e.g., using the `mkfifo` command or system call) and can persist even after the processes using them have terminated (until explicitly deleted).