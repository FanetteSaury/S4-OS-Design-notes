# Operating System Services

An operating system provides an environment for execution of programs and services to programs and users.

Functions that are helpful to the user:
- **User Interface**: Almost all operating systems have a user interface (UI)
	- Command Line Interface (CLI): sometimes implemented in the kernel, sometimes by system program (shells). CLIs fetch a command from the user and execute it.
	- Graphical User Interface (GUI): user-friendly desktop interface, usually containing mouse, keyboard, and monitor.
	- Touch-screen
	- Batch
- **Program Execution**: load a program into memory and run the program - either normally or abnormally indicating an error
- **I/O operations**: If a running program requires I/O, the OS must be able to fulfill the required actions for the user
- **File-System Manipulation**: read and write files and directories, create and delete them, search them, list file information, permissions management
- **Communications**: exchange of information between processes (shared memory/message passing) or over the network
- **Error Detection**: The OS needs to be constantly aware of possible errors (CPU, memory, I/O, or user program). For each type of error, the OS should take the appropriate action to ensure correct and consistent computing.

Functions that ensure the efficient operation of the system itself:
- **Resource Allocation**: resource must be allocated to each user or job that is running
- **Logging**: Creating a protocol of how much and what kinds of computer resources are used by users
- **Protection and Security**:
	- Protection: controlling of access to system resources
	- Security: access to the system from outsiders, defending I/O devices from invalid access attempts

The following figure represents a view of the OS services. Usually, the user interfaces access the operating system services through system calls.

![[os_services_overview.png]]
# System Services

System programs provide a convenient environment for program development and execution. The system services is normally the users' view of the operating system. Some of them are simply user interfaces to system calls, others are considerably more complex.

- File Management and Modification
- Status Information
- Programming-language support
- Program loading and execution
- Communications
- Background Services (services, subsystems, daemons)
- Application programs