System Calls are programming interfaces (APIs) to access the services provided by the OS/kernel. They are typically written in C or C++. Normally, the system calls are hidden in APIs of high-level programming languages.
# Implementation

Typically, a number is associated with each system call to identify it, i.e. read = 2, write = 3. This is called the *system call number*. The system call interface maintains a table indexed according to the system call numbers.

As the system call interface invokes the intended system call in the OS kernel and returns the result, the caller (function that executes the system call) doesn't have to know anything about how the system call is implemented.

Depending on the type of system call that is invoked, more parameters are required to execute it. *Calling conventions* normally declare how the parameters for functions are passed (registers/stack). There are three common ways how to pass arguments:
- Registers - as there is only a limited amount of registers per CPU, sometimes other ways to pass arguments are required
- A block/table in memory - in this case the information is stored in certain memory cells and the address of the first argument is passed to the API
![[system_calls_parameter_passing_memory.png]]
- Stack

The following figure displays the execution of the system call *open()* by a user application. The system call number for the *open()* call is saved at a location defined by the interface. Then, the system call will switch to kernel mode (either using a software interrupt - trap - or a fast system call) to execute the system call.
![[system_calls_implementation.png]]

# Types of System Calls

- Process control: create, terminate, end, abort, load, execute, get/set attributes, wait for time or event, signal event, memory allocation, memory dump in case of an error, debugger, locks
- File Management: create, delete, open, close, read, write, reposition of files, get and set attributes
- Device Management: request, release device, read, write, reposition, get/set device attributes, attach or detach devices
- Information Maintenance: get/set time or date, get/set system data
- Communications: send/receive messages (message passing model), shared-memory model to create and gain access to memory regions
- Protection: control access to resources, get and set permissions

# Standard C Library Example

![[system_calls_c_lib_example.png]]