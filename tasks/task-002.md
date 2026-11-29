---
id: task-002
title: V7 Unicode Anchor 修复与隔离验收
status: done
depends_on: [task-001]
created: 2026-11-29
---

## 目标
实现最小写入修复与可重复回归，保持 ASCII key 及既有数字规则。

## 验收及证据
- [修复提交](https://github.com/zzp-elio/MIRIX/commit/9247878a86ef7c2f3e0cea1092f8790ef03febed): graph_memory_manager_v7.py、test_memory_identity_regressions.py、test_v7_unicode_ingestion.py；远端已核实。
- NFC/lower/空白规范化，保留顺序和宽度差异；紧凑无大小写名称及 Concept/Method 准入；共享入图键；对话角色精确排除。无需新依赖或 LLM。
- Codex 报告 144 项定向通过、10000 ASCII 样本 key 逐字节一致、Ruff/Pyright 无新增诊断；真实隔离 Neo4j 中文/混合样本恢复 Fact 与边，英文对照不变。上述测试数与数据库结果来自本机报告，ChatGPT 未独立复跑。测试脚本及原始结果未全部进入提交。
- 已完成编码阶段，不等于通过独立审查或上游合并。

## 边界
旧错误 Anchor 与新键可并存；不自动迁移；宽度变体明确保留，与早期建议 NFKC 不同，待 003 确认说明。

