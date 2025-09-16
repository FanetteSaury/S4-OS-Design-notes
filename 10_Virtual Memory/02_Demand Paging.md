In demand paging, a page is only brought into memory when it is needed. Consequently, not the entire process is loaded into memory during startup. If a page is needed, the page is referenced. However, if it is an invalid reference, the system aborts. If it is just not in memory, it will be brought into memory.

This results in following advantages:
- Less I/O needed, no unnecessary I/O
- Less memory needed
- Faster response

The concept is similar to [[02_Paging#Swapping|swapping]]. With swapping, the pager guesses which pages will be used before swapping out again. Instead, the pager brings in only the necessary pages (which are requested).
## MMU Functionality

The MMU needs to support new functionality to implement demand paging:
- If pages needed are already memory resident -> no changes
- If page needed and not memory resident -> need to detect and load the page into memory from storage without changing the program behavior (execute the same instruction again) and without the programmer needing to change his code

A valid-invalid bit is attached to each entry in the page table:
- *valid* indicates that the associated page is in the process' logical address space (memory resident), and is thus a legal page
- *invalid* indicates that the page is not in the process' logical address space

Initially, all valid-invalid bits are set to *i* (invalid).

![[virtual_memory_demand_paging_mmu.png]]

**If a frame has to be looked up in the page table and the entry is invalid, the MMU creates a page fault.**
# Handling Page Fault

1. If there is a reference to an invalid page, the MMU will generate a trap/page fault to the operating system.
2. The operating system handles the page fault. It looks at another table to decide:
	1. is it an invalid reference $\implies$ abort
	2. Just not in memory
3. If the page is just not in memory, a free frame has to be found where the necessary page can be inserted. Most operating systems maintain a free-frame list, a pool of free frames for satisfying such requests. Before the allocation, the OS typically performs a technique known as zero-fill-on-demand, in which the content of the frame is zeroed-out before being allocated for security reasons.
4. Swap page into frame via scheduled disk operation
5. Reset tables to indicate that the page is in memory now (valid bit = v)
6. Restart the instruction that caused the page fault

![[virtual_memory_demand_paging_pf.png]]
# Worst Case in Demand Paging

The worst case in demand paging occurs if the following sequence happens:

1. Trap to the OS because of a missing page
2. Save the user registers and process state
3. Determine that the interrupt was a page fault
4. Check that the page reference was legal and determine the location of the page on the disk
5. Issue a read from the disk to a free frame (I/O operation):
	1. Wait in a queue for this device until the read request is serviced
	2. Wait for the device seek and/or latency time
	3. Begin the transfer of the page to a free frame
6. While waiting, the CPU is allocated to some other process
7. Receive an interrupt from the disk I/O subsystem (I/O completed)
8. Save the registers and process state for the other user process
9. Determine that the interrupt was from the disk
10. Correct the page table and other tables to show page is now in memory
11. Wait for the CPU to be allocated to this process again (as process is currently in the ready list waiting for CPU time)
12. Restore the user registers, process state, and new page table, and then resume the interrupted instruction
# Performance

The performance of demand paging is dependent of three major activities:
- Servicing the interrupt (creating the page fault) - if this is implemented carefully, the time used to service it is negligible
- Read the page from disk into memory - because disk I/O is performed, this will take a lot of time
- Restart the process at the interrupted instruction - just a small amount of time

The ***page fault rate*** determines how probable a page fault is. So, $p=0$ means that no page faults occur and $p=1$ means that every reference is a fault.

The effective access time (EAT) is calculated as follows:
$EAT = (1-p)*\text{memory access time} + p*(\text{page fault overhead} + \text{swap page out} + \text{swap page in})$
To achieve a good EAT, page faults have to occur very rarely.
# Optimizations

1. Use swap space I/O instead of file system I/O, because it is faster even if it is saved on the same device.
2. Copy entire process image to swap space at process load time to page in and out of the swap space (= increased speed of swapping)
3. Pages containing program code don't have to be updated after they have been paged out. Not doing so will save some time
# Copy-on-Write (COW)
>[! TODO learn]
>
Copy-on-Write (COW) allows both parent and child processes (**after a `fork()` system call)** **to initially share the same pages in memory**, resulting in a minimized memory usage for child processes. If either process modifies a shared page, this page is copied and modified accordingly.

This can be forced using the **`vfork()` system call.**

Here, $process_1$ is the child of $process_2$. They use COW and share the same pages initially:

![[virtual_memory_demand_paging_cow.png]]

When $process_1$ modifies a page, only **this page is copied and linked:**

![[virtual_memory_demand_paging_cow_2.png]]







