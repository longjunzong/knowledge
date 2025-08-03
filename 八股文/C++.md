##  用auto定义一个变量接收一个lambda表达式，对这个变量求sizeof是什么结果？
    当定义 lambda 时，编译器会为其生成一个匿名的闭包类型（closure type）。这个闭包类型可能包含：
    **无捕获 lambda**：如果 lambda **没有捕获变量**，它会被编译成一个 **空的闭包对象**，其 `sizeof` 通常是 `1`，因为空对象在 C++ 中最小也要占 1 字节。
    **有捕获 lambda**：如果 lambda **捕获了变量**，那么闭包对象会包含这些捕获的变量，其大小等于所有捕获变量的大小之和（再加上可能的对齐）。
无捕获 lambda	1
值捕获 lambda	12 或 16（取决于对齐）
引用捕获 lambda		1

## 有没有可能存在多个虚表指针的情况？
 多重继承导致多个虚表指针
当一个类从多个带有虚函数的基类继承时，编译器通常会为每个基类创建一个独立的 vptr，从而可能导致一个对象拥有多个虚表指针。

在**虚继承（virtual inheritance）**的情况下，编译器可能会为虚基类设置单独的 vptr，导致多个虚表指针的情况。

在模板继承的情况下，不同的基类实例化可能导致对象拥有多个 vptr。

## 用new的方式怎么把对象创建在栈上
使用 placement new 在栈上分配对象
```c++
alignas(MyClass) 
char buffer[sizeof(MyClass)]; 

// 使用 placement new 在 buffer 上构造对象 
MyClass* obj = new (buffer) MyClass(42);
```


## new了一个int类型的数组，new的前后发现进程中的内存占用是没有变化的，可能是什么原因导致的？

操作系统管理堆内存时，并不会立即向进程分配新的物理内存，而是使用“堆管理策略”来延迟分配。当你 new 一个数组时，可能只是在进程已有的“空闲堆空间”中分配了一块地址，但并没有导致操作系统真正增加进程的内存占用。

**现代操作系统（如 Linux、Windows）通常采用“懒分配”策略**：
- `new` 只是向操作系统申请了一块虚拟地址空间，但**真正的物理内存并不会立即分配**，而是等到程序**第一次访问这块内存时**才会触发分配（即**页面错误 page fault**）。
- 如果你 `new` 了一个数组，但**没有对其进行访问**，那么操作系统可能**并不会真正分配物理内存**。

在许多系统上，new 的底层实现依赖 malloc，而 malloc 本身也有内存池（memory pool）管理机制：如果之前的 new 释放了一块内存，新的 new 可能会复用这块空间，因此进程的整体占用不会增加

## 虚析构函数的作用
**确保在删除派生类对象时，基类的指针能正确调用派生类的析构函数**，避免**内存泄漏或未释放资源**

如果基类的析构函数**不是虚函数**，当通过**基类指针**删除派生类对象时，**只会调用基类的析构函数**，而不会调用派生类的析构函数，导致**资源泄漏**或**未正确释放内存**。

## 虚继承的意义
**虚继承（Virtual Inheritance）** 主要用于**解决 C++ 多重继承时的“菱形继承”问题**，避免基类的**冗余数据**导致的 **二义性** 和 **额外的内存开销**。

## 线程与进程的区别
![[Pasted image 20250301232900.png]]

## GC算法
### 标记清除法
最基础的收集算法是 “标记-清除”（Mark-Sweep）算法，顾名思义，算法分为 “标记” 和 “清除” 两个阶段：首先（通过可达性分析）标记出所需要回收的对象，在标记完成后统一回收所有被标记的对象。之所以说它是最基础的收集算法，是因为后续的收集算法都是基于这种思想并对其不足之处进行改进而得到的
它的主要不足之处有两个：一个是效率问题，标记和清除两个过程的效率都不高；另一个是空间问题，标记清除后悔产生大量的不连续的内存碎片，空间碎片太多可能会导致以后在程序运行过程中需要分配较大对象时，无法找到足够的连续内存而不得不提前触发另一次垃圾收集动作。
![[Pasted image 20250302161639.png]]
### 复制算法
为了解决效率问题，“复制” 算法出现了。它将可用内存按容量划分为大小相等的两块，每次只使用其中一块。当这一块的内存用完了，就将还存活着的对象按顺序连续地复制到另外一块上面，然后再把已使用过的内存空间一次清理掉。这样使得每次都是对整个半区进行回收，内存分配时也就不用考虑内存碎片等复杂情况，只要移动堆顶指针，按顺序分配内存即可。只是这种算法的代价是将内存缩小为原来的一半。

