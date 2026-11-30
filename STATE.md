# MIRIX 开源贡献 · STATE

仅用于个人 Fork 的 contribution-tracking 分支。不要合并、cherry-pick 或包含此分支于任何上游 PR。上游 main 保持同步，实际代码 PR 使用独立修复分支。

## 当前焦点（2026-11-30）

已按用户授权扩充上游 [PR #158](https://github.com/Mirix-AI/MIRIX/pull/158)，保留 `Fixes #157` 及原来源分支。`zzp-elio/MIRIX:codex/v7-unicode-anchors` 已 fast-forward 至 `f6bee8f9b73278ced46fee1aba363eb67cdb6bdf`，向 `Mirix-AI/MIRIX:main` 提交 6 个独立提交和 20 个代码及测试文件。已更新标题、英文正文并[说明范围变化](https://github.com/Mirix-AI/MIRIX/pull/158#issuecomment-7273823960)。

PR 仍开放，`license/cla` 已通过。[Tests](https://github.com/Mirix-AI/MIRIX/actions/runs/46387769150) 为 `action_required`，未启动测试 job。task-005 仍等待上游维护者反馈及 CI。实现与验收见[隔离记录](docs/research/v7-chinese-memory-implementation.md)和[英文维护者说明](docs/research/v7-unicode-memory-maintainer-notes.md)。

## 任务索引

- [task-001](tasks/task-001.md) | done | V7 Unicode 缺陷调查与隔离复现
- [task-002](tasks/task-002.md) | done | V7 Unicode Anchor 修复与隔离验收
- [task-003](tasks/task-003.md) | done | 独立审查与提交前收口
- [task-004](tasks/task-004.md) | done | 发布上游 Issue 与 PR
- [task-005](tasks/task-005.md) | blocked | 上游审查与反馈跟进
- [task-006](tasks/task-006.md) | done | 中文图检索适配调研与质量验证
- [task-007](tasks/task-007.md) | todo | PalBot 使用修复版与历史派生图恢复评估
- [task-008](tasks/task-008.md) | done | Frame Unicode 元数据与引号覆盖
- [task-009](tasks/task-009.md) | done | V7 中文超图检索
- [task-010](tasks/task-010.md) | done | 中文关键词检索与联合验收
- [task-011](tasks/task-011.md) | done | 中文兼容性提交前边界复核

用户已授权 task-006 的调研。task-007 仍待确认，正式数据与部署不在本轮范围。详见 AGENTS.md。
