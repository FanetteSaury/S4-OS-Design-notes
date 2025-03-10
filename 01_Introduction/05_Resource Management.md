# Process Management

A **process** is a program in execution. It is a unit of work within the system. Program is a passive entity, process is an active/running entity. This means that to run a program, additional information about the resources is required. The OS keeps track about this information.

The termination of a process contains the reclaim of any reusable resources (especially memory).

A single-threaded process has one instruction pointer (program counter) specifying the location of next instruction to execute. Therefore, the process executes instructions sequentially, one at a time, until it's completed.
Multi-threaded processes have one instruction pointer per thread.

The OS is responsible for:
- Creating and deleting both user and system processes
- Suspending and resuming processes
- Providing mechanisms for process synchronization
- Providing mechanisms for process communication
- Providing mechanisms for deadlock handling
# Memory Management

To execute a program all (or part) of the instructions and data must be in memory. Memory management determines what is in memory and when. This is used for optimization of CPU utilization and computer response to users.

- Keeping track of which parts of memory are currently being used and by whom
- Deciding which processes (or parts thereof) and data to move into and out of memory
- Allocating and deallocating memory space as needed
# File System Management

The OS provides a uniform, logical view of information storage. It abstracts physical properties to a logical storage unit, a file.

- Files are usually organized into directories.
- Access control
- Creating and deleting files and directories
- Primitives to manipulate files and directories (naming, renaming, metadata etc.)
- Mapping files onto secondary storage
- Backup files onto stable (non-volatile) storage media
# Mass-Storage Management

The mass-storage usually consists of disks used to store data that does not fit in main memory or data that must be kept for a long period of time.

- Mounting and unmounting
- Free-space management
- Storage allocation
- Disk scheduling (in multiple processor systems, hold a certain order - which process request is handled by the disk)
- Partitioning (multiple logical drives of single disk)
- Protection (maybe some requests to the disk are harmful for the disk and shouldn't be executed)
# Caching

see [[02_Storage Structure]]
# I/O Subsystem

The OS provides an interface to access hardware devices in a uniform way (same API). This role is assigned to the I/O subsystem.

- Memory management of I/O including
	- buffering: storing data temporarily while it is being transferred
	- caching: storing parts of data in faster storage for performance
	- spooling: the overlapping of output of one job with input of other jobs
- General device-driver interface
- Drivers for specific hardware devices