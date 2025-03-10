The are different types of storage:
- **main memory**: only large storage that the CPU can access directly
	- random access = access at any place using addresses
	- typically volatile = the data is lost without power
- **secondary storage**: extension of main memory that provides large nonvolatile storage capacity
	- Hard Disk Drives (HDD)
	- Non-volatile memory (NVM)
# Storage Hierarchy

The storage hierarchy is required for physical, logical and economic reasons (usually speed, cost and volatility)
- higher-value storage (registers, cache, RAM): higher access and transfer speed, lower susceptibility to transmission errors, lower security requirements
- Low-value storage (hard disks, external data carriers): lower price, higher price, higher capacity, larger transfer units

![[storage_hierarchy.png]]
# Caching

Caching is described as the practice of copying data from slower (usually memory) into faster storage system (higher in the storage hierarchy). When data is accessed, faster storage is checked first to determine if the information is there. If it is, the information is directly used from the cache. Otherwise, the data is copied into the cache and used there.

In a cache coherent system, if multiple clients (i.e. CPUs) have a cached copy of the same region of a shared memory resource, all copies are the same. It is important to preserve the integrity of the data, the most recent value in memory should always be copied into cache.

Caching can be done on many levels in a computer (hardware, OS, software).
## Principle of Locality

The **principle of locality** states that programs tend to access a small portion of memory repeatedly over a short period of time. It is divided into:
- **temporal locality**: recently accessed data is likely to be accessed again soon
- **spatial locality**: nearby memory locations are likely to be accessed together (i.e. sequential iteration in an array)

This principle is crucial for optimizing cache memory performance, as it allows frequently used data to be stored closer to the processor