## 1. MLIR是什么？
- 全称
> Multi-Level Intermediate Representation，
- 目标
> 构建一个可重用可扩展的编译器基础设施；解决软件碎片化问题，改进异构硬件的编译，显著的降低构建DSC（domain specific compiler）的成本，并连接已有的编译器；
## 2. MLIR 使用编译器加速
在tensorflow中MLIR是TensorFlow的中间表示和编译器框架，也是llvm项目的一部分
### 2.1  MLIR优点：
- 使用的是当前最新的compiler technology，解决了以前编译器存在的一些问题：**需要补充是哪些问题**
- 模块化、可扩展
- 可定制化
- 可支持动态shape
### 2.2 MLIR的应用
![工业界应用](images/mlir-industry-agrees.jpeg)
在tensorFlow中的使用主要是做为编译框架，不同计算框架之间进行优化和转换，进行模块的编译，实际用于生成AOT kernel，或者利用手写kernel
![](images/mlir-in-tensorflow.jpeg)

从下面这个图看出来MLIR能干的事情还真是多啊
![](images/mlir-enable-in-tensorflow.jpeg)
MLIR具备对不同层级IR的表示功能，具备对不同对硬件和功能进行建模的能力；

**MLIR 同样支持在编译器内部使用机器学习技术！这一点尤为重要，因为在进行扩展时，开发数字库的工程师无法跟上 ML 模型或硬件的多样化速度。MLIR 的扩展性有助于探索代码降阶策略，并在抽象之间执行逐步降阶。**
## 3. MLIR Tutorial
### 3.1 代码下载
`git clone git@github.com:llvm/llvm-project.git`
### 3.2 build
#### 3.2.1 环境准备-ninja
编译llvm的project需要使用ninja;
参考[ninja github](https://github.com/ninja-build/ninja)有多种方法安装ninja；由于特殊原因对于macos这里推荐使用两种方式
1. 直接下载[预编译的binaries文件](https://github.com/ninja-build/ninja/releases)
2. 下载源码后编译
编译命令如下
```shell
cmake -Bbuild-cmake
cmake --build build-cmake
```
编译完成后运行test测试安装是否正确`./build-cmake/ninja_test`

3. 由于macos使用了rootless功能，对/Usr/bin等系统目录取消了root可修改的权限，这里在使用前通过`export`来设置环境变量`export PATH="/Users/baijie/Work/ninja/build-cmake/:$PATH"`
4. ninja安装完成后，执行llvm project编译命令
```shell
mkdir llvm-project/build
cd llvm-project/build
cmake -G Ninja ../llvm \
   -DLLVM_ENABLE_PROJECTS=mlir \
   -DLLVM_BUILD_EXAMPLES=ON \
   -DLLVM_TARGETS_TO_BUILD="X86;NVPTX;AMDGPU" \
   -DCMAKE_BUILD_TYPE=Release \
   -DLLVM_ENABLE_ASSERTIONS=ON \
#  -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DLLVM_ENABLE_LLD=ON

cmake --build . --target check-mlir
```
**MLIR 同样支持在编译器内部使用机器学习技术！这一点尤为重要，因为在进行扩展时，开发数字库的工程师无法跟上 ML 模型或硬件的多样化速度。MLIR 的扩展性有助于探索代码降阶策略，并在抽象之间执行逐步降阶。**

