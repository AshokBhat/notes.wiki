## About
* Pointer Authentication Codes (PAC)
* First introduced in [[Armv8.3-A]]

## Description
The ARMv8.3-A architecture introduces a new feature at the hardware level that takes advantage of unused bits in the pointer address space to cryptographically sign pointer addresses. Before jumping to a pointer the signature is checked and an error occurs if the check fails.

## Compiler options
* Compilers (clang and gcc) support `-mbranch-protection` option
* `-mbranch-protection=pac-ret` enables branch protection using PAC

## See also  
* [[Armv8.3-A]] | [[BTI]]

## Resources
* https://www.qualcomm.com/media/documents/files/whitepaper-pointer-authentication-on-armv8-3.pdf
