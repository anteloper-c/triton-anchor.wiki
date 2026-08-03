# Backend-Integration-Guide

triton-anchor 的硬件后端以独立 Python 包存在，通过 `entry_points` 被 Triton 自动发现，不需要修改 Triton 或 triton-anchor 源码。

完整的项目结构、接口定义和代码示例请直接阅读[自定义硬件后端指南](https://github.com/RACE-org/triton-anchor/blob/main/docs/custom_backend.md)。

## 接入流程

现有后端指南包含以下步骤：

1. 建立独立后端包，包含 `compiler.py`、`driver.py` 和测试。
2. 在 `pyproject.toml` 的 `triton.backends` entry point 中注册后端。
3. 在包入口导出 `compiler_cls` 和 `driver_cls`。
4. 实现继承 `BaseBackend` 的编译器后端，并通过 `add_stages()` 定义编译管线。
5. 实现继承 `DriverBase` 的运行时驱动、Launcher 和设备接口。
6. 添加后端发现与运行时冒烟测试。

## 最小接入检查

- [ ] 后端作为独立 Python 包维护。
- [ ] 已注册 `[project.entry-points."triton.backends"]`。
- [ ] 包入口已导出 `compiler_cls` 和 `driver_cls`。
- [ ] 编译器后端实现目标识别、选项解析、元数据和编译 stages。
- [ ] 最后一个编译 stage 返回 `bytes`。
- [ ] 运行时驱动实现 Launcher 和所需设备接口。
- [ ] 后端发现与冒烟测试通过。

---

**文档维护**

- 权威来源：[docs/custom_backend.md](https://github.com/RACE-org/triton-anchor/blob/main/docs/custom_backend.md)
- 同步状态：已基于 `main` 分支公开内容整理（2026-08-03）
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
- 本页定位：现有后端接入文档的流程索引
