## About
* A C++ template library for [[linear algebra]]: vectors, matrices, and related algorithms.
* Used by [[TensorFlow]]

## Getting started
```
mkdir -p $HOMEDIR
cd $HOMEDIR
wget http://bitbucket.org/eigen/eigen/get/3.3.7.tar.bz2
tar xf 3.3.7.tar.bz2
cd eigen-eigen-323c052e1731/
mkdir build
mkdir ../install
cmake -DCMAKE_INSTALL_PREFIX:PATH=$HOMEDIR/eigen-eigen-323c052e1731/install/ ..
make -j
make install
mkdir ../testcode
cd testcode/
cat > main.cpp
g++ -I $HOMEDIR/eigen-eigen-323c052e1731/install/include/eigen3/Eigen/ main.cpp -o my_exec -O3
./my_exec
```
## See Also 
* [[OpenBLAS]]
