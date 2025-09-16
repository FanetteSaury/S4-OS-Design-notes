## 1. Consider the following snapshot of a system:
![[Pasted image 20250613230204.png]]
### Course elements
[[02_Handling Deadlocks]]
==> Banker's algorithm
### a. Is the system in a safe state? Show the reason of your answer. (2 pts)
### b. Can the request be granted immediately, if a request from P0 arrives for (0,3,2,0)? (2 pts)

~~Yes, because available resources for P0 are (1, 5, 2, 0)~~
==No, the request cannot be granted because it exceeds P0's declared maximum need.==
### c. Can the request be granted immediately, if a request from P1 arrives for (0,5,0,0)? (3 pts)
Yes, 
**Step 1: Check if request ≤ Need**

- P1's current need: (0,7,5,0)
- P1's request: (0,5,0,0) ≤ (0,7,5,0) ✓ (within need)

**Step 2: Check if request ≤ Available**

- P1's request: (0,5,0,0) ≤ (1,5,2,0) ✓ (resources available)

### Method for b and c
==**All three conditions satisfied:**
1. Request ≤ Need ✓
2. Request ≤ Available ✓
**Need represents the contract** - it's what the process declared it would need beyond its current allocation. If a process requests more than its declared need, it's violating its original resource contract.
**Available represents current system capacity** - even if the request is valid according to the process's contract, the system might not have enough resources right now.
## 2. Compare the following three memory allocation methods, contiguous memory allocation, pure segmentation, and pure paging, in terms of the following issues:
### Course elements

### a. External fragmentation (2pts)
- Contiguous memory allocation : there can be external fragmentation as a big contiguous block of memory might occupy the first big-enough available spot. Depending on the chosen algorithm, it can be reduced. TODO refine that
- Pure segmentation : pure segmentation cannot happen since the memory allocated is exactly what the process needs.
- Pure paging : divided into pages, the process memory resources need to be constrained to fixed blocks. Thus no external fragmentation can happen. Best case.
#### Correction
**Contiguous memory allocation**: External fragmentation occurs when free memory is broken into small, non-contiguous gaps that cannot accommodate new processes. As processes terminate, they leave holes of various sizes. Even if total free memory ≥ process size, fragmented layout prevents allocation.

**Pure segmentation**: External fragmentation occurs because segments have variable sizes. When segments are deallocated, they create gaps of different sizes. New segments may not fit existing holes despite sufficient total memory, leading to memory waste between allocated segments.

**Pure paging**: No external fragmentation because memory is divided into fixed-size pages (logical) and frames (physical). All units are uniform size, so any free frame can hold any page. No unusable gaps exist between allocated blocks.
### b. Internal fragmentation (2pts)
TODO again !
- Contiguous memory allocation : No internal fragmentation because the allocated block is continuous.
- Pure segmentation : Internal fragmentation can happen because the memory allocation is not continuous.
- Pure paging : If the memory needed is smaller than the page size, then internal fragmentation will happen. It is most frequent in internal fragmentation.
#### Correction
**Contiguous memory allocation**: Internal fragmentation occurs when allocated memory block exceeds actual process needs. Memory managers often round up to block boundaries or alignment requirements, leaving unused space within allocated regions.

**Pure segmentation**: Minimal internal fragmentation because each segment (code, data, stack) is allocated to exact size needed. Segments grow/shrink dynamically to fit contents precisely, minimizing wasted space within segments.

**Pure paging**: Internal fragmentation occurs in the last page when process size ≠ multiple of page size. Each process wastes ~½ page on average in final page. With 4KB pages, average waste = 2KB per process, making this the worst for internal fragmentation.
### c. Ability to share codes across processes (2pts)
- Contiguous memory allocation : Locating the memory block is no element is separated from the others.
- Pure segmentation : The code elements may be hard to locate since the segmentation can be done such that any empty frame can be occupied.
- Pure paging : 
#### Correction :
**Contiguous memory allocation**: Poor code sharing ability. Each process occupies single contiguous block with fixed layout. Sharing requires complex address translation and synchronization. Code must appear at same virtual addresses across processes, limiting flexibility.

