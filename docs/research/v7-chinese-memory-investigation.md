# MIRIX V7 中文记忆写入与检索审查

2026-11-30 · task-006 · 实施方案待确认

## 基线与结论

上游 `main` 为 `9077e4b229dd8f61c5703b431a97788c6b61acfb`。本次以仍开放的 PR #158 最终提交 `662f79d165860f112c5a0f865bfd3e6833bf594d` 为基线。独立修复分支从该提交出发。本轮只做调研和对照实验。

- **写入。** PR #158 已让中文、混合名称和同数字不同名称正确入图。另有一个独立的 Frame 解析缺陷。两个不同中文角色和两个不同中文字面量键可映射成同一串下划线，造成角色方向错误、字面量覆盖和事实合并。
- **图检索。** 向量种子合适时，真实 Neo4j 的 Anchor、Frame、PostgreSQL 引用及图遍历可返回中文证据。向量漏过正确种子时，中文 exact lane 无法补召回，中文 Predicate 也无法开启关系通道。数字和缩写还会为错误实体制造精确命中。
- **关键词检索。** PostgreSQL `bm25`（`ts_rank_cd`）、RedisSearch 缓存以及 SQLite 的 Python BM25 是三条不同路径。相同中文关键词嵌入连续汉字文本时，现有三条路径都可漏召回。把 PostgreSQL 的 `english` 换成 `simple` 仍不足。两字及混合字形的分段对照支持无新依赖方案。

上游查重使用 `Unicode`、`Chinese`、`BM25`、`tokenization`。#157/#158 只处理 V7 Anchor 写入。已合并 #28 的文件全在旧前端，未改检索；也未发现同范围的开放检索修复。#158 的 CLA 已通过，未观察到维护者人工决定和完整测试结果。[Issue #157](https://github.com/Mirix-AI/MIRIX/issues/157) · [PR #158](https://github.com/Mirix-AI/MIRIX/pull/158) · [PR #28](https://github.com/Mirix-AI/MIRIX/pull/28)

## 写入与检索证据

