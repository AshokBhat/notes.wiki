## About 
* Compiler Infrastructure
* Open source

## Key subprojects
|||
|-|-|
|LLVM Core libraries|Source- and target-independent optimizer, along with code generation support|
|[[clang]] | C/C++/Objective-C compiler|
|[[LLD]] | Linker|
|[[LLDB]] | Debugger|
|[[llvm-libc]]| C standard library|
|[[libc++]]| C++ standard library|
|[[compiler-rt ]]| Compiler runtime library|
|[[libomp]] | OpenMP runtime|

## How it works
![LLVM ](https://blog.gopheracademy.com/postimages/advent-2018/llvm-ir-and-go/llvm_compiler_pipeline.png)

## Release process
## Packaging
* https://llvm.org/docs/Packaging.html
* Suggestion - Ship multiple versions as LLVM’s API changes with each release and users will want multiple versions installed at the same time.

## Major Releases
* Roughly every 6 months
* Release manager - Hans Wennborg (Google)

## Dot releases
* Stable release manager (X.n): Tom Stellard (Red Hat)
* Who decides? Release manager. No set date.
* Typical scenarios of release
  * If there are a large number of bug-fixes in the stable branch 
  * A critical bug has been discovered that affects a large number of users.
* Patch rules 
  * Only bug-fixes
  * All patches must maintain both API and ABI compatibility with the previous major release 

## Versions 
* See [[LLVM versions]]

## Linux distribution versions
|Distro|LLVM|Notes|
|-|-|-|
|[[RHEL]] 8|8.0|
|[[CentOS]] 8|8.0.1|
|[[Ubuntu]] 22.04|14.0?|
|[[Ubuntu]] 20.04|10.0|
|[[Ubuntu]] 18.04|6.0|
|[[OpenSUSE]] Leap 15.2|9.0.1|
|[[OpenSUSE]] Leap 15.1|7.0.1|
|[[SLES]] 15|NA|
|Amazon Linux 2|?|

1. See also https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Linux_compatibility_matrix
1. See also https://pkgs.org/download/llvm

## See also
* [[Intermediate Representation]]
* [[MLIR]]
* [[LLVM Toolchain|llvm]]: [[llvm]] | [[llvm libc]] | [[lldb]] | [[lld]] | [[libc++]] | [[compiler-rt]]
* [[GNU Toolchain]] : [[gcc]] | [[glibc]] | [[binutils]] | [[gdb]] | [[libstdc++]] | [[libgcc]]
