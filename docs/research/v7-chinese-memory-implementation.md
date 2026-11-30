# MIRIX V7 中文记忆修复 · 独立复审材料

2026-11-30 · task-008～010 · 基线 `662f79d165860f112c5a0f865bfd3e6833bf594d`

[调查与对照基线](v7-chinese-memory-investigation.md) · [代码分支](https://github.com/zzp-elio/MIRIX/tree/codex/v7-chinese-retrieval) · [三组变更](https://github.com/zzp-elio/MIRIX/compare/662f79d165860f112c5a0f865bfd3e6833bf594d...96d4b89be9732d102cb25cd25608df8d554f9b56)

## 三个代码提交

| 提交 | 实现范围 |
| --- | --- |
| [bbef984](https://github.com/zzp-elio/MIRIX/commit/bbef9840ac4d2664efab468a3b181ee442578639) | Frame 角色和字面量键保留 Unicode 字母、数字与组合记号。日期和状态的少量结构键映射到既有字段，已有显式字段优先。成对引号内明确的 Unicode 名称用完整字面匹配决定是否触发原有的一次补漏。 |
| [428bdaa](https://github.com/zzp-elio/MIRIX/commit/428bdaa03ad3904542d530d1dfd23bb97fa0ff4c) | 复用 PR #158 的 canonical key 和 Neo4j 复合索引，让中文及混合名称在向量不足时仍可进入遍历。过滤同数字、缩写和嵌套子串的错误精确命中。读取合并后的别名，保存写入消歧明确接受的原名。中文 Predicate 在 Neo4j 截断前匹配已有字面谓词，沿用引用存活校验。排序补明确日期和有方向标记的结构化 Role。 |
| [96d4b89](https://github.com/zzp-elio/MIRIX/commit/96d4b89be9732d102cb25cd25608df8d554f9b56) | Han 相邻单元分段，保留 Latin、连续数字和原有大小写、NFC 约束。episodic、semantic、resource、knowledge-vault 以及 procedural 字段搜索和技能排序均接上。SQLite 保留 BM25，PostgreSQL 普通检索把命中的词及首次位置投影为查询专用 `tsvector`，沿用 `ts_rank_cd`；技能继续计算全语料文档长度及加权词频。RedisSearch 的英文缓存路径照旧，含 Han 的 BM25 由权威库排序。 |

PR #158 的两项代码提交继续作为依赖，Unicode Anchor Key、宽度区分及现有 ASCII Key 规则未改。三个提交只包含 MIRIX 实现及测试。旧 Issue #157 与 PR #158 的分支和发布状态按原流程保留，后续如何呈现依赖关系待用户确认。

## 隔离验收

使用 Neo4j 5.26.6、PostgreSQL 15.4/pgvector、Redis Stack 和 SQLite，加载合成数据及固定向量。真实数据库用于检索、写图和读取引用，模型、鉴权与向量供应由测试夹具控制。六个原中文样本覆盖三字人名、两字人名、技术词、混合名、两个同数字实体；另加三个自然问句、不同人名、带近似缩写及数字的干扰，以及英文控制。

| 模式 | 结果 |
| --- | --- |
| 写入 | 原 7 条合成记录生成 14 个参与 Anchor、7 个 Fact、14 条 ARG 关系和 7 个正确来源。角色互换后，原来被折叠为 1 条的两个事实分开写入，各自有两条角色边和独立来源。 |
| Graph-only | 故意让图向量命中 22 个干扰 Anchor，正确实体掉出向量 top 15。原基线 0/6；改后 6/6 原中文问句和 3/3 新问句均先返回正确的 `graph_relation`，随后有对应的 `graph` 记忆。目标关系引用都指向正确 ID。同数字的另一个实体、软删除引用和他用户同名未成为目标关系证据。无向量且按合并后别名“沈女士”查询，返回 `person` 引用。 |
| Flat | 向量模式为独立控制，图向量的干扰不改变其输入。关键词查询在 episodic 和 semantic 的六个中文名称及三个自然问句上均将目标 ID 排首位。自然问句允许词重合的相关候选排在目标后，零重合的“未知客艇99号”无返回。英文名称对照正常。 |
| Union | 向量和关键词分别验证。Flat 目标保留首位，图的 `graph_relation` 作为附加证据，目标 PG ID 只出现一次。测试对每一模式断言来源并拒绝 `flat_fallback`，Flat 结果不会替代 Graph-only 验收。 |
| Keyword 后端 | 在真实 PostgreSQL 和 SQLite 上用同一回归测试覆盖五种用户和组织级搜索，验证字段、scope、来源及 Redis 缓存不抢占中文。Procedural 的中文词频、scope 与预筛前后 BM25 分数相同。生产 SQL 的原始 episodic/semantic 部分投影遗漏了 schema 必填的 provenance 字段，导致中文自然问句虽然 SQL 命中，转换仍失败；中文原生排序路径已补足，保留原英文分支。 |

具体样例为“帮我翻一下旧记录，后来林禾到底到达了哪里？”，Graph-only 首条引用 `short`，Flat 的 `short` 位于首位，“林舟”只作为词法弱相关候选。问“之前那艘青岚7号最后停靠在什么地方？”时，Graph-only 的关系证据只引用 `number`。Flat 自然问句允许把同为“停靠”的 `other_number` 列为低位相关结果，完整关键词 `青岚7号` 只返回目标。

本地定向 pytest **312 通过**，包括 #158 原有 **154 项**定向回归。真实 PostgreSQL 的通用关键词回归 **5 通过**，技能回归 **19 通过**。上游技能测试 fixture 在新库中通过手写 INSERT 跳过 `users` 的两个非空计数默认值，在 `662f79d` 也会失败；只给临时测试库补列默认值后，基线 18/18，改后 19/19。未运行全量测试。文件级 Ruff 对照保持 11 条既有 lint 和 14 条既有 import 诊断，Pyright 全仓无新增，`git diff --check` 通过。

可重复执行的回归入口如下。实库脚本应通过仓库的临时库方式运行。各用例只使用合成数据。

```sh
python -m pytest -q tests/test_frame_unicode.py tests/test_v7_unicode_retrieval.py \
  tests/test_han_keyword_search.py tests/test_memory_identity_regressions.py tests/test_v7_unicode_ingestion.py
scripts/run_pg_integration_tests.sh tests/test_skill_retrieval_pg.py
```

## 性能对照

同机隔离实测，主要用于比较路径成本。Neo4j 使用 `PROFILE`，作用域内每 10 个 Anchor 有一个带两个别名，另有其他 scope 的 Anchor。PostgreSQL 使用 `EXPLAIN (ANALYZE, BUFFERS)`，按用户过滤，每个规模另有同等数量的他用户记录，背景每条约 150 汉字。报告的是丢弃预热后的中位数。下列值只覆盖本夹具，未测生产并发或尾延迟。

| 同用户节点数 | Neo4j 规范名 DB hits | Neo4j 别名回查 DB hits | 别名查询中位延迟 |
| ---: | ---: | ---: | ---: |
| 1,000 | 37 | 2,008 | 19.6 ms |
| 10,000 | 37 | 20,008 | 22.4 ms |
| 50,000 | 37 | 100,008 | 44.8 ms |

规范名是复合唯一索引查找。别名使用索引按用户取 Anchor 后检查属性数组，未建新索引。规范名命中时跳过数组回查；已进入向量候选的 Anchor 自身的别名仍参与匹配。Neo4j 的 `LIMIT` 只约束结果，50,000 个 Anchor 的无命中回查也读取约 100,000 次。别名扫描成本随该用户节点数增长。

| 同用户行数 | 原英文 FTS 查中文词，目标缺失 | 最终 Han 选择性查询，有正确目标 | 全文逐行分段原型，常见双字 | 最终投影，常见双字 | 最终投影，常见四字 |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 1,000 | 0.10 ms | 8.3 ms | 554 ms | 25.6 ms | 33.9 ms |
| 10,000 | 91 ms | 82.6 ms | 5,450 ms | 260.6 ms | 308.9 ms |
| 50,000 | 462 ms | 426.5 ms | 27,750 ms | 1,345.9 ms | 1,587.1 ms |

PostgreSQL 优化先用廉价字面条件筛掉无词重合的记录，再构造只含命中词位置的 `tsvector`。数字和 Latin 片段端点仍需符合边界。大 scope 的常见词仍需扫描，和英文 GIN 路径的扩展性不同。技能 BM25 需要完整语料统计，继续按现有权限和预筛机制计算；上述延迟表不包括技能排名。

## 复审边界

- 精确候选对原查询最多取 384 个字符并限制窗口和种子数，专门给两三字名称留出预算。长查询、未入图的别名、只命中其他规范名时落在向量候选之外的别名，仍可能漏召。没有语言扩展的关系同义词与复杂句法推断。
- 图内支持明确的中文完整日期及 ISO，并限制 Role 推断到已知结构化标签和紧邻名称的方向词。相对时间、历史图数据及全局时间解析器保持原规则。
- 普通 PostgreSQL 中文 FTS 的词位置投影只承诺首个出现位置及现有字段权重，重复出现次数不参与该位置投影。SQLite 和 procedural 仍用完整词频。自然问句的宽松匹配能保留近似候选，验收以目标排序、来源及关系引用为准。
- 已有正式数据库、历史图恢复、迁移和部署均未参与实验。上游未新发 Issue 或 PR。
