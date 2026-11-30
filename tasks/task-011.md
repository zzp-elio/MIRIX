---
id: task-011
title: 中文兼容性提交前边界复核
status: done
depends_on: [task-009, task-010]
created: 2026-11-30
---

## 目标

按用户批准的三项范围复现中文行文中的 ASCII 实体边界、显式 Anchor 附近的单字谓词和单字关键词，实施可验证的最小修复。

## 验收

运行定向及隔离数据库回归，记录最终 SHA、限制和英文维护者说明。保留 PR #158 的原有回归、现有索引及依赖。上游发布待用户另行确认。

## 收口结果

- [`f6bee8f`](https://github.com/zzp-elio/MIRIX/commit/f6bee8f9b73278ced46fee1aba363eb67cdb6bdf)。混合问句允许完整英文名称紧邻 Han 字符，保留 Latin、数字及连接符的边界保护。真实 Graph-only 在向量种子错配时找回 Python 记忆及 MIRIX 的对应引用。
- 单字谓词只支持“买”和“住”的少量紧邻精确种子的写法。按种子向 Neo4j 传入对应谓词，继续校验引用存活。实测正确引用分别为 `buy` 与 `live`，“记住”“住院”“买卖”不触发。
- 单个 Han 关键词按字符召回，PostgreSQL、SQLite 和技能 BM25 均已验证。修正单字验收触发的 Knowledge Vault 严格分支重复行。双字和长词继续按既有 Han 相邻单元匹配。
- 定向 330 通过，包含 #158 的 154 项。真实 PostgreSQL 关键词 7 项、技能 19 项通过。与 `96d4b89` 对照未新增 Ruff 或 Pyright 诊断。未跑全量，沿用上一轮已记录的性能数据。
- [英文维护者说明](../docs/research/v7-unicode-memory-maintainer-notes.md)，包含完整 diff、最小复现、实际结果和限制。未发布上游 Issue 或 PR。

## 上游发布记录（2026-11-30）

- 用户授权扩充现有 [PR #158](https://github.com/Mirix-AI/MIRIX/pull/158)。最终 `f6bee8f9b73278ced46fee1aba363eb67cdb6bdf` 已通过 fast-forward 推送至原来源分支，英文说明已成为 PR 正文，另发表了[范围变更评论](https://github.com/Mirix-AI/MIRIX/pull/158#issuecomment-7273823960)。发布验收见 [task-004](task-004.md)，后续上游评审和 CI 见 [task-005](task-005.md)。