改进：将内存分为一块较大的 Eden 空间和较小的 Survivor 空间（Survivor 空间再被分为很多块），每次使用 Eden 和其中一块 Survivor。当回收时，将 Eden 和 Survivor 中还存活着的对象一次性复制到另外一块 Survivor 空间上，最后清理掉 Eden 和刚才用过的 Survivor 空间。HotSpot 虚拟机默认 Eden 和 Survivor 的大小比例是 8：1，也就是每次新生代中可用内存空间为整个新生代容量的 90%，只有 10% 的内存会被 “浪费”
![[Pasted image 20250302161645.png]]
### 标记-整理算法
复制收集算法在对象存活率较高时就要进行较多的复制操作，效率将会变低。更关键的是，如果不想浪费 50% 的空间，就需要有额外的空间进行分配担保，以应对被使用的内存中所有对象都 100% 存活的极端情况，所以在老年代不能使用该算法
“标记-整理” 算法的标记过程仍然与 “标记-清除” 算法一样，但后续步骤不是直接对可回收对象进行清理，而是让所有存活的对象都向一端移动，然后直接清理掉端边界以外的内存。“标记-整理” 算法的示意图如下：
![[Pasted image 20250302161655.png]]

## c++ stl
算法：STL 提供了大量的算法，用于对容器中的元素进行各种操作，这些算法在使用时不需要关心容器的具体类型，只需要指定要操作的范围即可。

迭代器（iterators）：迭代器用于遍历容器中的元素，允许以统一的方式访问容器中的元素，而不用关心容器的内部实现细节

容器是 STL 中最基本的组件之一，提供了各种数据结构，从实现的角度来看，容器是一种 class template。

仿函数：也称为函数对象（Function object），行为类似函数，可作为算法的某种策略。从实现角度来看，仿函数是一种重载了 `operator()` 的 class 或者 class template。

配接器：一种用来修饰容器或者仿函数或迭代器接口的东西。例如 STL 提供的 queue 和 stack，就是一种空间配接器，因为它们的底部完全借助于 deque。

空间配置器：负责空间的配置与管理。从实现的角度来看，配置器是一个实现了动态分配空间、空间管理、空间释放的 class template。
## 内存溢出和内存泄漏
内存泄漏是指内存分配后没有得到释放，然后由于自己把访问那块内存的指针弄丢了，导致申请到的那块内存你自己也不能再访问。

内存溢出是指操作系统能给你分配的内存无法满足请求的内存。

内存泄漏会导致内存溢出

## 如何判断一个对象是子类还是父类

- `typeid(obj).name()` 获取对象的实际类型。
- **适用于多态类（即至少有一个虚函数的类）。**
- 若父类无虚函数，则只会返回父类的类型

`dynamic_cast<Derived*>`	
判断指针指向的实际类型。用它转为父类，若转失败（返回nullptr）则表示是父类，否则是子类
**只能用于指针或引用**

## 动态库和静态库
 windows 系统静态库为 **.lib**， 动态库为 **.dll**。静态库和动态库就是在链接阶段行为不同，静态库会在链接阶段将汇编生成的目标文件 .o 与引用的库一起链接打包到可执行文件中

静态库特点有：
● 静态库对函数的链接在编译时期完成；
● 程序在运行时与函数库再无关系，因为静态库里的东西都被复制进可执行文件中；
● 浪费资源空间，因为所有相关的目标文件都会被链接到一个可执行文件中。
● 静态库中不能再包含其他的动态库或者静态库，而动态库还可以再包含其他的动态库或静态库

动态链接库
使用动态库的原因，正是因为静态库很耗费内存空间，并且静态库更新简直是灾难，如果库源码发生变动，那么静态库将不得不重新生成。

## lambda表达式
Lambda表达式是一种可以在特殊的地方（例如在函数被调用的位置、作为参数传递给函数的位置）定义匿名函数对象（闭包）的简便方法。它由4部分组成（捕获列表，参数列表，返回值和函数体）。捕获列表使得Lambda表达式可以访问的外部变量，以及规定是按值还是按引用的方式访问。是参数列表，用于表示 Lambda表达式的参数，还可以在 c++14 中使用 `auto` 关键字来实现泛型参数。返回值类型用于指定 Lambda表达式的返回值类型，可以省略，表示由编译器根据函数体推导，也可以使用 `->` 符号显式指定，还可以在 c++14 中使用 `auto` 关键字来实现泛型返回值。

Lambda表达式本质上也是一种函数对象，也就是重载了 `operator()` 的类的对象。每一个 Lambda表达式都对应一个唯一的匿名类，这个类的名称由编译器自动生成，因此我们无法直接获取或使用。Lambda表达式的捕获列表实际上是匿名类的数据成员，Lambda表达式的参数列表和返回值类型实际上是匿名类的 `operator()` 的参数列表和返回值类型，Lambda表达式的函数体实际上是匿名类的 `operator()` 的函数体。

