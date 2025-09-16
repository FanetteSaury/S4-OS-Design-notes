When saving a new file to disk, a free space has to be found. For this reason, the file system maintains a free-space list, tracking available blocks.
# Bit Map (/Bit Vector)

A bit map is essentially an array of ***n*** bits, saving information of ***n*** disk blocks (or clusters of blocks).

![[fs_implementation_free_space_bitmap_1.png]]

$bitmap[i] = 0 \implies$ block at index ***i*** is occupied
$bitmap[i] = 1 \implies$ block at index ***i*** is free

A bitmap only requires a small amount of storage space as only one bit is saved for each block.
![[fs_implementation_free_space_bitmap_2.png]]
(*one cluster = one state*)
Additionally, it is easy to find contiguous files by checking neighbor bits.
# Linked list (free list)

In the linked list free space management scheme, the free blocks contain/save a reference to the next free block. Therefore, no disk space is wasted for additional data structures. In addition, if the total number of free blocks is saved, the entire list doesn't have to be traversed. In contrast, contiguous space cannot be retrieved easily.

![[fs_implementation_free_space_linked.png]]
# Grouping

The grouping free space management scheme is a modified [[#Linked list (free list)|linked list method]]. Here, a block saves the address of the next n-1 free blocks as well as a pointer to the next block that contains free-block pointers.
# Counting

In counting, the free space list has entries containing addresses to free blocks and a count of contiguous free blocks. Therefore, for each contiguous collection of free blocks, the address of the first block and the count of the following free blocks are saved.
# Efficiency and Performance
>[! Warning] main takeaway :

The efficiency of the system depends on various factors:
- disk allocation and directory algorithms
- types of data kept in file's directory entry (additional metadata like last access or write time need some supplementary write operations)
- Fixed-size or varying-size data structures

There are some ways to increase the performance after selecting the algorithms:
- Keep data and metadata close together, omitting additional read operations
- Usage of a buffer cache (separate section of main memory for frequently used blocks)
- Free-behind (in sequential access, the data read earlier is not needed anymore and can therefore be deleted from memory) and read-ahead (load next data before it is actually needed) to optimize sequential access