A free frame is necessary to load a page that was referenced and caused a page fault. The same applies for kernel applications, I/O buffers etc. **Page replacement** refers to the process of finding a page in memory that is or is not in use to page it out in order to page in another one.

![[virtual_memory_page_replacement_need.png]]

An additional bit in each page table entry is used to determine whether the page has been modified recently. The bit is called ***modify*** or ***dirty bit*** and set whenever a write operation is performed onto the page. In case a page out operation has to be performed, only pages that have the dirty bit set have to be written back to disk.
# Basic Page Replacement

1. Find the location of the desired page on disk
2. Find a free frame to load the page into
	1. If there is a free frame, use it
	2. If there is no free frame, use a page replacement algorithm to select a ***victim frame*** (frame to be written back to disk) and write it to disk if it is dirty
3. Bring the desired page into the (newly) free frame, update the page and frame tables
4. Continue the process by restarting the instruction that cause the trap

Now there are potentially 2 page transfers for a page fault (page out of victim page and page in of referenced page).

![[virtual_memory_page_replacement_basic.png]]

# Algorithms

A **frame-allocation algorithm** determines how many frames are assigned to each process and which frame to replace.

In comparison, a **page-replacement algorithm** is used to determine which page to write back onto disk to load another page. The objective of the algorithm is to have the lowest page-fault rate on both first access and re-access.

If we have more frames in the memory allocated simultaneously (= more physical memory space), there are less page faults:

![[virtual_memory_page_replacement_algorithm.png]]
## First-In First-Out (FIFO)

In FIFO, a FIFO queue maintains the order in which pages are loaded into memory. In case there is no free frame, the page that was loaded first is evicted.

The reference string refers to the order in which pages are accessed. The memory space in the following example is limited to 3 frames at the same time.

![[virtual_memory_page_replacement_fifo.png]]

The example above results in 15 page faults.
### Bélàdy's Anomaly

Generally, the rule states that if we can maintain more frames in physical memory, the amount of page faults decreases. However, Bélàdy's anomaly proves that this is not true for FIFO. Adding more frames can cause more page faults.


