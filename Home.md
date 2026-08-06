# Triton Anchor Wiki

## 项目简介

triton-anchor 是面向多款芯片的共性编译前端，在统一的 Triton 编译前端中，以插件化方式支持 RISC-V Matrix、RISC-V Tensor 和 SIMT/GPGPU 等计算架构。

triton-anchor 基于上游 Triton 处理 `@triton.jit` Kernel，当前提供统一的 TTIR 优化管线、TTIR 到 Linalg 的转换 Adapter、硬件能力描述和 AnchorIR 合规性验证，为 out-of-tree 硬件后端生成硬件感知 IR 提供公共前端基础。PyTorch 算子注册与 Triton Kernel 编写由 FlagGems 等算子库负责；硬件指令选择、寄存器分配、二进制生成和运行时驱动由各硬件后端负责。

AnchorIR 是 triton-anchor 定义的双轨统一输出契约，用于管理 Linalg 与 TritonGPU 两条转换路径的输出。项目的详细边界、架构和编译流程请阅读[项目 README](https://github.com/anteloper-c/triton-anchor/blob/main/README.md)。

## 快速导航

| 页面 | 简介 | 状态 |
| --- | --- | --- |
| [Getting-Started](Getting-Started) | 构建、安装与验证 | 基于 `build.md` + `custom_backend.md` 整合 |
| [Triton-Upgrade-Guide](https://github.com/anteloper-c/triton-anchor/blob/main/docs/upgrade_triton.md) | 升级上游 Triton 版本 | 直接链接仓库文档 |
| [AnchorIR-Specification](https://github.com/anteloper-c/triton-anchor/blob/main/docs/anchor_ir_spec.md) | AnchorIR 规范 | 直接链接仓库文档 |
| [Adapter-Development](Adapter-Development) | Adapter 开发指南 | 文档待合入 |
| [Backend-Integration-Guide](Backend-Integration-Guide) | 自定义硬件后端接入指南 | 已同步 `docs/custom_backend.md`，接入清单待 T3.1 完成后同步 |
| [Compatibility-Matrix](Compatibility-Matrix) | 版本兼容性矩阵 | 文档待合入 |
| [Integration-Case-Studies](Integration-Case-Studies) | 接入案例 | 文档待合入 |
| [Troubleshooting](Troubleshooting) | 常见问题排查 | 文档待合入 |
| [Contributing](Contributing) | 贡献指南 | 文档待合入 |
| [Changelog](Changelog) | 版本变更记录 | 文档待合入 |
| [FAQ](FAQ) | README 中的常见问题 | 完整对应 README |

---

## Wiki 维护规范

> [!NOTE]
> - 与 [`docs/`](https://github.com/anteloper-c/triton-anchor/tree/main/docs) 目录保持同步。
> - 新文档优先写入 `docs/`，Wiki 作为导航索引层。
> - Wiki 维护责任人：[huangkang-riscv](https://github.com/huangkang-riscv)。
