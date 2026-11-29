---
id: task-006
title: 中文图检索适配调研与质量验证
status: todo
depends_on: []
created: 2026-11-29
---

## 目标
独立研究 V7 向量图召回、exact_anchor_terms/query_mentions_anchor、词重合、predicate/角色/时间规则中的英文假设；基于中英合成样本区分图召回与 flat/Union 的效果。

## 验收
先提出证据和最小范围，由用户讨论批准后才建具体实施卡；不预设算法、不承诺性能。当前只登记后续方向，不与首个 PR 混合。BM25 中文分词另行评估。

## 不做
不为测试覆盖率盲目重写规则，不在正式库实验。

