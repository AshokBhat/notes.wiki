## About
* Memory Tagging Extension (MTE)
* First introduced in [[Armv8.5-A]]

## Features
* 64-bit only
* Two types of tags
    - Every aligned 16 bytes of memory have a 4-bit tag stored separately
    - Every pointer has a 4-bit tag stored in the top byte
* LD/ST instructions check both tags, raise exception on mismatch
* New instructions to manipulate the tags

## Usage
* Tagging heap objects
* Tagging stack objects

## Compiler support
* LLVM - Stack tagging in LLVM 9.0
* GNU - TBD

## See also  
* [[Armv8.5-A]] | [[PAC]] | [[BTI]]

## Resources
* https://developer.arm.com/tools-and-software/open-source-software/linux-kernel/memory-tagging
* [Memory tagging poster - LLVM 2018](http://llvm.org/devmtg/2018-10/slides/Serebryany-Stepanov-Tsyrklevich-Memory-Tagging-Poster-LLVM-2018.pdf)
* [Memory tagging slides - LLVM 2018](https://llvm.org/devmtg/2018-10/slides/Serebryany-Stepanov-Tsyrklevich-Memory-Tagging-Slides-LLVM-2018.pdf)
* [Providing protection to complex software - Arm developer](https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/Learn%20the%20Architecture/Providing%20protection%20for%20complex%20software.pdf)