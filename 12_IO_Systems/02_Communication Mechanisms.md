This page discusses how the device and the CPU exchange data. Primarily, the CPU decides this. However, the device has to be ready to send and receive data. As the I/O device often operates at different speeds than the CPU, there are several possible mechanisms to communicate when the device is ready.
# Polling

In polling, the CPU asks the device continuously until the status is OK. This results in no delay for operation, but it paralyses the CPU (busy-wait):

1. Read busy bit from status register until it is 0 (= device is not busy)
2. Host sets write bit and copies data into data-out register
3. Host sets command-ready bit (to signal that the device should perform the task written in the port)
4. Device controller sets busy bit
5. Device controller executes transfer
6. Device controller clears busy bit, error bit, and command-ready bit after the transfer is done

This approach is reasonable if the device is (very) fast, but very inefficient if the device is slow.
# Interrupts

Because [[#Polling]] can result in a waste of resources, a more performant mechanism was developed using interrupts.

Here, the device interrupts the CPU as soon as it is ready, which is checked after almost every instruction. The interrupt controller indicates the interrupt number to the CPU. The CPU uses its  interrupt vector table to be able to call the corresponding interrupt handler matching the number.

This approach generates (at least) two context switches: one at the start and one at the end.

![[io_systems_interrupts.png]]

Interrupt chaining is a method used to handle interrupts from multiple I/O devices when there are fewer interrupt request lines (IRQs) available on the processor than there are devices. Instead of each device having its own dedicated interrupt line to the processor, devices share one or more lines in a specific arrangement. When the processor acknowledges the interrupt, it doesn't immediately know which device in the chain triggered it. The processor (or an interrupt controller) then queries the devices in the chain, usually starting with the device at the "head" or highest priority position in the chain. The first device in the chain that actually generated the interrupt identifies itself and its interrupt is serviced. If the first device didn't generate the interrupt, it passes the acknowledgment signal (or a similar signal) down the chain to the next device. This process continues until the interrupting device is found.
# Direct Memory Access (DMA)

In **Programmed I/O**, the CPU directly controls every step of the data transfer, moving data typically one byte or word at a time between the I/O device and memory. This results in high CPU overhead and is inefficient for large data volumes.

Conversely, **Direct Memory Access (DMA)** offloads this task to a specialized DMA controller. The CPU only initiates the transfer of a block of data, after which the DMA controller manages the direct movement between the I/O device and memory, freeing the CPU for other tasks and making DMA much more efficient for bulk data transfers.

The OS writes the DMA command or operation into memory, consisting of:
- source and destination addresses (device and memory location)
- read or write mode
- count of bytes to read or write
The location of the command block is sent to the DMA controller, starting the transfer. Then, the DMA controller will be bus master, grabbing it from the CPU. Although it is cycle stealing from the CPU, it is still much more efficient. After the operation has finished, an interrupt is sent to the CPU.

![[io_systems_dma.png]]

