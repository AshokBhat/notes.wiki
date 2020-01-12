## About
* GitHub repo https://github.com/ARM-software/optimized-routines
* Optimized implementations of various library functions for [[ARM]] architecture processors
* [[MIT License]]

### Releases
* Quarterly release YY.MM format.
* Last release 19.11 (Nov 2019)

### Math routines
|Function|Float-Scalar|Double-Scalar|Float-Vector|Double-Vector|
|-|-|-|-|-|
|exp|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|exp_1u|:x:|:x:|:heavy_check_mark:|:x:|
|exp2|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|exp2_1u|:x:|:x:|:heavy_check_mark:|:x:|
|pow|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:x:|
|log|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|log2|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|sin|:heavy_check_mark:|:x:|:heavy_check_mark:|:heavy_check_mark:|
|cos|:heavy_check_mark:|:x:|:heavy_check_mark:|:heavy_check_mark:|
|sincos|:heavy_check_mark:|:x:|:x:|:x:|

### String routines
|Function|AArch32|AArch64|AArch64-SIMD|AArch64-SVE|
|-|-|-|-|-|
|memcpy|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:||
|memmove||:heavy_check_mark:|:heavy_check_mark:||
|memset|:heavy_check_mark:|:heavy_check_mark:|||
|memchr|:heavy_check_mark:|:heavy_check_mark:||:heavy_check_mark:|
|memcmp||:heavy_check_mark:||:heavy_check_mark:|
|strcpy|:heavy_check_mark:|:heavy_check_mark:||:heavy_check_mark:|
|strcmp|:heavy_check_mark:|:heavy_check_mark:||:heavy_check_mark:|
|strncmp||:heavy_check_mark:||:heavy_check_mark:|
|strchr||:heavy_check_mark:||:heavy_check_mark:|
|strrchr||:heavy_check_mark:||:heavy_check_mark:|
|strchrnul||:heavy_check_mark:||:heavy_check_mark:|
|strlen||:heavy_check_mark:||:heavy_check_mark:|
|strnlen||:heavy_check_mark:||:heavy_check_mark:|

## See also
* [[Progress64]]
* [[libc]] | [[glibc]] | [[newlib]] | [[musl]] | [[bionic]]
