Kernel memory allocation is usually treated differently from user memory, because the kernel often requests memory for structures of varying sizes. It is often allocated from a free-memory pool. Additionally, some kernel memory needs to be contiguous.
# Buddy System

In the buddy system, memory is allocated from a fixed-size segment consisting of contiguous pages. Is is done using a power-of-2 allocator. This means that requests are always fulfilled in units sized as power of 2. Therefore, requests are rounded up to the next highest power of 2. If a smaller allocation needed than is available, the current chunk is split into two buddies of next-lower power of 2.

Example: 256 KB ($2^{18}$ bytes) chunk available, kernel requests 21 KB
1. Round up the request to the next higher power of 2: 21 KB = $32$ KB = $2^{15}$ bytes
2. Split the 256 KB chunk into two 128 KB chunks
3. Repeat step 2 until we have a 32 KB chunk
4. Allocate the chunk to service the request

![[virtual_memory_kernel_buddy.png]]
# Slab Allocator

Instead of allocating and freeing arbitrary blocks of memory, slab allocation works with **caches**. A cache is created for each type of kernel object (e.g., inodes, process descriptors). Each cache consists of one or more **slabs**, which are contiguous blocks of physical memory (typically one or more pages). These slabs are further divided into smaller, fixed-size **chunks**, each capable of holding one object of the cache's type.

- **Cache:** A collection of slabs that store objects of the same type. There's usually one cache per frequently used kernel data structure.
- **Slab:** A contiguous block of memory (one or more physical pages) divided into fixed-size chunks.
- **Chunk:** A fixed-size block within a slab that can hold one instance of the object type the cache manages.

![[virtual_memory_kernel_slab.png]]
## Slab States

A slab can be in one of three states:

- **Empty:** All chunks within the slab are free.
- **Partial:** Some chunks are allocated, and some are free.
- **Full:** All chunks within the slab are allocated.
## Allocation and Deallocation

1. **Allocation:** When the kernel needs an object of a specific type, the slab allocator first checks if there's a free chunk in a **partial** slab within the corresponding cache.
2. If a free chunk is found in a partial slab, it's allocated to the request.
3. If no free chunk is available in a partial slab, the allocator looks for a free chunk in an **empty** slab. If found, a chunk is allocated, and the slab's state becomes "partial."
4. If there are no empty slabs, a new slab is allocated from contiguous physical memory and added to the cache. A chunk is then allocated from this new slab, and the slab is marked as "partial."
5. **Deallocation:** When an object is no longer needed, it's marked as free and returned to its slab within the cache. The slab's state might change from "full" to "partial" or from "partial" to "empty." Importantly, the memory is usually _not_ immediately freed back to the general memory pool but remains within the slab for future allocations of the same object type.
## Application in Linux

Newer Linux version now use SLOB and SLUB allocators, more advanced versions of the SLAB allocator.
- SLOB is for systems with a limited amount of memory
- SLUB is a performance-optimized SLAB that removes per-CPU queues
