## About
* DNN performance primitives library
* For [[Intel]] hardware
* [[C]] and [[C++]] APIs
* Open Source GitHub project
* [[Apache 2.0|Apache License]] license. 

### Relationship with Intel MKL
* 0.21.x - Could take Intel MKL GEMMs for older compilers/platforms.
* 1.x onwards - Does not use MKL anymore. 
    - ["Intel MKL-DNN does not use Intel MKL anymore"](https://intel.github.io/mkl-dnn/dev_guide_transition_to_v1.html)
    - `MKLDNN_USE_MKL` is not applicable anymore.

### Versions
* 0.21.x series
* 1.0.x series - Removed dependency to MKL
* 1.1.x series - Renamed to DNNL

### Floating point support
* [[FP16]] - No support 
* [[Bfloat16]] - ?
* [[FP32]] - Supported
* [[Int8]] - Supported

### Prebuilt containers with frameworks and DNNL
* [AWS DL AMI images](https://docs.aws.amazon.com/dlami/latest/devguide/deep-learning-containers-images.html) - TF 1.12 onwards
* [Intel Docker Hub images](https://hub.docker.com/r/intelaipg/intel-optimized-tensorflow)
* [Google DL containers](https://cloud.google.com/ai-platform/deep-learning-containers/docs/choosing-container) - TF 1.14 onwards

### Prebuilt versions
* Downloads in the GitHub - Linux/Windows/Mac, GNU/Visual Studio C/C++ Compiler/ICC/Clang, [[OpenMP]]/TBB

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
["As we introduced DNN extensions to Intel MKL 2017, we realized that the area was changing very rapidly...we would like to...launch of Intel MKL-DNN, an open-source performance library for deep learning..."](https://01.org/mkl-dnn/overview)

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

### Resources
* When will mkl-dnn start supporting fp16 - https://github.com/intel/mkl-dnn/issues/417
