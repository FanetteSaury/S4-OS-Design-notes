A file is a logical concept, an abstract data type, represented as a contiguous address space (like a one-dimensional array). The file pointer marks the location where the current operation is performed in the file.
![[fs_interface_file.png]]

Secondary storage is used to save files. Regardless of the type of drive used, the file contents can be accessed in a uniform way.

There are different types of files:
- Data: data types always depend on how they are encoded or interpreted
	- numeric = number values
	- character strings
	- binary
- Program code: standardized structure understood by the OS

The contents are defined by the creator of the file.
# File Attributes

- **Name**: information in human-readable form
- **Identifier**: unique tag (number) identifies file within the file system
- **Type**: needed for systems that support different types
- **Location**: pointer to file location on (secondary storage) device
- **Size**: current file size
- **Protection**: controls who can do reading, writing, executing
- **Time, date, user identification**: data for protection, security and usage monitoring

This information is kept in the directory structure, which is maintained on the disk to. Additionally, the list above is not complete.
# File Operations

- Create
- Write - at the position of the write pointer
- Read - at the position of the read pointer
- Reposition within file - seek
- Delete
- Truncate (empty the file contents)
- $Open(F_i)$: search the directory structure on disk for entry $F_i$ and move the content of entry to memory. This has to be done before any manipulation on the file content can be performed.
- $Close(F_i)$: move the content of entry $F_i$ in memory to directory structure on disk
## Open Files

A process has to open a file before it can access its contents. There are several pieces of data needed to manage open files:
- **Open-file table**: table that tracks all open files
- **File pointer**: pointer to last read/write location, per process that has the file open
- **File-open count**: counter of number of times a file is open - to allow removal of data from open-file table when the last process closes it
- **Disk location of the file**: cache of data access information to improve performance
- **Access rights**: per-process access mode information

Access to files also involves locking to ensure only one writer can write and otherwise multiple readers can read:
- **Shared lock**: can be acquired by several processes concurrently to read a file
- **Exclusive lock**: can only be acquired by one process to write to a file

There are two open file types:
- **Mandatory**: access to a file can be denied depending on the locks that are held and requested
- **Advisory**: processes can find status of locks and decide what to do, meaning that they can ignore existing locks
# File Structure

There are different possibilities, how a file can be structured:

- None structure just a sequence of words or bytes
- Simple record structure consisting of lines with fixed or variable length
- Complex structures (i.e. formatted document, relocatable load file)

Both the simple and the complex structure can be simulated by inserting appropriate control characters.
# Access Methods

There are two base methods, how a file can be accessed:
- **Sequential Access**: Sequential access means that data in a file is processed in order, one record or byte after another, starting from the beginning and proceeding towards the end. To access a specific piece of data in the middle of the file, all the data that comes before it has to be read or skipped.
![[fs_interface_file_access_sequential.png]]
- **Direct Access**: read from or write to any specific location in a file directly, without needing to process the data in sequence from the beginning. You can jump to any byte or record in the file if you know its address or position
(n = relative block number, allow the OS to decide where file should be placed)
![[fs_interface_file_access_direct.png]]

There are some more sophisticated ways that build on top of the base methods. They often involve creating an index for the file that is kept in memory for fast determination of the location where to look. This can even be extended to a two-level indexing structure (index in memory of index on disk).

![[fs_interface_file_access_index.png]]
# File Sharing

Sharing of files on a multi-user system is desirable. On distributed system, files may even be shared across a network (NFS). This also requires a protection scheme.

- **User IDs** identify users, allowing permissions and protections to be assigned to a user
- **Group IDs** identify groups, grouping multiple users and permitting group access rights
- Owner (user) and group can be set for a file or directory
## Protection

The owner/create of a file should be able to control what can be done and by whom.
Type of access on a file:
- Read
- Write
- Execute
- (Append)
- (Delete)
- (List)
## Access Lists and Groups

The mode of access determines what a given user or group can be performed:
- read (R) = 4
- write (W) = 2
- execute (X) = 1

On Linux, these values are set for the owner, the group and other users set. It is represented as a decimal number (i.e. 6 = RW, 1 = X, 5 = RX).

![[fs_interface_access_lists.png]]