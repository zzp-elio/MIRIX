# MIRIX 个人贡献协作规范

本文件仅位于 contribution-tracking，不是上游 MIRIX 的 AGENTS.md。所有任务卡和审查/验收状态只在本分支维护；修复分支从 upstream/main 创建，遵循上游 CONTRIBUTING.md、CODE_STANDARDS.md 和现有测试风格。禁止把本分支合并、cherry-pick 到代码分支或提交给上游。

## 工作流

用户决定范围与公开发布授权；ChatGPT 负责调研、任务与独立审查；Codex 负责本机实施与验证。先读 STATE.md 和当前卡，必要时补源码依据；讨论批准后编码。一次一个 doing，状态 todo/doing/done/blocked；卡内状态与 STATE 索引一致。每次记录真实 SHA、测试/未验证限制及阻碍。外部 PR 反馈如实记录，不预设合并。仅新建必要的卡，不复制 PalBot 的完整管理制度。

## Git

使用 git fetch origin contribution-tracking；建议单独 worktree，避免污染编码工作树。所有管理文件只提交到 contribution-tracking；实际修复提交只包含上游需要的文件。任何向上游发布 Issue/PR 或正式库部署须得到用户明确同意。公开材料使用合成样本，不含真实记忆、凭据和私人路径。
