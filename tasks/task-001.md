---
id: task-001
title: V7 Unicode 缺陷调查与隔离复现
status: done
depends_on: []
created: 2026-11-29
---

## 目标
核实非 ASCII Anchor 被清空/碰撞及紧凑名称评分问题，确定首个上游 PR 边界。

## 验收及证据
- 上游基线 9077e4b229dd8f61c5703b431a97788c6b61acfb；graph_memory_manager_v7.py:103–115,318–384,482–580。
- Codex 报告真实 Neo4j 5.26.6 合成数据复现：4 实体/2 Frame，旧图仅 7/9 两 Anchor，零 Fact/边；定向 85 项通过。查重 73 Issue、80 PR 未发现同一修复（本机报告，非独立复跑）。
- Fork 与基线已由 ChatGPT 远端核实。用户批准限于 V7 写入，保留 ASCII key，图迁移与检索另议。

## 不做
不触及正式库、PalBot 或上游发布。

