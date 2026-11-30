---
id: task-006
title: 中文图检索适配调研与质量验证
status: done
depends_on: []
created: 2026-11-29
---

## 目标
在 PR #158 最终提交上复核中文 Frame 写入，研究 V7 向量图召回、实体与别名、词重合及 predicate、角色、时间规则，并验证中文 BM25。用合成数据分别执行 Graph-only、Flat 和 Union。

## 验收
记录源码行号、隔离复现、基线与对照结果，以及不扩大范围的修复方案。提交用户审阅后才实施。实际修复使用独立分支，管理文件留在本分支。

## 不做
不为测试覆盖率盲目重写规则，不在正式库实验。

## 调研收口（2026-11-30）

- [独立审查与实施方案](../docs/research/v7-chinese-memory-investigation.md)，基线是仍开放的 PR #158 最终提交 `662f79d165860f112c5a0f865bfd3e6833bf594d`，上游 main 为 `9077e4b`。后续代码分支为 `codex/v7-chinese-retrieval`。
- 真实隔离 Neo4j、PostgreSQL、RedisSearch 验证确认 Frame 角色和字面量键碰撞、中文图精确召回缺陷、别名未被查询及中文关键词漏召。报告区分 Graph-only、Flat、Union，含源码位置、最小复现及对照。PR #158 原定向回归 154 通过，未跑全量。
- 完成的是调研验收。具体编码、进一步验收及如何向上游集中反馈，等待用户批准。
