# Exercise 02 — Hybrid Retrieval Into Context — Minimal Stack — Solution

## 1. Solution overview

"Hybrid retrieval" means combining a sparse lexical retriever (BM25) with a dense
vector retriever and fusing their rankings before anything lands in the model's
context window. Lexical catches exact terms, product codes, and named entities
that an embedding may smooth over; dense catches paraphrase and semantic
neighbours. Alone, either one leaks obvious failure modes into production.
Together, with a defensible fusion rule, they cover more of the question space
than a single retriever at the same token budget.

This exercise builds the minimum viable hybrid stack — small enough to read in
one sitting, serious enough to swap into real code. The reference artifact is:

1. A **module layout** that separates index-build, retrieve, fuse, and rank.
2. A **runnable reference implementation** in pure Python using `rank_bm25` for
   sparse and `sentence-transformers` for dense, with a reciprocal-rank-fusion
   (RRF) combiner.
3. A **single call-site** showing how the retriever hands results across the
   contract from [[retrieval-to-context-contract-with-rag-engineer]].
4. A **test harness** that exercises the stack on a tiny canned corpus so the
   whole thing runs end-to-end locally without a GPU or an external service.

The goal is not a benchmark — it is a stack you can read, reproduce, and
regression-test. Scaling knobs (approximate-nearest-neighbour backends, batched
embedding, caching) are called out but intentionally not implemented.

## 2. Worked answer / implementation

### 2.1 Module layout

```
hybrid_retrieval/
├── corpus.py         # chunk schema + loader
├── sparse.py         # BM25 index + query
├── dense.py          # embedding index + query
├── fuse.py           # reciprocal-rank fusion
├── retriever.py      # public HybridRetriever facade
├── contract.py       # maps internal result to §2.1 of exercise-01 schema
└── tests/
    ├── fixtures/corpus_tiny.jsonl
    └── test_end_to_end.py
```

### 2.2 Chunk schema (`corpus.py`)

```python
# corpus.py
from dataclasses import dataclass, field
from typing import Any

@dataclass(frozen=True)
class Chunk:
    chunk_id: str
    doc_id: str
    source_uri: str
    text: str
    text_format: str = "plaintext"
    offset_start: int = 0
    offset_end: int = 0
    metadata: dict[str, Any] = field(default_factory=dict)

def load_jsonl(path: str) -> list[Chunk]:
    import json
    with open(path, "r", encoding="utf-8") as f:
        return [Chunk(**json.loads(line)) for line in f if line.strip()]
```

### 2.3 Sparse index (`sparse.py`)

```python
# sparse.py
from rank_bm25 import BM25Okapi
from .corpus import Chunk

def _tokenize(text: str) -> list[str]:
    # Intentionally simple: lowercase, split on non-alphanumerics.
    import re
    return re.findall(r"[a-z0-9]+", text.lower())

class SparseIndex:
    def __init__(self, chunks: list[Chunk]) -> None:
        self._chunks = chunks
        self._bm25 = BM25Okapi([_tokenize(c.text) for c in chunks])

    def query(self, q: str, k: int) -> list[tuple[Chunk, float]]:
        scores = self._bm25.get_scores(_tokenize(q))
        # Sort descending by score, keep top-k.
        idxs = sorted(range(len(scores)), key=lambda i: scores[i], reverse=True)[:k]
        return [(self._chunks[i], float(scores[i])) for i in idxs]
```

### 2.4 Dense index (`dense.py`)

```python
# dense.py
import numpy as np
from sentence_transformers import SentenceTransformer
from .corpus import Chunk

class DenseIndex:
    def __init__(self, chunks: list[Chunk], model_name: str = "all-MiniLM-L6-v2") -> None:
        self._chunks = chunks
        self._model = SentenceTransformer(model_name)
        emb = self._model.encode([c.text for c in chunks], normalize_embeddings=True)
        self._emb = np.asarray(emb, dtype=np.float32)

    def query(self, q: str, k: int) -> list[tuple[Chunk, float]]:
        qv = self._model.encode([q], normalize_embeddings=True)[0]
        # Normalized embeddings → dot product == cosine similarity.
        scores = self._emb @ np.asarray(qv, dtype=np.float32)
        idxs = np.argsort(-scores)[:k]
        return [(self._chunks[int(i)], float(scores[int(i)])) for i in idxs]
```