**Pure segmentation**: Excellent code sharing. Code segments are logical units that can be shared while maintaining separate data/stack segments. Multiple process segment tables can point code segments to same physical memory. Natural separation of code (shareable) from data (private).

**Pure paging**: Good code sharing capability. Read-only code pages can be shared among processes. ==Each process has separate page table==, but code pages reference same physical frames. Page-level protection bits enable fine-grained control over shared vs. private pages.
## 3. The following figure depicts the life cycle of an I/O operation requested by a user process, from the request I/O step to the I/O completed step. Fill the blanks to complete the explanation of the life-cycle. (10pts)
![[Pasted image 20250613230422.png]]
1. system call
2. kernel i.o subsystem ?
3. send request to device driver, block process if appropriate (todo why block process)
4. process request, issue commands to controller, configure controller to block until interrupt
5. 
#### Correction :
![[io_systems_kernel_io_subsystem_request_life_cycle.png]]
## 4. Why does a thrashing occur? (3pts) How can an operating system detect a thrashing? (2pts) How does an operating system handle a thrashing when it is detected? (2pts)
If a process does not have "enough" pages to support its **locality of reference**, a lot of paging is performed, leading to a very high page-fault rate. This circumstance is called ***thrashing***.

**Result**: 
- low CPU utilization ie High page-fault rate → constant disk I/O → CPU starvation → system performance collapse.
- OS thinking that is needs to increase the degree of **multiprogramming** ( :heart: *Multiprogramming is ==a technique where an operating system manages multiple programs residing in memory concurrently on a single processor==.*)

**The OS can detect thrashing through:**

1. **Page-fault frequency monitoring**: Track page-fault rate per process or system-wide. Thrashing indicated when page-fault rate exceeds acceptable threshold (e.g., >10 faults/second).
2. **CPU utilization monitoring**: Paradoxically low CPU utilization despite high system activity. CPU spends most time waiting for page I/O rather than executing processes.
Visual representation :
Normal:  CPU ████████░░ (80% busy)  Disk ██░░░░░░░░ (20% busy)
Thrash:  CPU ██░░░░░░░░ (20% busy)  Disk ██████████ (100% busy)
**When thrashing is detected, the OS can:**

3. **Reduce multiprogramming degree**: Suspend or swap out entire processes to free memory for remaining processes. This reduces competition for memory and allows remaining processes to have adequate pages.
4. **Increase memory allocation**: Give more page frames to thrashing processes if memory is available, or adjust memory allocation policies to better match working set requirements.
5. **Load balancing**: Move processes to less loaded systems in distributed environments, or defer new process creation until memory pressure decreases.

**Goal**: Restore balance between memory demand and supply to eliminate excessive paging.
## 5. What is buffering? (3pts) Show three reasons why buffering is used. (2pts) What is the difference of the buffering from caching? (2pts)
Buffering is used to save data during a change of operations, such as an interrupt.

Caching is the method of putting frequently access data found in a locality in the cache, which is a more restricted but faster accessible memory location. However buffering is very different as it is the act of putting aside some data to retrieve it later. It is not to increase the performance of the data retrieval.

*=> Great ! you had some good points, but the three reasons were missing.. You can do this !*
#### Correction ❤️
- **Speed mismatch handling**
	- Devices operate at differnt speeds (CPU vs disks,network vs memory). Buffer allows fast device to continue working while slow device catches up.
- **Transfer size differences handling**
	- Different devices may require different data chunk sizes. Buffer sticks together of breaks down data to match requirements. *Example:* Application writes 1 byte at a time, but disk prefers 4KB blocks. Then the buffer collects bytes until a full block is ready.
- **Interrupt handling and context switching** 
	- During interrupts or context switches, ongoing I/O operations need temporary storage to prevent data loss. *Example* :*When process is interrupted mid-transfer, buffer preserves partially transferred data until process resumes.

[ What you said on buffering vs caching was great. ]
Maybe add an example : 

