>[! Warning] **The file system is the combination of :
>- **Data structures** stored on secondary storage
>- **Algorithms and code** running in the OS
>- **Interfaces** that applications use

As explained in [[01_File Concepts]], a file is logically seen as a one-dimensional array. However, the actual file does not have to be stored in a continuous way on the physical media.

Disks provide in-place rewrite and random access. Definitions 👉
- In-place rewrite
	- means that when you want to modify data that's already stored on the disk, the disk can write the new data directly into the same physical location where the old data was. 
- Random access 
	- means that the disk can access any piece of data stored on it directly, without needing to read through all the preceding data.

An I/O transfer to or from a disk is usually performed in blocks consisting of multiple sectors (depending on the OS and file system):
- **Sector**
	- smallest physical unit of storage on a disk (traditionally 512 bytes, nowadays often 4KB). Think of a disk as being divided into many tiny, fixed-size compartments, and each compartment is a sector. The disk controller can only read or write whole sectors; it cannot address data smaller than a sector.
- **Block**
	- typically a logical unit of data transfer that consists of one or more contiguous sectors. The operating system usually manages data in blocks. The size of a block is often a multiple of the sector size

The file system, which is also saved on the secondary storage, provides a user interface to the storage and performs the mapping of logical to physical storage. The device driver controls the physical device itself, receiving commands from the file system.
# Layered File System
![[Pasted image 20250605185901.png]]
Layering is a useful approach to design a file system. It reduces complexity and redundancy. On the other side, it adds overhead and can decrease performance because every operation needs to traverse all layers.
### 🐒 Mnemonic: "Monkeys Find Really Useful Software Weekly"

|Step|Meaning|
|---|---|
|**M**onkeys|**Mount** the file system|
|**F**ind|**Find** the file (path lookup)|
|**R**eally|**Read** data into memory (RAM)|
|**U**seful|**Use** the file (edit/run it)|
|**S**oftware|**Save** changes|
|**W**eekly|**Write** back to disk (persist data)|
1. **Logical File System**: **
	1. manages metadata information of the file that needs to be accessed. It translates the file name into the file number, returns the file handle and maintains the physical file location using FCBs. Additionally, it performs directory management and ensures protection mechanisms.
2. **File Organization Module**: 
	1. translates a logical block number to a physical block number, manages free disk space, and allocates disk space.
3. **Basic File System**: 
	1. translates command to the device driver (e.g. "retrieve physical block 123") and manages memory buffers and caches.
4. **I/O Control**:  is split into...
	1. Device Drivers: manage I/O devices by accessing the I/O controllers. They translate the commands received by the basic file system to low-level hardware-specific instructions to the controller (e.g. "read drive1, cylinder 72, track 2, sector 10 into memory location 1060")
	2. I/O Controller

![[fs_implementation_layered_fs.png]]
# Operations

This chapter discusses how to implement the functionality of the system calls. To do so, various on-disk and in-memory structures are used.

File metadata is maintained in file control blocks (FCB). They represent the file system equivalent to process control blocks (PCB). A FCB typically contains the inode number, permission information, the file size and some time information.

![[fs_implementation_fcb.png]]
## On-Disk Structures

- **Boot Control Block**: contains information needed by the system to boot the operating system from a volume. This is needed by a volume that contains the OS and usually resides in the first block.
- **Volume Control Block (superblock, master file table)**: contains volume details, e.g. total number of blocks, number of free blocks, block size, free block pointers etc.
- **Directory Structure**: organizes the files, file names and inode numbers as well as the volume control block
## In-Memory Structures

Structures contained in memory are the ones that need to be accessed often and quickly compared to disk.

- **Mount table**: contains information about mounted devices, mount points and file system types
- **System-wide open-file table**: contains a copy of the FCB of each file and additional metadata
- **Per-process open-file table**: contains pointers to the entries in the system-wide open-file table as well as additional information
- **Buffers** that temporarily hold data blocks from secondary storage

When a user process initiates an `open()` system call with a file name, the kernel consults its in-memory directory structure **(cached from the on-disk directory structure)**, potentially loading parts of this structure and the file's specific file-control block (FCB) from secondary storage into kernel memory. The kernel then creates entries in system-wide and per-process open-file tables to manage the opened file, returning a file descriptor to the user process.

When the user process issues a `read()` system call using the obtained file descriptor, the kernel uses the per-process and system-wide open-file tables to locate the in-memory FCB. Based on information in the FCB, the kernel identifies and retrieves the required data blocks from secondary storage, copies the data into the user process's buffer, and updates the file's read offset.

![[fs_implementation_open_read.png]]
# Directory Implementation

We discussed two ways to implement a directory structure:

- **Linear list**: a file is represented as node containing the file name, a pointer to the data blocks and a pointer to the next file node. Although this is simple to program, it results in a linear search time, leading to performance degradation.
![[fs_implementation_dir_linear_list.png]]
- **Hash table**: a directory is represented as linear list with a hash table. A hash is calculated for each directory and file name, returning the bucket index of the hash table. Each bucket contains a linked list of files, resolving hash collisions. This method decreases the search time in the directory.
![[fs_implementation_dir_hash_table.png]]

The following image represents an example of a directory lookup of `/usr/ast/mbox`:
![[fs_implementation_dir_example.png]]
==> **cf Gemini question i asked called "OS chap 14"**