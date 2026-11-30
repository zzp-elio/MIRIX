---
id: task-004
title: 发布上游 Issue 与 PR
status: done
depends_on: [task-003]
created: 2026-11-29
---

## 目标
按照 MIRIX CONTRIBUTING.md 对外报告可复现 Bug、沟通修复方向并提交代码 PR。

## 验收
- 用户明确授权公开发布；刷新上游及查重，先 Issue/讨论说明最小复现与方案；根据反馈或用户确认向 Mirix-AI/MIRIX main 提交代码分支 PR，链接 Issue。
- PR diff 仅相关代码/测试，英文说明、合成数据、测试结果与兼容限制准确，无个人路径、凭据或真实记忆。
- 登记上游 Issue/PR URL、编号、提交 SHA 与状态。未发布不标 done。

## 不做
不替维护者批准/合并，不提交管理分支。

## 发布记录（2026-11-29）

- 发布前核对 `Mirix-AI/MIRIX:main` 为 `9077e4b229dd8f61c5703b431a97788c6b61acfb`，Fork 修复分支为 `662f79d165860f112c5a0f865bfd3e6833bf594d`。对上游已开及已关的 Issue/PR 检索 Unicode、`anchor_canonical_key`、hypergraph、Chinese 和 non-ASCII，未发现同一缺陷或修复。同一 Fork 分支此前也没有 PR。
- 先发布英文 [Issue #157](https://github.com/Mirix-AI/MIRIX/issues/157)，随后发布 [PR #158](https://github.com/Mirix-AI/MIRIX/pull/158)。GitHub 已确认 `Fixes #157` 关联、目标 `Mirix-AI/MIRIX:main` 和来源 `zzp-elio/MIRIX:codex/v7-unicode-anchors`。发布时 Issue 与 PR 均为 open，PR 为正式审查状态。
- 核对远端 PR 差异只有 `mirix/services/graph_memory_manager_v7.py`、`tests/test_memory_identity_regressions.py`、`tests/test_v7_unicode_ingestion.py`。公开复现仅含合成数据。发布前复跑 154 项定向测试通过，10,000 个确定性 ASCII 输入的 Canonical Key 逐字节相同。PR 记录了真实隔离 Neo4j 5.26.6 实验和本地未运行全量测试的限制。
- 上游实际检查及反馈状态转交 [task-005](task-005.md)。

## 扩充原 PR（2026-11-30）

- 按用户授权将 `codex/v7-unicode-anchors` 从 `662f79d` fast-forward 到 `f6bee8f9b73278ced46fee1aba363eb67cdb6bdf` 并普通推送。[原 PR #158](https://github.com/Mirix-AI/MIRIX/pull/158) 的目标仍为 `Mirix-AI/MIRIX:main`，保留 6 个独立提交和 `Fixes #157`。
- 标题更新为 `fix(memory): improve Unicode and Chinese support in memory construction and retrieval`，英文正文包含复现、实际验证、兼容性、性能数据和已知限制。[说明范围变化的评论](https://github.com/Mirix-AI/MIRIX/pull/158#issuecomment-7273823960) 已发布。
- 逐项比较远端提交、文件路径及完整 [diff](https://github.com/Mirix-AI/MIRIX/pull/158/files)，一致。20 个文件均属于实现或测试，共 +1486/-175，完整 patch ID 为 `aa6b6f0810e1c94bed11346cd13a85e56a17f574`。本轮未修改实现或合并上游 PR。
