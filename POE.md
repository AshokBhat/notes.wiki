## Arm Permission Overlay Extension
* Introduced in 2022
* Intra-process memory protection
* Lets software change memory access permissions from userspace (EL0) without system calls or TLB invalidations
* To constrain permissions on memory regions. 
* Can be used from userspace (EL0) without a system call or TLB invalidation.

## Linux Kernel
* POE is used to implement the [[MPK|Memory Protection Keys]] Linux syscall.

## See also
* [[POE2]]