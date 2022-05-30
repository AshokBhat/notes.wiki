## LTO (Link Time Optimization)

<img src="https://4.bp.blogspot.com/--p7jPdTVaxI/V19BygsO0aI/AAAAAAAAMhg/aJSiVLqd30AFDXPyQqZkQFaKPohsfNHwgCKgB/s640/Screen%2BShot%2B2016-06-13%2Bat%2B4.28.25%2BPM.png" width=480>

### Pros
* Better runtime performance through whole-program analysis and cross-module optimization. 
### Cons
* Monolithic LTO implements this by merging all input into a single module
* Not scalable in time or memory
* Prevents fast incremental compiles.

### Usage
* Starting Linux 5.12, Clang LTO-optimized kernel builds for greater performance and enabling additional functionality like CFI.
* [[RHEL]]9 enables LTO by default in userspace.
* Android - Pixel devices runs major kernel versions with LTO+CFI since 2018.

## ThinLTO
* New approach designed to scale like a non-LTO build, while retaining most of the performance achievement of full LTO.
* Support in LLVM since 4.0 release.
* Resources: http://blog.llvm.org/2016/06/thinlto-scalable-and-incremental-lto.html

<img src="https://1.bp.blogspot.com/-n15XLWlQoJE/V18v5zSXCGI/AAAAAAAAMgc/5utJmweTI8QoqCbfruf-LHLHyY7ij-UVgCKgB/s640/Screen%2BShot%2B2016-06-13%2Bat%2B3.12.16%2BPM.png" width=480>

## See also
* [[GNU Toolchain]]
* [[LLVM]]