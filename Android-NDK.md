## NDK
* Native Development Kit
* For compiling C/C++ libraries within Android.

## Contents
* [[LLVM]] toolchain, headers and [[libc++]]

## Release schedule
### Rolling quarterly release
* A frequent, "rolling" release that happens on a roughly quarterly basis
* Process - Beta, RC, and Stable
### LTS release
* A Long Term Support (LTS) release that releases once a year (typically in Q3)
* Backports and bug fixes until the next LTS is released
* Process - Beta, RC, and Stable
### NDK and Android Toolchain
* The NDK and the Android OS use the same toolchain. 
* Android's toolchain team is constantly working on updating to the latest upstream LLVM for the OS. 
* NDK toolchain may be older as it needs to be stable 
### LLDB
* First included in r22 NDK release - `ndk-gdb` supports the `--lldb` option
* Shipped as part of [[Android Studio]]
### GDB
* Part of NDK
* Roadmap to remove it from a future release of NDK.


## Releases
### NDK r21 release
* Current LTS release - r21 (https://github.com/android/ndk/wiki/Changelog-r21)
* [[LLVM]] - r365631 (the master branch as of 10 July 2019).
* Beta - Oct 2019
* Release (r21) - Jan 20
* Release (r21b) - Apr 20
* Release (r21c) - May 20
* Release (r21d) - June 20

### Upcoming release NDK r22 (Not LTS)
|Release|Expected Release Date|
|-|-|
|Beta 1	|Q3 2020|
|RC 1	|TBD|
|Release|TBD|

## See also
* [[Android]]
* [[Android Studio]]