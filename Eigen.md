## About
* A C++ template library for [[linear algebra]]: vectors, matrices, and related algorithms.
* Used by [[TensorFlow]]

## Getting started
* Download and extract 
```
mkdir -p $HOMEDIR
cd $HOMEDIR
wget http://bitbucket.org/eigen/eigen/get/3.3.7.tar.bz2
tar xf 3.3.7.tar.bz2
```
* Build and install
```
cd eigen-eigen-323c052e1731/
mkdir build install my_examples
cd build
cmake -DCMAKE_INSTALL_PREFIX:PATH=$HOMEDIR/eigen-eigen-323c052e1731/install/ ..
make -j
make install
```
* Test main.cpp [StackOverflow example](https://stackoverflow.com/questions/51656818/benchmarking-matrix-multiplication-performance-c-eigen-is-much-slower-than)
```
cd ../my_examples
cat > main.cpp
g++ -I $HOMEDIR/eigen-eigen-323c052e1731/install/include/eigen3/Eigen/ main.cpp -o my_exec -O3
./my_exec
```
## See Also 
* [[OpenBLAS]]
