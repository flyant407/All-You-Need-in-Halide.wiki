### MLIR是什么？
- 全称
> Multi-Level Intermediate Representation，
- 目标
> 构建一个可重用可扩展的编译器基础设施；解决软件碎片化问题，改进异构硬件的编译，显著的降低构建DSC（domain specific compiler）的成本，并连接已有的编译器；

### MLIR 使用编译器加速
在tensorflow中MLIR是TensorFlow的中间表示和编译器框架，也是llvm项目的一部分
#### MLIR优点：
- 使用的是当前最新的compiler technology，解决了以前编译器存在的一些问题：**需要补充是哪些问题**
- 模块化、可扩展
- 可定制化
- 可支持动态shape
#### MLIR的应用
![工业界应用](images/mlir-industry-agrees.jpeg)
在tensorFlow中的使用主要是做为编译框架，不同计算框架之间进行优化和转换，进行模块的编译，实际用于生成AOT kernel，或者利用手写kernel
![](images/mlir-in-tensorflow.jpeg)

从下面这个图看出来MLIR能干的事情还真是多啊
![](images/mlir-enable-in-tensorflow.jpeg)
MLIR具备对不同层级IR的表示功能，具备对不同对硬件和功能进行建模的能力；

**MLIR 同样支持在编译器内部使用机器学习技术！这一点尤为重要，因为在进行扩展时，开发数字库的工程师无法跟上 ML 模型或硬件的多样化速度。MLIR 的扩展性有助于探索代码降阶策略，并在抽象之间执行逐步降阶。**