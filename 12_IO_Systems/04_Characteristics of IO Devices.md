Devices vary in many dimensions, described further in this page. Even though some devices seem very similar, the details of the communication are usually hidden. The details are handled by device drivers.

Broadly, I/O devices can be grouped by the OS into:
- Block I/O devices
	- include devices where data can be read or written in a size of blocks (one or more blocks of a certain size), i.e. disks
	- normally have random access (seek command to set the location of the block to read or write)
	- **Raw I/O** or **direct I/O** describes a mode of data transfer that bypasses the operating system's buffer cache and sometimes other file system layers. Instead, data is moved directly between the application's memory buffers and the storage device. Alternatively, file-system access can be used.
	- Memory-mapped file access: data that is in consecutive addresses in memory are also consecutive blocks (possible with block devices)
- Character I/O devices (Stream)
	- Device that processes data as a continuous **stream of bytes or characters**, one at a time, or in variable, small quantities. They provide a serial flow of data.
	- Additionally, you often don't know what data and when they will be given as an input or output.
	- Examples: keyboards, mice, serial ports
- Network devices
	- Network devices vary enough from block and character device to have their own interface, called socket interface.
	- A connection is mapped to a certain identifier which is mapped to a socket/buffer.
	- The socket has a unique ID, usually consisting of the IP address and a port number, and refers to the buffer maintained for each process.
- Clocks and Timers
	- They are usually installed as hardware on the mainboard and can be accessed by the OS.
	- The programmable interval timer can be used for timed interrupts. To program more than one timer, the OS is required. Then, the timer is set for the earliest event among them. After the interruption by the earliest event, the timer is set for the second earliest event.
# Characteristics

![[io_systems_characteristics_io_devices.png]]

## Transfer Schedule

- **Blocking**: when I/O is performed, the process is suspended until the I/O is completed. This is easy to use and implement, but generates a big overhead.
- **Nonblocking**: even though the I/O might cannot fulfill the requested number of bytes (read or write), it just returns as much as possible. The process can instantly continue its operation.
- **Asynchronous**: when the I/O request has been issues, the process runs while the I/O is being executed. The I/O subsystem signals the process when the I/O operation is completed.

![[io_systems_characteristics_io_devices_transfer_schedule.png]]