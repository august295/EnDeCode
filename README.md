[TOC]



# 密码学

实现一些常见的加密算法。



## 1. 环境

- `Visual Studio 2022`
- `CMake3.15`
- `vcpkg`



## 2. 下载及编译

使用 `GoogleTest` 作为测试工具，所以需要下载 `submodule`。

```
git clone --recursive https://github.com/august295/EnDeCode.git
```

工程使用 `CMake` 构建。运行以 `test` 作为启动项即可，其他编译生成动态库。

对于**非对称密码算法**通常需要使用大数计算，所以采用 `gmp` 三方库进行大数计算。

### 2.1. 编译参数

```
# 使用 vcpkg (default=OFF)
-D"BUILD_VCPKG=ON"
# 生成测试工程 (default=OFF)
-D"BUILD_TEST=ON"
# 参数打印 (default=OFF)
-D"CONSOLE_PRINT=ON"
```

### 2.2. Windows

#### 2.2.1. Visual Studio 2022

在 `Windows` 上使用 `vcpkg + cmake` 导入 `gmp`。

```cmd
vcpkg install pkgconf:x64-windows
vcpkg install gmp:x64-windows
```

```cmd
cmake -B"build" -G"Visual Studio 17 2022" -D"BUILD_TEST=ON" -D"BUILD_VCPKG=ON" -D"CONSOLE_PRINT=ON"
cmake --build .\build\ --config Release
```

#### 32 位

```cmd
vcpkg install pkgconf:x86-windows
vcpkg install gmp:x86-windows
```

```cmd
cmake -B"build_win32" -G"Visual Studio 17 2022" -A"Win32" -D"BUILD_TEST=ON" -D"BUILD_VCPKG=ON" -D"CONSOLE_PRINT=ON"
cmake --build .\build_win32\ --config Release
```

### Linux

在 `Linux` 上使用 `vcpkg + cmake` 导入 `gmp`。

```shell
sudo apt-get install autoconf automake libtool m4 pkg-config
vcpkg install gmp
```


## 3. 分类

### 3.1. 密码

#### 3.1.1. 对称密码算法（Symmetric-key Algorithm）

- [x] A5-1
- [x] RC4
- [x] SNOW_3GPP
- [x] ZUC
- [x] DES
- [x] AES
- [x] SM4

#### 3.1.2. 非对称密码算法（Asymmetric-key Algorithm）

- [x] RSA
- [x] ECC
- [x] SM2

#### 3.1.3. 摘要算法（Digest Algorithm）

- [x] MD5
- [x] SHA1
- [x] SHA2(SHA2_256)
- [x] SHA3(SHA3_256)
- [x] SM3

#### 3.1.4. 未分类（Unknown Algorithm）

- [x] BASE64
- [x] CRC

### 3.2. ASN1

- [x] ASN1


## 4. 作为 CMake 包引入

### 4.1. find_package

Release 产物（`endecode-*.zip` / `endecode-*.tar.gz`）解压后即为安装目录，包含头文件、库、`endecodeTool` 及 CMake 配置文件：

```cmake
find_package(endecode 1.0 CONFIG REQUIRED)
target_link_libraries(app PRIVATE endecode::endecode)
```

```shell
cmake -B build -DCMAKE_PREFIX_PATH=/path/to/endecode-linux-amd64
```

也可以从源码构建并安装：

```shell
cmake -B build_linux -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_VCPKG=ON
cmake --build build_linux
cmake --install build_linux --prefix /path/to/install
```

### 4.2. FetchContent

```cmake
include(FetchContent)
set(BUILD_VCPKG ON CACHE BOOL "" FORCE)
set(BUILD_TEST OFF CACHE BOOL "" FORCE)
FetchContent_Declare(endecode
    GIT_REPOSITORY https://github.com/august295/EnDeCode.git
    GIT_TAG v1.0.0
    GIT_SUBMODULES_RECURSE TRUE
)
FetchContent_MakeAvailable(endecode)

target_link_libraries(app PRIVATE endecode::endecode)
```
