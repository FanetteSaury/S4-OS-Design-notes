As already mentioned in the [[09_Main Memory/01_Introduction|main memory introduction]], a program needs to be loaded into memory to be executed. However, the entire program is rarely used to successfully start and run the program. The central idea of virtual memory is to reduce the amount of memory a program needs to run at a given time. If something is missing, we can load it at this time.
As programs take less memory while running, more programs can run at the same time (higher degree of multiprogramming).
# Virtual Memory and Address Space

In virtual memory, the user logical memory is separated from the physical memory. With the goal in mind that only a part of a program needs to be in (physical) memory for execution, the logical address space can be much larger than the physical address space.

![[virtual_memory_mapping.png]]

The virtual address space represents the range of addresses a process can use. It usually starts at the address 0 and has contiguous addresses until the end of the space. The size of the address space is usually decided in advance.

Usually, the virtual address space maximizes address space usage by setting up the stack at the highest logical address growing down, while the heap grows up. Using this design, there will be a hole in between the stack and heap, allowing the OS to not allocate physical memory until either of them grows to a given page.

![[virtual_memory_address_space_usage.png]]

As explained in [[09_Main Memory/01_Introduction#Memory Management Unit (MMU)|the MMU chapter]], the MMU maps from virtual addresses to physical addresses.
## Shared Libraries

System libraries can be shared between processes by mapping them into virtual address spaces. Similarly, shared memory can be realized by mapping pages (in read-write mode) into the virtual address spaces of multiple processes.

![[virtual_memory_shared_library.png]]

