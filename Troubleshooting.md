# 常见问题排查

> [!WARNING]
> **来源待合入**：规划中的权威文档 `docs/troubleshooting.md` 当前尚未出现在 `main` 分支。本页只整理现有构建指南和后端指南能够支持的诊断入口。

## 先采集环境

```bash
python3 --version
cmake --version
ninja --version
git rev-parse HEAD
git submodule status triton
cat triton/cmake/llvm-hash.txt
echo "$LLVM_BUILD_DIR"
```

提交问题时同时附上失败命令、完整错误首尾、目标后端名称，以及问题发生在构建、发现、编译还是运行阶段。

## 1. `import triton_anchor` 失败

**检查顺序**

1. 确认当前 shell 已激活构建时使用的虚拟环境。
2. 确认 Wheel 已生成并安装。
3. 检查是否意外导入了其他环境中的 Triton。

```bash
which python3
python3 -m pip show triton-anchor
python3 -c "import sys; print(sys.executable); print(sys.path)"
```

如果 Wheel 尚未安装，回到[快速开始](Getting-Started)重新执行构建和安装步骤。

## 2. LLVM/MLIR 编译或链接错误

**常见信号**

- 找不到 MLIR 头文件或库。
- C++ 符号未定义。
- Dialect/Pass API 与源码不匹配。

**检查**

```bash
cat triton/cmake/llvm-hash.txt
git -C /path/to/llvm-project rev-parse HEAD
echo "$LLVM_BUILD_DIR"
```

确保 LLVM 来自 `llvm-hash.txt` 指定的提交，并重新 `source envsetup.sh`。不要仅凭 LLVM 大版本相同就假设 ABI 兼容。

## 3. 后端未被自动发现

```bash
python3 -c "from triton.backends import backends; print(backends)"
python3 -c "import importlib.metadata as m; print(list(m.entry_points(group='triton.backends')))"
```

核对：

- `pyproject.toml` 是否注册到 `triton.backends`。
- entry point 名称是否与 `GPUTarget` backend 名称一致。
- 后端包是否安装在当前 Python 环境。
- 包的 `__init__.py` 是否导出 `compiler_cls` 和 `driver_cls`。

## 4. 编译最后阶段缓存异常

后端指南明确要求最后一个 stage 返回 `bytes`。如果返回路径字符串，Triton 缓存无法按预期接管产物。

```python
with open(artifact_path, "rb") as artifact:
    return artifact.read()
```

同时检查传递给 Launcher 的元数据中是否包含必要的产物信息。

## 5. 自定义 Dialect 或 Op 被 AnchorIR 拒绝

按两阶段拆分问题：

1. `validate_pre_hook()` 失败：Adapter 输出已违反基础轨道契约。
2. hook 注入后失败：检查扩展 Dialect 是否加入允许集合。
3. `validate_post_hook()` 失败：后端扩展仍不满足最终契约。

完整白名单尚未发布，请记录违规 Op、轨道、验证阶段和最小 IR，并交由维护者确认。

## 6. Launcher 参数或运行时错误

检查：

- 框架参数与用户 Kernel 参数的切分位置。
- grid 三个维度的读取。
- Driver target 与 entry point 名称。
- 编译元数据到 Launcher 的传递。
- Event、Stream 和同步实现。

先用无参数或少参数的最小 Kernel 验证加载和启动，再逐步增加参数类型。

## 7. 哪些测试不需要完整 LLVM

当前 README 说明 `python/triton_anchor/tests/` 中的纯 Python 单元测试不依赖完整 C++ 构建：

```bash
pytest python/triton_anchor/tests/ -v --tb=short
```

完整冒烟和端到端编译仍需要正确的 LLVM/MLIR 环境：

```bash
python3 tests/test_smoke.py
```

## 问题报告最小清单

- [ ] triton-anchor 与 Triton 子模块提交 SHA
- [ ] LLVM 提交与构建参数
- [ ] Python、CMake、Ninja 版本
- [ ] 后端包、SDK、驱动版本
- [ ] 最小复现 Kernel 或 IR
- [ ] 失败 stage 与完整日志
- [ ] 期望行为和实际行为

---

**文档维护**

- 预期权威来源：`docs/troubleshooting.md`
- 当前可验证来源：[docs/build.md](https://github.com/RACE-org/triton-anchor/blob/main/docs/build.md)、[docs/custom_backend.md](https://github.com/RACE-org/triton-anchor/blob/main/docs/custom_backend.md)
- 同步状态：来源待合入；当前提供基于现有文档的诊断入口
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
- 本页定位：构建、发现、编译与运行问题的首轮分诊
