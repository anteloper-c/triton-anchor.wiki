# 贡献指南

> [!WARNING]
> **来源待合入**：规划中的根目录 `CONTRIBUTING.md` 当前尚未出现在 `main` 分支。本页整理 README 已公开的基础流程；完整签署、评审和发布政策需等待权威文件。

## 我们欢迎的贡献

| 类型 | 典型内容 |
| --- | --- |
| Bug 修复 | 修复前端、Adapter、验证器或测试问题 |
| 新功能 | 公共优化、接口能力或诊断增强 |
| 文档改进 | 修复错误、增加示例、同步 Wiki |
| 测试补充 | 单元测试、回归测试、端到端覆盖 |
| 新后端 | 独立 out-of-tree 后端及其接入材料 |

## 基础开发流程

```bash
# 1. Fork 并克隆，包括子模块
git clone --recurse-submodules https://github.com/<your-account>/triton-anchor.git
cd triton-anchor

# 2. 创建功能分支
git checkout -b feature/your-feature-name

# 3. 开发并添加测试

# 4. 执行检查
pytest python/triton_anchor/tests/ -v
ruff check python/ tests/
ruff format --check python/ tests/

# 5. 推送并提交 Pull Request
git push origin feature/your-feature-name
```

## 当前 README 中的代码要求

- 新增 Python 代码应包含类型标注。
- 公共 API 使用 Google 风格 docstring。
- 新功能必须附带单元测试。
- 使用 Ruff 执行 lint 和格式检查。

## 文档贡献规则

1. 规范、接口、兼容数据和案例首先提交到主仓库。
2. 同一个 PR 中更新受影响的 README 或 `docs/` 导航。
3. Wiki 仅同步摘要、页面状态和权威链接。
4. 缺失的来源文件不得用未经确认的 Wiki 内容替代。
5. 文档示例应标明前置环境，并尽量提供可执行验证命令。

## Wiki 变更检查清单

- [ ] 权威文档已经合入或在同一变更中提交。
- [ ] 页面摘要没有复制大段主仓库内容。
- [ ] 所有内部 Wiki 链接可解析。
- [ ] 外部链接指向稳定的仓库路径。
- [ ] 页面状态、同步日期和维护责任人已更新。
- [ ] 兼容、性能和厂商信息有可验证来源。
- [ ] 本地渲染与链接校验通过。

## 后端贡献的额外要求

- 后端以独立包维护并注册 entry point。
- 记录 triton-anchor、Triton、LLVM 和硬件 SDK 组合。
- 至少提供发现测试、编译测试和最小执行测试。
- 明确自定义 Dialect、Hook 和 AnchorIR 扩展范围。

详见[后端接入全流程](Backend-Integration-Guide)。

## 权威文件待补充的政策

- Developer Certificate of Origin 或 CLA
- Commit 与 PR 标题规范
- 必需评审人数和 CODEOWNERS
- 分支与发布策略
- 安全漏洞的私下报告流程
- 第三方代码与许可证审查

在 `CONTRIBUTING.md` 合入前，上述事项应由仓库维护者逐项确认。

---

**文档维护**

- 预期权威来源：`CONTRIBUTING.md`
- 当前可验证来源：[README.md 参与贡献](https://github.com/RACE-org/triton-anchor/blob/main/README.md)
- 同步状态：来源待合入；当前提供 README 已公开的基础流程
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
- 本页定位：贡献者入口与文档协作约定
