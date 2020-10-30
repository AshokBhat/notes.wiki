## About
* Arm core aimed at servers and networking market
* Announced in 2020, likely production in 2022+

## Features
|Feature|Feature tag |GCC flag|LLVM flag|
|-|-|-|-|
|[[Armv8.5-A]]             | |AARCH64_FL_FOR_ARCH8_5||
|SVE                       |FEAT_SVE| AARCH64_FL_SVE| |
|Random number generator   |FEAT_RNG| AARCH64_FL_RNG ||
|Memory tagging extension  |FEAT_MTE| AARCH64_FL_MEMTAG||
|FP16                      |FEAT_FP16| AARCH64_FL_F16| |
|BF16                      |FEAT_BF16| AARCH64_FL_BF16||
|Int8 Matrix Multiplication|FEAT_I8MM|AARCH64_FL_I8MM ||
|SVE2                      |FEAT_SVE2| AARCH64_FL_SVE2 || 
|SVE2 Bit Permute          |FEAT_SVE_BitPerm| AARCH64_FL_SVE2_BITPERM ||

Sources: 
1. GCC N2 patch - https://gcc.gnu.org/pipermail/gcc-patches/2020-September/554738.html
1. https://developer.arm.com/architectures/cpu-architecture/a-profile/exploration-tools/feature-names-for-a-profile


## Hardware
* 

## See also  
* [[List of Arm Cores]]

## Resources
* https://www.anandtech.com/show/16073/arm-announces-neoverse-v1-n2
