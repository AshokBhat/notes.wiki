## About
* Pointer Authentication Codes (PAC)
* First introduced in [[Armv8.3-A]]
* Can mitigate against Return-Oriented-Programming (ROP) attacks

## Description
* Cryptographically sign pointer addresses
* Before jumping to a pointer the signature is checked and an error occurs if the check fails.

![PAC in action](https://developer.arm.com/-/media/Arm%20Developer%20Community/Images/Tutorial%20Guide%20Diagrams%20and%20Screenshots/Learn%20the%20Architecture/Providing%20robust%20protections%20for%20complext%20software/ARM1199_Section_of_Code_Images_ST2__Code_4.png?revision=18f3c816-53d0-4cb4-b996-283c7f6f18bf&h=328&w=800&la=en&hash=BD764CFB3FE499536E2FB1A763F4B6B1F85779CF)

## Compiler options
* Compilers ([[clang]] and [[gcc]]) support `-mbranch-protection` option
* `-mbranch-protection=pac-ret` enables branch protection using PAC
* `pac-ret` enables return address signing for non-leaf functions using the A-key.
* `+leaf` increases the scope of return address signing to include leaf functions.
* `+b-key` uses B-key instructions to sign addresses instead of A-key instructions


## Usage in Apple devices
Keep these rules in mind when looking for possible issues in your code:
* Return addresses are signed 
    - with a key that’s unique per process, 
    - using a salt derived from the stack pointer.
* Function pointers are signed 
    - with a key that’s fixed across all processes, 
    - allowing sharing of library code between processes.
* Virtual method table entries are signed 
    - with a key that’s shared across all apps, 
    - using a salt derived from the method signature.
    
## See also  
* [[Armv8.3-A]] | [[BTI]] | [[MTE]]

## Resources
* https://www.qualcomm.com/media/documents/files/whitepaper-pointer-authentication-on-armv8-3.pdf
* [Providing protection to complex software - Arm developer](https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/Learn%20the%20Architecture/Providing%20protection%20for%20complex%20software.pdf)