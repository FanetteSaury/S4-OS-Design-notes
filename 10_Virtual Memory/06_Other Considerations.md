# Prepaging

Prepaging is an alternative to demand paging. To reduce the large number of page faults that occur at the process startup, prepaging can be performed. In this case, all or some of the pages a process may need are loaded before they are referenced. If prepaged pages are unused, I/O and memory was wasted.
# Page Size

Sometimes, OS designers have the choice about how big the pages should be. This decision isn't easy as there are several factors that have to be taken into account:
- Fragmentation: a smaller page size will lead to less fragmentation
- Resolution (how well the loaded frames are referenced/used): smaller page size will result in better resolution as it can be split and paged out/in more gradually
- Number of page faults: locality can be reflected better
- Locality
- Page table size: a bigger page size will result in a smaller page table size as less pages exist
- I/O overhead: a bigger page size will lead to less I/O transfers when paging/swapping is performed
- TLB size and effectiveness

The page size is always a power of 2, usually between $2^{12}$ and $2^{22}$.
# TLB Reach

TLB reach refers to the amount of memory that is accessible from the TLB:
$\text{TLB Reach} = \text{TLB Size } * \text{ Page Size}$

Ideally, the working set (all pages referenced in the current period of time) of each process is stored in the TLB. Otherwise, there is a high amount of page faults.

Because increasing the page size may lead to an increase in fragmentation, multiple page sizes could be used to allow applications the opportunity to use them without an increase in fragmentation.
# Program Structure

Program structure affects the program performance in terms of memory access.

![[virtual_memory_others_program_structure.png]]
# I/O Interlock

If an I/O devices is used, the buffer should be fixed to a certain location in the physical memory to ensure that it is saved into the right place of the process.

To avoid an error, I/O interlocks are used. They enforce that pages are locked into memory (pinning of pages).

![[virtual_memory_others_io_interlock.png]]