| 位置 | 实测或源码事实 | 产品影响 |
| --- | --- | --- |
| [graph_memory_manager_v7.py L100–151、L273–299、L342–410、L527–599](https://github.com/zzp-elio/MIRIX/blob/662f79d165860f112c5a0f865bfd3e6833bf594d/mirix/services/graph_memory_manager_v7.py#L100-L151) | 现有 Unicode Key、NFC、宽度区分、同数字保护、角色排除及实体重命名同步已验证。2 字人名、紧凑术语、中英混合方法及同数字实验用名各自保留其 Key。 | 直接沿用 #158 的代码和回归。 |
| [frame_extractor.py L199–284](https://github.com/Mirix-AI/MIRIX/blob/9077e4b229dd8f61c5703b431a97788c6b61acfb/mirix/services/frame_extractor.py#L199-L284) | 角色与 literal key 分别经过 `[^a-z0-9_]`。等长中文标签碰撞，值可覆盖；写入用角色和参与者生成 Frame 身份。真实库中两条方向相反的合成事实合并成 1 条，共用 2 个引用，两个角色均成 `__`，只剩 1 个字面量。给同一输入提供原 schema 能理解的结构化标签后，产生 2 条事实、4 条可辨方向的角色边、每条各有独立引用及日期和状态。 | 需要修复标签解析，现有中文名称 Key 完全可以复用。 |
| [frame_extractor.py L286–310、L348–425](https://github.com/Mirix-AI/MIRIX/blob/9077e4b229dd8f61c5703b431a97788c6b61acfb/mirix/services/frame_extractor.py#L348-L425) | `_coverage_gaps` 对 `“分布式调度”` 和 `「分布式调度」` 返回空，等价英文引文 `"Silver Compass"` 会列为待补。前者被 ASCII token 检查清空，后者还缺少相应引号规则。 | 现有有界提取补漏容易漏掉带引号的明确中文名称。仅修明确字面匹配，不扩大补漏触发面或重试数。 |
| [entity_resolver.py L41–92](https://github.com/Mirix-AI/MIRIX/blob/9077e4b229dd8f61c5703b431a97788c6b61acfb/mirix/services/entity_resolver.py#L41-L92) · [graph_reconsolidator.py L189–230](https://github.com/Mirix-AI/MIRIX/blob/9077e4b229dd8f61c5703b431a97788c6b61acfb/mirix/services/graph_reconsolidator.py#L189-L230) | 写入消歧把原名改为规范名，没有在这个入口存原名。后续合并会在保留节点上存 `aliases`。实跑 `_merge_anchor` 后，Neo4j 中 `沈知遥.aliases=['沈女士']`，精确查找仍无命中。同用户、已知别名的对照查询返回保留节点。 | 合并后按旧名称搜索应能进入既有 Anchor。写入时已接受的改名也可保留原名，使用同一查询语义。 |
| [retrieval_policy_v721.py L98–116、L168–172](https://github.com/Mirix-AI/MIRIX/blob/9077e4b229dd8f61c5703b431a97788c6b61acfb/mirix/services/retrieval_policy_v721.py#L98-L172) · [graph_retriever_v7.py L402–440](https://github.com/Mirix-AI/MIRIX/blob/9077e4b229dd8f61c5703b431a97788c6b61acfb/mirix/services/graph_retriever_v7.py#L402-L440) | 活跃 v7.24 转调旧 ASCII 验证。纯中文 terms 是 `[]`，`中文RAG检索` 仅产出 `rag`。问青岚7号却把白汀7号认成被提及，换成不同含 RAG 名称也有同类误判。Cypher 用复合键 `(user_id,name_lower)` 读取，不能用缩写或数字片段代替 Key。 | 既有漏召也有虚假精确命中。既有英文展示名顺序与排序 canonical key 的差别也存在，本批保持英文旧入口行为。 |
| [retrieval_policy_v720.py L33–84、L107–120](https://github.com/Mirix-AI/MIRIX/blob/9077e4b229dd8f61c5703b431a97788c6b61acfb/mirix/services/retrieval_policy_v720.py#L33-L120) · [retrieval_policy_v724.py L443–466](https://github.com/Mirix-AI/MIRIX/blob/9077e4b229dd8f61c5703b431a97788c6b61acfb/mirix/services/retrieval_policy_v724.py#L443-L466) | Anchor 词重合、证据重排、约束及同日近重复的词法入口存在 ASCII 假设。纯中文相关证据分为 0，混合或数字样本可因共享片段而得 1。近重复还要求至少五个词，目前纯中文通常不走此分支。 | 修复候选相关性，保留原英文权重；中文近重复先依靠现有 ID 去重，未测出需要放宽语义阈值。 |
| [graph_retriever_v7.py L113–168、L441–545、L755–779、L873–936](https://github.com/Mirix-AI/MIRIX/blob/9077e4b229dd8f61c5703b431a97788c6b61acfb/mirix/services/graph_retriever_v7.py#L113-L168) | 精确种子依赖 `plan.is_relation_query`。Neo4j 又依据 predicate hints 在截断前过滤，Python 排序还会要求正向 Predicate 分。中文 `到达` 得 0、计划无谓词；即使精确候选可查，照旧入口仍只返回噪声。嵌入为空也会在 exact 前返回。遍历和 PG 加载主要按用户和 ID，语言无关。 | 中文明确名称需要独立的精确种子入口。开放 Predicate 关系命中同时要改 Cypher 预筛和排序，最后仍须验证引用存活。涉及嵌入为空时，可先查精确名称再正常降级，沿用现有无向量 PG 加载。 |
| [retrieval_policy_v722.py L144–225](https://github.com/Mirix-AI/MIRIX/blob/9077e4b229dd8f61c5703b431a97788c6b61acfb/mirix/services/retrieval_policy_v722.py#L144-L225) · [retrieval_policy_v724.py L172–309、L321–392](https://github.com/Mirix-AI/MIRIX/blob/9077e4b229dd8f61c5703b431a97788c6b61acfb/mirix/services/retrieval_policy_v724.py#L172-L309) | Role 别名、名称位置和时间意图多由英文结构识别。`林禾2025年5月3日到达哪里？` 的年月日约束均空；事实字面量 `2025年5月3日` 解析为空，ISO 能解析。服务级 `temporal_parser.py:170` 在该问句也返回空。 | 优先处理图内明确日期及已知结构化角色，证据不足时给中性分。相对时间、开放角色解释、跨语言同义词和复杂关系问答保持现有边界。 |
| [rest_api.py L4538–4578、L5002–5085](https://github.com/Mirix-AI/MIRIX/blob/9077e4b229dd8f61c5703b431a97788c6b61acfb/mirix/server/rest_api.py#L4538-L4578) | Graph-only 在 episodic/semantic 上跳过全表 Flat，图抛异常时另有 `flat_fallback`。Union 先保留 Flat，追加图独有 PG 行及关系事实。 | 以来源和真实引用分别验收，Union 命中不能作为图召回通过。 |

`triple_extractor.py:65` 文档化的类型字段只接受既有 schema enum，模拟中文类型如 `方法` 会成为 `other`。目前复现的合法中文名称使用此 enum 均写入成功。可在提示词固定结构标签与日期格式，用测试明确契约；缺乏证据支持扩展所有类型、放开 Other 或改消歧判断策略。浏览过维护的 Anchor 合并和事实边重连路径，沿用现有功能，无需重算历史图。

### 关键词后端

| 路径与源码位置 | 复现 | 方案影响 |
| --- | --- | --- |
| PostgreSQL episodic / semantic，`episodic_memory_manager.py:1207–1430`、`semantic_memory_manager.py:216–431` | 当前查询经空格分片后走 `english` tsvector/tsquery。用 `林禾` 查摘要 `昨夜林禾到达星港。`，两个 API 类型均无命中。DB 中 `english` 和 `simple` 都仅产生一个连续汉字 lexeme。在六个汉字、混合及数字名称样本上重复得到 0/6。现有异常时 ILIKE 回退并不覆盖有效 SQL 的零命中。 | 中文字符分段须对文档和查询同时应用。保留字段、用户、权限、时间和条数约束。保持所有英文查询、英文索引与排序原样。 |
| SQLite 兼容分支，`episodic_memory_manager.py:67、1090–1152`、`semantic_memory_manager.py:91、950–1010` | 用生产预处理和真实 `BM25Okapi` 复现。连续中文为一个 token，同六个词的相关文档分为 0。 | 在现有受过滤的 BM25 文档／查询预处理增加同一汉字分段规则。零分回退和排序边界补测试，不扩大候选数据来源。 |
| RedisSearch，`redis_client.py:601–705、950–1088` | 用 MIRIX `search_text` 的默认 analyzer，六个关键词均未找到。用另一临时索引、同时设索引和查询的内置 Chinese analyzer，6/6 命中。英文名在默认 analyzer 正常。 | 新建或重建多语言缓存索引有运维成本。首版中文关键词走修正后的权威数据库，避免默认 analyzer 的正命中掩盖更相关的中文记录。 |
| Resource / Knowledge Vault 与 Procedural Skill | 前两类的 PostgreSQL FTS 与 Python fallback 复用同类空格/英语逻辑，证据见 `resource_memory_manager.py:60、138`、`knowledge_vault_manager.py:58、183`。技能走另一条真正的 BM25：SQLite `skill_retrieval.py:449` 对 Han 仍产出连续词，现有 tokenizer 已复现；PostgreSQL `skill_retrieval.py:897–1006` 与 `orm/procedural_memory.py:47` 的生产读取器和 BM25 计算已实跑。查 `分布式调度` 的词频为 0，相关技能无正分；文档和查询都预先分段后，同一评分器在全量评分、预筛两分支均给目标正分 2.958。英文对照在两个分支始终为 2.294。 | resource 和 vault 可复用同一最小规则，新增各自权限及搜索字段回归。技能 SQLite 共用预处理；PG 技能保留英文生成列和 BM25 权重，中文表达式需实测词频、用户范围与大语料预筛。 |

## 隔离实验

使用真实 Neo4j 5.26.6、PostgreSQL 15.4/pgvector 及 Redis Stack（Search 2.10.20）。全部容器独立、临时数据、随机 loopback 端口。应用进程使用临时 HOME、空白凭据环境，限制只能连接这三个端口。真实代码执行 V7 写入、索引、遍历、引用 SQL、PostgreSQL 关键词分支和 `search_memory` 的模式分支。只替换鉴权、提取供应商、消歧回包及向量输入，PG 用最小测试表。未调用真实 LLM 或 Embedding 服务。

| 样本 | 查询 | 真实入图关键名称 | Graph-only 向量命中目标 | Graph-only 种子失配 | Flat 向量 | Union 向量 | 图对照恢复目标及关系引用 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 三字人名 | 沈知遥任职于哪里？ | 沈知遥 | 命中 | 漏 | 命中 | 命中，来源 Flat | 是 |
| 两字人名 | 林禾到达哪里？ | 林禾 | 命中 | 漏 | 命中 | 命中，来源 Flat | 是 |
| 中文专业术语 | 分布式调度用于什么？ | 分布式调度 | 命中 | 漏 | 命中 | 命中，来源 Flat | 是 |
| 中英混合方法 | 中文RAG检索用于什么？ | 中文RAG检索 | 命中 | 漏 | 命中 | 命中，来源 Flat | 是 |
| 含数字 A | 青岚7号停靠哪里？ | 青岚7号 | 命中 | 漏 | 命中 | 命中，来源 Flat | 是 |
| 含数字 B | 白汀7号停靠哪里？ | 白汀7号 | 命中 | 漏 | 命中 | 命中，来源 Flat | 是 |
| 英文对照 | What did Avery Reed purchase? | Avery Reed | 命中 | 命中，有关系引用 | 命中 | 命中，另有图关系行 | 沿用现行行为 |

这 7 条来源在 Neo4j 留下 14 个参与者 Anchor、7 个 Fact、14 条角色边及 7 个正确的来源引用。漏召压力组给图向量注入一个匹配 22 个干扰 Anchor 的向量，实际 top 15 被干扰占满；Flat 向量单独固定为命中目标。图修复方向对照给真实精确查找和关系筛选输入已知的完整 Key、字面 Predicate 与对应正分，未实现自动生成机制。仅补 Key 时依然漏召，Key 与谓词都对照后恢复 6/6 Graph-only 正确引用，Union 仍保留 Flat 首位且追加关系结果。整个测试拒绝 `flat_fallback` 及其他用户的测试行。

Flat 关键词用每个完整名称检索嵌在句中的同一来源，PG episodic/semantic 均 0/6、SQLite BM25 0/6、默认 RedisSearch 0/6，英文短语对照命中。对文档和查询采用跨 Han 字形边界的二元片段、保留连续数字和 Latin 字段后，离线 Python BM25 在含近似干扰的语料上六个正确名称都有正分，真实 PostgreSQL 的分段 FTS 对照 6/6 返回正确名称；另一条真正包含同名的记录也会返回。混合缩写、相同数字的不同名称仍可共享少量二元片段，故二元重合仅用于召回或排序，完整名称检索需要足够覆盖并优先连续精确匹配。自然问句的关键词质量需要在批准后的实现中独立验收，不把这一关键词实验当作问句能力或规模性能基准。

### 可直接运行的最小复现

在安装上游开发环境的 `662f79d` 根目录运行。下列 Python 检查无需数据库、API Key 或网络。

```sh
python - <<'PY'
import json
from mirix.services.frame_extractor import _parse
from mirix.services import retrieval_policy_v724 as p
from mirix.services.retrieval_policy_v720 import evidence_lexical_score

data = {"frames": [{"predicate": "航行", "args": [
    {"name": "林禾", "type": "person", "role": "出发"},
    {"name": "星港", "type": "location", "role": "抵达"},
], "literals": {"日期": "2025年5月3日", "状态": "已到达"}}]}
f = _parse(json.dumps(data, ensure_ascii=False)).frames[0]
print(f.args, f.literals)
# [('__', '林禾'), ('__', '星港')] {'__': '已到达'}
print(p.exact_anchor_terms("林禾到达哪里？"), p.predicate_hints("林禾到达哪里？"))
# [] []
print(p.query_mentions_anchor("青岚7号停靠哪里？", "白汀7号"))
# True
print(evidence_lexical_score("林禾到达哪里？", "昨夜林禾到达星港。"))
# 0.0
PY
```

在任意**临时** PostgreSQL 15 UTF-8 实例中运行以下只读查询。

```sql
SELECT
  to_tsvector('english', '昨夜林禾到达星港。') @@ plainto_tsquery('english', '林禾') AS english,
  to_tsvector('simple', '昨夜林禾到达星港。') @@ plainto_tsquery('simple', '林禾') AS simple,
  to_tsvector('simple', '昨夜 夜林 林禾 禾到 到达 达星 星港') @@ plainto_tsquery('simple', '林禾') AS segmented;
-- f | f | t
```

保留并运行 PR #158 的原回归套件，包含 identity、Unicode ingestion、graph owned search、graph embedding、v7.20–v7.24 policy 与 AutoDream v7.14/16/17/19，隔离禁网实际 **154 通过**。本轮没有执行全量测试。

## 建议实施范围与验收

同一独立分支，按写入、图检索、关键词三组提交，最后做一次联合审查与验收。#158 仍开放，等待用户决定后再选择上游呈现方式。若 #158 先进入 main，后续差异只保留这三组；若仍待审，先综合反馈并协商依赖，不自行改动 #158。

1. **Frame 元数据。** 只改 `frame_extractor.py` 和定向写入测试。由一处 Unicode 安全的标签规范化处理角色及 literal key，保留字母、数字、组合记号、现有长度及 ASCII 规则，避免把不同标签归成同串下划线。对 `日期/事件日期`、`发生时间`、`状态` 等无歧义协议键映射到已有结构字段，明确提示结构键使用既有 enum、日期优先 ISO；保留原始实体书写。对配对引号内已经明确出现的 Unicode 名称做 NFC 字面覆盖检测，并沿用最多一次现有修复调用。验收同长度角色互换的事实分离、字面量和值完整、引用不串、原 Unicode ingestion 和英文 Frame 身份不变。中文自然日期值的解析放在图读侧，保持原值可审查。
2. **图检索。** 入口改动集中在 `graph_retriever_v7.py`、活跃 v7.24 policy 及共用词法位置。对 Unicode 名称保留完整、有界查询跨度，查找 Key 复用 #158 的 NFC、大小写及空白规则，宽度不折叠。候选上限要为两字名称保留空间，避免长候选耗尽预算；测试完整混合名称、CJK 连写和末尾人名。将同用户精确种子合到向量候选，并为明确命中保留名额，即使没有关系意图也走现有 ID 遍历。别名优先使用已存列表和候选 Anchor，未命中时评估受限的用户内精确别名查找；复用 `aliases`，保留已确认的写入原名，避免新增索引类型或重新写旧图。`LIMIT` 只能约束返回量，需用 `PROFILE` 核对用户内查询成本及大用户上限。只有在明确种子和实际图 Predicate 字面相合时开启有界额外关系召回，在 Cypher 截断前应用同一谓词条件。首版优先验证相同中文谓词，遇到跨语言或同义改写继续用向量和 Anchor 遍历。基于带上下文的 Han 二元片段恢复弱重排，禁止仅共享数字或缩写获得 exact boost。对明确 `YYYY年M月D日`、既有 ISO 与已知结构角色补读取规则，保留状态未知时的中性评分，不推断通用汉语句法。保持原有 240 事实 cap、PG 引用存活、候选及结果限制、纯 ASCII 入口和 Union 顺序。验收包含错误数字/缩写、别名合并及写入改名、跨用户、删除引用、无图向量、日期冲突、显式角色互换和英文排序基线。
3. **中文关键词。** 优先用标准库的轻量汉字分段规则，文档和查询一致，Latin 词及数字保持完整。SQLite 继续用已存在的 `rank_bm25`。PostgreSQL 的中文分支继续用原生 FTS 评分，在已有过滤内先验证按需分段表达式，不使用 Python 全量拉取；原英文表达式和索引保持，中文备选分段索引需有独立的规模数据才能决定。确认 SQLite 和 PostgreSQL 对中文复合数字名或 Latin 混合名不会只因公共片段抢排。默认 Redis 英文缓存照旧，中文查询走权威库，无需重建 Redis 索引。在 episodic、semantic、resource、knowledge-vault 上复用逻辑，各自验收字段、权限和 limit。Procedural PostgreSQL 的两种预筛路径已证实存在同一缺陷。实现时让中文查询词与按需文档分段进入同一语料统计、词频和预筛，保留英文生成列与原加权、融合规则。若在有代表性的授权规模出现明显开销，带实测数据单独讨论中文索引，暂不引入新模型、分词库或数据库扩展。重点验收短名称、混合名、含数字的两个不同实体、自然问句有真实关键词重叠以及零重叠、错账号、过滤与重复结果。

实施完成后，同一隔离夹具同时验收 Graph-only、Flat 的 vector/BM25、Union 的 vector/BM25，记目标 ID、排名、结果来源、引用及干扰。补无依赖回归测试与按需真实数据库验收。正式库、历史恢复和迁移、批量时间覆盖、Core Memory、网络重试、幂等性及 PR 发布均在本轮范围之外。

## 可验证范围

基线、源码判断和对照结果均在合成数据上成立。图向量压力组是故意可控地漏掉正确种子，未估计任何实际 Embedding 模型的失配率。别名控制是实际归并和已知别名匹配，未验证大用户查找耗时。Resource 和 Knowledge Vault 仅核对源码路径，待实施期单独跑 API。分段对照尚未接入应用路径，也未代表整库性能。此报告中的对照输出用于决定方案，正式修复和上线验收尚待实施。
