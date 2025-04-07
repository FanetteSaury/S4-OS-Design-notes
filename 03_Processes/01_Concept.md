A process is a **program in execution** and happens when an application is loaded into memory to run. An executable program is a passive entity stored on disk. In contrast, the process is active. Using the instruction pointer (also called program counter), the execution progresses in sequential fashion.

A process consists of multiple parts:
- Text section (program code/machine code itself)
- Current activity (program counter, processor registers)
- Stack (function parameters, return addresses and local variables)
- Data section (global, static variables that live during the entire process lifetime)
- Heap (dynamic memory for variables or data that need to exist for a longer time than a function call, initially small - gets bigger in time)

![[process_concept_memory.png]]

# Process States

A process is always in a state, representing its current operations:
- **New**: a process is freshly created
- **Running**: program code/instructions are being executed
- **Waiting**: process is waiting for some event to occur (i.e. I/O, waiting for signal)
- **Ready**: process is waiting in a queue to be assigned to a processor
- **Terminated**: process has finished execution

![[process_states.png]]

# Process Control Block (PCB)

A process control block (PCB), also sometimes called a process descriptor, is a data structure used by an operating system to store all the information about a process. The kernel stores PCBs in a process table. It consists of:

- [[#Process States|Process State]]
- Program counter: location of next instruction to execute
- CPU registers: contents of all process-centric registers (CPU state is saved when a process stops execution)
- CPU scheduling information: priorities, scheduling queue pointers
- Memory-management information: memory allocated to the process
- Accounting information: CPU used, clock time elapsed since start, time limits
- I/O status information: I/O devices allocated to process, list of open files

![[process_control_block.png]]

The following figure displays the representation of the PCB data structure in the Linux kernel:

![[process_representation_linux.png]]