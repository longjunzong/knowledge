用来构建c++项目
```c++
// 指定 CMake 的最低版本要求
cmake_minimum_required(VERSION <version>)
cmake_minimum_required(VERSION 3.10)

//定义项目的名称和使用的编程语言：
project(<project_name> [<language>...])
project(MyProject CXX)

# 设置 C++ 标准为 C++11  
set(CMAKE_CXX_STANDARD 11)  
set(CMAKE_CXX_STANDARD_REQUIRED ON)

//构建类型是debug还是release,并把它写入缓存中，CMAKE_BUILD_TYPE是变量名，STRING是变量类型，最后一个字符串是该变量的注释。"Release"可替换为"Debug"
//所谓写入缓存，就是指会帮你生成一个CMakeCache.txt文件（如果不存在该文件），然后把这个变量写入那个文件。之后便不用再明确指定。若想修改 则需要使用cmake -DCMAKE_BUILD_TYPE=Debug（变量名前加个D）
set(CMAKE_BUILD_TYPE "Release" CACHE STRING "Build type")

//搜索系统中的protobuf库，若搜索到，则设置一系列变量
//`Protobuf_FOUND` - 表示是否找到 Protobuf
//`Protobuf_INCLUDE_DIR` - Protobuf 头文件目录 
//`Protobuf_LIBRARIES` - Protobuf 库文件  
//`Protobuf_PROTOC_EXECUTABLE` - protoc可执行文件路径 中间那个是可执行文件名字（根据库）
find_package(Protobuf)

//把子目录里的camkefile.txt也用来构建，构建出的结果可以在这个文件里用
//它和include的区别在于include不会构建目标，不参加编译，也没有自己的作用域
add_subdirectory(src)

//list：扩展cmake的模块包含路径 include，引入自定义的cmake模块
//cmake模块就是类似c++中不同的源文件
list(APPEND CMAKE_MODULE_PATH "${CMAKE_SOURCE_DIR}/cmake")
include(MyModule)

//自动收集指定目录下(不会递归)所有 C/C++ 源文件（如 `.c`, `.cpp`, `.cxx` 等），并将它们的完整路径存入变量SRC_LIST中（这个变量可以自己取名字）。
aux_source_directory(. SRC_LIST) 
//接下来就可以用它了 add_executable(a.exe main.cpp SRC_LIST)
也可以手动设置 set(SRC_LIST xxx.cpp yyy.cpp zzz.cpp)

//创建一个可执行文件并指定需要的源文件：
add_executable(<target> <source_files>...)
add_executable(a.exe main.cpp other_file.cpp)

//创建一个库（静态库或动态库）并指定需要的源文件，且创建动态库时g++必须加 -fPIC选项：
add_library(<target> <source_files>...)
add_library(MyLibrary.so STATIC library.cpp) 库名称 库类型（STATIC或SHARED）源文件名集合

//链接目标文件与其他库。我们必须手动链接库即使我们在源文件中引用了那个库的头文件，因为那个头文件里只是库函数的声明
target_link_libraries(<target> <libraries>...)
target_link_libraries(a.exe x.lib)

//设置全局头文件搜索路径：${PROJECT_SOURCE_DIR}是一个默认变量，被解析为工作目录
include_directories(<dirs>...)
include_directories(${PROJECT_SOURCE_DIR}/include) 

//仅设置目标的头文件搜索路径：
|参数|含义|
|`<target>`|目标名，如 `my_app`、`my_lib`|
|`BEFORE`/`AFTER`|控制是否将路径放在其他 include 路径之前（一般默认就行）|
|`SYSTEM`|告诉编译器这是“系统头文件路径”，抑制这些路径下的警告|
|`PUBLIC`|本目标能用，**依赖它的下游目标也能用**|
|`PRIVATE`|只有本目标能用，下游不能继承|
|`INTERFACE`|本目标不能用（自己不用这些路径），但 **下游可以继承这些路径**|
|`<dir1> ...`|实际要添加的路径，如 `include/`、`src/headers/` 等|
target_include_directories(TARGET target_name
                          [BEFORE | AFTER]
                          [SYSTEM] [PUBLIC | PRIVATE | INTERFACE]
                          [items1...])
target_include_directories(MyExecutable.exe PRIVATE ${PROJECT_SOURCE_DIR}/include)

//设置变量的值：
set(<variable> <value>...)
set(CMAKE_CXX_STANDARD 11)

//条件语句 (if, elseif, else, endif 命令) 必须加括号
if(expression)
  # Commands
elseif(expression)
  # Commands
else()
  # Commands
endif()

//创建函数
function(my_custom_function)
  message(STATUS "This is a custom function!")
endfunction()
my_custom_function()调用
```

| 变量名                 | 示例值                                | 含义            |     |
| :------------------ | :--------------------------------- | :------------ | --- |
| PROJECT_SOURCE_DIR  | 无                                  | 当前项目的根目录      |     |
| CMAKE_CXX_STANDARD  | 11                                 | 当前项目使用的C++版本  |     |
| CMAKE_BUILD_TYPE    | “Release”                          | 构建的类型         |     |
| LIBRARY_OUTPUT_PATH | “${PROJECT_SOURCE_DIR}/lib”        | 生成的库存储的地方     |     |
| CMAKE_CXX_FLAGS     | "${CMAKE_CXX_FLAGS} -g -std=c++11" | 表示g++命令后的那些选项 |     |
|                     |                                    |               |     |
|                     |                                    |               |     |
|                     |                                    |               |     |
|                     |                                    |               |     |