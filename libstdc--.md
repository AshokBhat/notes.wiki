## libstdc++
* C++ Runtime Library of [[GNU toolchain]]
* Not part of [[glibc]], ships as part of the toolchain.

### Why libstdc++ ships separately with GCC while Glibc does not?
 - Standard C library is very fundamental to a system. It provides a bridge between the kernel and userspace. Hence glibc is shipped on any Linux system.
  - C++ standard library (and any other non-C runtime library) is less fundamental. It does not communicate with the kernel for any system-level stuff. Hence shipped as part of the toolchain.
## See also  
* [[libc++]] | [[glibc]] | [[libstdc++]] | 