- **Buffer**: Keyboard buffer holds keystrokes until application processes them
- **Cache**: Browser cache keeps web pages you visited for faster reload
## 6. The following figure depicts the procedure of accessing memory by CPU in paging hardware with TLB. Fill up (1)~(10). (1pt each)
![[Pasted image 20250614111148.png]]
>[!Note] ❤️❤️❤️ TLB : translation lookaside buffer. It's a ⚠ **hardware cache of the MMU** ⚠ that stores recent virtual-to-physical address translations to speed up memory access.

>[!Note] The **page table is stored in main memory (RAM)**.

1/ ~~page number~~ logical address
2/ page number
3/ ~~page number~~ TLB miss
4/ ~~frame number translation~~ frame number
5/ ~~frame translation~~ TLB hit
6/ frame number (f)
7/ page offset (d)
8/ ~~frame table~~ physical address
9/ ~~virtual memory~~ page table
10/ ~~Page Table~~ TLB
## 7. Explain blocking I/O (2pt), non-blocking I/O (2pt), and asynchronous I/O (2pt), respectively.
### Correction
├── Synchronous I/O (process actively manages I/O completion)
│   ├── Blocking I/O
│   │   └── Process is suspended until I/O completes
│   │   └── CPU control is given up during wait
│   │
│   └── Non-blocking I/O  
│       └── System call returns immediately (with data or error)
│       └── Process must poll repeatedly to check completion
│
└── Asynchronous I/O (process is passively notified)
    └── I/O operation runs independently in background
    └── Automatic notification via signals/callbacks when complete
## 8. The following figure shows the procedure of handling a page fault event. Fill the blanks. (6pts)
![[Pasted image 20250615160618.png]]
on frame, filesys, swap
1. ~~page fault~~ reference
2. ? -> **==trap==**
3. the page is in the ~~swap~~ (not specifically !) -> page in backing store
>[!Warning] Backing store = filesys + swap + (NFS, mounted filesys, et autres bricoles...)
4. ~~swap out page~~ bring in the page
5. refresh page table
6. ~~resume the instruction~~ restart the instruction
## 9. Explain FAT as in detail as possible. What is the advantage of FAT compared to the other methods you learned in the class? (8pts)
>[! Warning] by heart everything❤️

FAT (File Allocation Table) is a disk formatting technique that defines how data is organized and stored on storage devices like hard drives and USB drives. FAT is a variation of linked allocation where the linking information is centralized in a table at the beginning of the volume rather than distributed throughout individual disk blocks. The FAT table is structured as an array indexed by disk block numbers, where each entry contains the reference to the next block in the file chain. The File Control Block (FCB) stores the starting block number, which serves as the entry point into the FAT table for file access.

When accessing a file, the operating system reads the starting block from the FCB, uses it to index the FAT table, and follows the chain of entries until reaching the end-of-file marker. FAT offers significant advantages over standard linked allocation because all pointer traversal occurs in memory since the FAT table is cached, eliminating the need for disk seeks. Compared to indexed allocation, FAT supports unlimited file sizes and doesn't waste space on small files that don't require large index blocks. Unlike contiguous allocation, FAT eliminates external fragmentation and allows files to grow dynamically without relocation.

