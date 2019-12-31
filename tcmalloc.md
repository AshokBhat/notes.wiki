## About
* Thread-Caching Malloc
* Part of Google Perf Tools (gperftools)

## FAQs
- Why another malloc?
  - Faster than the Glibc malloc
  - Reduces lock contention for multi-threaded programs
  - Space-efficient representation of small objects

## See also
* [TCMalloc documentation in gperftools.github.io](https://gperftools.github.io/gperftools/tcmalloc.html)