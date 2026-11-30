---
id: task-009
title: V7 中文超图检索
status: done
depends_on: [task-008]
created: 2026-11-30
---

## 目标
精确名称、别名、谓词、证据重排、明确日期及结构化角色。验证 Graph-only 的实际 ID 和引用，以及别名查找成本。

## 验收
按 [已批准的 task-006 方案](../docs/research/v7-chinese-memory-investigation.md) 实施、隔离测试并独立提交。记录实际 SHA、验证证据及限制。

## 边界
沿用 PR #158 与既有英文合同。实现提交留在 `codex/v7-chinese-retrieval`，本卡仅用于管理分支。

- `428bdaa`，相关回归纳入最终 312 项定向验证。真实 Neo4j/PG 对照中，Graph-only 找回六个原中文样本及三个新增自然问句的目标事实和原始引用。实体 Key 查询固定 37 次 DB hit。别名回查按用户范围从 1,000 到 50,000 个 Anchor 线性增长，详见统一验收报告。

- task-011 复核并修复 Han 紧邻英文完整名称，以及精确种子后的“买”“住”关系。 最终证据见 [task-011](task-011.md)。