### 2.5 Fusion (`fuse.py`)

Reciprocal-rank fusion (RRF) is the canonical minimum. It is score-agnostic —
BM25 scores and cosine similarities live on different scales, so adding them
directly is wrong. RRF only needs the *rank* from each retriever.

```python
# fuse.py
from collections import defaultdict
from .corpus import Chunk

def reciprocal_rank_fusion(
    ranked_lists: list[list[tuple[Chunk, float]]],
    k: int,
    rrf_k: int = 60,
) -> list[tuple[Chunk, float, dict]]:
    """
    ranked_lists: output of each retriever, in descending-relevance order.
    rrf_k=60 is the canonical value used in the original RRF paper (Cormack,
    Clarke, Buettcher, SIGIR 2009). Keep configurable for tuning, but 60 is
    a safe default.
    Returns (chunk, fused_score, per_retriever_ranks).
    """
    acc: dict[str, float] = defaultdict(float)
    per_retriever: dict[str, dict[int, int]] = defaultdict(dict)
    index: dict[str, Chunk] = {}
    for retriever_id, ranked in enumerate(ranked_lists):
        for rank, (chunk, _score) in enumerate(ranked, start=1):
            acc[chunk.chunk_id] += 1.0 / (rrf_k + rank)
            per_retriever[chunk.chunk_id][retriever_id] = rank
            index[chunk.chunk_id] = chunk
    fused = sorted(acc.items(), key=lambda kv: kv[1], reverse=True)[:k]
    return [(index[cid], score, per_retriever[cid]) for cid, score in fused]
```

### 2.6 Public facade (`retriever.py`)

```python
# retriever.py
from .corpus import Chunk
from .sparse import SparseIndex
from .dense import DenseIndex
from .fuse import reciprocal_rank_fusion

class HybridRetriever:
    def __init__(self, chunks: list[Chunk]) -> None:
        self._sparse = SparseIndex(chunks)
        self._dense = DenseIndex(chunks)

    def retrieve(self, query: str, k: int = 8, candidate_k: int = 50) -> list[dict]:
        sparse = self._sparse.query(query, candidate_k)
        dense = self._dense.query(query, candidate_k)
        fused = reciprocal_rank_fusion([sparse, dense], k=k)
        return [
            {
                "chunk": chunk,
                "fused_score": fused_score,
                "components": {
                    "bm25_rank": per_retriever.get(0),
                    "dense_rank": per_retriever.get(1),
                },
                "rank": i + 1,
            }
            for i, (chunk, fused_score, per_retriever) in enumerate(fused)
        ]
```

### 2.7 Contract adapter (`contract.py`)

```python
# contract.py
from .corpus import Chunk

def to_contract_result(internal: dict, *, query_id: str, retriever_version: str) -> dict:
    """Map retriever output to the schema in exercise-01, §2.1."""
    chunk: Chunk = internal["chunk"]
    return {
        "chunk_id": chunk.chunk_id,
        "doc_id": chunk.doc_id,
        "source_uri": chunk.source_uri,
        "text": chunk.text,
        "text_format": chunk.text_format,
        "offset_start": chunk.offset_start,
        "offset_end": chunk.offset_end,
        "retrieval": {
            "retriever": retriever_version,
            "components": internal["components"],
            "rank": internal["rank"],
            "query_id": query_id,
            "fused_score": internal["fused_score"],
            "contract_version": "1.0.0",
        },
        "metadata": chunk.metadata,
        "safety": {
            "pii_scan": "unknown",
            "injection_scan": "unknown",
        },
        "trust_tier": chunk.metadata.get("trust_tier", "secondary"),
    }
```

