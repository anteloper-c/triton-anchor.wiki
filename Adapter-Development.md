# Adapter 开发指南

> [!WARNING]
> **来源待合入**：规划中的权威文档 `docs/custom_adapter.md` 当前尚未出现在 `main` 分支。本页仅给出 README 已确认的 Adapter 边界和开发前检查项，不替代接口规范。

## Adapter 位于哪里

Adapter 位于 TTIR 公共优化与 AnchorIR 验证之间，负责把前端 IR 转换到选定的硬件感知轨道：

```text
TTIR 公共优化
      │
      ▼
Adapter.convert()
      │
      ├─ Linalg Adapter → Linalg + Extensions
      └─ TritonGPU 路径 → TritonGPU IR
      │
      ▼
AnchorIR 两阶段验证
```

## README 已确认的接口类型

| 接口或实现 | 集成方式 | 适用场景 |
| --- | --- | --- |
| `ILinalgOptAdapter` | 子进程调用 `opt` | 需要隔离 LLVM/C++ ABI 的外部工具链 |
| `ILinalgPybindAdapter` | Python 进程内 Pybind | 需要低开销调用、ABI 已受控的场景 |
| `TritonLinalgAdapter` | Pybind | 使用 triton-linalg pass 管线 |
| `TritonSharedAdapter` | 子进程 | 使用 triton-shared 工具链 |
| `HybridAdapter` | 混合 | 组合不同转换策略 |

上表来自当前 README 的架构描述；构造函数、方法签名、错误协议和注册细节需等待权威文档确认。

## 选型原则

优先从部署约束而不是代码量出发：

| 决策问题 | 倾向子进程 Adapter | 倾向 Pybind Adapter |
| --- | --- | --- |
| LLVM 版本可能与主进程不同 | 是 | 否 |
| 需要进程级崩溃隔离 | 是 | 否 |
| 对转换调用延迟敏感 | 否 | 是 |
| 工具链只提供 CLI | 是 | 否 |
| 已有稳定的 Python 绑定 | 否 | 是 |

## 开发前检查

- [ ] 已确定 `ComputeParadigm` 与 `AnchorIRTrack`。
- [ ] 已明确输入 TTIR 的前置 pass 假设。
- [ ] 已明确输出属于 Linalg 还是 TritonGPU 契约。
- [ ] 已评估 LLVM/MLIR ABI 是否可与主进程共存。
- [ ] 已定义转换失败时的诊断信息和退出行为。
- [ ] 已准备最小合法输入、非法输入和扩展 Op 测试样例。

## 预期开发流程

以下流程是根据当前架构整理的接入顺序，不包含尚未公开的接口细节：

1. 选择 Adapter 基类与进程模型。
2. 实现 TTIR 到目标轨道 IR 的转换入口。
3. 注册或加载转换所需的 Dialect 与 pass。
4. 将 Adapter 输出交给 `validate_pre_hook()`。
5. 执行后端 `on_anchor_ir_ready` hook。
6. 将扩展集合交给 `validate_post_hook()`。
7. 覆盖转换成功、工具失败、非法 IR 和超时等测试。

## 待权威文档补齐

- Adapter 接口的完整方法签名
- registry 的注册和发现协议
- 子进程 stdin/stdout 与超时约定
- Pybind 生命周期和线程安全要求
- IR 序列化格式
- 错误类型、诊断字段和日志级别
- 自定义 Adapter 的最小可运行示例

后端如何消费 Adapter 输出，请继续阅读[后端接入全流程](Backend-Integration-Guide)。

---

**文档维护**

- 预期权威来源：`docs/custom_adapter.md`
- 当前可验证来源：[README.md](https://github.com/RACE-org/triton-anchor/blob/main/README.md)
- 同步状态：来源待合入；当前仅提供已验证概览
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
- 本页定位：Adapter 选型与开发入口