若使用`auto x=[](){return true;}`作为sort函数比较器时，直接使用值传递的方式：`sort(a.begin(),a.end(),x)`

## 友元
**友元的目的** 就是允许在一个函数或者类的作用范围内通过另一个类的对象（或指针）访问那个类中的私有成员。

对于全局函数，允许在那个函数中通过另一个类的对象去访问另一个类的私有成员
对于类，允许在那个类中的声明一个另一个类的对象，通过那个对象去访问另一个类的私有成员
对于类成员函数，和全局函数同理，只是声明友元时语法不同

**友元的三种实现**
- 全局函数做友元
- 类做友元
- 成员函数做友元

在定义私有变量的类里声明友元函数，如下图的函数均为全局函数
![[Pasted image 20250303143017.png]]
```c++
void laoWang1(Building *building)
{
	cout << "隔壁老王 全局函数 正在访问：（地址传递） " << building->m_SittingRoom << endl;

	cout << "隔壁老王 全局函数 正在访问：（地址传递） " << building->m_BedRoom << endl;
}
```

声明友元类
![[Pasted image 20250303143200.png]]

声明友元成员函数
![[Pasted image 20250303143309.png]]

## extern "C"
extern "C"的主要作用就是为了能够正确实现C++代码调用其他C语言代码。加上extern "C"后，会指示编译器这部分代码按C语言（而不是C++）的方式进行编译。由于C++<font color="red">支持函数重载</font>，因此编译器编译函数的过程中会将函数的参数类型也加到编译后的函数名中，而不仅仅是函数名；
<font color="red">而C语言并不支持函数重载，因此编译C语言代码的函数时不会带上函数的参数类型，一般只包括函数名。</font> 

例如c++函数`void add(int a, int b)`,这会生成一个`_add_int_int`的函数符号，而c函数`void add(int a, int b)`会生成一个`_add`的函数符号。当在c++文件中访问，.c文件中的函数时，链接器就会因为找不到`_add_int_int`符号而报错。

**extern "C"包含双重含义**，从字面上可以知道，首先，被它修饰的目标是"extern"的；其次，被它修饰的目标代码是"C"的。

为了让c++能使用C函数（例如c编写的库），由于c和c++在头文件这一块几乎相同，因此通常在头文件中使用extern "C"
```c
// example.h文件的内容，该头文件是一个.c文件的头文件 

//意思是如果使用该头文件example.h的文件定义了__cplusplus，
//则下面代码到#endif都是有效的

#ifdef __cplusplus  在一个.cpp文件中，编译器会自动定义一个__cplusplus宏
extern "C" {  //因此如果这个头文件被一个.cpp文件所include，那么链接器在寻找大括号里的函数符号
              //时，就会按照c风格去寻找函数定义，找到后把那些函数链接进来(按需链接，没用到的就
              //不管)			
#endif  //__cplusplus

int add (int x,int y);//加法
int sub(int x,int y);//减法
int mult(int x,int y);//乘法
int div(int x,int y); //除法

//意思是如果使用该头文件math.h的文件定义了__cplusplus，
//则下面代码到#endif都是有效的,在这里是 } 有效
#ifdef __cplusplus
}
#endif  //__cplusplus
```

## 指针和迭代器

指针：
指针是C++中的一种原始数据类型，直接存储内存地址。
它可以指向任何类型的数据（如基本类型、对象、函数等）。
指针的算术运算（如 ++、--、+、-）是基于所指向对象的大小进行的。
指针是低级的工具，直接操作内存，容易出错（如空指针解引用、越界访问等）。

迭代器：
迭代器是C++标准库（STL）中的一种抽象概念，用于遍历容器（如 vector、list、map 等）中的元素。它是对指针的封装，提供了统一的接口来访问容器中的元素。
迭代器的行为取决于容器的类型（如随机访问迭代器、双向迭代器等）。
迭代器是高级抽象，隐藏了底层细节，提供了更安全的访问方式。

## std::move和std::forward
std::move的作用就是进行无条件转化，任何的左值/右值通过std::move都转化为右值引用
```c++
template <typename T> typename remove_reference<T>::type&& move(T&& t) 
{ 
	return static_cast<typename remove_reference<T>::type&&>(t); 
}
```


