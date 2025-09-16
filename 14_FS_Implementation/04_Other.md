# Page and Buffer Caching

The page cache is primarily used by the operating system to cache pages of files (and other memory-mappable objects) residing on secondary storage (like HDDs or SSDs). When an application reads from or writes to a file, or when a program's code or data is loaded into memory (memory-mapped files), the data goes through the page cache. It stores entire pages (typically 4KB, but can vary by architecture) of file data. This includes executable files, shared libraries, and regular data files accessed by applications.

In comparison, the buffer cache was traditionally used to cache disk blocks that contain file system metadata or data for block devices when accessed in their raw form (not through the file system interface directly). It was more closely tied to the block I/O layer. It stored fixed-size disk blocks (e.g., 512 bytes, 1KB, 2KB, 4KB – corresponding to the physical or logical block size of the storage device).

![[fs_implementation_page_buffer_cache.png]]

This separation could lead to inefficiencies:

1. **Double Caching:** If a file's data was read through the standard file system interface, it might first be read into the buffer cache (as raw blocks) and then copied into the page cache (as file pages). This is redundant and wastes memory and CPU cycles. Similarly, file system metadata itself (which is part of a file on disk) could exist in both caches.
2. **Inefficient Memory Management:** Maintaining two separate caches meant that memory allocated to one couldn't be easily used by the other, even if one was underutilized and the other was under pressure. This made it harder to optimize overall memory usage.
3. **Complexity:** Managing two separate caching mechanisms added complexity to the operating system kernel.

For these reasons, most modern operating systems have moved towards a **unified buffer cache**.
# Recovery

Because file and directory information are often kept in both main memory and on disk, care must be taken to ensure a system failure doesn't result in data loss or inconsistency.

A file system can crash for various reasons:
- system crash
- bugs in file-system implementation, disk controllers, and user applications

We looked at two methods to recover the file system after a crash:
- consistency checking
- log structured file system
## Consistency Checking

Using consistency checking, the operating system compares the data in the directory structure with the data blocks residing on disk and tries to fix inconsistencies. This can be slow and sometimes fails because the amount of information in the directory structure is insufficient.

System programs should be used to back up data from disk to another storage device. Lost files or disks can then be restored from the backup.
## Log Structured File Systems

Log structured file systems record each metadata update to a file system as a transaction. All transactions are written to a central log file which can reside on a separate device or section of the disk. A transaction is considered committed once it is written to the log file. However, the file system may not be updated at this point. The file system accesses the log and performs the tasks/transactions that it is ordered. After completing a transaction, it is removed from the log file.

If the file system crashes, all remaining transactions in the log must still be performed, resulting in an easy recovery method.04_Other
### Example - WAFL File System

The "write-anywhere file layout" file system is used in distributed file system appliances. It is random access and write optimized for fast operation.

Each file system has a root inode. The metadata of a file lives in the files.

![[fs_implementation_recovery_log_structure_wafl_1.png]]

For each file system modification, a snapshot is created. When a block changes, the snapshot keeps the old version. Everything works with **moving pointers, no writing has to be performed for maintaining data blocks**. Therefore, it is **very fast** for writing.

![[fs_implementation_recovery_log_structure_wafl_2.png]]