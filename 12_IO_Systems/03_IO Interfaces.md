# Application I/O Interface

User applications use system calls to perform I/O operations, encapsulating the device behaviors. The application I/O interface is from the system call to the I/O device itself.

Using the device-driver layer, differences among I/O controllers are hidden from the kernel. Additionally, new devices that use existing drivers and protocols don't need extra work.

Each OS has its own I/O subsystem structures and device driver frameworks, making driver compatibility impossible.

![[io_systems_application_io_interface.png]]
# Kernel I/O Subsystem

The kernel I/O subsystem relays application commands to a specific device that handles the instruction. Device drivers directly talk to the device controllers, providing a uniform interface of the kernel to the I/O devices. The kernel does not have to know how to operate each device controller.

![[io_systems_kernel_io_subsystem.png]]

**Vectored I/O** allows a system call to perform multiple I/O operations. It decreases the number of context switches and system call overhead. Some versions also provide atomicity, making sure that the data won't be changed by another process.
## Device-status Table

To keep track of many I/O requests and to support asynchronous I/O, the kernel maintains a table:

![[io_systems_kernel_io_subsystem_device_status_table.png]]
## Functionalities

The kernel I/O subsystem provides additional functionalities that are important:
- **Management of the name space for files and devices**
- **Access control to files and devices**
- **Operation control** (check which operations can be performed)
- **File-system space allocation**
- **Device allocation**
- **Device driver configuration and initialization**
- **Scheduling**: devices which user process can access a given I/O device, maintaining a order via a per-device queue
- **Buffering**: data is stored in memory while it is transferred between devices to cop with device speed and transfer size mismatches as well as to maintain "copy semantics" (code should be executed in order without modifying any memory that maybe would be copied to a device)
	- Double Buffering: the kernel uses two system buffers to improve data transfer efficiency and throughput. While one kernel buffer is actively engaged with an I/O device (e.g., being filled with data from a disk or sending data to a network card), the other buffer can simultaneously transfer data to or from an application's memory space.
- **Caching**: a copy of frequently accesses data is held on a faster device to provide quicker response times
- **Spooling**: the output for a device is held if it can only server one request at a time (i.e. a printer)
- **Device Reservation**: provide exclusive access to a device for a user process
- **Error Handling**: recovering from disk read, device unavailable, transient write failures with a retry for example. Most OSes return an error number or code when the I/O request fails.
- **I/O Protection**: User processes may accidentally or purposefully (malicious) attempt to disrupt normal operation via illegal I/O instructions. Therefore, all I/O instructions are defined to be privileged and are executed using system calls.
![[io_systems_kernel_io_subsystem_sys_call.png]]
- **Power Management**: this is not strictly the domain of I/O, but is highly related. More I/O requires more power and generates more heat. Modern systems use advanced configuration and power interface (ACPI) firmware to run routines for device discovery, management, error and power management.
## Data Structures

The kernel keeps the state information for its I/O components, including open file tables, online/established network connections, and character device states. For this, many complex data structures are used.

- Linux uses object-oriented methods, supporting a uniform interface to encapsulate the difference of the operations
- Windows uses [[03_Interprocess Communication#Message Passing|message passing]] to send the I/O information from user mode to the kernel. The message is modified as it flows through to the device driver and back to the process

The following table shows a UNIX I/O kernel structure. It provides a uniform interface for files and network connections despite the difference in functionality.

![[io_systems_kernel_io_subsystem_data_structure.png]]
## Making an I/O Request

Example: reading a file from disk for a process:
1. Determine which device holds the file
2. Translate the file name to the device representation
3. Physically read the data from disk into the buffer
4. Make the data available to the requesting process
5. Return control to process

![[io_systems_kernel_io_subsystem_request_life_cycle.png]]