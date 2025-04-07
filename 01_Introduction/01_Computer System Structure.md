A Computer System can be divided into four components:
- **Hardware**: provides basic computing resources (CPU, RAM, I/O devices)
- **Operating System**: 
	- in the middle between hardware and application programs
	- nowadays we run a lot of programs at the same time. one of the main roles is to coordinate the HW resources among the application programs
	- control of the hardware instead of software directly (drivers, less crashes and errors)
- **Application programs**: make use of the computer (text processors, web browsers etc.)
- **Users**: people, machines, other computers

Usually, application programs communicate with the OS to access the hardware (using syscalls).

The user’s view of the computer varies according to the interface being used. This is an abstract view of the components of a computer system:
![[abstract_computer_system_structure.png]]
# Operating Systems Definition

Operating systems have a variety of purposes which always depend on the person using them. There is no universally accepted definition of the term.
Generally speaking, an OS is a **resource allocator** and **control program** making efficient use of HW. It could also be seen as "everything a vendor ships when you order an operating system."

**Kernel**: The one and only program running at all times on the computer
Everything else is either:
- A **system program**: ships with the operating system, but is not part of the kernel
- An **application program**: all programs not associated with the OS
Today, OSes for general purpose also include **middleware** - a set of software frameworks that provide additional services to application developers, i.e. databases, multimedia, graphics.
# Computer System Operation

A computer consists of one or more CPUs. The hardware is connected to the mainboard using a controller per device/protocol. A device controller maintains some local buffer storage and a set of special-purpose registers. The device controller is responsible for moving the data between the peripheral devices that it controls and its local buffer storage. Therefore, the controllers and the CPUs can work independently from each other. The CPU and controllers are all connected using a common **system bus** which is controlled by the CPU. The communication between I/O devices and the CPU is through the memory.

Each device controller type has an operating system device driver to manage it. Device drivers provide a uniform interface between controller and kernel. They are used to specify the interaction with a device like a manual to deliver an order to the device and receive the output again.

![[computer_system_operation_1.png]]

The term **I/O** refers to the operation from the device to the local buffer of the controller.
## I/O

To start an I/O operation, the device driver loads the appropriate registers in the device controller. The device controller, in turn, examines the contents of these registers to determine what action to take (such as “read a character from the keyboard”). The controller starts the transfer of data from the device to its local buffer. Once the transfer of data is complete, the device controller informs the device driver that it has finished its operation.

The CPU of a computer system is always busy. Therefore, the device controller needs to notify the CPU that the requested job is completed. There are some possibilities: polling with or without busy wait or using interrupts.
### Polling

Polling is the easiest mechanism to implement the I/O communication. The CPU asks the device regularly if the device is ready.
- With busy wait: CPU permanently polls the status (+no delay, -virtually paralyzes the CPU)
- Without busy wait: CPU polls the device at regular intervals and works on different tasks if the device is not ready
### Interrupt-driven

In this case, the device controller sets a CPU interrupt using the interrupt controller. The CPU suspends the currently running process and executes the interrupt handler.

The **interrupt controller**:
- is connected to each device that wants to send an interrupt
- is connected to the CPU using the interrupt pin
- tells the CPU the interrupt number

The CPU possesses an **interrupt vector table** which consists of pointers (=**interrupt vectors**) to functions which handle the interrupt (=**interrupt** **service routines**). Generally, the table of pointers is stored in low memory (the first hundred or so locations). In case of an interrupt, the interrupt controller tells the CPU the interrupt number. This number will be used as an index in the interrupt vector table to jump to the respective function.

![[interrupt_driven_io_1.png]]

The CPU checks after (almost) every instruction if the interrupt pin is set.
- If yes: CPU stops normal execution
	- CPU saves the instruction pointer and context (usually on the stack)
	- CPU gets the interrupt number $n$
	- CPU jumps to the interrupt handler that is referenced at the index $n$ of the interrupt vector table
	- CPU continues the execution from this point.
The jump back out of the interrupt service routine is done using special instructions which recover the instruction pointer and context before the interrupt. Then, the normal execution continues.

![[interrupt_driven_io_2.png]]

Most CPUs have two interrupt request lines. One is the non-maskable interrupt, which is reserved for events such as unrecoverable memory errors. The second interrupt line is maskable: it can be turned off by the CPU before the execution of critical instruction sequences that must not be interrupted. The maskable interrupt is used by device controllers to request service.

Unlike hardware interrupts, which are triggered by external devices (e.g., keyboard, network), traps and exceptions originate **from within the processor** during execution.
An **exception** is a broader term that includes traps, faults, and aborts. Exceptions are **synchronous events** caused by the program's execution.
Types of Exceptions:
1. **Traps** – intentionally generated by the processor to **transfer control to the OS kernel** for handling, execution continues after handling (e.g., system calls, debugging breakpoints). 
2. **Faults** – Can be corrected and resumed (e.g., page faults).
3. **Aborts** – Critical errors, execution cannot continue (e.g., memory corruption, division by zero).
### Direct Memory Access (DMA)

Using a direct memory access structure, the device can directly access the main memory. In this case, the device controller transfers large blocks of data from its local buffer directly into the main memory without CPU intervention. After finishing, only one interrupt is set and execution is continued.

DMA is often used for high-speed I/O devices.