std::forward的作用是完美转发，如果传递的是左值转发的就是左值引用，传递的是右值转发的就是右值引用。（设forward所在的模板函数的模板参数为T，那么调用这个就是forward\<T\>(变量)）
关于调用下面的哪个函数，主要取决于模板参数，因为是模板特化
```c++
template<typename _Tp>
constexpr _Tp&& forward(typename std::remove_reference<_Tp>::type& __t) noexcept
{ return static_cast<_Tp&&>(__t); }

template<typename _Tp>
constexpr _Tp&& forward(typename std::remove_reference<_Tp>::type&& __t) noexcept
{
  static_assert(!std::is_lvalue_reference<_Tp>::value, "template argument"
        " substituting _Tp is an lvalue reference type");
  return static_cast<_Tp&&>(__t);
}
```

remove_reference 的定义
```c++
// remove_reference
  template<typename _Tp>
    struct remove_reference
    { typedef _Tp   type; };

  template<typename _Tp>
    struct remove_reference<_Tp&>
    { typedef _Tp   type; };

  template<typename _Tp>
    struct remove_reference<_Tp&&>
    { typedef _Tp   type; };

```

关于模板参数带引用时的匹配规则
在模板函数匹配时，既要考虑参数类型匹配，也要考虑参数值类型的匹配（左值或右值）
编译器在模板函数匹配时，优先考虑值类别（左值/右值），然后根据值类别和参数本身的类型推导出模板参数 T，最后生成具体的函数实例。

## 协程(c++ 20)
协程是一个函数，只是这个函数比较特别，它的返回值必须是一个特定的类的对象（这个类可以是自定义的，但必须实现某些功能）。只要该函数返回值为那个特定类的对象，则该函数里就可以使用协程的一些专用操作符(co_await, co_yeild, co_return等)。
### 协程特定类的实现
```c++
template <typename T>
struct coro_ret
{
	struct promise_type;  //一个内部结构体的前置声明，可有可无
	using handle_type = std::coroutine_handle<promise_type>; //typedef，简化代码
	
	//! 协程句柄，必须要有
	handle_type coro_handle_;
	  
	//构造函数必须要有
	coro_ret(handle_type h)
		: coro_handle_(h)
	{
	}

	//拷贝构造和移动构造
	coro_ret(const coro_ret&) = delete;
	coro_ret(coro_ret&& s)
		: coro_handle_(s.coro_)
	{
		s.coro_handle_ = nullptr;
	}
	~coro_ret() //析构时需要销毁句柄，使用句柄自带的函数销毁
	{
		//!自行销毁
		if (coro_handle_)
			coro_handle_.destroy(); 
	}
	coro_ret& operator=(const coro_ret&) = delete;
	coro_ret& operator=(coro_ret&& s)
	{
		coro_handle_ = s.coro_handle_;
		s.coro_handle_ = nullptr;
		return *this;
	}

	//!恢复协程，返回是否结束（主要功能是coro_handle_.resume();让协程函数继续运行）
	bool move_next()
	{
		coro_handle_.resume();
		return coro_handle_.done();
	}
	
	//!通过promise获取数据，返回值，可有可无
	T get()
	{
		return coro_handle_.promise().return_data_;
	}
	//!promise_type就是承诺对象，承诺对象用于协程内外交流，必须要有
	struct promise_type
	{
		promise_type() = default;
		~promise_type() = default;

		//!生成协程返回值，刚开始调用协程函数时，系统自动调用该函数，作为协程函数返回值
		auto get_return_object()
		{
			return coro_ret<T>{handle_type::from_promise(*this)};
		}

		//! 注意这个函数,返回的就是awaiter
		//! 如果返回std::suspend_never{}，就不挂起，
		//! 返回std::suspend_always{} 挂起
		//! 当然你也可以返回其他awaiter
		//自动调用在协程刚开始时
		auto initial_suspend()
		{
			//return std::suspend_never{};
			return std::suspend_always{};
		}
		//!co_return 后这个函数会被调用
		void return_value(T v)
		{
			return_data_ = v;
			return;
		}
		//!
		auto yield_value(T v)
		{
			std::cout << "yield_value invoked." << std::endl;
			return_data_ = v;
			return std::suspend_always{};
		}
		//! 在协程最后退出后调用的接口。
		//! 若 final_suspend 返回 std::suspend_always 则需要用户自行调用
		//! handle.destroy() 进行销毁，但注意final_suspend被调用时协程已经结束
		//! 返回std::suspend_always并不会挂起协程（实测 VSC++ 2022）
		auto final_suspend() noexcept
		{
			std::cout << "final_suspend invoked." << std::endl;
			return std::suspend_always{};
		}
		//
		void unhandled_exception()
		{
			std::exit(1);
		}
		//返回值
		T return_data_;
	};
};
```


