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
## 3. 工程编译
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
## 4. 科大学生作业
[编译原理和技术-G7](https://www.bilibili.com/video/BV1hz4y1m7Cu?from=search&seid=1357984669132207803&spm_id_from=333.337.0.0)
[编译原理和技术-G5](https://www.bilibili.com/video/BV1hz4y1m7Cu?from=search&seid=1357984669132207803&spm_id_from=333.337.0.0)
[编译原理和技术-G4](https://www.bilibili.com/video/BV1kv411s7Tp?from=search&seid=1357984669132207803&spm_id_from=333.337.0.0)

指导老师是[张昱](http://staff.ustc.edu.cn/~yuzhang/cindex.html)

- toy dialect 中的 affine dialect主要是对for循环的操作，可以看一下这个里面能支持的类型。
- 如果要新增算子拓展支持，需要首先在Toy dialect中定义参数格式，类型推断，类型检查；然后为了能够使用affine dialect，还需要lower to affine dialect；利用affine提供的`buildAffineLoopNest`接口以及`AffineMap`、设计算子到`Affine`的转化；最后如果要lower to other dialect 则使用其他dialect中定义的算子，利用相应的`create`方法设计； 
- `linalg` Dialect是MLIR的一个模块，相当于MLIR版本的numpy
## 5.Toy Tutorial
### Chapter 5.1: Toy Language and AST
#### The Language
Toy 语言是一个tensor-base语言，可以定义function、一些math computation，以及打印结果。CodeGen限制tensor的rank <= 2, 仅支持64-bit浮点数，`Value`是不能改变的值；
example 1.1
```c++
def main()
    # 定义一个变量a，shape<2, 3>从并提供的字面值初始化中推算出来
    var a = [[1,2,3],[4,5,6]];
    
    # 定义一个变量b，其内容和shape与a一样，不同的是其初始化列表中的字面值会隐式的转换为定义的shape<2, 3>，要求初始化列表中的数量与shape必须一致；
    var b<2, 3> = [1,2,3,4,5,6];
    
    # transpose和print是Toy语言仅仅内置的两个builtin函数。完成element-wise乘法后print输出。
    print(transpose(a) * transpose(b));
```
类型检查是在类型推倒阶段静态做的，Toy语言能声明的类型只有shape，通常定义函数时不会去声明变量的rank，所以一般不知道函数作用的变量的维度，在上面的example的基础上添加一些用户定义的function
example 1.2
```c++
# 用户自定义函数，参数的shape是未知的
def multiply_transpose(a, b) {
    return transpose(a) * transpose(b);
}

def main()
    # 定义一个变量a，shape<2, 3>从并提供的字面值初始化中推算出来
    var a = [[1,2,3],[4,5,6]];
    
    # 定义一个变量b，其内容和shape与a一样，不同的是其初始化列表中的字面值会隐式的转换为定义的shape<2, 3>，要求初始化列表中的数量与shape必须一致；
    var b<2, 3> = [1,2,3,4,5,6];
    
    # 类型推倒可以得到c的shape<3, 2>
    var c = multiply_transpose(a, b);

    # 类型推倒可以得到c的shape<3, 2>
    var d = multiply_transpose(b, a);

    # 输入b转置后shape<3, 2>, c转置后shape<2, 3>，类型推倒发现二者shape不同，出发shape inference error
    var e = multiply_transpose(b, c);

    # 输入transpose转置后shape<3, 2>, c转置后shape<2, 3>，类型推倒发现二者shape不同，出发shape inference error
    var f = multiply_transpose(transpose(a), c);
    
    # transpose和print是Toy语言仅仅内置的两个builtin函数。完成element-wise乘法后print输出。
    print(transpose(a) * transpose(b));
```
#### The AST
上面demo code的执行如下命令
`baijie@baijiedeMacBook-Pro llvm-project % ./build/bin/toyc-ch1 ./mlir/test/Examples/Toy/Ch1/ast.toy -emit=ast`
可以dump到如下AST：
```shell
  Module:
    Function 
      Proto 'multiply_transpose' @./mlir/test/Examples/Toy/Ch1/ast.toy:4:1
      Params: [a, b]
      Block {
        Return
          BinOp: * @./mlir/test/Examples/Toy/Ch1/ast.toy:5:25
            Call 'transpose' [ @./mlir/test/Examples/Toy/Ch1/ast.toy:5:10
              var: a @./mlir/test/Examples/Toy/Ch1/ast.toy:5:20
            ]
            Call 'transpose' [ @./mlir/test/Examples/Toy/Ch1/ast.toy:5:25
              var: b @./mlir/test/Examples/Toy/Ch1/ast.toy:5:35
            ]
      } // Block
    Function 
      Proto 'main' @./mlir/test/Examples/Toy/Ch1/ast.toy:8:1
      Params: []
      Block {
        VarDecl a<> @./mlir/test/Examples/Toy/Ch1/ast.toy:11:3
          Literal: <2, 3>[ <3>[ 1.000000e+00, 2.000000e+00, 3.000000e+00], <3>[ 4.000000e+00, 5.000000e+00, 6.000000e+00]] @./mlir/test/Examples/Toy/Ch1/ast.toy:11:11
        VarDecl b<2, 3> @./mlir/test/Examples/Toy/Ch1/ast.toy:15:3
          Literal: <6>[ 1.000000e+00, 2.000000e+00, 3.000000e+00, 4.000000e+00, 5.000000e+00, 6.000000e+00] @./mlir/test/Examples/Toy/Ch1/ast.toy:15:17
        VarDecl c<> @./mlir/test/Examples/Toy/Ch1/ast.toy:19:3
          Call 'multiply_transpose' [ @./mlir/test/Examples/Toy/Ch1/ast.toy:19:11
            var: a @./mlir/test/Examples/Toy/Ch1/ast.toy:19:30
            var: b @./mlir/test/Examples/Toy/Ch1/ast.toy:19:33
          ]
        VarDecl d<> @./mlir/test/Examples/Toy/Ch1/ast.toy:22:3
          Call 'multiply_transpose' [ @./mlir/test/Examples/Toy/Ch1/ast.toy:22:11
            var: b @./mlir/test/Examples/Toy/Ch1/ast.toy:22:30
            var: a @./mlir/test/Examples/Toy/Ch1/ast.toy:22:33
          ]
        VarDecl e<> @./mlir/test/Examples/Toy/Ch1/ast.toy:25:3
          Call 'multiply_transpose' [ @./mlir/test/Examples/Toy/Ch1/ast.toy:25:11
            var: b @./mlir/test/Examples/Toy/Ch1/ast.toy:25:30
            var: c @./mlir/test/Examples/Toy/Ch1/ast.toy:25:33
          ]
        VarDecl f<> @./mlir/test/Examples/Toy/Ch1/ast.toy:28:3
          Call 'multiply_transpose' [ @./mlir/test/Examples/Toy/Ch1/ast.toy:28:11
            Call 'transpose' [ @./mlir/test/Examples/Toy/Ch1/ast.toy:28:30
              var: a @./mlir/test/Examples/Toy/Ch1/ast.toy:28:40
            ]
            var: c @./mlir/test/Examples/Toy/Ch1/ast.toy:28:44
          ]
      } // Block
```
如上的AST是通过`mlir/examples/toy/Ch1/include/toy/`目录下的`Lexer.h和Parser.h`
### Chapter 5.2: Emitting Basic MLIR
LLVM这样的编译器会提供一组固定的预定义类型和指令，在emitting IR之前，由前端对给定的特定语言执行类型检查、分析和转换。比如，Clang使用AST来执行静态分析，转换。因此，需要多个前端来来支持这些分析和转换。而MLIR则通过设计可扩展性来解决这类问题，所以，MLIR中很少有预定义的指令和类型。
MLIR被设计成一个完全可扩展的基础设施，没有封闭的属性集、操作或者类型，通过方言的概念支持这种可扩展性。方言在唯一的命名空间下为抽象提供分组的机制。
在MLIR中，operation是抽象和计算的核心单元，在很多方面类似于LLVM中的指令；operation可以具有特定于应用程序的语义，可用于表示LLVM中的所有核心IR结构：指令、全局变量（函数）、模块等。
以Toy language中的一个operation为例来分解各部分
```c++
%t_tensor = "toy.transpose"(%tensor) {inplace = true} : (tensor<2x3xf64>) -> tensor<3x2xf64> loc("example/file/path":12:1)
```
> %t_tensor
>> 用来表示这个operation定义的结果，加前缀(_t)是为了避免冲突。一个operation可以定义0个或者多个result。且是[SSA值](https://blog.csdn.net/qq_35865125/article/details/108684238)，这个名称主要是在解析期间使用。

**MLIR 同样支持在编译器内部使用机器学习技术！这一点尤为重要，因为在进行扩展时，开发数字库的工程师无法跟上 ML 模型或硬件的多样化速度。MLIR 的扩展性有助于探索代码降阶策略，并在抽象之间执行逐步降阶。**

