## lesson01
### 知识点
- `Halide::Func` 表示一个pipeline stage；表示对每一个像素点应该是什么值，可以理解为一个computed image，在每一个坐标处都定义为变量的表达式（Expr）
- `Halide::Var` 表示`Halide::Func`中的一个变量；一般x表示column坐标，y表示row坐标
- `Halide::Expr`表示的是有固定值的对象；
- Halide是`meta-programming`，（在运行时完成部分本应在编译时完成的工作）描述计算的c++ program仅仅是在memory中的，没有实际对每个像素进行操作；对于`JIT`模式下可以使用`realize`编译并运行算法的描述代码；`realize`需要传入被处理的图像的domain作为参数和输出的resolution；
- Halide支持type inference，规则与c一样。
### 疑问


## lesson02
### 知识点
```c++
Halide::Func brighter;
Halide::Buffer<uint8_t> input = load_image("images/rgb.png");
brighter(x, y, c) = Halide::cast<uint8_t>(min(input(x, y, c) * 1.5f, 255));
```
- koenig lookup也叫做argument dependent lookup(ADL)。ADL只对namespace起作用；当编译器在编译一段代码的时候，不仅会在current scope和global scope寻找这个函数，同样会在函数的形参声明的地方去寻找这个函数，编译器查找阿顺序：current scope->global scope->使用ADL。这三者是有优先级的，最后使用ADL，放大招。如果在之前（ADL之前）就找到了对应的名称，那么就不找了，停止找。
- 如果Halide只需要处理一部分输入，我们可以在`realize`中指定小一点的size；如果处理的size比input大，则会在runtime阶段报`read out of bounds`错误。
## lesson 3: Inspecting the generated code
- 通过环境变量`HL_DEBUG_CODEGEN`设置为不同级别，打印不同的信息，1的级别最低；
- 可以将编译的中间结果打印成html
```c++
gradient.compile_to_lowered_stmt("gradient.html", {}, HTML);
```

## lesson 4: Debugging with tracing, print, and print_when

- to be notified of all evaluations.`trace_stores()`用来打印func的值
- `parallel`在Linux中使用的是线程池，在OS X中使用的是grand central dispatch；在Linux系统中可以使用环境变量`HL_NUM_THREADS`来设置；
- `print`是halide内置的功能，用来打印expr的值
- `print`可以附加一些打印信息
- `print_when`只在条件满足时才打印
- `cout`print expr at compile-time

## lesson 5: Vectorize, parallelize, unroll and tile your code
- `print_loop_nest`是Halide内置的打印伪代码的功能；
- `reorder`参数是innermost loop到out
- `split(x,x_outer,x_inner,2)`：将loop x分为两个loop，x_outer和x_inner,x_inner的范围是从0到split factor（2）；x_outer的范围0到extent required of x divided by the split factor; 如果x不是split factor的整数倍，则最后一个循环会往回多算；
- `fuse`是split的反过程
- `tile`将domain划分成小的rectangular tiles综合了split和reorder，在相邻的像素使用重叠的输入时，会有性能收益。
```c++
Var x_outer, x_inner, y_outer, y_inner;
gradient.split(x, x_outer, x_inner, 4);
gradient.split(y, y_outer, y_inner, 4);
gradient.reorder(x_inner, y_inner, x_outer, y_outer);
//等效于下面的
gradient.tile(x, y, x_outer, y_outer, x_inner, y_inner, 4, 4);
```
- `vectorize`一般是和split一起使用，将split factor作为vectorized的长度计算；
- `unroll`主要用在多个pixels share overlapping data；使用unroll后share的overlapping data只计算或者加载一次；
- `processing tiles in parallel`：This is where fusing shines. Fusing helps when you want to parallelize across multiple dimensions without introducing nested parallelism. Nested parallelism (parallel for loops within parallel for loops) is supported by Halide, but often gives poor performance compared to fusing the parallel variables into a single parallel for loop.

```c++
// tile(x, y, x_outer, y_outer, x_inner, y_inner, 4, 4)
for y_outer
    for x_outer
        for y_inner
            for x_inner

// fuse(x_outer, y_outer, tile_index)
for tile_index
    for y_inner
            for x_inner

// parallel(tile_index)
最外层的tile_index采用并行。
```

- `Putting it all together`：
```c++
gradient_fast
    .tile(x,y,x_outer,y_outer,x_inner,y_innner,64,64)
    .fuse(x_outer,y_outer, tile_index)
    .parallel(tile_index);
    .tile(x_inner, y_inner, x_inner_outer, y_inner_outer, x_vectors, y_pairs, 4, 2)
    .vectorize(x_vectors)
    .unroll(y_pairs);
```

