## About
* A library of DNN performance primitives 
* Optimized for Intel architectures
* C and C++ APIs
* Open Source GitHub project
* Apache 2.0 license. 

### Relationship with Intel MKL
* Intel MKL-DNN includes an optimized matrix-matrix multiplication ([[GEMM]]) implementation for modern platforms. The library can also take advantage of GEMM functions from Intel MKL to improve performance with older versions of compilers or on older platforms.
* Starting 1.x version ["Intel MKL-DNN does not use Intel MKL anymore"](https://intel.github.io/mkl-dnn/dev_guide_transition_to_v1.html), MKLDNN_USE_MKL is not applicable anymore.

### Versions
* 0.20.x series
* 0.21.x series
* 1.0.x series - Removed dependency to MKL
* 1.1.x series - Renamed to DNNL

### Prebuilt versions
* Downloads in the GitHub - Linux/Windows/Mac, GNU/Visual Studio C/C++ Compiler/ICC/Clang, OpenMP/TBB
* AWS DL AMI images
* Intel Docker images
* Google DL containers

### Release contents (1.x series)
Size - 10-15MB  
Directory structure and contents
* lib - `libmkldnn.so`..
* include - `mkldnn.h`, `mkldnn.hpp`...
* examples - RNN/CNN inference/training FP32/BF16/INT8
* LICENSE, README.md

### Code generation
* Detects instruction set architecture (ISA) in the runtime 
* Uses just-in-time (JIT) code generation to deploy the code optimized for the latest supported ISA
### Why open source?
From Intel Website "As we introduced DNN extensions to Intel MKL 2017, we realized that the area was changing very rapidly. Now we would like to bring the collaboration to the new level with launch of Intel MKL-DNN, an open source performance library for deep learning. We invite researchers, framework developers and production software developers to work together on accelerating deep learning workloads on Intel® architectures."

### Build and Test
*  Clone repo
`git clone https://github.com/intel/mkl-dnn.git`
* Create build directory
`cd mkl-dnn`
`mkdir -p build`
* Build
`cd build`
`cmake ..`
`make -j`
* Validate the build
`make test`

### See Also
* [[cuDNN]]
* [[ArmNN]]