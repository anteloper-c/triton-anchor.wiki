# 快速开始

> [!NOTE]
> 本页面向第一次接触 triton-anchor 的开发者，提供从环境准备到安装验证的最短路径。完整参数和 LLVM 构建细节以仓库内的构建指南为准。

## 1. 确认环境

| 依赖 | 当前文档给出的基线 | 说明 |
| --- | --- | --- |
| 操作系统 | 推荐 Ubuntu 24.04 | 推荐在 Docker 中构建 |
| Python | 3.9+，推荐 3.10 | 用于包构建和前端逻辑 |
| CMake | 3.20+ | 构建 C++ 扩展 |
| Ninja | 1.10+ | 构建后端 |
| LLVM/MLIR | 与 `triton/cmake/llvm-hash.txt` 对齐 | 完整构建必需 |
| pybind11 | 2.10+ | Python 与 C++ 绑定 |

> [!WARNING]
> 上表是当前 README 与构建文档中的环境基线，不等同于正式版本兼容性承诺。正式矩阵见[兼容性矩阵](Compatibility-Matrix)。

## 2. 获取代码

克隆时必须同时获取 Triton 子模块：

```bash
git clone --recurse-submodules https://github.com/RACE-org/triton-anchor.git
cd triton-anchor
```

如果已经克隆但遗漏了子模块：

```bash
git submodule update --init --recursive
```

## 3. 创建隔离环境

项目文档推荐使用 `uv`：

```bash
pip3 install uv --break-system-packages
uv venv /opt/venv
source /opt/venv/bin/activate
uv pip install setuptools wheel ninja pybind11
```

团队环境若已有统一 Python 镜像，可继续使用现有方案，但应确保上表中的依赖基线满足要求。

## 4. 准备 LLVM 并加载环境

LLVM 必须与当前 Triton 子模块固定的提交相匹配：

```bash
cat triton/cmake/llvm-hash.txt
export LLVM_BUILD_DIR=/path/to/llvm-release
source envsetup.sh
```

需要启用特殊 TTGPU pass 时：

```bash
export TTGPU=1
source envsetup.sh
```

构建 LLVM 的完整 CMake 参数和 Docker 示例请参阅[构建与环境配置指南](https://github.com/RACE-org/triton-anchor/blob/main/docs/build.md)。

## 5. 构建并安装

```bash
uv build --wheel --no-build-isolation
uv pip install dist/triton_anchor-*.whl
```

构建结果应在 `dist/` 中生成 `triton_anchor-*.whl`。

## 6. 验证安装

先确认 Python 包能够导入：

```bash
python3 -c "import triton_anchor; print('triton-anchor loaded')"
```

再确认 Triton 能发现已安装的后端：

```bash
python3 -c "from triton.backends import backends; print(backends)"
```

最后运行项目提供的冒烟测试：

```bash
python3 tests/test_smoke.py
```

只验证纯 Python 逻辑、暂时不构建 LLVM 时，可以运行：

```bash
pytest python/triton_anchor/tests/ -v --tb=short
```

## 7. 下一步

- 要接入自有芯片：继续阅读[后端接入全流程](Backend-Integration-Guide)。
- 要理解前端输出边界：阅读[AnchorIR 规范](AnchorIR-Specification)。
- 构建或发现过程异常：转到[常见问题排查](Troubleshooting)。
- 要参与项目开发：查看[贡献指南](Contributing)。

## 完成标准

- [ ] Triton 子模块已初始化。
- [ ] LLVM 版本与 `llvm-hash.txt` 对齐。
- [ ] `envsetup.sh` 已在当前 shell 中加载。
- [ ] Wheel 构建并安装成功。
- [ ] `import triton_anchor` 成功。
- [ ] 预期后端出现在 `triton.backends.backends` 中。
- [ ] 冒烟测试或适用的纯 Python 测试通过。

---

**文档维护**

- 权威来源：[docs/build.md](https://github.com/RACE-org/triton-anchor/blob/main/docs/build.md)、[docs/custom_backend.md](https://github.com/RACE-org/triton-anchor/blob/main/docs/custom_backend.md)
- 同步状态：已基于 `main` 分支公开内容提炼（2026-07-31）
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
- 本页定位：首次接入者的最短可验证路径
