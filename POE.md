## Permission Overlay Extension (POE)
* Arm architecture feature introduced in 2022
* Intra-process memory protection
* Lets software change memory access permissions from userspace (EL0) without system calls or TLB invalidations
* To constrain permissions on memory regions. 
* Can be used from userspace (EL0) without a system call or TLB invalidation.

## Linux Kernel
* POE is used to implement the [[Memory Protection Keys|MPK]] Linux syscall.

## Stage 1 vs Stage 2 POE
| Parameter | FEAT_S1POE | FEAT_S2POE |
|---|---|---|
| Full name | Stage 1 Permission Overlay Extension | Stage 2 Permission Overlay Extension |
| Translation stage | Stage 1 | Stage 2 |
| Address translation | VA → IPA/PA | IPA → PA |
| Managed by | Application, OS or hypervisor | Hypervisor |
| Typical use case | Process-level and per-thread memory isolation | Guest memory isolation |


## See also
* [[POE2]]