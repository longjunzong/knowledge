## new的概念
我们通常讲的new是指的是new operator，其实还有另外两个概念，operator new 和 placement new。

我们在使用new operator的时候，实际上是执行了三个步骤:
1）调用operator new分配内存 ；2）调用构造函数生成类对象；3）返回相应指针。

所以说operator new做的事情是new operator的一部分。operator new的原型是
void* operator new(size_t size);
参数size指定待分配的内存大小，默认实现内部调用malloc初始化内存，返回指向这个内存的指针。

你可以重载这个函数(注意是重载operator new，而不能重载new operator，因为new operator是个关键字，而operator new是操作符)。operator new默认情况下首先调用分配内存的代码，尝试得到一段堆上的空间，如果成功就返回，如果失败，则转而去调用一个new_handler(异常处理函数)，若没有定义new_handler，则抛出异常，否则执行new_hander，然后继续重复前面过程。你可以在重载的时候加上额外的参数，但是第一个参数类型必须是size_t

相应的，delete也有delete operator和operator delete之分，后者也是可以重载的。并且，如果重载了operator new，就应该也相应的重载operator delete，这是良好的编程习惯。

<font color="red">placement new是用来实现定位构造的，因此可以实现new operator三步操作中的第二步。</font>

其实它也只是operator new的一个重载的版本，只是我们很少用到它。如果你想在已经分配的内存中创建一个对象，使用new时行不通的。也就是说placement new允许你在一个已经分配好的内存中（栈或者堆中）构造一个新的对象。原型中void \*p实际上就是指向一个已经分配好的内存缓冲区的的首地址。

<font color="red">注意，在2里面，new后面多了个括号</font>。关于对象的销毁和内存的释放，这是不同的。销毁是指把对象里的成员都初始化成0或空指针。内存释放是指物理内存释放
![[Pasted image 20250221235227.png]]

## ::new与new

在全局命名空间中有一个自带的、隐藏的operator new专门用来分配内存。默认情况下编译器会将new这个关键字翻译成这个operator new和相应的构造函数。

但在有的情况下，用户自己会在类中重载operator new，这种情况下，编译器默认会使用类中重载的operator new（本质上因为编译器会从命名空间由内而外查找自己想要的函数，选用第一个）。

如果我们想要继续使用默认的operator new，就应该写成::new 字面意思就是调用最外层命名空间中的operator new
