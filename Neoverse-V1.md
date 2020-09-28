## About
* Arm core aimed at servers market
* Announced in 2020, likely production in 2021+

## Features
|Feature|Feature tag |GCC flag|LLVM flag|
|-|-|-|-|
|[[Armv8.4-A]]| |AARCH64_FL_FOR_ARCH8_4||
|SVE|FEAT_SVE| AARCH64_FL_SVE| |
|Random number generator|FEAT_RNG| AARCH64_FL_RNG ||
|FP16|FEAT_FP16| AARCH64_FL_F16| |
|BF16 |FEAT_BF16| AARCH64_FL_BF16||
|Int8 Matrix Multiplication|FEAT_I8MM|AARCH64_FL_I8MM ||
|Statistical Profiling Extension (SPE)|FEAT_SPE|AARCH64_FL_PROFILE|-|
|Speculative Store Bypass Safe Instruction|FEAT_SSBS|AARCH64_FL_SSBS|-|

Sources: 
1. GCC V1 patch - https://gcc.gnu.org/pipermail/gcc-patches/2020-September/554610.html
1. https://developer.arm.com/architectures/cpu-architecture/a-profile/exploration-tools/feature-names-for-a-profile


## Hardware
* 

## See also  
* [[List of Arm Cores]]

## Resources
* https://www.anandtech.com/show/16073/arm-announces-neoverse-v1-n2