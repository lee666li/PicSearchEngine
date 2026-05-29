# PicSearchEngine

PicSearchEngine 是一个 C++17 图片搜索引擎学习项目。

当前阶段目标是搭建最小可运行工程，确保项目可以通过 CMake 编译，并输出启动信息。

## 目录结构

```text
.
├── CMakeLists.txt
├── README.md
├── include/
├── src/
│   └── main.cpp
├── tests/
├── docs/
│   ├── 项目构想.md
│   └── 项目进度规划.md
└── data/
```

## 构建

```bash
cmake -S . -B build
cmake --build build
```

## 运行

```bash
./build/MiniImageSearch
```

预期输出：

```text
MiniImageSearch started.
```

## 当前阶段

阶段 1：项目骨架

- Git 仓库初始化
- C++17 + CMake 工程
- 基础目录结构
- 最小可运行 `main.cpp`