## lesson 6: Realizing Funcs over arbitrary domains
- `realize(8, 8)`做了4件事情：
> 1）生成可以计算任意矩形速记的代码；
> 2）申请一块新的8x8的image
> 3) 运行1）中生成的代码，从(0,0)到(7,7)，将结果写入到2）中申请的空间；
> 4) 返回新申请的image
- 可以换一种方式，不用重新申请新的内存空间
```c++
Buffer<int> result(8, 8);
gradient.realize(result);
```
- 也可以不从(0,0)开始计算；使用shifted和set_min功能，计算某一个矩形区域；
```c++
// We start by creating an image that represents that rectangle:
Buffer<int> shifted(5, 7);  // In the constructor we tell it the size.
shifted.set_min(100, 50);   // Then we tell it the top-left corner.
printf("Evaluating gradient from (100, 50) to (104, 56)\n");
gradient.realize(shifted);
```
需要注意的是shifted里面只存了(100,50)到(104,56)的值，访问(0,0)之类的可能会报read out-of-bounds and probably crash.**奇怪的是，这个shifted没有(0,0)，那么是怎么表示的？实测是有的，只是值是随机的**
- 当前Halide只支持矩形，不支持其他形状；
## lesson 7: Multi-stage pipelines
- 处理补边问题可以使用`clamp(x, a, b) is equivalent to max(min(x, b), a)`或者`BoundaryConditions::repeat_edge(input)`
## lesson 8: Scheduling multi-stage pipelines
- `producer.compute_root()`在consumer计算之前，先将producer全部算完；
- `producer.compute_at(consumer, y)`按照consumer的y轴来每次提前将consumer 的y轴上需要的x的producer先一次性算完，然后再计算一个y中的所有x；其中producer的计算结果每次不会保存；
- `producer.store_root()`在producer的最外层将`producer.compute_at(consumer,y)`的结果存储起来；
- `producer.store_at(consumer, yo)`
## lesson 9: Multi-pass Funcs, update definitions, and reductions
- `update definition` or `reduction definition` 是递归的方式引用当前点上函数的值来更新当前点的值；使用的规则是在`reduction definition`中的变量必须与纯定义时的位置一致：
```c++
// correct
f(x, 17) = x + 8;
f(0, y) = y * 8;
f(x, x + 1) = x + 8;
f(y / 2, y) = f(0, y) * 17;
// error
f(x, 0) = f(x + 1, 0);
f(y, y + 1) = y + 8;
f(y, x) = y - x;
f(3, 4) = x + y;
```
- `RDom r(0,50)`即reduction domain，一般用在reduction definition中，使用变量r表示某个轴的update的范围；
```c++
RDom r(0, 50);
f(x, r) = f(x, r) * f(x, r);
// Equivalently using a compile-time loop in our C++:
for (int i = 0; i < 50; i++) {
    f(x, i) = f(x, i) * f(x, i);
}
```

- `Func::update(int)` 对Func的reduction definition的调度；func的pure definition和每一个update definition都需要有自己的scheduling；
- 配和`RDom r`使用的常用功能有`sum`,`product`, `minimum`,`maximum`, `argmin`, and `argmax`。

## lesson 10: AOT compilation
- 在AOT模式下，输入和输出的类型使用的是`ImageParam`，而不是JIT模式下使用的Buffer。这个是为了编译好了之后可以适用于更多的输入类型；`ImageParam`可以当Expr或者Buffer使用；
- `brighter.compile_to_static_library("lesson_10_halide", {input, offset}, "brighter")`
生成了`lesson_10_halide.a`和`lesson_10_halide.h`
- `lesson_10_halide.h`中生成的接口是`int brighter(struct halide_buffer_t *_p1_buffer, uint8_t _p0, struct halide_buffer_t *_f0_buffer);`其中`halide_buffer_t`只有在c代码中才会直接用到，在Halide中使用`Halide::Runtime::Buffer`,在JIT中使用`Halide::Buffer`,这两个是shared pointer

## lesson 11: Cross-compilation
- 使用`Target target`,
`brighter.compile_to_file("lesson_11_arm_32_android", args, "brighter", target);`
## lesson 12: Using the GPU

## lesson 13: Tuples
- `select`?
- `tuple`是`Exprs`的固定大小集合。 `tuple`中的每个`Expr`可能具有不同的类型。 
- `tuple`的realize返回的是一组std::vector<Buffer>的集合
- 所有`Tuple`元素在同一循环嵌套中的同一域上一起求值，但存储在不同的分配中。
- 经常用在reductions中 


## lesson 14: The Halide type system
```c++
Type valid_halide_types[] = {
    UInt(8), UInt(16), UInt(32), UInt(64),
    Int(8), Int(16), Int(32), Int(64),
    Float(32), Float(64), Handle()};
```
## lesson 15: Generators
- Generators用在AOT方式中，继承自`Halide::Generator`；在新增的Generators类中重载void generate()函数来实现computer和scheduling；
- 需要注册`HALIDE_REGISTER_GENERATOR(MyFirstGenerator, my_first_generator)`;
- 编译需要依赖`tools/GenGen.cpp`,生成可执行文件：lesson_15_generate；
- 使用lesson_15_generate可以生成带有halide runtime的文件；也可以生成没有halide runtime的target文件，然后单独生成standalone halide runtime，再与没有halide runtime的target 文件链接在一起使用；

## lesson 17: Reductions over non-rectangular domains
- `RDom::where`实现非矩形区域的reduction domain的update definition

## lesson 18: Factoring an associative reduction using rfactor
- 

## lesson 19: Wrapper Funcs
- 使用`Func::in`和`ImageParam::in`对func在不同的地方进行不同的调度；
- 可用于通过一些较小的中间缓冲区（可能在堆栈上或在共享的GPU内存中）从Func分阶段加载。
- `Func::in`也可用于将Func的多个阶段组合到同一循环嵌套中。 

## lesson 21: Auto-Scheduler
- `set_estimates()`用来设置参数范围，auto-scheduler在这个范围内找到一个好的schedule，这个参数范围可以是任意值，但是与实际使用的值接近对最终的schedule的效果越好；
- 每一个Generator都有一个隐含的叫做`auto_schedule`的GeneratorParam，将其设置为true，halide会在所有的output pipeline上自动调用auto-schedule()；
- 每一个Generator都有一个隐含的叫做`machine_params`的GeneratorParam，用来设置auto-scheduler对应的硬件的参数；没有特别指定的话，默认是通用cpu；比如：并行度，cache大小等；
- 当前auto-schedule不支持与已有的schedule混合使用；
- 把`HL_DEBUG_CODEGEN`设置到3就可以把生成的schedule打印到stdout；更常用的方式是使用-e选项；
- 当前auto-schedule只支持cpu做tiling、简单vectorization和parallelization；不支持line buffer、storage reordering和factoring reduction；










