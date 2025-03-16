Again, there is no "one-fits-all" solution for designing the OS structure. There are some approaches that are often used and sometimes mixed.
# Monolithic

The original UNIX operating system is based on a monolithic structure. The OS consists of two separable parts:
- system programs
- kernel - consists of everything below the system-call interface and above the physical hardware

What characterizes a monolithic kernel design is that every function is implemented in a single module/program. The entire OS kernel is a single, static binary file that runs in a single privileged address space (Ring 0).

Using this approach, the kernel is very fast. However, it is unreliable and hard to upgrade. In case of a single-function failure, the entire kernel can crash. Additionally, in order to upgrade one single function, the whole kernel must be upgraded.

![[os_structure_monolithic.png]]
# Layered Approach

Using the layered approach, the operating system is divided into a number of layers (levels), each built on top of lower layers. The bottom layer (layer 0) is the hardware, the highest (layer N) is the user interface.

The layers are selected that each uses functions and services only of the lower-level layers.

The main reasons to use the layered approach are modularity, simplicity of construction and debugging. Upgrading and modification of layers/modules are very easy. However, some modules might require an up and down relation, which can't be realized using this design.

![[os_structure_layered.png]]
# Microkernel

The microkernel design tries to move as much as possible from the kernel into the user space. A big advantage of this compared to other methods is stability. If a driver running in user mode fails, the kernel will be able to restart the driver instead of crashing too. Additionally, it is easier to extend or upgrade the microkernel.

A potential drawback is the frequent switching between user space and kernel space, which may lead to a performance overhead.

Mac OS X kernel (Darwin) is partly based on Mach, an example of a microkernel.

![[os_structure_microkernel.png]]
# Loadable Kernel Modules (LKM)

**Loadable Kernel Modules (LKMs)** are pieces of code that can be dynamically loaded into or unloaded from the **kernel at runtime**, without requiring a system reboot. The kernel has a set of core components and can link in additional services via modules.

They are known for their ability to extend the kernels core functionality without modifying the core kernel.

An example is the Linux kernel (monolithic plus modular design):

![[os_structure_linux.png]]
# Hybrid Systems

Most operating system don't rely on one pure model. They rather combine multiple approaches to address performance, security, and usability needs.

- Linux and Solaris: monolithic plus modular for dynamic loading of functionality
- Windows: mostly monolithic, microkernel for subsystems
- Apple Mac OS X hybrid, layered Aqua UI plus Cocoa programming environment. The kernel consists of the Mach microkernel and BSD Unix parts and some dynamically loadable modules.

macOS and iOS structure:
![[os_structure_macos_ios.png]]
Darwin kernel structure:
![[os_structure_darwin.png]]

Android:
![[os_structure_android.png]]
