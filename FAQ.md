# FAQ

以下内容整理自项目 README 的 FAQ。完整上下文请查看[README.md](https://github.com/RACE-org/triton-anchor/blob/main/README.md#11-faq)。

## triton-anchor 与上游 Triton 的关系是什么？

triton-anchor 在上游 Triton 的基础上扩展编译前端，使其支持非 GPU 硬件。`triton/` 目录以子模块方式包含上游 Triton 核心，项目通过 Adapter 和 Plugin 机制扩展。

## 我需要自己写 Triton Kernel 吗？

不需要。triton-anchor 负责编译已有 Triton Kernel，例如 FlagGems 提供的 Kernel，不负责算子编写。

## 我的硬件后端使用 Linalg Track 还是 TritonGPU Track？

- SIMT 架构 GPU 通常使用 TritonGPU Track。
- Tensor Processor 或 RISC-V 矩阵扩展通常使用 Linalg Track。
- `ComputeParadigm` 与 `AnchorIRTrack` 解耦，应根据硬件特性选择。

## 不安装 LLVM 也能运行测试吗？

可以运行 `python/triton_anchor/tests/` 下的纯 Python 单元测试；端到端测试需要完整构建环境。

```bash
pytest python/triton_anchor/tests/ -v --tb=short
```

## 如何为新的芯片创建后端？

请查看[后端接入全流程](Backend-Integration-Guide)或直接阅读[自定义硬件后端指南](https://github.com/RACE-org/triton-anchor/blob/main/docs/custom_backend.md)。

---

**文档维护**

- 权威来源：[README.md FAQ](https://github.com/RACE-org/triton-anchor/blob/main/README.md#11-faq)
- 同步状态：已基于 `main` 分支 README FAQ 整理（2026-08-03）
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
- 本页定位：README FAQ 导航
