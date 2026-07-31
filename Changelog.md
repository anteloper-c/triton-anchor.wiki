# 版本变更记录

> [!WARNING]
> **来源待合入**：规划中的根目录 `CHANGELOG.md` 当前尚未出现在 `main` 分支。公开仓库当前也未提供可用的正式版本记录，因此本页不推断版本号、发布日期或变更内容。

## 当前状态

| 信息 | 状态 |
| --- | --- |
| 最新正式版本 | 尚无权威来源 |
| 发布日期 | 尚无权威来源 |
| 兼容性变更 | 尚无权威来源 |
| Breaking Changes | 尚无权威来源 |
| 迁移指南 | 尚无权威来源 |

在正式 Changelog 建立前，可通过以下入口了解开发进展，但不能把提交历史直接当作发布承诺：

- [提交历史](https://github.com/RACE-org/triton-anchor/commits/main/)
- [Pull Requests](https://github.com/RACE-org/triton-anchor/pulls)
- [项目路线图](https://github.com/RACE-org/triton-anchor/blob/main/ROADMAP.md)

## 建议的记录格式

```markdown
## [Unreleased]

### Added
- ...

### Changed
- ...

### Fixed
- ...

### Deprecated
- ...

### Removed
- ...

## [x.y.z] - YYYY-MM-DD
...
```

每个发布条目至少应说明：

- 用户可见的新功能和修复
- AnchorIR、Adapter 或后端接口变化
- Triton 与 LLVM 锁定版本变化
- Breaking Changes 与迁移步骤
- 已知限制
- 对应标签、提交和兼容矩阵

## Wiki 同步规则

正式 `CHANGELOG.md` 合入后，本页只保留：

1. 最新版本摘要。
2. Breaking Changes 快速入口。
3. 最近版本到仓库 Changelog 锚点的链接。
4. [兼容性矩阵](Compatibility-Matrix)和迁移文档入口。

不在 Wiki 中维护第二份完整变更历史。

---

**文档维护**

- 预期权威来源：`CHANGELOG.md`
- 当前可验证来源：[仓库 main 分支](https://github.com/RACE-org/triton-anchor)
- 同步状态：来源待合入；当前不提供未经确认的版本信息
- 维护责任人：`anteloper-c/triton-anchor Maintainers`
- 本页定位：发布与 Breaking Changes 导航入口
