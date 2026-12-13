# Lab 4 eBPF Template

本实验使用 eBPF 实现 NAT 和代理功能。请先阅读 Lab 4 相关文档，按照其中的说明在 Clab 上配置运行环境。

## 项目结构

```text
├── user/           # 在这里实现 NAT 和代理
├── test_utils/     # 公开测试代码和脚本
├── googletest/     # GoogleTest 测试框架
└── CMakeLists.txt  # 构建配置
```

## 1. 初始化子模块并编译

使用 Git 克隆实验模板后，在项目根目录下执行以下命令，初始化子模块并编译测试程序。

```bash
git submodule update --init
mkdir -p build
cd build
cmake ..
cmake --build .
```

## 2. 初始化测试网络

后续命令都在 `build/` 目录下执行。每次开机后的首次测试前，运行一次初始化脚本。只要没有重启云主机或手动清理测试网络，就无需重复执行。

```bash
sudo ../test_utils/scripts/setup.sh
```

## 3. 运行公开测试

执行以下命令运行全部公开测试。

```bash
sudo ./Lab4_ebpf
```

如果只修改了 `user/` 目录下的代码，无需重新执行 CMake 编译命令，直接重新运行测试程序即可。

也可以先列出所有测试点，再单独运行其中一个。下面以环境检查 `Basic.Env` 为例。

```bash
./Lab4_ebpf --gtest_list_tests
sudo ./Lab4_ebpf --gtest_filter=Basic.Env
```

## 4. 清理测试网络（可选）

如果不再需要当前测试网络，可以执行以下命令进行清理。

```bash
sudo ../test_utils/scripts/cleanup.sh
```

清理后如需再次测试，请重新执行第 2 步，初始化测试网络。
