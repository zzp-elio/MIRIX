# V7 Unicode memory construction and retrieval

Draft for MIRIX maintainers. All examples and database fixtures are synthetic.

## Scope and review links

[#157](https://github.com/Mirix-AI/MIRIX/issues/157) reports Unicode entity names being dropped or conflated while constructing the V7 hypergraph. [#158](https://github.com/Mirix-AI/MIRIX/pull/158) preserves exact Unicode anchor identities and admits compact, specific names. It keeps the legacy ASCII key algorithm and uses the same identity for each Anchor and its Frame arguments. Dialogue-role filters still apply. The follow-up branch includes both commits from #158.

- [Complete diff from upstream main](https://github.com/zzp-elio/MIRIX/compare/9077e4b229dd8f61c5703b431a97788c6b61acfb...f6bee8f9b73278ced46fee1aba363eb67cdb6bdf)
- [Follow-up diff from the #158 head](https://github.com/zzp-elio/MIRIX/compare/662f79d165860f112c5a0f865bfd3e6833bf594d...f6bee8f9b73278ced46fee1aba363eb67cdb6bdf)
- [Final edge-case diff](https://github.com/zzp-elio/MIRIX/compare/96d4b89be9732d102cb25cd25608df8d554f9b56...f6bee8f9b73278ced46fee1aba363eb67cdb6bdf)

The follow-up has three parts.

| Area | Failure and change |
| --- | --- |
| Frame ingestion | The ASCII sanitizer folded distinct role labels and literal keys into underscores. Two frames with reversed roles became one fact. Frame labels now preserve Unicode letters, numbers and marks, with a small set of aliases for existing date and status fields. Explicit quoted Unicode names use full normalized text in the existing extraction repair check. |
| Hypergraph retrieval | Chinese names could be present in Neo4j and still have no route into the exact lane. Retrieval uses indexed `(user_id, name_lower)` lookups, the existing alias property and bounded traversal. Exact seeds work independently of vector recall. Literal predicates, explicit dates and structured role cues refine already-scoped facts. ASCII names can touch Han text in a mixed query. The existing longest-match step protects known mixed names that contain a shorter anchor. The one-character predicates `买` and `住` enter the relation lane only for tested forms immediately following the corresponding exact seed. |
| Keyword retrieval | PostgreSQL and SQLite previously treated stretches of Chinese text as a single token. Han-adjacent pairs provide lexical overlap and keep continuous Latin and numeric units intact. A single Han keyword can match a character inside continuous text. PostgreSQL's ordinary memory search projects matched query terms into its existing full-text ranking. The separate skill BM25 path retains full weighted term frequencies. Han keyword searches use the authoritative database; the default RedisSearch analyzer continues to serve its existing English cache path. All five memory types use the relevant path. |

The branch uses the existing dependencies, indexes and schema. Scope filters and citation liveness checks still apply.

## Minimal reproductions

Run from the repository root with the development dependencies installed. The Python probes require no database, provider key or network access.

**Original issue #157.** Run at upstream `9077e4b`, then on the fix branch.

```sh
python - <<'PY'
from mirix.services.graph_memory_manager_v7 import anchor_canonical_key

print([anchor_canonical_key(name) for name in ("青岚7号", "白汀7号", "林禾")])
# Upstream: ['7', '7', '']
# With #158 and on this branch: ['青岚7号', '白汀7号', '林禾']
PY
```

**Frame labels.** Run at the #158 head `662f79d`, then on the fix branch.

```sh
python - <<'PY'
import json
from mirix.services.frame_extractor import _parse

result = _parse(json.dumps({"frames": [{
    "predicate": "航行",
    "args": [
        {"name": "林禾", "type": "person", "role": "出发"},
        {"name": "星港", "type": "location", "role": "抵达"},
    ],
    "literals": {"日期": "2025年5月3日", "状态": "已到达"},
}]}))
frame = result.frames[0]
print(frame.args, frame.literals)
# Before: [('__', '林禾'), ('__', '星港')] {'__': '已到达'}
# After:  [('出发', '林禾'), ('抵达', '星港')] {'date': '2025年5月3日', 'status': '已到达'}
PY
```

**Final retrieval boundaries.** Run at `96d4b89`, then on the fix branch.

```sh
python - <<'PY'
from mirix.services import retrieval_policy_v724 as policy
from mirix.services.han_keyword_search import rank_documents

print(policy.query_mentions_anchor("我之前用Python做了什么", "Python"))
print(policy.query_mentions_anchor("我们之前讨论过MIRIX吗", "MIRIX"))
for question, predicate in [("林禾买了什么", "买"), ("林禾住在哪里", "住")]:
    if hasattr(policy, "anchored_short_predicates"):
        hints = policy.anchored_short_predicates(question, ["林禾"])
        print(policy.predicate_match_score(question, predicate, short_predicates=hints))
    else:
        print(policy.predicate_match_score(question, predicate))
documents = ["林禾养了一只猫。", "桌上有一杯绿茶。", "昨夜林禾到达星港。"]
print(rank_documents(documents, "猫", 3), rank_documents(documents, "茶", 3))
# Before: False, False, 0.0, 0.0, [] []
# After:  True, True, 0.72, 0.72, [0] [1]
PY
```

Focused regressions are in `tests/test_memory_identity_regressions.py`, `tests/test_v7_unicode_ingestion.py`, `tests/test_frame_unicode.py`, `tests/test_v7_unicode_retrieval.py` and `tests/test_han_keyword_search.py`.

```sh
python -m pytest -q tests/test_memory_identity_regressions.py tests/test_v7_unicode_ingestion.py \
  tests/test_frame_unicode.py tests/test_v7_unicode_retrieval.py tests/test_han_keyword_search.py
```

Use the existing PostgreSQL runner with a disposable pgvector server to run the keyword tests against PostgreSQL. The final `-m ''` includes the shared SQLite/PostgreSQL test file.

```sh
scripts/run_pg_integration_tests.sh -m '' tests/test_han_keyword_search.py
```

## Measured results

- **Construction.** With Neo4j 5.26.6, the two-character-name example went from zero Anchors and facts to two Anchors, one fact and two role edges. The separate swapped-role Frame case went from one merged fact to two facts with distinct role edges and source IDs.
- **Graph-only, Flat and Union.** The fixture deliberately placed the desired Anchor outside the graph vector shortlist. Graph-only previously missed all six Chinese targets and now retrieves all six with correct relation citations. Three additional natural Chinese questions also returned the expected citations. Flat and Union were checked separately. Union kept the Flat target first, added graph relation evidence and returned a given target memory ID once.
- **Final edge cases.** Under the same vector stress, Graph-only recovered the `Python` memory and the cited `MIRIX` fact from unspaced Chinese questions. `买` and `住` previously returned ordinary graph-selected memories without relation rows. The fixed lane returned the expected `buy` and `live` citations. `记住`, `住院` and `买卖` did not open the single-character relation lane. In actual PostgreSQL Flat search, `猫` and `茶` went from no result to the correct semantic and episodic IDs. The database tests also assert scoped user and organization reads without duplicate IDs.
- **Regression suites.** 330 targeted tests passed, including the 154 tests carried forward from #158. On disposable PostgreSQL 15.4/pgvector, 7 keyword tests and 19 skill tests passed. The existing skill fixture inserts users without two required counters. The comparison added defaults for those counters to the disposable database only, as documented in the validation record. Diff checks passed, with no new Ruff or Pyright diagnostics compared with the reviewed baseline. The full suite was outside this validation run.

## Performance and limits

Earlier measurements on the same follow-up design used synthetic data and isolated databases. At 50,000 anchors per user, Neo4j exact lookup remained indexed and the alias fallback had a median of about 45 ms. The fallback scans that user's alias arrays on a canonical miss. At 50,000 PostgreSQL rows per user, a selective Han keyword query took about 0.43 s and two common-term cases took about 1.35–1.59 s. Broad terms still scan the authorized row set. These measurements predate the final boundary checks.

The graph path prefers known complete stored names over contained shorthand. An ambiguous Latin run can still be interpreted as an entity when the graph has no longer matching name. Single-character predicate support is deliberately limited to the two listed verbs and the tested local forms. Single-character keyword support applies to a standalone Han character. Synonyms, general Chinese syntax, relative dates, historical graph repair and data migration remain outside scope.
