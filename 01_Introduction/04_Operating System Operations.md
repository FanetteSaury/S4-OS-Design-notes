When a computer system boots, the bootstrap program is started by the hardware. The bootstrap program is simple code to start the system and load the kernel and knows where the kernel is saved in secondary storage. Then, the kernel loads and system daemons are started.

The kernel is interrupt driven (hardware and software):
- Hardware interrupt by one of the devices (see [[01_Computer System Structure#Interrupt-driven|Interrupt-driven I/O]])
- Software interrupt (exception or trap) (see [[01_Computer System Structure#Interrupt-driven|Interrupt-driven I/O]])
# Multiprogramming (Batch system):
- A technique where multiple programs reside in memory at the same time. Usually, only a subset of total jobs in system is kept in memory and one job is selected and run via job scheduling.
- The CPU switches between them to **maximize CPU utilization**, but only **one program executes at a time**.
- Example: In early batch processing systems, multiple jobs were loaded into memory, and the CPU switched between them when one job was waiting for I/O.

![[multiprogrammed_system.png]]
# Multitasking (Timesharing)

- An extension of multiprogramming where the **CPU rapidly switches between processes**, creating the illusion that multiple tasks run simultaneously. This results in interactive computing as the users can interact with each job while it is running.
- Response time < 1 s, each user has at least one program executing in memory (process). If several jobs are ready to run at the same time, CPU scheduling is required.
- Example: A user browsing the web while listening to music and downloading a file.
# Dual- and Multi-Mode Operation

Dual-mode operation allows the OS to protect itself and other system components. It is split into **user mode** and **kernel mode**. Only the OS can change the **mode bit** which is provided by the hardware. The hardware checks if the mode bit is set or not.

All instruction can be executed in kernel mode. In user mode, some important operations can't be executed.

In case of the system call the OS changes to kernel mode, jumping back will switch to user mode again.

![[dual_mode_syscall.png]]

Nowadays, CPUs support multi-mode operations.
## Transition from User to Kernel Mode

Before scheduling a process and changing to the kernel process, a timer is set to interrupt the computer after some time period. This measure is taken to prevent infinite loops and a long resource usage. The timer is decremented by a hardware module. If it reaches zero, an interrupt is generated.