Example with the reference string: `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5

| Page 1                    | 1   | 1   | 1   | 2   | 3   | 4   | 1   | 1   | 1   | 2   | 5   | 5   |
| ------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Page 2                    |     | 2   | 2   | 3   | 4   | 1   | 2   | 2   | 2   | 5   | 3   | 3   |
| Page 3                    |     |     | 3   | 4   | 1   | 2   | 5   | 5   | 5   | 3   | 4   | 4   |
| Page fault ? O:yes / X:No | O   | O   | O   | O   | O   | O   | O   | X   | X   | O   | O   | X   |
= 9 page faults
> [! Warning] avant exam relire ordre FIFO !!


if we have 4 frames that can be allocated simultaneously, the number of page faults increases to 10:
![[virtual_memory_page_replacement_fifo_belady_2.png]]

This can also be seen in a graph:
![[virtual_memory_page_replacement_fifo_belady_3.png]]
## Optimal (Bélàdy's algorithm)

The optimal page replacement algorithm is a theoretical algorithm that can be used as a comparison tool for a custom procedure. It is guaranteed to lead to the least amount of page faults.

The page that will not be used for the longest period of time is replaced. That is, it looks into future references (which is not possible in real implementations) and chooses the victim page that will be used last.

![[virtual_memory_page_replacement_optimal.png]]
## Least Recently Used (LRU)
> [!TODO] this is very important for the exam !

The LRU algorithm is close to the optimal algorithm in terms of number of page faults. It replaces the page that has not been used in the most amount of time.

![[virtual_memory_page_replacement_lru.png]]

There are two possibilities to implement LRU. In the **implementation with a counter**, each page table entry saves the nb of times it was used. When a page needs to be changed, evict the frame whose mapped page has the smallest value.

Another implementation method is using a **stack**. The stack contains page numbers in a double link form. If a page is referenced, it is moved to the top of the stack. In case of a page fault, the bottom page of the stack is replaced.

![[virtual_memory_page_replacement_lru_stack.png]]
## Second Chance

Second chance is an extension of the [[#First-In First-Out (FIFO)]] algorithm. It uses an additional bit, the reference or access bit, which is set to 1 each time a page is referenced. 

In second chance, if a page has to be replaced, it checks from the beginning:
- reference bit = 0 $\implies$ replace it
- reference bit = 1 $\implies$ set the reference bit to 0, leave page in memory, check the next page in the list

The algorithm can be implemented using a linked list as a clock where pointers have to be changed to know which pages are checked.

![[virtual_memory_page_replacement_second_chance.png]]
### Enhancement
>[! TODO] great, do note on what each bit name means ~
The algorithm can be improved by considering the combination of the reference bit and the dirty bit (reference, dirty):
- `(0, 0)`: the page has neither been recently used nor modified (= best page to replace)
- `(0, 1)`: not recently used but modified (= must write to disk but unlikely to be used soon again)
- `(1, 0)`: recently used but clean (=will probably be used again soon)
- `(1, 1)`: recently used and modified (= will probably be used again soon and need to write out before replacement)

Using the second chance replacement algorithm, replace the page in the lowest non-empty class. 
## Counting algorithms (LFU and MFU)

In counting algorithms, a counter is used to save the number of references that have been made to each page.

- **Least Frequently Used (LFU)**: replace the page with the smallest count value
- **Most Frequently Used (MFU)**: based on the argument that the page with the smallest count was probably just brought in and has yet to be used, the page with the highest count value is replaced.

These algorithms can be combined using aging to weight in how recently the page was accessed.
## Page-Buffering

In page-buffering algorithms, the victim is defined before the page fault happens. The OS tries to always keep a pool of free frames. When a missing frame is referenced, it can be loaded into the free frame and another victim is evicted. 

Also, writing back modified pages to disk and resetting the dirty bit during idle times can reduce the time during a page fault.

In addition, if a page is written back to disk, the free frame contents can be kept intact. When the same page is referenced again, reloading it from disk may be skipped.
# Global vs. Local Replacement

In global replacement, the victim page is selected from the set of all frames. Therefore, a process can take a frame from another process.

In contrast, when performing local replacement, a page to replace is selected from its own set of allocated frames. This results in a more consistent per-process performance but also makes it possible to underutilize the memory space.
## Reclaiming Pages

A strategy to implement a global page-replacement policy is called "reclaiming pages". In this case, the OS performs page replacement in advance to always have sufficient space in the free-frame list. **Page replacement is triggered when the list of free frames falls below a certain threshold.**

![[virtual_memory_page_replacement_reclaiming.png]]
# Thrashing

If a process does not have "enough" pages, a lot of paging is performed, leading to a very high page-fault rate. This circumstance is called ***thrashing***.

This leads to:
- low CPU utilization
- OS thinking that is needs to increase the degree of multiprogramming

![[virtual_memory_page_replacement_thrashing.png]]

Demand paging only works because of the [[02_Storage Structure#Principle of Locality|locality model]]. Similarly, thrashing only occurs because the total number of pages needed by a process in a given time exceeds the total memory size:
$\Sigma \text{ size of locality} > \text{total memory size}$
If the whole working set of a program can't be loaded into memory, thrashing happens.

The diagram below shows the pages accessed during a certain execution time:
![[virtual_memory_page_replacement_locality.png]]
# Working Set Model

The working set (or working set window) $\Delta$ refers to a time interval or a fixed number of page references (i.e. 10'000 instructions). It is a hyper parameter.
$WSS_i$ is the working set of process $P_i$ and refers to the number of pages referenced in the most recent $\Delta$.
- if $\Delta$ is too small, it will not encompass the entire locality
- if $\Delta$ is too large, it will encompass several localities
- if $\Delta = \infty$, the whole program will be covered

![[virtual_memory_page_replacement_working_set.png]]

$D=\Sigma WSS_i$  equals to the total demand of frames by a process.
if $D > m$, $m=$ number of available physical frames, thrashing occurs.
### Keeping Track of the Working Set

To keep track with the current working set of a process, two (or more) bits are associated with every memory page. Regularly issue timer interrupts and check the reference bit of each page. If the bit is set, set one of the bits that is associated to the page and reset it. After $\Delta$ has passed, if one of the bits associated to a page is set, the page is in the working set.

As an improvement, use more than two bits and issue timer interrupts more often.
### Page-Fault Frequency

The goal is to establish an acceptable page fault frequency (PFF) rate. If the page fault frequency is above a threshold, we can assume that thrashing is happening. On the other hand, if it is low, the current process is not thrashing.

In general, it is a more direct approach than using the working set.

![[virtual_memory_page_replacement_pff.png]]