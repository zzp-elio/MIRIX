---
id: task-007
title: PalBot 使用修复版与历史派生图恢复评估
status: todo
depends_on: []
created: 2026-11-29
---

## 目标
在经过独立审查的可用修复版本上，确定安全部署与既有 E/S 来源重建 Neo4j 的办法。

## 验收
核实上游/本地可用 SHA、隔离环境真实写读、Graph-only/flat/Union 对照、备份与恢复方案、身份隔离和来源引用；用户另行批准正式维护后执行。可在首个 PR 尚未合并时单独评估本地修复，但不可将它描述为上游已发布版本。

## 不做
不自动删除旧图，不改 PostgreSQL/Core/Vault/JSONL 原始数据，不将个人数据库内容公开。