The main advantages of FAT include fast traversal through memory-based operations, support for both sequential and random access, and improved reliability since pointer information is separated from data blocks. FAT's simplicity in implementation and memory efficiency make it particularly suitable for smaller storage devices and embedded systems.
## 10. LRU method works very well as a page replacement algorithm. However, it is not used as it is. Explain why (4pts) and show the solution to handle the problem. (4pts)
~~LRU (Least Recently Used)  is the most optimal frame replacement algorithm but is theoretical. Indeed, to perfectly know which frame will not be used anymore, the OS would need to see the future instructions, but that is impossible.
Thus we only use approximations of LRU, by adding a counter to each frame, incremented at each access, to choose the smallest counter when we need to evict frames. There can also be the technique of using a stack with the least recently used frame at the top of the stack.~~
### Why my answer is totally wrong
```
I need to correct several points in your answer:

## Corrections:

### **1. LRU is NOT the most optimal algorithm**

- **Optimal algorithm** is **Bélády's algorithm** (also called MIN or OPT)
- Bélády's replaces the page that will be used **farthest in the future**
- LRU is a **good practical approximation**, but not theoretically optimal

### **2. Your description mixes up LRU with Bélády's**

- **Bélády's algorithm** needs to "see future instructions"
- **LRU** only needs to track **past usage** (which is possible)
- LRU doesn't need future knowledge - it uses historical access patterns

### **3. Counter implementation is incorrect**

- Counters are **incremented at each memory access** (not just frame access)
- We choose the frame with the **largest counter value** (oldest timestamp), not smallest
- Alternative: Choose frame with **smallest counter** if counter represents "time since last access"

### **4. Stack description is wrong**

- In LRU stack implementation, **most recently used** page is at top
- **Least recently used** page is at bottom (gets replaced)

## Corrected Answer:

**Why LRU isn't used directly:** LRU requires tracking exact access order for all pages, which is **expensive in hardware**. Each memory access would need to update timestamps or reorder data structures, creating significant overhead.

**Solutions:**

1. **Reference bit + Counter**: Approximate LRU using reference bits and periodic aging
2. **Clock algorithm**: Circular list with reference bits for second-chance approximation
3. **LRU Stack**: Maintain stack where recently accessed pages move to top, LRU page at bottom gets replaced

The key issue is **implementation cost**, not theoretical impossibility.
```
### Correction
LRU requires tracking the exact access order of all pages in memory. This creates excessive hardware overhead because every memory access must update timestamps or reorder data structures. The cost of maintaining perfect LRU information outweighs the benefits, making it impractical for real systems.
#### Solutions to handle the problem (4pts)

**Approximation algorithms are used instead:**

1. **Reference bit approximation**: Each page has a reference bit set on access, periodically cleared by OS to approximate recency
2. **Second chance algorithm**: Circular buffer with reference bits providing "second chance" - approximates LRU behavior
3. **Aging counters**: Shift reference bits into counters over time to estimate access history
4. **LRU stack simulation**: Software maintains approximate stack of recently accessed pages

These methods provide good LRU approximation
## 11. Why does a modern operating system utilize a virtual memory system? Show the reason. (7pts)
When a program is loaded into memory, the memory necessary for that program is usually bigger than the actual available continuous physical memory. 
Moreover, for protection reasons, we wouldn't want a program to use direct memory access (DMA) and be able to corrupt another process's data.. 
However, virtual memory is a technique to trick the process to think that the memory used is continuous, big enough, and encapsulating.
Let's explain the concept with paging. In paging, a process might need N pages.
Instead of using the physical addresses of the computer, the computer will refer to virtual addresses, which are continuous, mapped to physical frames that can be non-contiguous, by a hardware component called the Memory-Management Unit (MMU). 

*==> Excellent ! add the concepts of **multi-programming**, **demand paging**, **program relocation*** (cf Correction)
#### Correction
[...]
Additionally, virtual memory makes **multiprogramming more efficient** by dynamically sharing physical memory among processes instead of using fixed partitions. **Demand paging** ensures only needed pages are loaded rather than entire programs, maximizing memory utilization. **Program relocation** becomes automatic since programs use virtual addresses and don't need to be compiled for specific physical memory locations.
## 12. Consider the page table shown below for a system with 12-bit virtual and physical addresses and 256-byte pages. The list of free page frames is D, E, F (that is, D is at the head of the list, and F is last). Convert the following virtual addresses to their equivalent physical addresses in hexadecimal. All numbers are given in hexadecimal. (A dash for a page frame indicates that the page is not in memory.)
![[Pasted image 20250615161128.png]]
---

> [!TODO ] bear that in mind ! You need to remember that, its so easy ! ❤️