C++20协程在启动前，开始会new 一个协程状态（`coroutine state`）。然后构造协程的承诺对象（`promise`)。承诺对象（`promise`)通过`get_return_object()`构造协程的返回值`result`。这个返回值在协程第一次挂起时，赋值给调用者。然后通过`co_await promise.initial_suspend()`，决定协程初试完成后的行为。如果返回`std::suspend_always`，初始化就挂起，如果返回`std::suspend_never` ，初始化后就继续运行。(注意initial_suspend也可以返回其他协程体)

### 协程的co_await

`cw_ret = co_await awaiter` 或者`cw_ret = co_await fun()`，先计算表达式fun，fun返回结果，就是一个等待体`awaiter`。系统先调用`awaiter.await_ready()`接口，看等待体是否准备好了，没准备好（`return false`）然后自动调用`awaiter.await_suspend()`。`await_suspend`根据参数可以记录这个协程的的句柄。`await_suspend`的返回值为`return true` ，或者 `return void` 就会挂起协程。后面在外部如果恢复了协程的运行或者`awaiter.await_ready()`返回了true，`awaiter.await_resume()`接口被调用。其返回结果，作为`co_await`的返回值。

`co_yield cy_ret;`，相当于调用`co_wait promise.yield_value(cy_ret)`，你可以在`yield_value`中记录参数`cy_ret`后面使用（例如在promise_type中用个成员变量存起来），`yield_value`的返回值如果是`std::suspend_always`，协程挂起，如果返回`std::suspend_never` ，协程就继续运行。

`co_return cr_ret;`，调用`promise.retun_value(cr_ret)`，如果不传cr_ret相当于调用`promise.retun_void()`，可以在`retun_value`中记录参数`cr_ret`后面使用。然后系统自动调用`co_await promise.final_suspend(void)`，如果返回值是`std::suspend_always`，你需要自己手动清理`coroutine handle`，调用`handle.destroy()`。

### 协程状态（coroutine state）或协程帧

协程状态（`coroutine state`）也被称为协程帧。是协程启动开始时，new空间存放协程状态，协程状态记录协程函数的参数，协程的运行状态，变量。挂起时的断点。

注意，协程状态 (`coroutine state`)并不是就是协程函数的返回值RET。虽然我们设计的RET一般里面也有`promise`和`coroutine handle`，大家一般也是通过RET去操作协程的恢复，获取返回值。但`coroutine state`理论上还应该包含协程运行参数，断点等信息。而**协程状态** (`coroutine state`)应该是协程句柄（`coroutine handle`）对应的一个数据，而由系统管理的。

### 承诺对象（promise）

承诺对象的表现形式必须是`result::promise_type`，`result`为协程函数的返回值。

承诺对象是一个实现若干接口，用于辅助协程，构造协程函数返回值；提交传递`co_yield`，`co_return`的返回值。明确协程启动阶段是否立即挂起；以及协程内部发生异常时的处理方式。其接口包括：

- `auto get_return_object()` ：用于生成协程函数的返回对象。
- `auto initial_suspend()`：用于明确初始化后，协程函数的执行行为，返回值为等待体（`awaiter`），用`co_wait`调用其返回值。返回值为`std::suspend_always` 表示协程启动后立即挂起（不执行第一行协程函数的代码），返回`std::suspend_never` 表示协程启动后不立即挂起。（当然既然是返回等待体，你可以自己在这儿选择进行什么等待操作）
- `void return_value(T v)`：调用`co_return v`后会调用这个函数，可以保存`co_return`的结果
- `auto yield_value(T v)`：调用`co_yield`后会调用这个函数，可以保存`co_yield`的结果，其返回其返回值为`std::suspend_always`表示协程会挂起，如果返回`std::suspend_never`表示不挂起。
- `auto final_suspend() noexcept`：在协程退出是调用的接口，返回`std::suspend_never` ，自动销毁 coroutine state 对象。若 `final_suspend` 返回 `std::suspend_always` 则需要用户自行调用 `handle.destroy()` 进行销毁。但值得注意的是返回std::suspend_always并不会挂起协程。

前面我们提到在协程创建的时候，会new协程状态（`coroutine state`）。你可以通过可以在 `promise_type` 中重载 `operator new` 和 `operator delete`，使用自己的内存分配接口。

### 协程句柄（coroutine handle）

协程句柄（`coroutine handle`）是一个协程的标示，用于操作协程恢复，销毁的句柄。

协程句柄的表现形式是`std::coroutine_handle<promise_type>`，其模板参数为承诺对象（`promise`）类型。句柄有几个重要函数：

- `resume()`函数可以恢复协程。
- `done()`函数可以判断协程是否已经完成。返回false标示协程还没有完成，还在挂起。

协程句柄和承诺对象之间是可以相互转化的。

