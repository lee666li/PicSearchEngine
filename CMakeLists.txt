cmake_minimum_required(VERSION 3.10)

# PicSearchEngine 是一个 C++17 图片搜索引擎原型项目。
project(PicSearchEngine LANGUAGES CXX)

# 要求整个项目使用 C++17 标准。
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# 构建阶段 1 的可执行程序。
add_executable(MiniImageSearch
    src/main.cpp
)

# 项目头文件统一放在 include/ 目录下。
target_include_directories(MiniImageSearch PRIVATE
    ${PROJECT_SOURCE_DIR}/include
)
