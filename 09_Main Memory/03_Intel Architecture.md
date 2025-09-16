Intel is one of the most dominant chip manufacturer.
- Intel Pentium CPUs are 32-bit and use the IA-32 architecture
- Current Intel CPUs are 64-bit and use the IA-64 architecture
# IA-32

The IA-32 architecture supports both segmentation and segmentation with paging.

Segmentation refers to dividing the memory into their usage types (i.e. symbol table, code, global variables). Each segment has a different size (when used without paging), up to 4 GB or 16 K per process. The segments are divided into two partitions:
1. up to 8K segments are private to the process (kept in local descriptor table - LDT)
2. up to 8K segments shared among all processes (kept in global descriptor table - GDT)

A logical 32 bit address is separated into:

| selector | offset |
| -------- | ------ |
| 16 bit   | 16 bit |

which produces a linear address:

| s (segment) | g (global - LDT/GDT) | p (protection) | offset |
| ----------- | -------------------- | -------------- | ------ |
| 13 bits     | 1 bit                | 2 bits         | 16 bit |
![[main_memory_intel_ia32_linear_addr.png]]

When paging is used, the linear address is given to the paging unit (MMU) which generates the physical address in main memory. It uses two level paging to retrieve the final address.

![[main_memory_intel_ia32_physical_addr.png]]

![[main_memory_intel_ia32_physical_addr_2.png]]
## Page Address Extension (PAE)
>[!Todo] PAE video

> [!Warning] will be at exam most probably

![[Pasted image 20250608150707.png]]

Because the 32 bit addressing limits the physical address space to 4 GB, Intel created the page address extension (PAE), allowing 32 bit applications access to more than 4 GB of memory space.

In this case, three level paging is used, where the top two bits are used to get a pointer to the page directory. The page directory and page table entries are 64 bits in size. This mechanism increases the address space to 36 bits (up to 64 GB).

![[main_memory_intel_ia32_pae.png]]
# IA-64

64 bits provides an enormous amount of space in the address space. In practice, only 48 bits are used for addressing. Page sizes of 4 KB, 2 MB (red offset in image), or 1 GB (green offset in image) in a four level hierarchical page table can be used.

![[main_memory_intel_ia64_address.png]]

Page address extension (PAE) can be used too to extend 48 bit virtual addresses to 52 bits physical addresses.

![[main_memory_intel_ia64_pae.png]]