- `std::coroutine_handle<promise_type>::from_promise` ：这是一个静态函数，可以从承诺对象（promise）得到相应句柄。
- `std::coroutine_handle<promise_type>::promise()` 函数可以从协程句柄`coroutine handle`得到对应的承诺对象（`promise`）

### 等待体（awaiter）

co_wait 关键字会调用一个等待体对象(`awaiter`)，等待体就是一堆结构体。这个对象内部也有3个接口。根据接口co_wait 决定进行什么操作。
```c++
// 一个等待体结构体。里面有一堆成员函数，协程的工作流程取决于这些成员函数的返回值
_EXPORT_STD struct suspend_always {
    _NODISCARD constexpr bool await_ready() const noexcept {
        return false;
    }

    constexpr void await_suspend(coroutine_handle<>) const noexcept {}
    constexpr void await_resume() const noexcept {}
};
```

- `bool await_ready()`：等待体是否准备好了，返回 false ，表示协程没有准备好，立即调用await_suspend。返回true，表示已经准备好了。
- `auto await_suspend(std::coroutine_handle<> handle)`如果要挂起，调用的接口。其中handle参数就是调用等待体的协程，其返回值有3种可能

- void 同返回true
- bool 返回true 立即挂起，返回false 不挂起。
- 返回某个协程句柄（`coroutine handle`），立即恢复对应句柄的运行。

- `auto await_resume()` ：协程挂起后恢复时，调用的接口。返回值作为co_wait 操作的返回值。

**等待体**（awaiter）值得用更加详细的笔墨书写一章，我们就放一下，先了解其有2个特化类型。

- `std::suspend_never`类，不挂起的的特化等待体类型。
- `std::suspend_always`类，挂起的特化等待体类型。

前面不少接口已经用了这2个特化的类，同时也可以明白其实协程内部不少地方其实也在使用`co_wait` 关键字。

### 协程和线程的区别
有栈协程在切换时确实比系统线程要轻量，但是和无栈协程相比仍然是偏重的

协程被分为有栈协程和无栈协程
有栈（stackful）协程通常的实现手段是在堆上提前分配一块较大的内存空间（比如 64K），也就是协程所谓的“栈”，参数、return address 等都可以存放在这个“栈”空间上。如果需要协程切换，那么通过 swapcontext 一类的形式来让系统认为这个堆上空间就是普通的栈，这就实现了上下文的切换。有栈协程的“栈”空间普遍是比较小的，在使用中有栈溢出的风险；而如果让“栈”空间变得很大，对内存空间又是很大的浪费。无栈协程则没有这些限制，既没有溢出的风险，也无需担心内存利用率的问题。

![[Pasted image 20250424172959.png]]
![[Pasted image 20250424173136.png]]

## MUDUO
Muduo库有三个核心组件支撑一个reactor实现 [持续] 地 [监听] 一组fd，并根据每个fd上发生的事件 [调用] 相应的处理函数。这三个组件分别是`Channel`类、`Poller/EpollPoller`类以及`EventLoop`类。

### Channel
Channel类其实相当于单个文件描述符的管理者。
 Channel类则封装了一个 [fd] 和这个 [fd感兴趣事件] （可读、可写、关闭、错误）以及**保存**了该fd的每种事件对应的处理函数。同时保存了事件监听器监听到 [该fd实际发生的事件]。存储这个fd属于哪个EventLoop对象。同时Channel类还提供了**设置**该fd的感兴趣事件，以及将该fd及其感兴趣事件**注册**到事件监听器或从事件监听器上移除。

### Poller/EpollPoller
**负责监听文件描述符事件是否触发**并且**返回发生事件的文件描述符以及对应发生的具体事件**。在multi-reactor模型中，有多少reactor就有多少Poller。
重要成员变量
epollfd_: 就是用epoll_create方法返回的epoll句柄，这个是常识。
channels_：std::unordered_map<int, Channel*>类型，负责记录 fd —> Channel的映射，存储所有-注册在这个Poller上的Channel。
ownerLoop_：所属的EventLoop对象
重要成员函数
`TimeStamp poll(int timeoutMs, ChannelList *activeChannels)`
该方法底层其实是通过epoll_wait获取这个事件监听器上发生事件的fd及其对应发生的事件，把监听结果存储在形参的activeChannels中。