*Takeaways to make*
- **256B pages => 2⁸ = 256 => 8 bits for offset**
- **12-8 = 4 bits for page number**
- **(With 4 bits for the page number, we can represent: 2^4 = 16 different pages)**
- **Pages are numbered 0-15 in hex**
- ⚠ First hex digit (4 bits) is the page number
### a. 5EF (2pts)
page nb: 5, offset: EF
From page table : page 5 -> frame B
Physical address : BEF
### b. 311 (2pts)
page nb = 3, offset = 11
from page table : page 3 -> frame 2
Physical address : 211
### c. 013 (2pts)
page nb = 0, offset = 13
from page table : page 0 -> page not in memory. Page fault.
### d. 4AB (2pts)
page nb = 4, offset = AB
from page table : page 4 -> page not in memory. Page fault.
## 13. Suppose the stack-based LRU is utilized and the number of frame pages is three, which is numbered 1~3, respectively. On the following sequence of the page references, show the state of the stack at every page reference including the page # that is assigned to each page frame. (7pts) Page reference sequence: 1 3 2 6 4 5 2 1 5 4 1 2 3 1 3
![[lrustack.jpeg]]
### Correction

| Step | Page Ref | Frame 1 | Frame 2 | Frame 3 | Stack (Top→Bottom) | Page Fault?     |
| ---- | -------- | ------- | ------- | ------- | ------------------ | --------------- |
| 1    | 1        | **1**   | -       | -       | [1]                | Yes             |
| 2    | 3        | 1       | **3**   | -       | [3, 1]             | Yes             |
| 3    | 2        | 1       | 3       | **2**   | [2, 3, 1]          | Yes             |
| 4    | 6        | **6**   | 3       | 2       | [6, 2, 3]          | Yes (replace 1) |
| 5    | 4        | 6       | **4**   | 2       | [4, 6, 2]          | Yes (replace 3) |
| 6    | 5        | 6       | 4       | **5**   | [5, 4, 6]          | Yes (replace 2) |
| 7    | 2        | **2**   | 4       | 5       | [2, 5, 4]          | Yes (replace 6) |
| 8    | 1        | 2       | **1**   | 5       | [1, 2, 5]          | Yes (replace 4) |
| 9    | 5        | 2       | 1       | **5**   | [5, 1, 2]          | No (hit)        |
| 10   | 4        | **4**   | 1       | 5       | [4, 5, 1]          | Yes (replace 2) |
| 11   | 1        | 4       | **1**   | 5       | [1, 4, 5]          | No (hit)        |
| 12   | 2        | **2**   | 1       | 5       | [2, 1, 4]          | Yes (replace 5) |
| 13   | 3        | 2       | **3**   | 5       | [3, 2, 1]          | Yes (replace 4) |
| 14   | 1        | 2       | 3       | **1**   | [1, 3, 2]          | No (hit)        |
| 15   | 3        | 2       | **3**   | 1       | [3, 1, 2]          | No (hit)        |
## ❤‍🔥14. The following figure depicts the life cycle of an I/O operation requested by a user process, from the request I/O step to the I/O completed step. Fill the blanks to complete the explanation of the life-cycle. (7 pts)
![[Pasted image 20250615161329.png]]
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! 😠
A/ system call
B/ return from system call
C/ make a request to the device driver~~with commands~~ ==, block process if appropriate==
D/~~ input ready, output complete, transfer complete~~ ==place data in return values or in process space== 
E/ ~~receive interrupt handler message, inform the I/O subsystem~~ ==determine which I/O completed, indicate state chnages to I/O subsystem==
F/ handle interrupt~~, unblock device driver, set state bits~~ ==, store data in device-driver buffer if input, signal to unblock device driver==
G/ ==I/O complete,== generate interrupt
### Correction
A/ **system call**
B/ **return from system call**
C/ send request to device driver, block process if appropriate
D/ place data in return values or in process space
E/ determine which I/O completed, indicate state chnages to I/O subsystem
F/ receive interrupt, store data in device-driver buffer if input, signal to unblock device driver
G/ I/O complete, i~~nput ready, output complete~~ generate interrupt

