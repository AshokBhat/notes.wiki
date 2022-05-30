## PGO (Profile Guided Optimization)
* (aka Pogo, FDO, -fprofile-use)
* Consume profile information to improve code generation
* Allow placement of code (and data) for spatial and temporal locality
* Drive inlining decisions (inline hot paths, ignore cold paths)
* Intra-function Code layout

## Usage
### Microsoft
* Microsoft Windows heavily utilizes both [[LTO]] and PGO
* Windows sees 5-20% improvements from PGO
* Source: https://lpc.events/event/7/contributions/771/attachments/630/1193/Exploring_Profile_Guided_Optimization_of_the_Linux_Kernel.pdf

### Google Chrome
* Uses PGO on x86
* https://blog.chromium.org/2020/08/chrome-just-got-faster-with-profile.html

## See also
* [[GNU Toolchain]]
* [[LLVM]]
* [[LTO]]