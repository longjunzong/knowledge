## 准备工作
1. 从官网下载lua的源文件（通常是一个tar.gz的压缩包），在vs中新建一个c++的dll项目，然后打开lua源文件，把里面的src目录下的所有文件复制到dll项目下（新建个文件夹方便管理）。
2. 复制过去后，还要在vs中把那些文件添加进项目，点击vs项目的解决方案，添加现有项，把从压缩包里复制出来的东西全部添加进来，那些东西会自动被分到源文件和头文件的文件夹里面，然后打开源文件文件夹，选择lua.c和luac.c把里面的main函数全部改为一个其他的名字。因为现在还用不上它们，但它们会影响项目编译。
3. 点击项目（项目和解决方案不一样），属性，c/c++，预编译头。点击第一排，选择不使用预编译头，这样才能编译通过。
4. 修改输出目录，用于输入一个.lib文件。因为.dll文件在使用时需要一个.lib文件用于存储动态库里的函数指针。 `..`是相对于vcxproj文件的上一个目录
![[Pasted image 20250314223228.png]]
5. 修改链接器，使得编译器在编译时，知道去哪里找lib文件
 ![[Pasted image 20250314223520.png]]
 6. 添加该宏LUA_BUILD_AS_DLL;，使得lua中的函数可以导出到lib中
 ![[Pasted image 20250314223907.png]]
 点击生成解决方案。现在lua的dll和lib就做好了

7. 新建一个c++项目，打开项目设置，把第一步复制的那些头文件的路径加进来，这样可以直接include。并且由于lua的那些函数都是c编写的，所以需要extern "C"。然后在链接器中加上lib的路径，方便去找生成的lua动态库。之后在链接器的输入里指明去找哪个lib，记得不要忘记分号
![[Pasted image 20250314225233.png]]
![[Pasted image 20250314225343.png]]
![[Pasted image 20250314225626.png]]
![[Pasted image 20250314225745.png]]

8.  指明寻找的dll的路径（刚刚找的是lib，现在是dll）<font color="red">注意下图的两个路径都必须在最后面加个 \ ，否则要报错</font>
![[Pasted image 20250314230313.png]]
![[Pasted image 20250314230258.png]]

9. 在dll所在的目录下新建一个lua脚本文件，例如"main.lua"。就可以开始写lua代码了
## Lua语法
尽量使用local 声明变量，便于垃圾回收。使用local声明的变量只能在该文件中使用，否则可以跨文件使用

`dofile("test.lua")`,类似于c++中的include。把另一个文件test.lua中的代码复制到这里面来。甚至可以访问到当前这个文件里的变量，如果那个变量定义在dofile之前的话

boolean 只有false和nil为假。即使是0也为真

number 使用tonumber进行string和number的转换。`local b=tonumber("100")`,只能对字符串用

string使用tostring()进行转换 `local c = tostring(199)`
多行字符串 使用双中括号括起来，通常用于写html
```lua
local x = [[
<html>
<div>
	<p1>xyz<\p1>
</div>
</html>
]]
```
字符串支持转义，也是用\转义
字符串拼接使用.. `str = "123"..456` ,可以拼接数字等。但是不能拼接nil，否则报错
字符串长度`string.len(str)` 或 `utf8.len(str)`或直接使用#号`#"xyz"` utf8通常用于有中文的字符串，而string仅用于ASCII码字符串，并且使用string.len 需要导入lua的标准string库

### 判断
```lua
-- 不等于使用~=
if(1==2 and 1~=1) then

    print(1)

elseif (not(2==3) or 2==2) then

    print(2)

else

    print(3)

end
```

### 循环
---
while condition do 
	xxx
end

--- 
它至少执行循环体一次。类似do while
repeat
     xxx
until condition

---
start，end，step均为number，step默认为1（可省略）
且执行区间为`[start,end]`
for 变量名=start,end,step do
	 xxx
end

---
类似于python里的enumerate，i是序号，从1开始。v是具体的值
可以把<font color="red">ipairs</font>改为<font color="red">pairs</font> 用来遍历字典类型（不严谨）的可迭代对象
for i,v in <font color="red">ipairs</font>(一个数组) do
	 xxx
end
![[Pasted image 20250315001331.png]]

### 表
表大小 table.getn(表名)

插入表 table.insert(表名，位置，要插入的行)，可不传位置，默认从尾部插入
删除    table.remove（表名，位置）返回删除的行，不传位置相当于pop_back

不加位置的插入和删除天然形成了一个栈

初始化 t={id=123,age=456} 若键是字符串，则可以省略中括号，且不用加双引号。若键为其他类型，例如bool，或数字，则必须加中括号` t={[1]=123,[true]=456}`