The adapter deliberately refuses to lie: `safety.*` is set to `"unknown"` until a
scanner runs. The contract from exercise-01 forbids the context engineer from
treating `"unknown"` as `"clean"`. This is the enforcement surface — the retriever
cannot make a safety claim it did not actually verify.

### 2.8 End-to-end test (`tests/test_end_to_end.py`)

```python
# tests/test_end_to_end.py
from hybrid_retrieval.corpus import Chunk
from hybrid_retrieval.retriever import HybridRetriever
from hybrid_retrieval.contract import to_contract_result

CORPUS = [
    Chunk(chunk_id="a#1", doc_id="a", source_uri="mem://a", text=
          "Refunds for digital goods are approved within 14 days of purchase."),
    Chunk(chunk_id="b#1", doc_id="b", source_uri="mem://b", text=
          "Shipping policy: physical goods ship within 2 business days."),
    Chunk(chunk_id="c#1", doc_id="c", source_uri="mem://c", text=
          "Our team is based in Lisbon and operates in CET business hours."),
]

def test_lexical_term_wins():
    r = HybridRetriever(CORPUS)
    out = r.retrieve("digital refund 14 days", k=1)
    assert out[0]["chunk"].chunk_id == "a#1"

def test_semantic_paraphrase_wins():
    r = HybridRetriever(CORPUS)
    # No overlapping literal token with "shipping policy", but close in meaning.
    out = r.retrieve("when will my parcel arrive", k=1)
    assert out[0]["chunk"].chunk_id == "b#1"

def test_contract_adapter_shape():
    r = HybridRetriever(CORPUS)
    internal = r.retrieve("refund", k=1)[0]
    result = to_contract_result(internal, query_id="q_test", retriever_version="hybrid-v2")
    for required in ("chunk_id", "doc_id", "source_uri", "text",
                     "retrieval", "metadata", "safety", "trust_tier"):
        assert required in result
    assert result["safety"]["pii_scan"] == "unknown"
```

### 2.9 Where this would scale (and why it is out of scope here)

| Dimension | What the minimal stack does | What a production version would do |
|---|---|---|
| Dense index | In-memory matrix, exact search | ANN backend (FAISS, HNSW, pgvector) with batched updates |
| Embedding model | Loaded in-process | Hosted embedding service with per-tenant isolation |
| Sparse index | `rank_bm25` over whole corpus | Lucene/Opensearch with field boosting and analyzers |
| Fusion | RRF with `rrf_k=60` | Learned ranker (gradient-boosted trees or a reranker LLM) |
| Caching | None | Embedding cache keyed on `(model, text_hash)` |
| Observability | Score components in the response | Per-retriever rank histogram + per-query trace span |

The minimal stack is the baseline these optimisations must beat in an eval. Do
not lose it.

## 3. Validation steps

1. **Runs locally.** `pip install rank_bm25 sentence-transformers numpy pytest`
   then `pytest hybrid_retrieval/tests` from the module root. All three tests
   pass on CPU.
2. **Static validation.** `python -m py_compile hybrid_retrieval/*.py` is clean.
   Type-check with `mypy --strict hybrid_retrieval` — only the external library
   types should trigger ignores.
3. **Fusion correctness.** With BM25 top-1 = X and dense top-1 = Y and X ≠ Y,
   RRF top-1 depends on `rrf_k`. Change `rrf_k` from 60 to 1 and 1000; the top-1
   should swing. If it does not, the fusion is broken (one list is empty or
   ranks are miscounted).
4. **Schema conformance.** Validate `to_contract_result` output against the
   schema in exercise-01, §2.1 using any JSON Schema validator.
5. **Determinism.** Run `retrieve("refund", k=5)` twice in the same process.
   The two ranked chunk-id lists must be byte-identical. If the dense model
   introduces non-determinism (GPU reduction order, batched inference), pin the
   environment and document it; otherwise retrieval-contract §2.2 "determinism"
   is violated.

