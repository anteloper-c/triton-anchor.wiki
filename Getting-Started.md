# Getting-Started

本页仅整理现有构建文档中的最短安装路径。Docker、系统依赖和 LLVM 源码构建等完整说明，请直接阅读[构建与环境配置指南](https://github.com/RACE-org/triton-anchor/blob/main/docs/build.md)。

## 环境要求

README 当前列出的基础依赖为 Python 3.9+（推荐 3.10）、CMake 3.20+、Ninja 1.10+、pybind11 2.10+，以及与 `triton/cmake/llvm-hash.txt` 对齐的 LLVM/MLIR。构建文档推荐使用 Ubuntu 24.04 Docker 环境。

## 构建与安装

```bash
git clone --recurse-submodules https://github.com/RACE-org/triton-anchor.git
cd triton-anchor

pip3 install uv --break-system-packages
uv venv /opt/venv
source /opt/venv/bin/activate
uv pip install setuptools wheel pybind11

export LLVM_BUILD_DIR=/path/to/llvm-release
source envsetup.sh

uv build --wheel --no-build-isolation
uv pip install dist/triton_anchor-*.whl
```

LLVM 版本应以当前仓库的 `triton/cmake/llvm-hash.txt` 为准。

## 验证

```bash
python3 -c "import triton_anchor; print('triton-anchor loaded')"
python3 -c "from triton.backends import backends; print(backends)"
python3 tests/test_smoke.py
```

接入自定义硬件后端时，继续阅读[后端接入全流程](Backend-Integration-Guide)或直接查看[原始后端指南](https://github.com/RACE-org/triton-anchor/blob/main/docs/custom_backend.md)。

---

**文档维护**

- 权威来源：[README.md](https://github.com/RACE-org/triton-anchor/blob/main/README.md)、[docs/build.md](https://github.com/RACE-org/triton-anchor/blob/main/docs/build.md)
- 同步状态：已基于 `main` 分支公开内容整理（2026-08-03）
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
- 本页定位：现有构建文档的快速入口
