## About
* Branch Target Indication
* First introduced in [[Armv8.5-A]] to prevent Jump-Oriented Programming related attacks

## How does it work?
* BTI instructions serve as landing pad instructions
* Processor can be configured so that indirect branches (BR and BLR) can only allow target landing pad instructions
* If the target of an indirect branch is not a landing pad, a Branch Target Exception is generated

![BTI protection](https://developer.arm.com/-/media/Arm%20Developer%20Community/Images/Tutorial%20Guide%20Diagrams%20and%20Screenshots/Learn%20the%20Architecture/Providing%20robust%20protections%20for%20complext%20software/ARM1199_Section_of_Code_Images_ST2__Code_7.png?revision=56f559bc-41c4-4e02-9a63-0affaae5f4a9&h=397&w=650&la=en&hash=BAA9058A3F0F36E23F77E30AA3A0824F31314AE8)

## Compiler support
* Compilers ([[clang]] and [[gcc]]) support `-mbranch-protection` option

|Option| Description|
|-|-|
|`-mbranch-protection=bti`|Enables branch protection using BTI|
|`-mbranch-protection=standard`|Enables [[PAC]] (`pac-ret`) and [[BTI]] (`bti`)|
|`-mbranch-protection=none`|Disables all types of branch protection|

## See also  
* [[Armv8.5-A]] | [[PAC]] | [[MTE]]

## Resources
* [Providing protection to complex software - Arm developer](https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/Learn%20the%20Architecture/Providing%20protection%20for%20complex%20software.pdf)