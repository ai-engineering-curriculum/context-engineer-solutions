# Exercise 03 — Context-Selection Policy Ablation — Solution

## 1. Solution overview

Hybrid retrieval returns a ranked candidate set. The last mile — which of those
candidates actually enters the token budget — is a *policy* decision, not a
retrieval decision. Teams usually make this call once at scaffolding time
("top-5 by rerank score, dedup by doc_id") and then never revisit it, even
though the policy frequently matters more than the retriever's ranking model.

This exercise asks the learner to design and execute a **policy ablation**: hold
the retriever constant, vary the context-selection policy, and measure the
behavioural delta end-to-end. The reference artifact is:

1. A **policy family** named explicitly, each policy small enough to implement
   in under 20 lines.
2. An **ablation protocol** — one eval set, one model, one prompt template,
   one retriever — so the only independent variable is the policy.
3. A **metric panel** that includes grounding, token cost, redundancy, and
   coverage. "Accuracy" alone will hide most of the effects.
4. A **worked ablation table** on a small, labelled fixture so the learner sees
   the shape of the result before running it on a real eval.
5. A **decision rubric** for when to prefer each policy, grounded in the
   trade-offs the ablation surfaces.

## 2. Worked answer / implementation

### 2.1 Policy family

Pick policies that are *distinguishable in principle*, not variations on the
same theme. The reference family has six:

| ID | Policy | Rule |
|---|---|---|
| `P0` | Top-K unfiltered | Take the first `k` candidates by the retriever's rank. |
| `P1` | Top-K by threshold | Take candidates with `rerank_score ≥ τ`, up to `k`. |
| `P2` | MMR | Maximal Marginal Relevance: greedy pick of relevance − `λ·max-similarity-to-already-selected`. |
| `P3` | Doc-dedup | Top-K, but at most one chunk per `doc_id`. |
| `P4` | Diversify-by-source | Top-K subject to a per-`source_uri` quota (e.g., ≤2 chunks per source). |
| `P5` | Token-fill + reranker | Rerank candidates with a cross-encoder, then pack greedily into `max_tokens`. |

These policies span four distinct axes:

- **Threshold vs. count** (P0 vs. P1) — does the token slot shrink when nothing
  is confident?
- **Redundancy control** (P0 vs. P2 vs. P3) — many near-duplicates vs.
  diverse-but-weaker.
- **Source bias** (P0 vs. P4) — does a single dominant source monopolise the
  slot?
- **Effort budget** (P0 vs. P5) — cheap heuristic vs. an extra cross-encoder
  call per query.

### 2.2 Ablation protocol

Hold constant:

- The retriever (hybrid stack from [[hybrid-retrieval-into-context-minimal-stack]]).
- The eval set: ≥ 100 queries labelled with (a) the ground-truth answer and
  (b) the set of `chunk_id`s a human expert considered *sufficient* to answer.
- The prompt template, system block, and model.
- The decoding settings (temperature 0, fixed seed if supported).
- The candidate pool size (e.g., `candidate_k = 50`) and the final slot cap
  (`k = 5` or a `max_tokens` budget, documented).

Vary:

- The policy (one of P0–P5).

Run each policy on every query. Log, per (query, policy) pair:

- The chosen `chunk_id`s.
- The token count of the retrieval slot.
- The model's answer.
- An auto-judge verdict + a sample for human review.

### 2.3 Metric panel

Accuracy alone will hide most ablation effects. The reference panel is five
metrics; a submission must report at least four.

| Metric | Definition | Why it matters |
|---|---|---|
| **Answer correctness** | Human (or strong-model) judgement: does the answer match the labelled truth? | The outcome variable, but noisy. |
| **Grounding precision** | Fraction of the answer's cited `chunk_id`s that appear in the expert-labelled sufficient set. | Catches policies that let the model answer from unrelated-but-confident chunks. |
| **Grounding recall** | Fraction of the expert-labelled sufficient `chunk_id`s that were in the envelope at all. | Catches policies that dropped the right chunk. Grades the *selection*, not the model. |
| **Slot token cost** | Mean / p95 tokens in the retrieval slot. | Policies that look identical on correctness differ wildly in cost — relevant to cache fit and provider spend. |
| **Redundancy** | Mean pairwise cosine similarity between selected chunks. | Measures whether the slot is wasted on near-duplicates. |

