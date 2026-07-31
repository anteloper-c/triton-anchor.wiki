# FAQ

## triton-anchor 与上游 Triton 是什么关系？

triton-anchor 在上游 Triton 基础上扩展共性编译前端，使同一套前端能够面向非 NVIDIA GPU 等多类硬件。仓库中的 `triton/` 作为子模块提供上游核心；扩展通过 Adapter、AnchorIR 和后端插件完成。

## triton-anchor 的“前端”边界在哪里？

输入是 `@triton.jit` Python 函数，输出是硬件感知但非最终硬件二进制的 IR，例如 TritonGPU IR 或 Linalg + Extensions IR。

项目负责 DSL 解析、TTIR 生成和优化、指针分析、tiling 决策及计算原语匹配；硬件指令选择、寄存器分配和最终二进制生成属于 out-of-tree 后端。

## 我需要自己编写 Triton Kernel 吗？

通常不需要。triton-anchor 负责编译已有 Triton Kernel，例如 FlagGems 算子库提供的实现；它本身不负责 PyTorch 算子注册或业务算子开发。

## 我的后端应选择 Linalg 还是 TritonGPU Track？

- SIMT 架构 GPU，具有 thread/warp/shared-memory 模型：通常选择 TritonGPU Track。
- Tensor Processor、NPU 或 RISC-V 矩阵扩展：通常选择 Linalg Track。

`ComputeParadigm` 与 `AnchorIRTrack` 是解耦的，最终选择仍需结合硬件编程模型和[AnchorIR 规范](AnchorIR-Specification)。

## AnchorIR 为什么需要两阶段验证？

第一阶段检查 Adapter 的基础输出；后端 Hook 注入扩展 Op 后，第二阶段再检查基础与扩展白名单。这样既允许硬件扩展，也避免扩展绕过公共契约。

## 如何为新的芯片创建后端？

核心步骤是：

1. 创建独立 Python 包。
2. 在 `pyproject.toml` 中注册 `triton.backends` entry point。
3. 导出继承 `BaseBackend` 的 `compiler_cls`。
4. 导出继承 `DriverBase` 的 `driver_cls`。
5. 声明硬件能力和 AnchorIR Track。
6. 完成发现、编译和执行测试。

完整流程见[后端接入全流程](Backend-Integration-Guide)。

## 为什么后端要作为独立包？

独立包可以隔离硬件 SDK、运行时依赖和 C++ ABI，并允许各后端独立发布、测试和维护，不需要修改 triton-anchor 核心。

## 编译最后一个 stage 可以返回产物路径吗？

不可以。当前后端指南明确要求最后一个 stage 返回 `bytes`，Triton 缓存系统会接管字节流。文件路径等信息可通过元数据传递给 Launcher，但不能代替返回值。

## 不安装完整 LLVM 能运行测试吗？

可以运行 `python/triton_anchor/tests/` 中的纯 Python 单元测试：

```bash
pytest python/triton_anchor/tests/ -v --tb=short
```

完整冒烟测试、C++ 绑定、MLIR Dialect 和端到端编译需要正确的 LLVM/MLIR 环境。

## LLVM 应该选择哪个版本？

读取当前仓库 `triton/cmake/llvm-hash.txt`，使用其中锁定的提交。不要只依据 LLVM 大版本进行匹配。参阅[快速开始](Getting-Started)和[兼容性矩阵](Compatibility-Matrix)。

## Wiki 与仓库 `docs/` 谁是事实来源？

仓库 `docs/` 是权威来源，Wiki 是入口导航和摘要层。新的规范、兼容数据、案例和排障结论应先进入主仓库，再更新 Wiki 链接和摘要。

## 找不到答案怎么办？

先执行[常见问题排查](Troubleshooting)中的环境采集和分诊步骤。如果需要报告问题，应附带最小复现、版本组合、失败阶段和完整日志。

---

**文档维护**

- 权威来源：[README.md FAQ](https://github.com/RACE-org/triton-anchor/blob/main/README.md)
- 同步状态：已根据 README FAQ 与现有构建/后端文档扩展（2026-07-31）
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
- 本页定位：高频项目边界和接入问题