***
# Notes
> [! Warning] the OS software has a device driver software to speak with certain types of devices (ex: SATA disks). It connects to the Hardware **chip** called a device controller, which is the translator to speak to the device itself.
> **Example** ❤️: Hard Disk ←→ SATA Controller ←→ SATA Driver ←→ I/O Subsystem ←→ File System ←→ Application

## Effective Access Time (EAT)
there can be a calculation question on this.
![[Pasted image 20250615172542.png]]

### Bélàdy's Anomaly

Generally, the rule states that if we can maintain more frames in physical memory, the amount of page faults decreases. However, Bélàdy's anomaly proves that this is not true for FIFO. Adding more frames can cause more page faults.


Example with the reference string: `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5

| Page 1       | 1   | 1   | 1   | 2   | ...cf chapitre |     |     |     |     |
| ------------ | --- | --- | --- | --- | -------------- | --- | --- | --- | --- |
| Page 2       |     | 2   | 2   | 3   |                |     |     |     |     |
| Page 3       |     |     | 3   | 3   |                |     |     |     |     |
| Page fault ? | X   | X   | X   | O   |                |     |     |     |     |
> [! Warning] avant exam relire ordre FIFO !!
## Page fault is decided because of the valid-invalid bit
A valid-invalid bit is attached to each entry in the page table:
- *valid* indicates that the associated page is in the process' logical address space (memory resident), and is thus a legal page
- *invalid* indicates that the page is not in the process' logical address space

Initially, all valid-invalid bits are set to *i* (invalid).
## goal of virtual memory vs DMA
Solves
- protection (each process has its own virtual memory space)
- insufficient (with extension of physical memory with physical RAM + disk (Swapping)
so locality is taken into account for the page replacement algorithm ? id on't understand## Locality vs. Page Replacement Algorithms

### **Not All Algorithms Use Locality**

**FIFO (First In, First Out):**

- Does NOT consider locality at all
- Only looks at arrival time of pages
- Ignores whether pages are frequently or recently used
- This is why Bélády's Anomaly can occur with FIFO

**Random Replacement:**

- Completely ignores locality
- Just picks pages randomly for replacement

### **Some Algorithms DO Exploit Locality**

**LRU (Least Recently Used):**

- Directly exploits **temporal locality**
- Assumes recently used pages will be used again soon
- Replaces the page that hasn't been used for the longest time

**LFU (Least Frequently Used):**

- Exploits frequency-based locality
- Assumes frequently used pages will continue to be used

**Clock/Second Chance:**

- Uses reference bits to approximate LRU
- Gives recently accessed pages another chance

## The Key Distinction

**Demand paging as a concept** works because of locality - without locality, we'd constantly be page faulting.

**Individual page replacement algorithms** may or may not exploit locality:

- **Good algorithms** (like LRU) try to keep pages that exhibit locality
- **Poor algorithms** (like FIFO) ignore locality patterns entirely

## Why This Matters

```
Process behavior shows locality → Demand paging is viable
     ↓
Choose replacement algorithm:
- FIFO: Ignores locality (can perform poorly)
- LRU: Exploits locality (generally performs better)
```

So locality makes demand paging feasible, but whether the page replacement algorithm actually takes advantage of that locality depends on which algorithm you choose.

## Polling

Polling is the easiest mechanism to implement the ==I/O communication==. The CPU asks the device regularly if the device is ready.

## Common Page-level Protection Bits

**Read (R)**: Page can be read from **Write (W)**: Page can be written to  
**Execute (X)**: Page contains executable code **User/Supervisor (U/S)**: Controls privilege level access **Present (P)**: Page is currently in physical memory **Dirty (D)**: Page has been modified since loaded **Accessed (A)**: Page has been referenced recently
### Example Scenario

```
Process A page table:
Page 5 → Physical Frame 100, bits: R=1,W=0,X=1 (shared code)
Page 6 → Physical Frame 200, bits: R=1,W=1,X=0 (private data)

Process B page table:  
Page 3 → Physical Frame 100, bits: R=1,W=0,X=1 (same shared code)
Page 4 → Physical Frame 300, bits: R=1,W=1,X=0 (different private data)
```