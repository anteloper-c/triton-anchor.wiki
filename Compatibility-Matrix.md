# 版本兼容性矩阵

> [!WARNING]
> **来源待合入**：规划中的权威文档 `docs/compatibility_matrix.md` 当前尚未出现在 `main` 分支。以下内容只是 README 和构建指南可验证的环境基线，不构成正式版本兼容承诺。

## 当前可验证的环境基线

| 组件 | 基线或选择方式 | 来源说明 |
| --- | --- | --- |
| Python | 3.9+；README 推荐 3.10 | 项目快速开始 |
| CMake | 3.20+ | 项目快速开始 |
| Ninja | 1.10+ | 项目快速开始 |
| pybind11 | 2.10+ | 项目快速开始 |
| LLVM/MLIR | 读取 `triton/cmake/llvm-hash.txt` | 必须与当前 Triton 子模块对齐 |
| Linux | 构建指南推荐 Ubuntu 24.04 | 推荐环境，不等同于唯一支持平台 |
| Triton | 仓库 `triton/` 子模块所固定版本 | 不应自行替换为任意上游版本 |

## 版本选择原则

1. **以仓库锁定为准**：Triton 子模块与 `llvm-hash.txt` 是当前构建的直接依据。
2. **不要只比较大版本**：LLVM/MLIR 的具体提交差异可能影响 C++ API 和 Dialect。
3. **后端单独记录 SDK**：每个 out-of-tree 后端需要记录自己的驱动、SDK、固件和运行时版本。
4. **通过测试确认组合**：兼容矩阵中的每一行都应对应可重复的 CI 或验收记录。

## 正式矩阵应采用的结构

来源文档合入后，建议每个已验证组合至少记录：

| triton-anchor | Triton 提交 | LLVM 提交 | Python | 操作系统 | 后端/SDK | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 待发布 | 待发布 | 待发布 | 待发布 | 待发布 | 待发布 | 待验证 |

状态值建议限定为：

- **支持**：进入常规 CI 或发布验收。
- **受限支持**：已知存在明确限制，并有文档说明。
- **不支持**：已验证无法工作。
- **未验证**：不能据此作兼容承诺。

## 接入者应记录的本地信息

遇到兼容性问题时，先保存以下输出：

```bash
python3 --version
cmake --version
ninja --version
git submodule status triton
cat triton/cmake/llvm-hash.txt
```

同时记录：

- triton-anchor 提交 SHA
- 后端包版本与提交 SHA
- LLVM 构建目录对应的提交
- 硬件 SDK、驱动和固件版本
- 失败阶段与最小复现 Kernel

构建异常请转到[常见问题排查](Troubleshooting)。

---

**文档维护**

- 预期权威来源：`docs/compatibility_matrix.md`
- 当前可验证来源：[README.md](https://github.com/RACE-org/triton-anchor/blob/main/README.md)、[docs/build.md](https://github.com/RACE-org/triton-anchor/blob/main/docs/build.md)
- 同步状态：来源待合入；当前仅列出环境基线
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
- 本页定位：兼容信息的索引、状态和采集模板
