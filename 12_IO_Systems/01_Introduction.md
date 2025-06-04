As every process is split into [[05_CPU Scheduling/01_Concept|CPU bursts and I/O bursts]], managing I/O devices has great impact on the overall systems' performance. Because I/O devices vary greatly and new types of devices are introduced frequently, this provides a major challenge of OS design.

I/O is a major factor in system performance:
- it demands the CPU to execute a device driver and the kernel I/O code
- Context switches happen due to interrupts
- Data copying and network traffic (especially stressful)
# PC Bus Structure

There are several hardware components involved to establish the I/O subsystem:

- **Port**: interface or connection point on a computer that allows it to communicate with external or internal devices. It acts as a gateway for data to enter or leave the system
- **Bus**: set of electrical conductors (wires or traces on a printed circuit board) that transmit data, addresses, control signals, and power between various components within a computer system
	- **System Bus** (already known): connects the CPU to main memory
	- **I/O or Peripheral Bus (i.e. PCI, PCIe)**: Connects the CPU (often via a bridge or chipset) to peripheral device controllers
		- **Expansion bus** connects relatively slow devices, i.e. a keyboard or a mouse
		- Can be implemented in two ways:
			- **Daisy chaining**: Devices are connected one after another, like links in a chain. There's a "bus grant" line (or a similar control signal) that passes sequentially through each device. When the bus controller (e.g., part of the CPU or a dedicated bus arbiter) indicates the bus is available, it sends a bus grant signal to the first device in the chain. If that first device wants to use the bus, it takes control and does not pass the grant signal further down the chain. If the first device does not need the bus, it passes the grant signal to the next device in the chain. This continues until a device that needs the bus accepts the grant, or the signal reaches the end of the chain. This is an old concept and not preferred.
			- **Shared direct access**: multiple I/O devices are connected to a common (shared) set of bus lines and can directly access system memory. Multiple devices (like the CPU or a DMA-capable I/O controller) can request to become the "bus master." The bus master is the device that currently has control of the bus and can initiate data transfers.
- **Device Controller** (host adapter): specialized electronic circuit (often a chip or a set of chips) that manages the operations and data transfer for a specific type of I/O device or a group of similar devices. It acts as an intermediary between the relatively high-level commands from the CPU/operating system and the low-level, device-specific operations. They are primarily located either directly onto the motherboard (often within the chipset or CPU) or as separate expansion cards that plug into slots like PCIe.
- **Device Driver**: piece of software that acts as a translator or intermediary between the operating system (OS) and a specific hardware device (via its controller). Each hardware device typically requires a specific driver. It encapsulates device details and provides a uniform interface to the I/O subsystem.

![[io_systems_pc_bus_structure.png]]
# CPU Accessing the Device

With the help of the device driver, the OS translates instructions or I/O commands to device specific instructions. The I/O devices usually provide registers where the driver places the commands, addresses, and the data to write, or they read data from the register to check whether the execution has successfully completed. In general, they provide a data-in register (return values from the I/O device), a data-out register (data to write to the I/O device), a status register containing status codes, and a control register to submit operation instructions.

But how does the CPU access the device using the bus? There are several methods that provide a solution to this question.
## Memory-mapped I/O

In memory-mapped I/O, each device gets a range of the virtual memory address space, used to communicate with the device controller. The communication is performed using the shared memory bus. However, the addresses in the range cannot be used for accessing the main memory, representing a major disadvantage of this method.

![[io_systems_memory_mapped_io_1.png]]
![[io_systems_memory_mapped_io_2.png]]

The following image represents an example used in the Intel architecture.
![[io_systems_memory_mapped_io_example.png]]
## Port-mapped I/O

Using port-mapped I/O, devices have a separate bus, providing a second address space separated from the memory. This also requires special CPU instructions to access the device address space. 

![[io_systems_port_mapped_io.png]]
## Port-mapped I/O using the memory bus

(not covered in this course but worth mentioning)

In this case, devices are connected to the shared memory bus. However, the bus contains an additional bit cable, determining whether the bus is used for memory or for I/O. This also requires special CPU instructions to execute I/O operations, but it connects the advantages of both previously described methods.