### Eventloop
EventLoop就是负责实现“**循环**”，即epoll中循环调用wait，它里面封装了poller和channel(因为在poller的poll方法中要传一个引用channelList进去，这个channelList就是Eventloop的成员变量)
每一个EventLoop都绑定了一个不同的线程（One Loop Per Thread）
```c++
void EventLoop::loop()
{ //EventLoop 所属线程执行
    省略代码 省略代码 省略代码  
    while(!quit_)
    {
        activeChannels_.clear();
        pollReturnTime_ = poller_->poll(kPollTimeMs, &activeChannels_);//此时activeChannels已经填好了事件发生的channel
        for(Channel *channel : activeChannels_)
            channel->HandlerEvent(pollReturnTime_);
        省略代码 省略代码 省略代码
    }
    LOG_INFO("EventLoop %p stop looping. \n", t_loopInThisThread);
}
```


### Acceptor
接受新用户连接并分发连接给SubReactor（SubEventLoop）。他是专门为服务端的监听socket设计的类。Accetpor封装了服务器监听套接字fd以及相关处理方法。
重要参数
acceptSocket_：这个是服务器监听套接字的文件描述符
acceptChannel_：这是个Channel类，把acceptSocket_及其感兴趣事件和事件对应的处理函数都封装进去。
EventLoop \*loop：监听套接字的fd由哪个EventLoop负责循环监听以及处理相应事件，其实这个EventLoop就是main EventLoop。
std::functional newConnectionCallback_: TcpServer构造函数中将- TcpServer::newConnection( )函数注册给了这个成员变量。这个TcpServer::newConnection函数的功能是公平的选择一个subEventLoop，并把已经接受的连接分发给这个subEventLoop。把这个函数被该类的成员函数`handleRead()`调用，而`handleRead()`又被绑定到acceptChannel_的读事件回调中。

### Buffer
Buffer类其实是封装了一个用户缓冲区，以及向这个缓冲区写数据读数据等一系列控制方法。
这个Buffer类是vector（方便动态扩容）用两个游标（readerIndex_和writerIndex_）标记可读缓冲区的起始位置和空闲空间的起始位置。
![[Pasted image 20250427234619.png]]

### TCPConnection
这个类主要封装了一个已建立的TCP连接，以及控制该TCP连接的方法（连接建立和关闭和销毁），以及该连接发生的各种事件（读/写/错误/连接）对应的处理函数。

他和Acceptor有一些相似性和不同：Acceptor用于main EventLoop中，对服务器的监听套接字fd及其相关方法进行封装（监听、接受连接、分发连接给SubEventLoop等），TcpConnection用于SubEventLoop中，对客户端的连接套接字fd及其相关方法进行封装。它也像acceptor一样有handleRead方法（handle开头的通常用于绑定到channel中的回调函数里），他还有handlewrite方法等，这些handle方法先处理读写消息逻辑，之后各自调用下面四个对应的回调。这些handle中

回调变成了这四个`connetionCallback_`、`messageCallback_`、`writeCompleteCallback_`、`closeCallback_`，这四个绑定用户自定义的函数

它比acceptor多两个成员

inputBuffer_：这是一个Buffer类，是该TCP连接对应的用户接收缓冲区。

outputBuffer_：也是一个Buffer类，不过是用于暂存那些暂时发送不出去的待发送数据。因为Tcp发送缓冲区是有大小限制的，假如达到了高水位线，就没办法把发送的数据通过send()直接拷贝到Tcp发送缓冲区，而是暂存在这个outputBuffer_中，等TCP发送缓冲区有空间了，触发可写事件了，再把outputBuffer_中的数据拷贝到Tcp发送缓冲区中。

![[Pasted image 20250609170050.png]]
![[Pasted image 20250609170419.png]]
### TCPServer
负责Server相关的所有事情，它里面保存了Acceptor

### 运转流程
1. 用户创建一个TCPServer对象，并传入一个EventLoop作为main reactor的loop，以及传入一个ip和端口号来说明想要监听哪一个端口。在TCPServer的构造函数中，会构造一个线程池，Acceptor，并为Acceptor绑定一个回调函数TcpServer::newConnection。该回调函数在监听socket收到读事件时被调用

2. 构造Acceptor。构造时只会创建一个socket，并设置属性。例如是否是非阻塞，是IPv4还是IPv6，端口是否可重用等，然后绑定地址和端口。绑定完后，用那个socket生成一个channel，然后设置读事件发生后的回调函数handRead，该回调函数中会调用上一步TCPServer传进来的newConnection函数

3. 构造线程池。线程池的构造只是一些初始化值的操作，并且把main reactor所属的event loop赋值给它的成员变量。真正复杂的逻辑在它的start()成员函数里

4. 用户调用TCPServer的start()函数。此时首先调用线程池的start()函数，然后调用acceptor的listen()函数。acceptor的listen()函数就是调用系统函数listen，同时往poller中注册这个socket，让它对读事件感兴趣。此时监听socket被注册到epoll中，若有连接请求到来，epoll会触发回调函数。

