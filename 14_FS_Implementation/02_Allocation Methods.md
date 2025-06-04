An allocation method refers to methods for storage allocation in case a new file is created. To be more precise, it decides how disk blocks are allocated for files.
# Contiguous

Each file is saved in a set of contiguous blocks, providing the best performance in most cases due to easy random access. Additionally, It requires little storage space because only the starting block number and the length of the file (number of blocks) have to be saved.

![[fs_implementation_allocation_methods_contiguous.png]]

Problems include finding space for a file, knowing the file size, external fragmentation and therefore a need for compaction (either offline or online).
## Extent-based

The extent-based allocation method is an advanced contiguous allocation scheme. An extent is a collection of contiguous disk blocks, where a link to the next extent is saved if it cannot be assigned contiguous. The last block of an extent marks the start of the next extent. A file consists of one or more extents.

![[fs_implementation_allocation_methods_extent.png]]

Extent-based systems don't suffer from external fragmentation but they have higher search complexity.
# Linked

In linked allocation, each file is a linked list of disk blocks. Each node contains the data itself and a pointer to the next block. The file ends with a node that has a null pointer as next node.

![[fs_implementation_allocation_methods_linked.png]]

This method doesn't suffer from external fragmentation, therefore requiring no compaction. However, no random access can be performed as the blocks need to be traversed to obtain all data. Additionally, reliability can be a problem because storage is usually not error-free. If a link or block is not retrieved correctly, the next block cannot be retrieved. Furthermore, locating a block can take many I/O cycles and disk seeks.
## File Allocation Table (FAT)

FAT is a variation of linked allocation. Using FAT, the beginning of a volume has a table (array) which is indexed by the disk block number. Each entry in the table contains the reference/index to the next block. The FCB has to save the start block which can be used to look up the next block in the FAT table etc. Traversing the table is very fast and random access is supported.

![[fs_implementation_allocation_methods_fat.png]]
# Indexed

In indexed allocation, each file has its own index block(s) (or tables) that contain pointers to the data blocks.

An advantage of indexed allocation is its speed to retrieve the data blocks. Additionally, it provides random access without external fragmentation. However, in order to retrieve data, it needs to load the index table as well as the data block itself. 

![[fs_implementation_allocation_methods_indexed_1.png]]

If multiple index tables have to be used to index all of the data blocks, the index table references the next index block. For this reason, a file can have unlimited size.

![[fs_implementation_allocation_methods_indexed_2.png]]

Multilevel indexing can be used to increase the number of data blocks that can be saved.

![[fs_implementation_allocation_methods_indexed_3.png]]
# Performance

There is no universal best allocation method. The best method always depends on the file access type and the system.

- contiguous allocation is great for sequential and random
- linked allocation is good for sequential but not for random
- indexed allocation is more complex, requiring multiple I/O accesses to retrieve data