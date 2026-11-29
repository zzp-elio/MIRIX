---
id: task-003
title: 独立审查与提交前收口
status: doing
depends_on: [task-002]
created: 2026-11-29
---

## 目标
审查 9247878a86ef7c2f3e0cea1092f8790ef03febed、复核行为边界，准备可复现的英文 Issue/PR；不增加无关范围。

## 审查记录（2026-11-29）
ChatGPT 已读三个远端文件；旧 ASCII key 路径保留，Unicode 路径 NFC/lower/空白规范化，使用 % 转义保护 frame identity 分隔符；共享 _ingest_anchor_key 接在 Anchor 与 Frame，正常 resolver rename 同步到 Frame。保留原维护角色集，避免借新规则删除旧节点。整体方向认可。

两个需本机核实的具体边界（源码推断，未复跑）：
1. _specificity_score 的 compact_uncased 检查所有字母是否无大小写。中文混合 Concept/Method 如 中文RAG检索、向量RAG召回 或 eBPF追踪 可能仍被单词低分规则拒绝；现有混合测试只覆盖 organization。加定向测试，确认是本次修复所需的紧凑名称准入还是清晰的范围限制；优先做小改，不放开所有长句或所有 Other。
2. _clean_name 仅剥 ASCII 引号，_INGEST_ROLE_NOISE_KEYS 精确比较；带中文引号的 “用户”/「助手」可能通过，且 Frame 匹配可能接入已有噪声节点。补测试，若复现则只在角色判定处处理常见外层引号，不为一般名称强制删标点；保留 用户体验。

## 验收
- [ ] Codex 复现或证伪以上两点，最小必要修复及测试；NFC 与全角/半角保持区别的保守选择写明，不要求 NFKC。
- [ ] 更新可执行的最小公开复现：至少链接提交中的现有测试及执行命令，明确真实 Neo4j 固定样本/embedding 验证是额外本地实验；若可行提供简短合成复现命令/脚本，不提交个人资料或大量日志。
- [ ] 英文草稿说明修复范围 V7 ingestion，不宣传全面 Unicode 检索；描述旧图重建不自动发生；报告实际最终定向测试数量与基线诊断。重新核实 PR diff 仅相关文件、upstream main、CI/检查状态；明确未跑全量的限制。
- [ ] 将最新代码 SHA、测试输出摘要、草稿交 ChatGPT 再核对；用户确认后方可发布。

## 不做
不引入中文词典、分词、翻译、额外模型、图迁移或正式库操作。不要把任务管理文档合并或 cherry-pick 到代码 PR 分支。

