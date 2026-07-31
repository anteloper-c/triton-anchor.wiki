# triton-anchor Wiki

> [!IMPORTANT]
> **项目定位**：triton-anchor 是面向多款芯片的共性编译前端，在统一的 Triton 编译前端中，以插件化方式支持 RISC-V Matrix、RISC-V Tensor 与 SIMT/GPGPU 等不同计算架构。

## 从这里开始

triton-anchor 接收 `@triton.jit` Kernel，将 Triton DSL 经由 TTIR 优化和 AnchorIR 契约管理，转换为硬件感知 IR；硬件相关的指令选择、寄存器分配与二进制生成由各 out-of-tree 后端完成。

| 我想要…… | 推荐入口 | 预计阅读时间 |
| --- | --- | ---: |
| 第一次构建并验证项目 | [快速开始](Getting-Started) | 10 分钟 |
| 接入新的芯片后端 | [后端接入全流程](Backend-Integration-Guide) | 20 分钟 |
| 了解 AnchorIR 双轨契约 | [AnchorIR 规范](AnchorIR-Specification) | 8 分钟 |
| 开发或选择 Linalg Adapter | [Adapter 开发](Adapter-Development) | 10 分钟 |
| 查询版本与环境要求 | [兼容性矩阵](Compatibility-Matrix) | 5 分钟 |
| 定位构建或运行问题 | [常见问题排查](Troubleshooting) | 8 分钟 |

## 编译链路

```text
PyTorch / FlagGems
        │  @triton.jit kernel
        ▼
Triton DSL → TTIR → 公共优化管线
        │
        ├─ Linalg Track ──────→ Linalg + Extensions IR
        │
        └─ TritonGPU Track ───→ TritonGPU IR
                  │
                  ▼
          AnchorIR 两阶段验证
                  │
                  ▼
      out-of-tree 硬件后端 → 二进制
```

AnchorIR 是双轨统一输出契约。它让不同计算范式复用公共前端，同时把硬件专用代码生成保留在独立后端中。

## 文档导航

| 页面 | 内容 | 当前状态 |
| --- | --- | --- |
| [快速开始](Getting-Started) | 环境准备、构建、安装、验证与下一步 | 已根据现有文档提炼 |
| [AnchorIR 规范](AnchorIR-Specification) | 双轨契约与两阶段验证概览 | 来源待合入 |
| [后端接入全流程](Backend-Integration-Guide) | 插件注册、编译器、驱动与验收清单 | 已根据现有文档提炼 |
| [Adapter 开发](Adapter-Development) | Adapter 边界、选型与开发入口 | 来源待合入 |
| [兼容性矩阵](Compatibility-Matrix) | 当前可验证的环境基线与未来矩阵 | 来源待合入 |
| [四家接入经验](Integration-Case-Studies) | 接入案例的统一记录框架 | 来源待合入 |
| [常见问题排查](Troubleshooting) | 构建、发现、编译与运行诊断入口 | 部分内容可用 |
| [FAQ](FAQ) | 项目边界、轨道选择、测试与接入问答 | 已根据 README 提炼 |
| [贡献指南](Contributing) | 贡献流程与文档协作约定 | 部分内容可用 |
| [版本变更记录](Changelog) | 发布与兼容性变更入口 | 来源待合入 |

## 核心边界

| triton-anchor 负责 | triton-anchor 不负责 |
| --- | --- |
| Triton DSL 到硬件感知 IR | 编写 Triton Kernel |
| TTIR 公共优化与转换 | 注册 PyTorch 算子 |
| AnchorIR 契约验证 | 生成目标硬件二进制 |
| Adapter 与后端扩展接口 | 实现硬件运行时驱动 |

## Wiki 维护规则

1. **仓库文档是事实来源**：新增规范、兼容信息和案例优先提交到主仓库 `docs/`。
2. **Wiki 是导航索引层**：只维护概述、任务入口、接入清单和指向权威文档的链接。
3. **缺失信息不推断**：来源文件尚未合入时，页面必须显示“来源待合入”，不得补写未经维护者确认的数据。
4. **变更同步可追踪**：更新 Wiki 时在提交说明中标注对应主仓库 PR、提交或版本。

## 项目链接

- [Wiki 所在仓库](https://github.com/anteloper-c/triton-anchor)
- [上游项目仓库](https://github.com/RACE-org/triton-anchor)
- [构建与环境配置指南](https://github.com/RACE-org/triton-anchor/blob/main/docs/build.md)
- [自定义硬件后端指南](https://github.com/RACE-org/triton-anchor/blob/main/docs/custom_backend.md)
- [路线图](https://github.com/RACE-org/triton-anchor/blob/main/ROADMAP.md)
- [安全策略](https://github.com/RACE-org/triton-anchor/blob/main/SECURITY.md)

---

**文档维护**

- 权威来源：[README.md](https://github.com/RACE-org/triton-anchor/blob/main/README.md)
- 同步状态：已基于 `main` 分支公开内容提炼（2026-07-31）
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
- 本页定位：Wiki 首页与协作知识库导航
