---
id: task-010
title: 中文关键词检索与联合验收
status: done
depends_on: [task-009]
created: 2026-11-30
---

## 目标
覆盖 PostgreSQL、SQLite、RedisSearch 和全部相关记忆类型。分模式验证目标、错误召回、排序、权限和性能。

## 验收
按 [已批准的 task-006 方案](../docs/research/v7-chinese-memory-investigation.md) 实施、隔离测试并独立提交。记录实际 SHA、验证证据及限制。

## 边界
沿用 PR #158 与既有英文合同。实现提交留在 `codex/v7-chinese-retrieval`，本卡仅用于管理分支。

## 验收记录（2026-11-30）

- `96d4b89`。本地定向 312 项通过，真实 PostgreSQL 关键词 5 项、技能回归 19 项通过。
- [统一复审记录](../docs/research/v7-chinese-memory-implementation.md) 列出三种检索模式、引用及干扰样本、PG 性能、未做全量测试和已知边界。未发布或编辑上游 PR。

- task-011 复核并修复单个 Han 关键词，复跑真实 PostgreSQL、SQLite 和技能路径。 最终证据见 [task-011](task-011.md)。