## 4. Rubric / review checklist

| Criterion | Weight | Passing bar |
|---|---|---|
| Both retrievers implemented and independently queryable | 15% | `SparseIndex.query` and `DenseIndex.query` return sensible top-k on the fixture. |
| Fusion is score-agnostic (RRF or equivalent) | 15% | No naive score addition across retrievers. Fusion depends on *rank*, not raw score. |
| Facade separates retrieval from the contract | 10% | Internal results carry debugging fields; the contract adapter is the only place that renames fields. |
| Contract adapter respects "unknown" safety fields | 10% | Does not fabricate `safety.pii_scan = "clean"`. |
| Tests cover lexical, semantic, and shape | 15% | Three tests: term-literal wins, paraphrase wins, contract schema conformance. |
| Determinism | 10% | Same query twice → same ranks. |
| Scaling limits honestly declared | 10% | §2.9-style table or equivalent prose. No "production-ready" claim. |
| Sources cited; no invented benchmarks | 15% | RRF paper cited; no made-up precision/recall numbers. |

Pass threshold: **80%**. A submission that passes tests but fuses by raw score
addition **fails** regardless of the other scores — it will regress silently
once one retriever's score distribution changes.

## 5. Common mistakes

- **Adding BM25 and cosine scores directly.** Different scales, different
  distributions. Use RRF, score normalisation, or a learned combiner — not raw
  sums.
- **Running dense only.** Embeddings miss rare tokens (order IDs, SKUs,
  acronyms). The sparse side is the rare-token insurance.
- **Running sparse only.** BM25 misses paraphrase ("parcel" vs. "shipping"), and
  user queries are frequently paraphrases of the chunk.
- **Returning full documents, not chunks.** Breaks the token budget assumed in
  the retrieval contract.
- **Forgetting the query is untrusted content too.** Downstream the model sees
  it inside the envelope; if the retriever logs it or re-emits it verbatim into
  the retriever logs, that is still a prompt-injection vector (MITRE ATLAS
  external-content techniques; OWASP ML06).
- **Hiding retriever components.** Logging only the fused score. The context
  engineer needs the per-retriever rank to debug a regression — the facade
  keeps both.
- **Benchmarking with cherry-picked queries.** Any claim like "hybrid beats
  dense by X%" needs a labelled eval set; without one, call it "qualitatively
  better on our tiny corpus" and move on.
- **Hard-coding the embedding model in multiple places.** Changing it later
  invalidates the vector cache; isolate it in one constructor.

## 6. References

- Cormack, Clarke, Buettcher. *Reciprocal Rank Fusion outperforms Condorcet and
  individual Rank Learning Methods.* SIGIR 2009 —
  <https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf> — canonical RRF
  reference; source of the `rrf_k = 60` default used in §2.5.
- Robertson & Zaragoza. *The Probabilistic Relevance Framework: BM25 and
  Beyond.* Foundations and Trends in IR, 2009 —
  <https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf> —
  authoritative treatment of BM25 used in §2.3.
- `rank_bm25` library — <https://pypi.org/project/rank-bm25/> — exact
  implementation used in §2.3.
- `sentence-transformers` — <https://www.sbert.net/> — supplies the dense
  encoder in §2.4 and documents `normalize_embeddings=True` → cosine-similarity
  equivalence with dot product.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/> — motivates
  the "retrieved content is untrusted" framing applied in §2.7 and §5.
- MITRE ATLAS — <https://atlas.mitre.org/> — technique catalog that frames
  external-content and index-poisoning risks relevant to the hybrid stack.
- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework> — grounds the
  "do not fabricate safety fields" rule under *Govern* and *Map*.

Companion exercises inside this module:
[[retrieval-to-context-contract-with-rag-engineer]] defines the hand-off shape
this retriever adapts to, and
[[context-selection-policy-ablation]] measures what the fused ranking lets
through once it meets the token budget.
