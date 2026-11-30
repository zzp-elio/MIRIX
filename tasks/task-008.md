---
id: task-008
title: Frame Unicode 元数据与引号覆盖
status: done
depends_on: [task-006]
created: 2026-11-30
---

## 目标
保留中文角色和字面量 Key；识别明确的成对 Unicode 引号。测试独立的事实身份、字面量冲突优先级、英文兼容。

## 验收
按 [已批准的 task-006 方案](../docs/research/v7-chinese-memory-investigation.md) 实施、隔离测试并独立提交。记录实际 SHA、验证证据及限制。

## 边界
沿用 PR #158 与既有英文合同。实现提交留在 `codex/v7-chinese-retrieval`，本卡仅用于管理分支。

- `bbef984`，Frame 标签与明确引号覆盖。60 项定向测试和文件级 Ruff 通过。
