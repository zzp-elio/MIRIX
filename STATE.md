# MIRIX 开源贡献 · STATE

仅用于个人 Fork 的 contribution-tracking 分支。不要合并、cherry-pick 或包含此分支于任何上游 PR。上游 main 保持同步，实际代码 PR 使用独立修复分支。

## 当前焦点（2026-11-29）

首个 PR 修复 V7 写入的 Unicode 实体名称。已在上游发布 [Issue #157](https://github.com/Mirix-AI/MIRIX/issues/157) 和 [PR #158](https://github.com/Mirix-AI/MIRIX/pull/158)，两者均为 open。PR 从 Fork 的 `codex/v7-unicode-anchors` 提交 [662f79d](https://github.com/zzp-elio/MIRIX/commit/662f79d165860f112c5a0f865bfd3e6833bf594d) 指向上游 `main` 的发布基线 [9077e4b](https://github.com/Mirix-AI/MIRIX/commit/9077e4b229dd8f61c5703b431a97788c6b61acfb)。task-004 已完成。task-005 等待维护者反馈，CLA 待贡献者签署，Tests 为 `action_required`。

## 任务索引

- [task-001](tasks/task-001.md) | done | V7 Unicode 缺陷调查与隔离复现
- [task-002](tasks/task-002.md) | done | V7 Unicode Anchor 修复与隔离验收
- [task-003](tasks/task-003.md) | done | 独立审查与提交前收口
- [task-004](tasks/task-004.md) | done | 发布上游 Issue 与 PR
- [task-005](tasks/task-005.md) | doing | 上游审查与反馈跟进
- [task-006](tasks/task-006.md) | todo | 中文图检索适配调研与质量验证
- [task-007](tasks/task-007.md) | todo | PalBot 使用修复版与历史派生图恢复评估

006/007 是后续调研与部署评估，须由用户另行确认启动，非首个 PR 依赖；维护者审查期间可讨论后续方向。详见 AGENTS.md。