总之在表内(一对大括号之内)使用字符串时，不需要双引号，在表外使用字符串时，需要加双引号

访问表，若键为字符串，可以使用 点 来访问 `a = mytable.key1`,其他都只能用中括号访问
### 函数
function 函数名(para1,para2)
	xxxx
end

 或者
function 函数名(para1,...)
	xxxx
end
使用三个点表示可变参数，可变参数只能放在末尾。可变参数通过函数内自带的arg来访问，arg是一个数组，可通过下标去访问那些参数

调用函数时，函数需要的那些参数可以不传，这时那些参数在函数内的值为nil

函数可以返回多个返回值（直接`return 1,2,3`   多个返回值用逗号分开就可），此时外部用多个变量去接收即可

若定义多个同名函数，最后一个函数会覆盖之前的函数，通过这种方式实现函数重载，在需要重载时，只需要重新定义那个函数，然后调用即可

## c++和lua交互
![[Pasted image 20250315112755.png]]
若希望lua调用c++函数，则c++函数的参数只能是一个`lua_State*` 。若该函数想要接收其他参数，需要借助lua堆栈
![[Pasted image 20250315113053.png]]
然后在c++代码里通过lua堆栈告知lua我已经定义了这个函数
`lua_register(L, "CTest", CTest);` 三个参数分别为lua句柄，在lua中使用时函数的名称，函数指针

### 普通参数传递
在lua中，使用`CTest("123",567,true)` ，表示调用了c++的`CTest`函数，且调用时传递了三个参数。但在c++里定义的函数只有一个句柄。我们接收参数的方式应该是从lua堆栈中获取。这三个参数按先后顺序被压入堆栈，那么true在栈顶。-1必为栈顶指针
![[Pasted image 20250315124519.png]]

### 数组参数传递
传递数组时，lua把数组本体存储在lua堆内存中，而在lua栈中只保留一个指向那个数组的指针（或引用）。通过`lua_len(L,-1)`,该函数获取栈中位置为-1的地方的元素，并判断是否是一个表，如果是一个表则往栈顶压入那个表的长度。然后在c++中用一个变量去接收那个长度，然后把那个长度pop掉。
![[Pasted image 20250315141120.png]]

### 表参数传递
在c++中，使用`lua_gettable(L, 1)`先获取到在栈中位置为1的表，然后把栈顶元素作为键，得到值，再把栈顶元素<font color="red">换成</font> （而不是压入）那个值。因此在访问值之前，我们需要先把键压入栈顶

在c++中，使用`lua_next(L,1)`首先获取到在栈中位置为1的表，然后弹出栈顶的键（为此在最开始遍历时，需要压入一个nil键），然后得到表的关于弹出的那个键的下一行的键和值（若弹出的是nil，则取第一行，若没有下一行了，返回0），先把键压入栈，再把值压入栈。获得键和值后，弹出值，留下键，方便下次调用`lua_next(L,1)`。
![[Pasted image 20250315143636.png]]

表的访问
`lua_getfield` 是专门用于访问表中字符串键的函数。它的定义如下
`void lua_getfield(lua_State *L, int index, const char *key);`
index指明表在栈中的位置

使用 lua_gettable 访问任意类型的键
lua_gettable 是一个更通用的函数，可以用于访问任意类型的键。

在c++中，使用`lua_gettable(L, 1)`先获取到在栈中位置为1的表，然后把栈顶元素作为键，得到值，再把栈顶元素<font color="red">换成</font> （而不是压入）那个值。因此在访问值之前，我们需要先把键压入栈顶

### c++返回值
在 C++ 中，你可以通过以下步骤给 Lua 函数返回值：
将返回值压入栈：
使用 lua_push* 系列函数（如 lua_pushnumber、lua_pushstring 等）将返回值压入栈中。
返回值的数量：
在 C++ 函数中，返回一个整数，表示返回值的数量。

在lua脚本中直接写变量接收即可
![[Pasted image 20250315145541.png]]
![[Pasted image 20250315145603.png]]

如果我们需要返回一个表，可以使用 lua_newtable 创建一个新表，并使用 lua_setfield 或 lua_seti 设置表的键值对。settable时，栈顶的键和值会被自动弹出
![[Pasted image 20250315145745.png]]

### c++获取lua中的全局变量
Lua 中的全局变量存储在全局表（`_G`）中。你可以通过以下步骤获取 Lua 中的全局变量：
1. **使用 `lua_getglobal` 获取全局变量**：
    - `lua_getglobal(L, name)` 会将全局变量 `name` 的值压入栈顶。
