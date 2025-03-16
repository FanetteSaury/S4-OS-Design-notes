Most systems use a single general-purpose processor, often, however, in combination with special-purpose processors.

The core is the component of a CPU that executes instructions and registers for storing data locally. The one main CPU with its core is capable of executing a general-purpose instruction set, including instructions from processes.
# Multiprocessing Architecture

Multiprocessor systems (or parallel systems, tightly-coupled systems) are becoming more popular and gain importance. These systems have two or more processors.

Advantages:
- increased throughput (amount of work to be completed in a given time)
- the cost per processor decreases
- increased reliability - graceful degradation or fault tolerance

Two types:
1. **Asymmetric Multiprocessing**: each processor is assigned a specific task. There is one master processor that gives orders to several slaves.
2. **Symmetric Multiprocessing**: each processor performs all tasks. There is only one "type" of processor. They have to communicate for cooperation and use the same shared bus for the main memory (results in competition between processors)
# Dual/Multi-Core Design

In a dual-core (multicore) design, one processor has multiple cores, each containing their own L1 cache. The L2 cache is shared between the cores. There is only one single shared bus to access the main memory.

In comparison to the multiprocessor architecture, they can achieve even more throughput because on-chip communication is faster than between-chip communication. In addition, the power consumption is reduced.

![[dual_core_design.png]]
# Non-Uniform Memory Access (NUMA)

In a NUMA-System each CPU has it's own memory and the access to this memory is fast, to the others it's slow. The CPUs are connected by a shared system interconnect, so that all CPUs share one physical address space.

The OS must be very careful to choose where to place the data in the memory regarding to the CPU that accesses it.

![[numa_system.png]]
# Clustered Systems

In clustered systems, multiple systems work together. They usually share storage over the network (for example using a storage-area network - SAN).

Clustered systems provide a high-availability (HA) service which survives failures.

- **Asymmetric clustering**: one machine is in hot-standby mode (ready to jump in if an error happens)
- **Symmetric clustering**: multiple nodes running applications, all have the same role. This involves a technique known as parallelization.