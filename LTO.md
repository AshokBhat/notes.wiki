## LTO (Link Time Optimization)

<img src="https://1.bp.blogspot.com/-TJ_rYc42VWI/YaeXP883q1I/AAAAAAAABwU/1LWmjCYSuVYWj3Ou2IzSpWM4dnmH877XQCLcBGAsYHQ/w577-h384/image4.png" width=480>

* Advantages - Reduced binary size and higher performance.
* Disadvantages - Longer link time (even incremental), more memory usage

### Usage
* [[Linux kernel]] - Starting Linux 5.12, Clang LTO-optimized kernel builds are enabled.
* [[RHEL]] - Starting RHEL 9, LTO is enabled by default in userspace.
* [[Android]] - Starting in 2018, Google Pixel devices run major kernel versions with LTO+CFI.
* Microsoft Windows heavily utilizes both LTO and [[PGO]]

### Also known as 
* LTCG, WPA/WPO/IPA

## ThinLTO
* New approach designed to scale like a non-LTO build, while retaining most of the performance achievement of full LTO.
* Support in LLVM since 4.0 release.
* Resources: http://blog.llvm.org/2016/06/thinlto-scalable-and-incremental-lto.html

<img src="https://1.bp.blogspot.com/-owYckDrSAr0/YaeXesh7WjI/AAAAAAAABwY/hrvwTy6onlsfxevg-r1Qcu6fh_84s2hbQCLcBGAsYHQ/w608-h405/image3.png" width=480>

### Usage
* [[Google]] Chrome team uses ThinLTO on MacOS (running on Apple hardware) and Windows builds.

## See also
* [[GNU Toolchain]]
* [[LLVM]]