2. **从栈中获取值**：
    - 使用 `lua_to*` 系列函数（如 `lua_tostring`、`lua_tonumber` 等）将栈顶的值转换为 C++ 类型。

Lua 中的函数也是全局变量。你可以通过以下步骤调用 Lua 中的函数：
1. **使用 `lua_getglobal` 获取函数**：
    - `lua_getglobal(L, name)` 会将全局函数 `name` 压入栈顶。
2. **将函数参数压入栈**：
    - 使用 `lua_push*` 系列函数将函数的参数压入栈中。
3. **调用函数**：
    - 使用 `lua_pcall` 调用函数，并指定参数的数量和返回值的数量。当出错时，记得把错误信息pop掉
4. **从栈中获取返回值**：
    - 使用 `lua_to*` 系列函数将返回值转换为 C++ 类型。
```c++
extern "C" {
#include "lua.h"
#include "lualib.h"
#include "lauxlib.h"
}

#include <iostream>

int main() {
    lua_State* L = luaL_newstate();  // 创建 Lua 状态
    luaL_openlibs(L);  // 打开标准库

    // 加载并运行 Lua 脚本
    const char* lua_script = R"(
        global_var = 42
        function add(a, b)
            return a + b
        end
    )";

    if (luaL_dostring(L, lua_script)) {
        std::cerr << "Lua error: " << lua_tostring(L, -1) << std::endl;
        lua_pop(L, 1);  // 弹出错误信息
    }

    // 获取 Lua 中的全局变量
    lua_getglobal(L, "global_var");  // 将全局变量 global_var 压入栈顶
    if (lua_isnumber(L, -1)) {
        lua_Number global_var = lua_tonumber(L, -1);  // 获取栈顶的值
        std::cout << "Global variable: " << global_var << std::endl;
    }
    lua_pop(L, 1);  // 弹出栈顶的值

    // 调用 Lua 中的函数
    lua_getglobal(L, "add");  // 将全局函数 add 压入栈顶
    if (lua_isfunction(L, -1)) {
        // 压入函数参数
        lua_pushnumber(L, 10);  // 栈: [add, 10]
        lua_pushnumber(L, 20);  // 栈: [add, 10, 20]

        // 调用函数，2 个参数，1 个返回值,最后一个参数是指出错时，错误处理函数在栈中的坐标
        if (lua_pcall(L, 2, 1, 0) == LUA_OK) {  // 栈: [result]
            lua_Number result = lua_tonumber(L, -1);  // 获取栈顶的返回值
            std::cout << "Function result: " << result << std::endl;
            lua_pop(L, 1);  // 弹出返回值
        } else {
            std::cerr << "Lua error: " << lua_tostring(L, -1) << std::endl;
            lua_pop(L, 1);  // 弹出错误信息
        }
    } else {
        std::cerr << "Expected a function" << std::endl;
    }

    lua_close(L);  // 关闭 Lua 状态
    return 0;
}
```

//先往栈顶压入一个字符串，然后调用setglobal函数，把那个字符串设置为lua中的全局变量，之后lua就可以使用value变量了，尽管在lua中没有定义过value变量
lua_pushstring(L,"xyz");
lua_setglobal(L,"value");

### c++获取lua中的表的一行
```c++
lua_getglobal(L,"ta"); //把表放栈顶
lua_getfiled(L,-1，"name"); //把这个键对应的值放栈顶
const char* str = lua_tostring(L,-1); //读栈顶值
lua_pop(L,2); //把表和值都弹出，清理栈，如果还要用表，那就只pop最后一个
```

### c++在lua中建一个全局表

```c++
lua_newtable(L); //在栈中创一个临时表
lua_pushstring(L,"name"); //压键
lua_pushstring(L,"zhangsan"); //压值
lua_settable(L,-3);  //把键值对设置进入表中，然后弹出键值对，此时栈顶就是那个表
lua_setglobal(L,"ctable"); //给那个临时表取个lua中的变量名，在lua中就可以访问那个表了
```

## 元表
Lua 查找一个表元素时的规则，其实就是如下 3 个步骤:
- 1.在表中查找，如果找到，返回该元素，找不到则继续
- 2.判断该表是否有元表，如果没有元表，返回 nil，有元表则继续。
- 3.判断元表有没有 __index 方法，如果 __index 方法为 nil，则返回 nil；如果 __index 方法是一个表，则重复 1、2、3；如果 __index 方法是一个函数，则返回该函数的返回值。

## 中文参考手册
[Lua 5.3 参考手册 - 目录](https://www.runoob.com/manual/lua53doc/contents.html)

## vscode的lua调试工具
luapanda，使用手册[[access-guidelines]]

热更新工具 hotpatcher