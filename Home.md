## 概述
Welcome to the MyHalide wiki!

## 如何使用
### 下载
> git clone https://github.com/flyant407/All-You-Need-in-Halide.git
### 编译依赖
#### llvm
- 下载已经编译好的版本
> http://llvm.org/releases/download.html. 
> cd llvm现在的目录
> export LLVM_ROOT=$PWD
> export LLVM_CONFIG=$LLVM_ROOT/bin/llvm-config

- 编译Halide
> cd ..
> mkdir halide_build
> cd halide_build
> cmake -DCMAKE_BUILD_TYPE=Release -DLLVM_DIR=$LLVM_ROOT/lib/cmake/llvm -S . -B build ../Halide
> cmake --build build
> 如果遇到隐私问题造成打不开的llvm的话，更改一下隐私策略。


## 关键信息

- Halide also provides a Python binding that provides full support for writing Halide embedded in Python without C++.
- At any point in time, building Halide requires either the latest stable version of LLVM