5. 启动线程池。在线程池中初始化很多个EventLoopThread对象，这个对象保存了一个loop指针和它对应的线程（自定义）。初始化EventLoopThread对象时，传入需要执行的线程初始化回调函数和线程名并构造一个自定义的线程类对象，然后调用EventLoopThread的startloop函数，该函数启动线程执行EventLoopThread类中的线程函数。该函数初始化一个栈上的eventloop，并执行线程初始化回调函数，然后做一些赋值操作，最后调用loop_->loop();线程池保存所有loop句柄和EventLoopThread对象。

6. 之后就等待用户发连接请求来，即循环执行loop.loop()。epoll提示有连接来了，然后在loop.loop()中调用channel对应的回调函数，这个回调函数就是acceptor给他绑定的handRead。在handRead中先调用accept取出文件描述符，然后调用TCPServer::newConnection回调函数。

7. 在TCPServer::newConnection中先轮询选该fd被分配给哪一个subReactor，然后用该fd和被选中的subReactor生成一个TCPConnectionPtr对象（其实就是一个TCPConnection的共享指针）。然后给TCPConnection对象绑定一堆回调函数（onConnection，onMessage等），在TCPConnection的构造函数中，会利用传入的fd生成一个channel，并给那个channel绑定一堆TCPConnection的成员函数，这些成员函数会分别调用onConnection，onMessage等。最后调用TCPConnection的connectEstablished函数（ioLoop->runInLoop(std::bind(&TcpConnection::connectEstablished, conn));），该函数把自己和channel绑定，并给channel感兴趣读事件。这个runInLoop函数就是唤醒那个loop所在的线程，来执行这个函数connectEstablished这个函数。

8. 关于channel和eventloop的绑定，其实就是指channel和某个eventloop的成员变量poller绑定。eventloop本身并不维护所有和它绑定的channel的容器
## 网络编程函数
```c++
//初始化一个socket
int fd=socket(AF_INET,SOCK_STREAM| SOCK_NONBLOCK | SOCK_CLOEXEC,0) ; //AF_INET是指ipv4,SOCK_STREAM指tcp，SOCK_NONBLOCK是指非阻塞

//给socket绑定ip和端口
struct sockaddr_in servaddr;  // 用于存放服务端IP和端口的结构体。
memset(&servaddr,0,sizeof(servaddr));
servaddr.sin_family = AF_INET; //ipv4
// 指定服务端的IP地址。
servaddr.sin_addr.s_addr=inet_pton(AF_INET, "192.168.1.2", &servaddr.sin_addr); 
servaddr.sin_port = htons(atoi(argv[2]));    // 指定服务端的通信端口。
bind(fd, (sockaddr*)servaddr, sizeof(servaddr));

//监听该socket
int state=listen(fd,1024);//参数2为半连接队列长度，正常返回值为0

//从监听socket对应的全连接队列中取一条连接出来，返回代表该连接的socket
int clientfd=accept(listenfd,0,0);
//参数2分别代表客户端的ip和端口结构体，都传入0代表不关心对方的ip等信息
sockaddr_in client_addr;
int clientfd=accept(listenfd,(sockaddr*)&client_addr, &addrlen);

//打印客户端的ip
sockaddr_in client_addr;
memset(&client_addr,0,sizeof(client_addr));
//clientsock是accept的返回值
getpeername(clientsock, (sockaddr*)&client_addr, &len)
//还有个和它差不多的 getsockname(clientsock, (sockaddr*)&client_addr, &len)得到当前端
char client_ip[INET_ADDRSTRLEN];
inet_ntop(AF_INET, &client_addr.sin_addr, client_ip, sizeof(client_ip));

//epoll
int epollfd=epoll_create1(EPOLL_CLOEXEC);//更安全的方式
// 为服务端的listensock准备读事件
epoll_event ev;              // 声明事件的数据
ev.data.fd=listensock;   // 指定事件的自定义数据，会随着epoll_wait()返回的事件一并返回。
// ev.data.ptr=(void*)obj;   // 指定事件的自定义数据，会随着epoll_wait()返回的事件一并返回。
ev.events=EPOLLIN; // 打算让epoll监视listensock的读事件。EPOLLOUT写事件
epoll_ctl(epollfd,EPOLL_CTL_ADD,listensock,&ev);   // 把需要监视的socket和事件加入epollfd中。EPOLL_CTL_DEL 从epoll中删除 EPOLL_CTL_MOD 修改
epoll_event evs[10];      // 存放epoll返回的事件。
int infds=epoll_wait(epollfd,evs,10,-1);//参数3，接收的事件缓冲区大小，参数4超时时间毫秒
```
