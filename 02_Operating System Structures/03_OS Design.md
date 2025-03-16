# Linkers and Loaders

Usually, the C toolchain works as follows to create an executable binary:
C source (file/s) → Preprocessor → cleaned C-source → C-Compiler → Assembler-file → Assembler → Object file → Linker → Executable

In short, the C source code is compiled into relocatable object files. Most of the steps above are hidden by the compiler that also takes care of the assemblers tasks.

A **linker** combines multiple object files into a single binary executable file.
A **loader** loads the binary executable into memory to execute it. An executable must provide its entry point. The loader is responsible for performing a relocation depending on the destination memory address.
## Dynamically linked libraries

Modern general purpose systems don't link program libraries into the executable.

DLL (Windows) or SO (Linux) files provide a mean to save a reference/pointer in the executable to the library instead of loading the whole code of the library into memory every time. the memory of the library can then be conditionally executed or accessed multiple times.

![[c_linker_loader.png]]
## Formats

Object files and executable files typically have standard formats that include the compiled machine code and a symbol table containing metadata about functions and variables that are referenced in the program.

UNIX and Linux systems use the ELF (Executable and Linkable Format), Windows systems use the Portable Executable (PE) format, and macOS uses the Mach-O format.
# Why Applications are OS and Architecture specific

Applications compiled on one system usually aren't executable on other operating systems or architectures. There are many reasons for this:

- Each operating system has a binary format for applications that dictates the layout of the header, instructions, and variables
- Each OS provides its own unique system calls
- CPUs have varying instruction sets

Applications can be multi-operating system when:
- written in interpreted programming languages (Python, Ruby)
- written in language with a VM as runtime environment (Java)
- compilation of the application for each operating system

An **Application Binary Interface** (ABI) is a set of rules that define how compiled programs interact with the operating system, system libraries, and other binaries at the machine/architecture level. It ensures binary compatibility, meaning that a compiled program can run on different versions of an OS without recompilation.
They contain: calling conventions, binary format (structure of executable files), system call interface, endianness, memory alignment
# Design & Implementation

There is not only one correct way to implement an operating system. It always comes down to the goals and specification of the design. The requirements can be divided into two basic groups: user goals (convenient to use, easy to learn and to use, reliable, safe, and fast) and system goals (easy to design, implement, and maintain, flexible, reliable and error free). However, some approaches have proven themselves as successful.

The separation of policy and mechanism is very important while designing an operating system. The mechanism should be designed in a way to provide maximal flexibility in case the policy changes after some time.
**Policy**: *What* will be done?
**Mechanism**: *How* to do it?

Early operating systems were written in assembly. Then, system programming languages like Algol and PL/1 became popular. Nowadays, C and C++ are mainly used for development.