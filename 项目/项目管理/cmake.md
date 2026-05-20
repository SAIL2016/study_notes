```cmake
# cmake最低版本
# cmake_minimum_required(3.20)
# 项目名称
project(opencvtest)
set (CMAKE_C_COMPILER "D:/Qt/Tools/mingw1120_64/bin/gcc.exe")
set (CMAKE_CXX_COMPILER "D:/Qt/Tools/mingw1120_64/bin/g++.exe")

# set(OpenCV_DIR)

# 使用set指定C++标准,也可在执行cmake命令时指定，-D指定宏的值
# cmake .. -DCMAKE_CXX_STANDARD=11
set(CMAKE_CXX_STANDARD 11)

# 设置编译完成的exe输出位置
set(EXECUTABLE_OUTPUT_PATH output)


# 参数1：要搜索的路径；参数2：变量
aux_source_directory(${CMAKE_CURRENT_SOURCE_DIR}/src SRC_SUB)
aux_source_directory(${CMAKE_CURRENT_SOURCE_DIR} SRC_CUR)
# 可以用set将SRC_SUB和SRC_CUR合并
# set()

set(OpenCV_DIR ${CMAKE_CURRENT_SOURCE_DIR}/opencv)
find_package(OpenCV REQUIRED)
message(STATUS "OpenCV library status:")
message(STATUS "    version: ${OpenCV_VERSION}")
message(STATUS "    libraries: ${OpenCV_LIBS}")
message(STATUS "    include path: ${OpenCV_INCLUDE_DIRS}")
# Add OpenCV headers location to your include paths
include_directories(${OpenCV_INCLUDE_DIRS})


# file(GLOB/GLOB_RECURSE 变量名 要搜索的文件路径和文件类型*.cpp或其他)

include_directories(${CMAKE_CURRENT_SOURCE_DIR}/include)
# include_directories(${CMAKE_CURRENT_SOURCE_DIR}/opencv/src/include/opencv2/core)
add_executable(opencvtest ${SRC_SUB} ${SRC_CUR})

# Link your application with OpenCV libraries
target_link_libraries(opencvtest ${OpenCV_LIBS})


# file(GLOB_RECURSE LIBRARIES ${CMAKE_CURRENT_SOURCE_DIR}/opencv/bin/*.a)


# # 添加链接库的路径
# link_directories(${CMAKE_CURRENT_SOURCE_DIR}/opencv/bin)
# # 添加链接的静态库
# target_link_libraries(opencvtest ${LIBRARIES})


# PROJECT_SOURCE_DIR  #执行cmake命令时后面跟随的路径
# CMAKE_CURRENT_SOURCE_DIR # CMakeLists.txt所在的路径

# add_library(库名称 STATIC 源文件1[源文件2]...) 静态库，静态库无可执行权限
# add_library(库名称 SHARED 源文件1[源文件2]...) 动态库，动态库有可执行权限
# LIBRARY_OUTPUT_PATH,库文件的输出位置，其中动态库由于可执行也可以用add_executable
```

