# triton-anchor Wiki

triton-anchor 是面向多款芯片的共性编译前端，在统一的 Triton 编译前端中支持 RISC-V Matrix、RISC-V Tensor 和 SIMT/GPGPU 等计算架构。AnchorIR 是项目定义的双轨统一输出契约。

详细的项目边界、架构和编译流程请直接阅读[项目 README](https://github.com/RACE-org/triton-anchor/blob/main/README.md)。

## 快速导航

| 页面 | 内容 | 状态 |
| --- | --- | --- |
| [快速开始](Getting-Started) | 构建、安装与验证 | 基于现有文档整理 |
| [后端接入全流程](Backend-Integration-Guide) | 自定义硬件后端接入索引 | 基于现有文档整理 |
| [FAQ](FAQ) | README 中的常见问题 | 基于现有文档整理 |
| [AnchorIR 规范](AnchorIR-Specification) | AnchorIR 规范 | 文档待合入 |
| [Adapter 开发](Adapter-Development) | Adapter 开发指南 | 文档待合入 |
| [兼容性矩阵](Compatibility-Matrix) | 版本兼容性矩阵 | 文档待合入 |
| [四家接入经验](Integration-Case-Studies) | 接入案例 | 文档待合入 |
| [常见问题排查](Troubleshooting) | 常见问题排查 | 文档待合入 |
| [贡献指南](Contributing) | 贡献指南 | 文档待合入 |
| [版本变更记录](Changelog) | 版本变更记录 | 文档待合入 |

## 现有仓库文档

- [README.md](https://github.com/RACE-org/triton-anchor/blob/main/README.md)
- [构建与环境配置指南](https://github.com/RACE-org/triton-anchor/blob/main/docs/build.md)
- [自定义硬件后端指南](https://github.com/RACE-org/triton-anchor/blob/main/docs/custom_backend.md)
- [升级 Triton 指南](https://github.com/RACE-org/triton-anchor/blob/main/docs/upgrade_triton.md)
- [路线图](https://github.com/RACE-org/triton-anchor/blob/main/ROADMAP.md)
- [安全策略](https://github.com/RACE-org/triton-anchor/blob/main/SECURITY.md)

## 维护约定

- 新内容优先合入仓库 README 或 `docs/`。
- Wiki 只维护短摘要、导航和原文链接。
- 来源尚未合入的页面只标记“文档待合入”。

---

**文档维护**

- 权威来源：[README.md](https://github.com/RACE-org/triton-anchor/blob/main/README.md)
- 同步状态：已基于 `main` 分支公开内容整理（2026-08-03）
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
- 本页定位：Wiki 首页与文档导航
