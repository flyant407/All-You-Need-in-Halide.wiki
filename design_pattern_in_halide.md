## Design Pattern in Halide
### Visitor
#### 解决的问题
在Halide中需要遍历语法树，对语法树做出修改。而且在stmtnode或者exprnode这些IRNode中没有办法提前知道需要什么样的修改，在这些类中就没有办法提前写好相应的方法；在编译器中使用的是pass来做语法树的遍历和修改，这里使用了访问者设计模式，访问者模式是一种行为设计模式，可以将算法与其作用的对象隔离开；使用访问者设计模式可以在pass中创建自己的vistor方法，多个pass之间的vistor互不影响，也不会影响作用的stmt对象；
#### 实现分析
访问者模式将新的行为放在一个访问者独立类中，被操纵的对象作为参数传递给访问者中的方法，让该方法能访问对象所包含的信息；
`IRVisitor`作为遍历IR的基类，默认只实现了遍历的功能，后续不同的Visitor方法可以做各自的重载实现
`IRVisitor.h`和`IRVisitor.cpp`中有如下实现
```c++
class IRVisitor {
protected:
    // ExprNode<> and StmtNode<> are allowed to call visit (to implement accept())
    template<typename T>
    friend struct ExprNode;
    template<typename T>
    friend struct StmtNode;
    virtual void visit(const Add *)
    {
        op->a.accept(this);
        op->b.accept(this);
    }
};
```

### curiously recurring template pattern（CRTP）
#### 奇异递归模板模式介绍
奇异递归模板模式是c++模板编程时的一种用法，把派生类作为基类的模板参数。
主要作用
1、添加功能，通过继承基类来扩展派生类的接口，减少重复代码；
2、实现静态多态：静态多态是编译时绑定，相比动态多态需要重写虚函数，查找虚函数表，静态多态运行更高效；
CRTP的代码样式如下：
```c++
template <typename T>
class Base
{
    ...
};

// 使用派生类作为基类的模板参数
class Derived : public Base<Derived>
{
    ...
}
```
先来看一个demo
```c++
#include <iostream>
#include <iomanip>
#include <vector>
#include <string>
#include <map>
#include <set>
#include <queue>
#include <stack>
using namespace std;

template<typename T>
class Base
{
public:
    Base()
    {
        std::cout << "Base::Base<" << typeid(T).name() << "> ctor\n";
    }
    ~Base()
    {
        std::cout << "~Base::Base<" << typeid(T).name() << "> dtor\n";
    }
    void Interface()
    {
        std::cout << "Base::Interface()\n";
        static_cast<T*>(this)->Implement1();
    }
};


class D : public Base<D>
{
public:
    D()
    {
        std::cout << "D::D<" << typeid(this).name() << "> ctor\n";
    }
    ~D()
    {
        std::cout << "~D::D<" << typeid(this).name() << "> dtor\n";
    }

    void Implement()
    {
        std::cout << "D::Implement()\n";
    }
};
int main()
{
    D b;
    b.Interface();
    return 0;
}
```
该demo输出如下：
```
Base::Base<1D> ctor
D::D<P1D> ctor
Base::Interface()
D::Implement()
~D::D<P1D> dtor
~Base::Base<1D> dtor
```
可以看到在没有使用虚函数实现动态多态的情况下，派生类的对象调用继承自基类的接口`Interface`间接的调用了派生类中新增实现的`Implement`方法，这种方式又称为静态多态；与重载不同，`Implement`方法在基类中没有定义；
在基类代码中使用未知的派生类中的方法，这里实际类似使用的是c++ static_cast<T*>(this)将基类做了向上的强制转换，在编译时编译器是不会检查对错的；
#### 在Halide中的使用
目前看到的好像是这样的，在`ExprNode`和`StmtNode`的基类中，将派生类T中的`_node_type`用来初始化相应的Base基类；如果不使用CRPT则在派生类中需要显示的调用基类的构造函数，初始化最冤死基类`IRNode`的`_node_type`，由于Halide又各种派生Node非常多，这样会产生很多重复代码；
```c++
template<typename T>
struct ExprNode : public BaseExprNode {
    void accept(IRVisitor *v) const override;
    Expr mutate_expr(IRMutator *v) const override;
    ExprNode()
        : BaseExprNode(T::_node_type) {
    }
    ~ExprNode() override = default;
};

template<typename T>
struct StmtNode : public BaseStmtNode {
    void accept(IRVisitor *v) const override;
    Stmt mutate_stmt(IRMutator *v) const override;
    StmtNode()
        : BaseStmtNode(T::_node_type) {
    }
    ~StmtNode() override = default;
};

/** Integer constants */
struct IntImm : public ExprNode<IntImm> {
    int64_t value;

    static const IntImm *make(Type t, int64_t value);

    static const IRNodeType _node_type = IRNodeType::IntImm;
};
```

