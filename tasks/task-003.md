---
id: task-003
title: 独立审查与提交前收口
status: done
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
- [x] 复现两项缺陷并完成小幅修复和回归测试。保留 NFC 及全角、半角键的区别。
- [x] 英文 Issue 和 PR 草稿包含可运行命令、固定到代码提交的测试链接，以及独立的 Neo4j 实验摘要。
- [x] 草稿限定为 V7 写入，说明旧图需要另行重建，记录定向测试、全量未跑及静态检查基线。核实上游 main、最终 diff 及 Fork 检查状态。
- [x] 最新代码 SHA、验证摘要和英文草稿已准备好交 ChatGPT 复核。公开发布等待用户确认，由 task-004 跟进。

## 收口记录（2026-11-29）

- 最终代码提交 [662f79d165860f112c5a0f865bfd3e6833bf594d](https://github.com/zzp-elio/MIRIX/commit/662f79d165860f112c5a0f865bfd3e6833bf594d) 已推送到 `codex/v7-unicode-anchors`。核实上游 `main` 仍为 `9077e4b229dd8f61c5703b431a97788c6b61acfb`，最终 diff 包含 V7 manager 和两个测试文件。Fork 的该提交无 status、check run 或 workflow run。现有 Tests 工作流的 push 分支列表未包含修复分支。
- 在 `9247878` 运行新增回归用例，得到 9 失败、23 通过。三种混合 Concept/Method 被拒绝，四种常见引号包裹的角色名通过 Anchor 筛选，另有超长混合概念借首字母大写通过筛选，以及带引号角色进入实体消歧。[紧凑名称筛选](https://github.com/zzp-elio/MIRIX/blob/662f79d165860f112c5a0f865bfd3e6833bf594d/mirix/services/graph_memory_manager_v7.py#L364-L405)继续要求单一紧凑名称与至少两个无大小写字母，Concept/Method 沿用 24 字母上限，`Other` 沿用原规则。[角色判定](https://github.com/zzp-elio/MIRIX/blob/662f79d165860f112c5a0f865bfd3e6833bf594d/mirix/services/graph_memory_manager_v7.py#L137-L151)只在精确比较角色时忽略四种配对外层引号。合法名称的规范化键和旧节点维护规则保持原样。
- 用固定合成提取结果和嵌入对隔离 Neo4j 5.26.6 复验。三个混合名称的 Anchor / Fact / 角色边从 `0 / 0 / 0` 到 `3 / 2 / 4`，引用均指向合成来源。预置带引号的「助手」时，角色样本从 `4 / 1 / 4` 到 `3 / 1 / 2`，两条保留边均为实质参与者，旧助手节点只保留历史来源。此前的中文、数字冲突、英文别名、合并和查询邻接验证也在最终提交上通过。正式实例未参与实验。
- 最终 154 项相关测试通过，未运行全量测试。改动文件 Ruff lint 与 import 检查通过。对照上游全仓 Ruff lint `460 → 460`，import `170 → 168`，Pyright 均为 13 错误、1218 警告，均无新增诊断。按 120 字符格式检查的既有 270 个文件不变。
- 最小复现实测在上游得到 `['7', '7', '']`，在最终提交得到 `['青岚7号', '白汀7号', '林禾']`。草稿中的下列回归命令在最终提交实跑得到 90 通过。[身份测试](https://github.com/zzp-elio/MIRIX/blob/662f79d165860f112c5a0f865bfd3e6833bf594d/tests/test_memory_identity_regressions.py) · [写入测试](https://github.com/zzp-elio/MIRIX/blob/662f79d165860f112c5a0f865bfd3e6833bf594d/tests/test_v7_unicode_ingestion.py)

```sh
python -c "from mirix.services.graph_memory_manager_v7 import anchor_canonical_key as k; print([k(n) for n in ('青岚7号', '白汀7号', '林禾')])"
python -m pytest -q tests/test_memory_identity_regressions.py tests/test_v7_unicode_ingestion.py
```

## 不做
不引入中文词典、分词、翻译、额外模型、图迁移或正式库操作。不要把任务管理文档合并或 cherry-pick 到代码 PR 分支。

