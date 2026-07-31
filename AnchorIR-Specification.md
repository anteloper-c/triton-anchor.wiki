# AnchorIR 规范

> [!WARNING]
> **来源待合入**：规划中的权威文档 `docs/anchor_ir_spec.md` 当前尚未出现在 `main` 分支。本页只整理 README 已公开的高层契约，不定义完整 Op 白名单、版本策略或扩展规则。

## AnchorIR 是什么

AnchorIR 是 triton-anchor 的双轨统一输出契约。所有从 TTIR 到硬件感知 IR 的转换，无论采用 Linalg 路径还是 TritonGPU 路径，都应接受 AnchorIR 契约管理。

它解决三个协作问题：

1. **统一边界**：明确共性前端输出到什么层次。
2. **多轨共存**：允许不同计算范式选择适合自己的 IR 轨道。
3. **扩展受控**：硬件后端注入扩展 Op 后仍需经过契约验证。

## 双轨模型

| 轨道 | 面向场景 | README 中已确认的输出形态 |
| --- | --- | --- |
| Linalg Track | Tensor Processor、RISC-V 矩阵扩展等 | Linalg + Extensions IR |
| TritonGPU Track | SIMT/GPGPU | TritonGPU IR |

`ComputeParadigm` 与 `AnchorIRTrack` 相互解耦。硬件能力声明负责表达计算范式，轨道选择负责表达前端输出契约；具体组合由后端根据硬件特性确定。

## 两阶段验证

```text
Adapter 输出
    │
    ▼
validate_pre_hook()       基础白名单验证
    │
    ▼
on_anchor_ir_ready()      后端 Hook 注入
    │
    ▼
validate_post_hook()      基础 + 扩展白名单验证
```

README 已确认以下公开概念：

- `AnchorIRTrack.LINALG`
- `AnchorIRTrack.TRITON_GPU`
- `AnchorIRValidator.validate_pre_hook()`
- `AnchorIRValidator.validate_post_hook()`
- 后端扩展 dialect 可通过 post-hook 阶段的扩展集合接受验证

## 当前可依赖与不可依赖的信息

| 可以依赖 | 尚不能作为规范依赖 |
| --- | --- |
| AnchorIR 采用双轨契约 | 每条轨道的完整 Op 白名单 |
| 验证分为 hook 前后两个阶段 | Dialect/Op 的版本化与废弃策略 |
| Linalg 和 TritonGPU 均受契约管理 | 未合入文档中的错误码和诊断格式 |
| 后端扩展也需要验证 | 跨版本兼容承诺 |

## 待权威文档补齐

权威规范合入后，本页应更新并链接以下章节，而不是复制全部内容：

- 术语和目标
- Linalg Track 白名单
- TritonGPU Track 白名单
- 两阶段验证算法
- 扩展 dialect 注册约束
- 违规诊断与示例
- 规范版本和兼容政策

继续了解实现入口可查看仓库 README 的 API 参考；开发 Adapter 请转到[Adapter 开发](Adapter-Development)。

---

**文档维护**

- 预期权威来源：`docs/anchor_ir_spec.md`
- 当前可验证来源：[README.md](https://github.com/RACE-org/triton-anchor/blob/main/README.md)
- 同步状态：来源待合入；当前仅提供已验证概览
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
- 本页定位：AnchorIR 规范的 Wiki 索引与状态入口
