A directory is a collection of nodes containing information about all files. Both the directory structure and the files contained in it reside on disk.

![[fs_interface_dir_structure.png]]

The following operations can be performed on a directory:
- search for a file
- create a file
- delete a file
- list a directory
- rename a file
- traverse the file system
# Disk Structure

A disk can be divided into partitions. The disk or partition can be used raw (without a file system) or formatted with a file system.

An entity containing a file system is called a volume. Each volume tracks that file systems information in a device directory or volume table of contents.

![[fs_interface_disk_structure.png]]
# Directory Organization

The directory is organized logically to obtain:
- **Efficiency** to locate a file quickly
- **Naming** for user convenience
	- Two users should be able to have the same name for different files
	- The same file can have several different names (aliases, symbolic links)
- **Grouping** of files by properties
## Single-Level Directory

In this case, only one directory is used for all users. All files are put into the same directory, leading to a naming and grouping problem.

![[fs_interface_directory_organization_single.png]]
## Two-Level Directory

In the two-level directory structure, each user has a separate directory. This requires users to specify a path name including the master file directory and the file name. The naming problem is solved and it support efficient searching. However, grouping is not supported.

![[fs_interface_directory_organization_two.png]]
## Tree-Structured Directory

Tree-structured directories support efficient searching, grouping and naming possibilities. They are commonly found on operating systems.

![[fs_interface_directory_organization_tree.png]]

Users can use absolute paths or paths that are relative to their current working directory.
## Acyclic-Graph Directory

Acyclic-graph directory structures support all requirements for a directory structure, including aliasing.

Dangling pointer could result in a faulty state. A dangling pointer is created if a file is deleted but a symbolic link from somewhere else still points to the file. Solutions can be implemented using backpointers to all file locations a file is referenced to delete all pointers.

![[fs_interface_directory_organization_acyclic.png]]
## General Graph Directory

In a general graph directory structure, cycles can occur, making searching for files or traversing file systems very inefficient (because traversing always has to check whether cycles are traversed, otherwise an infinite loop could be created). For this reason, they are rarely seen.

There are solutions to avoid cycles:
- allow only links to files and not to subdirectories
- Garbage collection (remove found/detected cycles by regularly running an algorithm)
- Every time a new link is added, use a cycle detection algorithm to determine whether the state is OK

![[fs_interface_directory_organization_general.png]]