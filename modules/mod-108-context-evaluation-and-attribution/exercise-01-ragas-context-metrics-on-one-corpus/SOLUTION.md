# exercise-01 — Ragas Context Metrics On One Corpus — Solution

> Reference solution for `mod-108/exercise-01`. The learner's job is to run the
> context-focused Ragas metrics against **one** corpus they already own,
> interpret the numbers, and leave an artefact a reviewer can re-run.

## 1. Solution overview

Ragas ([ragas.io](https://docs.ragas.io/)) is an OSS evaluation library for
Retrieval-Augmented Generation. It separates **retrieval quality** from
**generation quality**, which is what makes it useful in a context-engineering
course: you can tell whether a regression is in what you put *into* the
envelope versus what the model did *with* it.

The exercise asks for the context-side metrics only (faithfulness and answer
relevance belong to the generation half). The three Ragas context metrics the
solution reports are:

- **`context_precision`** — of the retrieved chunks, how many are actually
  relevant to the ground-truth answer, weighted by rank. Order-aware.
- **`context_recall`** — of the sentences in the reference answer, how many
  are entailed by the retrieved context. Coverage from the answer's side.
- **`context_entity_recall`** — of the entities named in the reference
  answer, how many are present in the retrieved context. Cheaper and more
  robust on entity-heavy corpora (policies, product catalogs) where sentence
  entailment is brittle.

(Ragas also ships `noise_sensitivity` and `response_relevancy`; they live on
the generation side and are out of scope for this exercise. See the Ragas
metric reference.)

The deliverable is a small, deterministic harness that:

1. loads one corpus and a hand-labeled QA set,
2. runs retrieval once and freezes the retrieved context per question,
3. computes the three metrics with a documented judge model,
4. writes a CSV and a short markdown report.

Freezing retrieval is the subtle bit: if the retriever is nondeterministic,
every re-run moves the metrics for reasons unrelated to envelope quality.

## 2. Worked answer / implementation

### 2.1 Dataset shape

Ragas consumes a `Dataset` (HF datasets) or a list of dicts with at least
these columns; names are the current Ragas canonical names:

| Column           | Type        | Meaning                                                           |
|------------------|-------------|-------------------------------------------------------------------|
| `user_input`     | `str`       | The question.                                                     |
| `retrieved_contexts` | `list[str]` | The chunks your retriever returned, in rank order.             |
| `response`       | `str`       | The model's answer. Optional for pure context metrics.            |
| `reference`      | `str`       | The gold answer — required for `context_recall` and entity recall.|

Older Ragas examples use `question`, `contexts`, `answer`, `ground_truth`.
The library accepts either set via column mapping; this solution uses the
current names (`user_input`, `retrieved_contexts`, `reference`) so the code
matches today's docs without a shim.

### 2.2 Choosing the corpus and the QA set

- **Corpus**: pick *one* corpus you already own — the ingestion exercises
  from [[hybrid-retrieval-into-context-minimal-stack]] or
  [[retrieval-to-context-contract-with-rag-engineer]] produce a suitable
  chunked store. Do not switch corpora mid-exercise; the metrics are only
  meaningful relative to one indexed set.
- **QA set**: 30–50 hand-written Q/A pairs is enough to see metric
  differences. Each pair needs a reference answer written by a human who
  has seen the source documents. Do not generate the gold set with the same
  LLM you are evaluating — that leaks the judge into the data.
- Record which chunks *should* retrieve for each question in a sidecar
  column `relevant_chunk_ids` (optional, but makes retrieval regressions
  traceable later).

### 2.3 Harness (`ragas_context_eval.py`)

```python
"""Compute Ragas context-only metrics on one frozen corpus.

Deterministic retrieval + pinned judge model so metric movement means an
envelope change, not retriever drift.
"""
from __future__ import annotations

import csv
import json
import os
from pathlib import Path

from datasets import Dataset
from ragas import evaluate
from ragas.llms import LangchainLLMWrapper
from ragas.embeddings import LangchainEmbeddingsWrapper
from ragas.metrics import (
    LLMContextPrecisionWithReference,
    LLMContextRecall,
    ContextEntityRecall,
)
from langchain_openai import ChatOpenAI, OpenAIEmbeddings


ROOT = Path(__file__).parent
QA_PATH = ROOT / "qa_set.jsonl"            # hand-labeled Q/A, see §2.2
CTX_PATH = ROOT / "retrieved_contexts.jsonl"  # frozen retriever output
OUT_CSV = ROOT / "ragas_results.csv"
OUT_MD  = ROOT / "report.md"

JUDGE_MODEL = "gpt-4.1-mini"               # pinned; record in report
EMBED_MODEL = "text-embedding-3-small"     # pinned; used by entity recall


def load_rows() -> list[dict]:
    qa  = {r["qid"]: r for r in map(json.loads, QA_PATH.read_text().splitlines())}
    ctx = {r["qid"]: r for r in map(json.loads, CTX_PATH.read_text().splitlines())}
    rows: list[dict] = []
    for qid, q in qa.items():
        c = ctx[qid]
        rows.append({
            "user_input":         q["question"],
            "reference":          q["reference_answer"],
            "retrieved_contexts": c["chunks"],         # list[str], rank order
        })
    return rows


def main() -> None:
    assert os.getenv("OPENAI_API_KEY"), "OPENAI_API_KEY required"

    dataset = Dataset.from_list(load_rows())
    judge   = LangchainLLMWrapper(ChatOpenAI(model=JUDGE_MODEL, temperature=0))
    embeds  = LangchainEmbeddingsWrapper(OpenAIEmbeddings(model=EMBED_MODEL))

    metrics = [
        LLMContextPrecisionWithReference(llm=judge),
        LLMContextRecall(llm=judge),
        ContextEntityRecall(llm=judge),      # entity extraction via judge LLM
    ]

    result = evaluate(
        dataset=dataset,
        metrics=metrics,
        llm=judge,
        embeddings=embeds,
        raise_exceptions=True,   # fail loud; silent judge errors poison aggregates
    )

    df = result.to_pandas()
    df.to_csv(OUT_CSV, index=False)

    agg = df[[m.name for m in metrics]].mean().round(3).to_dict()
    OUT_MD.write_text(
        "# Ragas context metrics\n\n"
        f"- Judge: `{JUDGE_MODEL}`  (temperature 0)\n"
        f"- Embeddings: `{EMBED_MODEL}`\n"
        f"- N questions: {len(df)}\n\n"
        "| metric | mean |\n|---|---|\n"
        + "\n".join(f"| {k} | {v} |" for k, v in agg.items()) + "\n\n"
        "See `ragas_results.csv` for per-question scores.\n"
    )


if __name__ == "__main__":
    main()
```

The harness has two deliberate properties:

- **Retrieval is frozen off-process** into `retrieved_contexts.jsonl`. The
  eval does not re-run the retriever. This is what lets you attribute a
  metric change to an envelope change.
- **Judge and embeddings are pinned**. Record the model strings in the
  report; changing the judge model changes the scale of the scores.

### 2.4 Interpreting the three numbers

| Metric                  | What a low score means                                        | First thing to check                        |
|-------------------------|---------------------------------------------------------------|---------------------------------------------|
| `context_precision`     | Retriever is bringing in off-topic chunks or burying the good ones deep in the list. | Top-k too large? Reranker missing? Embedding model mismatch? |
| `context_recall`        | Required facts are not making it into the window for some questions. | k too small? Chunk size truncating the key sentence? Query rewrite dropping entities? |
| `context_entity_recall` | Named entities (IDs, product names, policy numbers) missing from retrieved text — often a chunking boundary issue. | Chunk overlap too small? Entity-split-across-chunks? |

Report **per-question** scores alongside the mean. An average of 0.7 hides
the shape of the failure: ten questions at 1.0 and three at 0.0 is a
different problem than everything at 0.7.

### 2.5 Reporting template (`report.md` skeleton)

```markdown
# Ragas context eval — <corpus name>
- commit: <git sha>
- judge: gpt-4.1-mini (temperature 0)
- embeddings: text-embedding-3-small
- N: 42

## Aggregate
| metric | mean | min | p25 | p50 | p75 | max |
|---|---|---|---|---|---|---|

## Worst-5 by context_recall
| qid | question | recall | diagnosis |
|---|---|---|---|

## Changes vs. prior run
- Delta in context_precision: ...
- What changed in the envelope: <link to commit>
```

The *worst-5* block is what makes this useful. A reviewer should be able to
read five rows and understand what the retriever/envelope is getting wrong.

## 3. Validation steps

1. Run `python ragas_context_eval.py`. `ragas_results.csv` must have one
   row per question with columns for each metric; `report.md` must list
   the judge/embedding models.
2. **Determinism check.** Re-run with no code changes; the metric means
   must be identical (temperature 0, frozen contexts). If they drift, the
   retrieval step is leaking into the eval — fix by writing `contexts`
   once and reading from disk.
3. **Judge-sensitivity check.** Swap `JUDGE_MODEL` to a different pinned
   model and re-run. The *rank* of worst-5 questions should be mostly
   stable; large reshuffles mean the judge is noisy for your domain and
   you need more raters or a human spot-check.
4. **Human spot-check.** Sample 5 questions at random. For each, confirm
   that the context-precision verdict ("relevant / not relevant") would
   match a human reader. ≤ 1 disagreement out of 5 is acceptable;
   ≥ 3 is a sign the judge prompt or the metric choice is wrong for
   this corpus.
5. **Reference-answer sanity.** If `context_recall` is 1.0 on every
   question, inspect the reference answers — they may be too short to
   expose missing context. If it is 0.0 everywhere, chunks are too small
   or the retriever is silently returning empty results.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 10/14.

| Dimension                        | 0                                           | 1                                              | 2                                                                        |
|----------------------------------|---------------------------------------------|------------------------------------------------|--------------------------------------------------------------------------|
| One corpus, one QA set           | Mixed corpora / synthetic + manual QA mixed | One corpus, QA source unclear                  | One corpus, QA hand-labeled by a human who saw the sources               |
| Context metrics only             | Ran answer-relevancy / faithfulness instead | Ran a mix; context metrics present but not isolated | Reported `context_precision`, `context_recall`, `context_entity_recall` |
| Retrieval frozen for the eval    | Retriever re-ran on every eval              | Retriever run once but not persisted           | Retrieved chunks pinned to a file; eval reads from disk                  |
| Judge and embeddings pinned      | Not recorded                                | Model named but not version-pinned             | Model + version + temperature recorded in report                         |
| Per-question scores in output    | Only aggregate                              | Aggregate + sample                             | Per-question CSV + worst-5 narrative                                     |
| Interpretation grounded          | "Scores are low, retriever is bad"          | Some metric-specific reasoning                 | Each metric mapped to a concrete envelope/retriever hypothesis           |
| Re-runnable                      | Script not included                         | Script runs but not deterministic              | Deterministic rerun produces identical means                             |

## 5. Common mistakes

- **Running retrieval inside the eval.** Every rerun becomes partially a
  retrieval benchmark. Freeze contexts to disk. The eval measures what you
  did with context, not how you got it.
- **Reporting only means.** A mean of 0.8 can hide a bimodal failure mode
  (half the questions at 1.0, half at 0.6). Always show the distribution.
- **Changing the judge mid-experiment.** The judge model sets the scale.
  If you switch from `gpt-4.1-mini` to a different family, your prior
  numbers are no longer comparable. Pin it and record it.
- **Confusing `context_recall` with "does the answer contain everything"**.
  `context_recall` is a property of the **retrieved context**, not the
  answer. A model can answer correctly with poor context recall by
  hallucinating consistent-sounding facts — which is exactly why you also
  need a faithfulness metric on the generation side later.
- **Gold answers generated by the same LLM you're evaluating.** The judge
  will systematically favor its own phrasing. Write references by hand or
  from a different model family.
- **Over-generalising from 10 questions.** Ragas's own guidance is that
  small datasets have wide confidence intervals; cite your N and avoid
  one-decimal-point comparisons across runs with N < 30.
- **Picking metrics without a reference answer.** `context_recall` and
  `context_entity_recall` both require a reference. If you skipped the
  gold-answer step, you can only run `context_precision` (the LLM-based,
  no-reference variant exists but is weaker).

## 6. References

- Ragas documentation — https://docs.ragas.io/ — current metric names,
  column schema, and judge-LLM wiring.
- Ragas metric list — https://docs.ragas.io/en/stable/concepts/metrics/
  for the authoritative set of context metrics
  (`LLMContextPrecisionWithReference`, `LLMContextRecall`,
  `ContextEntityRecall`).
- Ragas repo — https://github.com/explodinggradients/ragas — source for
  verifying the exact class names on the version you install.
- NIST AI Risk Management Framework —
  https://www.nist.gov/itl/ai-risk-management-framework. The **Measure**
  function lists "test, evaluation, verification, and validation" as a
  required practice; a frozen-retrieval eval satisfies the "repeatable
  measurement" expectation for context-side risk.
- OWASP Machine Learning Security Top 10 —
  https://owasp.org/www-project-machine-learning-security-top-10/.
  Relevant when the corpus includes user-supplied content: context
  metrics do not catch prompt-injection payloads; they only score
  relevance. Pair this eval with the security checks in
  [[retrieval-to-context-contract-with-rag-engineer]].
- MITRE ATLAS — https://atlas.mitre.org/. Retrieval poisoning
  (ATLAS technique family: ML supply-chain / data poisoning) shows up
  as high `context_precision` with wrong answers — a signal to combine
  this eval with a faithfulness check rather than trust context metrics
  alone.
