## About
* GNU Compiler Collection (GCC)

## Development stages
|Stage| [GCC 8](https://gcc.gnu.org/gcc-8/) | [GCC 9](https://gcc.gnu.org/gcc-9/)| [GCC 10](https://gcc.gnu.org/gcc-10/)| [GCC 11](https://gcc.gnu.org/gcc-11/)| [GCC 12](https://gcc.gnu.org/gcc-12/)|
|-|-|-|-|-|-|
|Stage 1 start  |2017-04-20|2018-04-25|2019-04-25|2020-04-30|2021-04-20|
|Stage 3 start  |2017-11-18|2018-11-12|2019-11-17|2020-11-15|-|
|Stage 4 start  |2018-01-15|2019-01-07|2020-01-13|2021-01-17|-|
|Branch creation|2018-04-25|2019-04-25|2020-04-30|-|-|
|x.1 release    |2018-05-02|2019-05-03|2020-05-07|2021-04-27|-|
|x.2 release    |2018-07-26|2019-08-12|2020-07-23|-|-|
|x.3 release    |2019-02-22|2020-03-12|2021-04-08|-|-|
|x.4 release    |2020-03-04|Q2, 2021?|-|-|-|
|x.5 release    |Q2, 2021?|-|-|-|-|
|Retired        |-|-|-|-|-|

## Release
### Major Releases
|Release |Release date|Notes|
|-|-|-|
| GCC 11.1 | April 27, 2021|
| GCC 10.1 | May 5, 2020| |
| GCC 9.1 | May 3, 2019| |
| GCC 8.1 | May 2, 2018| |
| GCC 7.1 | May 2, 2017| |
| GCC 6.1 | April 27, 2016| |
| GCC 5.1 | April 22, 2015| |
| GCC 4.9.1 | July 16, 2014| |
| GCC 4.9.0 | April 22, 2014| |
| GCC 4.8.1 | May 31, 2013| |

### Minor/update releases
|Release |Release date|Notes|
|-|-|-|
| GCC 7.5 | November 14, 2019| |
| GCC 6.5 | October 26, 2018| |
| GCC 5.5 | October 10, 2017| |
|-|-|-|
| GCC 8.4 | March 4, 2020| |
| GCC 7.4 | December 6, 2018| |
| GCC 6.4 | July 4, 2017| |
| GCC 5.4 | June 3, 2016| |
|-|-|-|
| GCC 10.3| April 8, 2021||
| GCC 9.3 | March 12, 2020| |
| GCC 8.3 | February 22, 2019| |
| GCC 7.3 | January 25, 2018| |
| GCC 6.3 | December 21, 2016| |
| GCC 5.3 | December 4, 2015| |
|-|-|-|
| GCC 10.2 | July 23, 2020 ||
| GCC 9.2 | August 12, 2019| |
| GCC 8.2 | July 26, 2018| |
| GCC 7.2 | August 14, 2017| |
| GCC 6.2 | August 22, 2016| |
| GCC 5.2 | July 16, 2015| |

## Internals
### Intrinsic implementation
* asm - least optimal - Intrinsic directly maps to asm
* UNSPEC - GCC does not understand
* SPEC - GCC partially understands
* Native - GCC fully understands 

## See also
* [[GNU Toolchain]] : [[gcc]] | [[glibc]] | [[binutils]] | [[gdb]] | [[libstdc++]]
* [[LLVM Toolchain|llvm]]: [[clang]] | [[llvm libc]] | [[lldb]] | [[lld]] | [[libc++]]
