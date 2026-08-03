# Getting-Started

本页整合 README 与构建文档中的环境配置、构建、安装和验证流程。Docker 配置、LLVM 编译参数等最新细节以[构建与环境配置指南](https://github.com/anteloper-c/triton-anchor/blob/main/docs/build.md)为准。

## 1. 环境要求

| 依赖 | 要求 | 用途 |
| --- | --- | --- |
| 操作系统 | 推荐 Ubuntu 24.04 | 推荐在 Docker 中构建 |
| Python | 3.9+，推荐 3.10 | Python 包与前端逻辑 |
| CMake | 3.20+ | C++ 扩展构建 |
| Ninja | 1.10+ | 构建系统 |
| LLVM/MLIR | 与 `triton/cmake/llvm-hash.txt` 对齐 | 完整构建必需 |
| pybind11 | 2.10+ | Python 与 C++ 绑定 |

## 2. 获取代码

克隆仓库时需要同时获取 Triton 子模块：

```bash
git clone --recurse-submodules https://github.com/anteloper-c/triton-anchor.git
cd triton-anchor
```

已经克隆但未初始化子模块时执行：

```bash
git submodule update --init --recursive
```

## 3. Docker 与系统依赖

构建文档推荐使用 Ubuntu 24.04 容器：

```bash
docker run --privileged -itd --name triton-anchor-dev     -v $PWD/workspace:/workspace     ubuntu:24.04

docker exec -it triton-anchor-dev bash

apt update
apt install -y     build-essential     cmake     ninja-build     git     python3     python3-pip     python3-venv     python3-dev     libz-dev     libzstd-dev     libxml2-dev
```

如果已有满足依赖要求的开发环境，可以直接进入 Python 和 LLVM 配置步骤。

## 4. Python 虚拟环境

现有文档推荐使用 `uv` 管理隔离环境：

```bash
pip3 install uv --break-system-packages
uv venv /opt/venv
source /opt/venv/bin/activate
uv pip install setuptools wheel pybind11
```

## 5. 准备 LLVM 工具链

triton-anchor 需要与 LLVM/MLIR 进行 C++ 级链接。LLVM 提交必须与当前 Triton 子模块锁定的版本一致：

```bash
cat triton/cmake/llvm-hash.txt
```

当前构建文档列出两种方式：

1. 使用预编译 LLVM Release 包；获取方式仍标记为待完善。
2. 从源码编译 LLVM，并切换到 `llvm-hash.txt` 指定的提交。

源码构建示例：

```bash
cd /path/to/llvm-project
mkdir build
cd build

cmake -G Ninja   -DCMAKE_BUILD_TYPE=Release   -DLLVM_ENABLE_ASSERTIONS=ON   -DLLVM_ENABLE_PROJECTS="mlir;llvm;lld;clang"   -DLLVM_TARGETS_TO_BUILD="host;RISCV"   ../llvm

ninja
```

目标架构应根据实际硬件调整。完整说明参阅[构建原文](https://github.com/anteloper-c/triton-anchor/blob/main/docs/build.md#3-准备-llvm-工具链)。

## 6. 配置环境变量

`envsetup.sh` 使用以下主要变量：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `WORKSPACE` | `/workspace` | 工作目录，可手动指定 |
| `LLVM_BUILD_DIR` | `$WORKSPACE/llvm-release` | LLVM 编译产物目录 |
| `TTGPU` | 空 | 是否启用特殊 pass |

使用默认 LLVM 路径：

```bash
source envsetup.sh
```

使用自定义 LLVM 构建目录：

```bash
export LLVM_BUILD_DIR=/path/to/llvm-release
source envsetup.sh
```

需要启用特殊 TTGPU pass 时：

```bash
export TTGPU=1
source envsetup.sh
```

## 7. 构建并安装

在仓库根目录执行：

```bash
uv build --wheel --no-build-isolation
uv pip install dist/triton_anchor-*.whl
```

构建完成后，wheel 位于 `dist/` 目录。

## 8. 验证安装

验证 Python 包：

```bash
python3 -c "import triton_anchor; print('triton-anchor loaded')"
```

验证 Triton 自动发现已安装的硬件后端：

```bash
python3 -c "from triton.backends import backends; print(backends)"
```

运行项目冒烟测试：

```bash
python3 tests/test_smoke.py
```

该测试覆盖 C++ 绑定、MLIR Dialect 注册、HWCapability、AnchorIR Validator、TTIR Pipeline 和 TTIR 生成等核心功能。

## 9. 接入硬件后端

硬件后端以独立的 out-of-tree 包构建和发布。完成 triton-anchor 安装后，请继续阅读：

- [Backend-Integration-Guide](Backend-Integration-Guide)
- [自定义硬件后端指南原文](https://github.com/anteloper-c/triton-anchor/blob/main/docs/custom_backend.md)

---

**文档维护**

- 权威来源：[README.md](https://github.com/anteloper-c/triton-anchor/blob/main/README.md)、[docs/build.md](https://github.com/anteloper-c/triton-anchor/blob/main/docs/build.md)、[docs/custom_backend.md](https://github.com/anteloper-c/triton-anchor/blob/main/docs/custom_backend.md)
- 同步状态：已基于当前 `main` 分支公开内容整理
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
