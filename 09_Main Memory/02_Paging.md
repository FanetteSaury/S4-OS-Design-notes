To avoid external fragmentation, in paging, the physical address space of a process can be noncontiguous. It can be scattered all over the physical memory.

This is achieved by dividing the physical memory into equal sized chunks called ***frames*** (size is power of 2, usually between 512 bytes = $2^9$ bytes and 16 MB = $2^{24}$ bytes). Similarly, the logical address space is split into chunks of the same size called ***pages***.

The pages of a program can thus be mapped to the available frames in main memory, not necessarily contiguous. This is done using a ***page table*** which performs the translation of logical to physical addresses. Page tables are kept for each existing process. In addition, a list of free frames is maintained.

Although no external fragmentation can occur, internal fragmentation happens if a process' request does not exactly fit into the requested pages.
# Address Translation Scheme
>[! TODO]
>Watch useful illustration https://www.youtube.com/watch?v=6neHHkI0Z0o

A logical address consists of page number (p) and an offset (d) within the page. The size of the virtual address depends on the size of the logical address space and the size of the page:
> [! TODO ] have in mind before exam
- if the space has a size of $2^m$ bytes, $m$ bits are required for an address in total
- if a page has a size of $2^n$ bytes, $n$ bits are used as offsets (each byte of the page needs a unique address)

| page number | page offset |
| ----------- | ----------- |
| $p = m - n$ | $d=n$       |
The translation of a logical address is done using the page table:
1. split the logical address into page number (p) and page offset (d)
2. use p as an index in the page table (which is saved as an array)
3. retrieve the frame number of the physical memory
4. combine the frame number with the original page offset d to retrieve the physical memory address

In the following image, a page size of 4 KB = $2^{12}$ bytes, so 12 bits are used for the offset. This is represented by the hexadecimal numbers inside of the frame.
![[main_memory_paging_address_translation.png]]

Here is an example of the allocation of a new process (grey slots are empty):
![[main_memory_paging_free_frames.png]]
# Page Tables

A page table is kept in main memory for each process. PTBR and PTLR (see below) are updated after each context switch because they differ from another. These values are saved in the PCB.

- the page table base register (PTBR) points to the page table
- the page table length register (PTLR) indicates the size of the page table

Because the page table resides in main memory too, the translation of an address has to be done using two memory accesses; one for the translation of the address and one for the actual data operation.
## Translation Look-Aside Buffer (TLB)

The two memory access problem can be solved by the use of a special fast-lookup hardware cache called translation look-aside buffer (TLB, also called associative memory). They provide the possibility of a parallel lookup of every entry.

Some TLBs store address-space identifiers (ASIDs) in each TLB entry which uniquely identifies each process to provide address-space protection for that process. Otherwise, the TLB has to be flushed at every context switch.

On a TLB miss (not contained in the TLB), the value is loaded into the TLB for faster access next time.

![[main_memory_paging_tlb.png]]
## Effective Access Time (EAT)

The *hit ratio* refers to the percentage of times that a page number is found in the TLB (ratio of TLB hits). For example, an 80% hit ratio means that we find the desired page number in the TLB 80% of the time.

$$
\begin{align}
EAT &= p*m+(1-p)*2*m \\
p &= \text{hit ratio} \\
m &= \text{time to access memory}
\end{align}
$$
Example: Consider a hit ratio of 99% and 10 ns to access memory
$EAT = 0.99*10ns+0.01*20=10.1 ns$
in this case, only a slowdown of 1% in access time occurs.
## Memory Protection

Memory protection is implemented by associating a protection bit with each frame in the page table to indicate if the page is read-only or read-write. More bits can be added to indicate other situations.

Normally, a valid-invalid bit is additionally attached to each entry in the page table:
- *valid* indicates that the associated page is in the process' logical address space, and is thus a legal page
- *invalid* indicates that the page is not in the process' logical address space

Any violations result in a trap to the kernel.

![[main_memory_paging_valid_invalid.png]]
## Shared Pages

Pages can be shared between different processes, i.e. can one copy of read-only (reentrant) code be shared (text editors, compilers, window systems).

![[main_memory_paging_shared_pages.png]]
## Structures

Memory structures for paging can get huge using a single level, resulting in a huge overhead of memory usage. There are different approaches that divide the page table into smaller units.
### Hierarchical Page Tables

In hierarchical page tables, there are simply more levels of page tables used. The logical address is split into multiple parts to get the references to smaller data structures.

In the case of two-level paging using a 32-bit machine (= a logical address has 32 bits) with 4 K page size, the address is split into:
- page number of 20 bits -> further divided into
	- 10 bit outer page table number
	- 10 bit inner page table offset
- page offset of 12 bits

![[main_memory_paging_hierarchical_1.png]]

![[main_memory_paging_hierarchical_2.png]]

This can be extended to three or even four levels (nowadays, four levels are often used). Especially for 64-bit logical addresses, three or four level hierarchy makes sense.
### Hashed Page Tables

Hashed page tables apply a hashing function to the page number to retrieve the index of the hash table (bucket). Because hash collisions can occur, each element consists of:
- the virtual page number (to make sure to get the right entry)
- the value of the mapped frame in physical memory
- a pointer to the next element

![[main_memory_paging_hashed_pt.png]]

A variation for 64-bit addresses is called clustered page tables. The difference between the hashed page table is that each entry refers to several pages rather than 1.
### Inverted Page Tables

Instead of maintaining the mapping of pages to frames for each process, all physical frames are tracked. The page table consists of one entry for each frame in the memory. The entry consists of:
- virtual address of the page that is stored in the frame
- information about the process that owns the page

This approach decreases the amount of memory needed to store each page table. However, it increases the time needed to search the table when a reference occurs (linear traversal). Using a hash table and TLBs can reduce the required time.

![[main_memory_paging_inverted_pt.png]]
# Swapping

A process can be swapped temporarily out of memory to a backing store (secondary storage), and then brought back into memory for continued execution. Using swapping, the total physical memory space of processes can exceed the amount of physical memory.

**Roll out, roll in** swapping can be used for priority-based scheduling algorithms. In this case, lower-priority processes are swapped out so higher-priority processes can be loaded and executed.

![[main_memory_paging_swapping.png]]

If the next process to receive CPU time is not in memory, another process has to be swapped out and the desired process has to be swapped in. This can significantly increase the time required to perform a context switch.
However, there are other constraints on swapping as well:
- pending I/O (can't swap out a process as the I/O would occur to the wrong process then, possibly leading to a corrupt process)
- as a solution, I/O can always be transferred to kernel space and then to the I/O device or into the other direction. This process is known as double buffering and adds an overhead.

Standard swapping is not very commonly seen in modern OSes, modified versions are usually deployed.

On mobile systems, swapping is normally not supported because they use flash memory, having a limited number of write cycles. They have other approaches to free memory if it is low:
- iOS asks apps to voluntarily release allocated memory
	- read-only data is thrown out and reloaded from flash if needed
	- failure to free can result in termination
- Android terminates apps if low free memory, but first writes the application state to flash for a fast restart

Swapping can be more flexible when paging is used, certain parts of a program can be swapped out. Often only read-only pages are swapped out and in when necessary to reduce unexpected errors.

![[main_memory_paging_swapping_2.png]]