Optional extras: **latency added by the policy itself** (critical for P5,
negligible for P0–P4), and **refusal rate** (how often the model says it
doesn't know — a signal that the policy stripped the needed chunks out).

### 2.4 Worked ablation on a 5-query fixture

Hypothetical but illustrative. On a real eval set, the shape is similar; the
numbers are not portable.

| Policy | Correct | Ground. prec. | Ground. recall | Slot tokens (mean) | Redundancy |
|---|---|---|---|---|---|
| P0 top-5 | 4 / 5 | 0.70 | 0.80 | 740 | 0.52 |
| P1 top-5 τ=0.6 | 3 / 5 | 0.83 | 0.60 | 480 | 0.45 |
| P2 MMR λ=0.5 | 4 / 5 | 0.78 | 0.80 | 740 | 0.22 |
| P3 doc-dedup | 4 / 5 | 0.72 | 0.85 | 720 | 0.19 |
| P4 ≤2 per source | 4 / 5 | 0.74 | 0.85 | 740 | 0.24 |
| P5 rerank + fill | 5 / 5 | 0.88 | 0.90 | 820 | 0.30 |

Read this table like a decision document, not a leaderboard:

- **P0 vs. P2** — same correctness and token cost, but redundancy drops from
  0.52 to 0.22. On a longer envelope or a model that attends to prefix tokens
  disproportionately, P2 is strictly better even though their top-line scores
  tie.
- **P1 vs. P0** — threshold trades recall for precision, and in this fixture
  drops one correct answer. The threshold policy is correct when a confident
  refusal is preferred over a confident wrong answer; the ablation says *how
  much* recall you pay.
- **P5** wins on correctness but costs an extra cross-encoder call per query.
  Decision depends on whether the latency / cost budget allows it. The number
  to beat for P5 in production is the gap between P5 and the best heuristic
  (here, P3 or P4).
- **P3 and P4 are near-ties** on this fixture. They diverge once documents are
  structured as many chunks per file (typical of PDFs): P3 caps per-doc, P4
  caps per-source — different levers.

### 2.5 Decision rubric (when to choose each)

| Situation | Preferred policy | Rationale |
|---|---|---|
| Few-document, long-tail-fact app (knowledge base, docs) | **P2 (MMR)** or **P3 (doc-dedup)** | Redundancy is the dominant failure mode; the right fact is in the corpus but near-duplicate chunks starve the slot. |
| Small, high-authority corpus | **P1 (threshold)** | Prefer refusal over confident wrong; the tail has no good answer. |
| Many-source federation (web + internal docs + tickets) | **P4 (per-source quota)** | One source will dominate on raw score; the quota preserves cross-source evidence. |
| Latency-insensitive, accuracy-critical | **P5 (rerank)** | Extra call is worth it; the cross-encoder catches query-chunk interactions the fused rank misses. |
| First production cut, unknown corpus | **P0 (top-K)** + an ablation plan for month two | Cheapest baseline; the ablation is how you earn the right to pick a more complicated policy. |

### 2.6 Harness skeleton

```python
# ablation.py
from collections.abc import Callable
from typing import Iterable

Policy = Callable[[list[dict], int], list[dict]]  # (candidates, k) -> selected

def ablate(
    queries: Iterable[dict],
    policies: dict[str, Policy],
    retriever,
    judge: Callable[[str, dict], dict],   # (answer, query) -> {"correct": bool, ...}
    k: int = 5,
    candidate_k: int = 50,
) -> list[dict]:
    rows: list[dict] = []
    for q in queries:
        candidates = retriever.retrieve(q["text"], k=candidate_k)
        for pid, policy in policies.items():
            selected = policy(candidates, k)
            prompt = render_prompt(system=q["system"], question=q["text"], chunks=selected)
            answer = model_call(prompt)
            metrics = judge(answer, q)
            rows.append({
                "query_id": q["id"],
                "policy": pid,
                "selected_ids": [c["chunk"].chunk_id for c in selected],
                "slot_tokens": sum(count_tokens(c["chunk"].text) for c in selected),
                "answer": answer,
                **metrics,
            })
    return rows
```

The harness only knows about inputs, outputs, and metrics. It never inspects
policy internals. That property is what makes the ablation a fair comparison.

## 3. Validation steps

1. **Baseline runs.** All six policies execute on the fixture and produce the
   five metrics in §2.3. Missing metrics → not a passing submission.
2. **Confound check.** Run P0 twice with the same fixture and the same seed.
   Both runs must produce byte-identical `selected_ids`. Non-determinism in
   the policy invalidates every other row.
3. **Threshold calibration.** For P1, vary τ across at least three values and
   plot precision/recall. A single-point P1 is not an ablation.
4. **Human spot check.** On ≥ 10 queries, a human re-reads the selected chunks
   and confirms the judge's `correct` label. A judge that disagrees with the
   human on > 20% of cases is a confound; pin a stronger judge or fall back to
   human-only scoring and declare the smaller sample.
5. **Statistical significance.** With n=100 queries and six policies, use a
   paired bootstrap (e.g., 10 000 resamples) over query ids to compute a 95%
   CI on the correctness delta. Report the CI, not just the point estimate.
   Correctness deltas smaller than the CI width are not conclusions.
6. **Replay artifact.** For every row in the output, the envelope must be
   reconstructible from `query_id + policy + selected_ids`. Store the
   envelope template version and the retriever version in the row.

## 4. Rubric / review checklist

| Criterion | Weight | Passing bar |
|---|---|---|
| Policy family spans distinct axes | 15% | At least four policies covering threshold, redundancy, source bias, and reranker effort. |
| Everything but the policy is held constant | 15% | Retriever, model, template, decoding, candidate pool all pinned. |
| Metric panel is multi-dimensional | 15% | ≥ 4 of 5 metrics in §2.3 reported, including at least one grounding metric and one cost metric. |
| Harness does not peek inside policies | 10% | Policy is a `(candidates, k) → selected` function; no cross-coupling with the evaluator. |
| CIs reported, not just point estimates | 10% | Paired bootstrap or equivalent for correctness deltas. |
| Decision rubric maps situations to policies | 10% | Each policy has at least one clearly identified "best use" case with a rationale grounded in a metric. |
| Replay artifact reproducible | 10% | Rows contain enough information to rebuild the envelope byte-for-byte. |
| No invented numbers; empirical claims are from the ablation | 15% | Every metric in the report is traceable to a row in the output log, not a cited external benchmark. |

Pass threshold: **80%**. Submissions that compare only two policies, or that
report only accuracy, **fail** regardless of prose quality: the point of an
ablation is a multi-axis comparison.

## 5. Common mistakes

- **Comparing policies with different retrievers.** Confound: the retriever's
  ranking was the lever, not the policy. Lock the retriever.
- **Reporting accuracy only.** Two policies tie on correctness and look
  identical. Add grounding + cost + redundancy and the choice becomes obvious.
- **Changing k and the policy together.** "Top-10 did better than threshold" —
  but one had twice the tokens. Use the same `k` or the same token budget
  across policies.
- **Threshold without calibration.** A fixed τ on an un-calibrated score is a
  magic number. Either sweep τ or justify the chosen value with a held-out
  score histogram.
- **Judging with the same model that answers.** The judge inherits the model's
  failure modes. Use a different model family, or human review, or both.
- **No determinism.** Temperature > 0 or missing seed pins → the answer varies
  across runs and swamps the policy effect.
- **Confusing "fewer tokens" with "better."** Smaller slot is only better at
  equal correctness and recall. Report cost *alongside* quality.
- **Running ablation on 10 queries.** Any effect smaller than ~15% absolute
  will not be detectable. State n and the CI width honestly.
- **No security framing.** Policies that let untrusted sources dominate change
  the attack surface. MITRE ATLAS and OWASP ML Top 10 both call out retrieval
  as an entry point for data/instruction injection — P4's per-source quota
  is partly a safety control, not only a quality one.

## 6. References

- Carbonell & Goldstein. *The Use of MMR, Diversity-Based Reranking for
  Reordering Documents and Producing Summaries.* SIGIR 1998 —
  <https://www.cs.cmu.edu/~jgc/publication/The_Use_MMR_Diversity_Based_LTMIR_1998.pdf>
  — source of the MMR formulation in P2.
- Cormack, Clarke, Buettcher. *Reciprocal Rank Fusion outperforms Condorcet and
  individual Rank Learning Methods.* SIGIR 2009 — background on why the
  fused-rank baseline (used as retriever in this ablation) is a reasonable
  starting point.
- Robertson & Zaragoza. *The Probabilistic Relevance Framework: BM25 and
  Beyond.* Foundations and Trends in IR, 2009 — background on BM25 scoring,
  relevant when discussing threshold calibration in P1.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/> — grounds
  the "selection policy is a safety control" framing (ML06 Insecure Output
  Handling; ML02 Data Poisoning via selected retrieval content).
- MITRE ATLAS — <https://atlas.mitre.org/> — technique catalog that frames
  retrieved content as an attacker-reachable surface; P4's source quota maps
  to defence-in-depth against single-source dominance.
- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework> — Measure 2.9
  (trustworthiness/transparency) motivates reporting grounding precision and
  recall, not just answer correctness.

Companion exercises inside this module:
[[hybrid-retrieval-into-context-minimal-stack]] is the fixed retriever whose
candidate pool is the input here;
[[chunk-formatting-behavioural-delta-measurement]] measures the orthogonal
effect of *how* the selected chunks are rendered.
