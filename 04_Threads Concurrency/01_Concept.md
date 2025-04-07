Almost all of today's computers provide multiple cores to take advantage of multiple threads. One process can consist of multiple threads to perform multiple tasks simultaneously, potentially improving performance significantly. The creation of a process is heavy-weight compared to the creation of a thread.

In a single threaded process, there is only one thread using all information of the process: the program code (text section), data (global and static variables), files, CPU registers, program counter (PC) and a single stack.

In multithreaded processes, the design is different:
- Every thread saves it's CPU cores state, an own stack and an own program counter
- the threads share the code, data and files
- several functions can run concurrently (this is why the values are saved on their own - each thread needs it's own registers, stack etc.)

When a [[03_Processes/02_Scheduling#Context Switch|context switch]] happens, every thread must still know it's current state for the next processing time (reason for the register saving).

![[thread_concept.png]]

For example, in a client-server architecture, the server may create a new thread for each client request to service it. The reception thread can still continue to run in order to handle new requests.
# Benefits

- **Responsiveness**: allows continued execution if a part of a process is blocked (i.e. if it is waiting for I/O), especially important for user interfaces (make sure that the UI is responsive although some processing is being performed)
- **Resource sharing**: threads share resources of a process. This is easier to maintain than shared memory or message passing.
- **Economy**: creating of and switching to a thread is less expensive compared to processes
- **Scalability**: take advantage of multicore architectures