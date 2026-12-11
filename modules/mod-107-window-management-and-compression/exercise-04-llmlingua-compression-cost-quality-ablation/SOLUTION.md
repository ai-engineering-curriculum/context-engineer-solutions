# exercise-04 — LLMLingua Compression Cost-Quality Ablation — Solution

> Reference solution for `mod-107/exercise-04`. The learner is asked to run
> a controlled ablation of **prompt compression** using LLMLingua
> (Jiang et al., EMNLP 2023) or a successor, measuring where compression
> trades tokens for task quality on their own task — and deciding on a
> compression ratio that is honest for their use case.

## 1. Solution overview

Prompt compression tools drop or re-encode tokens in a prompt — usually by
scoring token-level importance with a small language model and keeping the
higher-scoring tokens — to produce a shorter prompt that still elicits a
good answer from a larger model. LLMLingua is the canonical example; its
authors report large compression ratios (reportedly up to ~20×) with
limited quality loss on several benchmarks (Jiang et al.,
*LLMLingua: Compressing Prompts for Accelerated Inference of Large Language
Models*, EMNLP 2023).

Those reported ratios are *benchmark averages*. The learner's own task has
its own cost-quality curve, and the only way to know where the acceptable
operating point is is to measure it.

The deliverable is:

1. A **pipeline** that runs the same task end-to-end at multiple
   compression ratios, holding the model and prompt template constant.
2. A **cost-quality curve** (one point per ratio) with 95% CIs on quality.
3. A **sensitivity table** showing how the curve shifts across task
   categories (short-answer QA, extractive summary, long-form generation).
4. A **chosen operating point** with a written justification and a
   fallback plan for when compression visibly hurts.
5. A **security note** about compressing untrusted content.

This is not a reproduction of LLMLingua's paper numbers; it is a
calibration on the learner's own stack.

## 2. Worked answer / implementation

### 2.1 Pipeline

```
raw_prompt ──▶ compressor(ratio=r) ──▶ compressed_prompt ──▶ model ──▶ answer
                      │
                      ▼
                tokens_before, tokens_after, compression_time
```

Hold constant:

- The target model and its decoding (temperature=0, fixed seed if
  supported).
- The prompt **template** — compression operates only on the *content*
  slot (retrieved docs, long context), not on the system block or the
  final question. System blocks and instructions are **not** compressed;
  they are load-bearing.
- The question set.
- The compression library and its version.
- The scoring-model used inside the compressor (LLMLingua uses a small LM
  such as GPT-2 or LLaMA-7B to score tokens; the choice of scoring model
  matters enough to pin and log).

Vary:

- The target compression ratio `r ∈ {1.0, 1.5, 2.0, 3.0, 5.0, 10.0}`.
  `r = 1.0` is the uncompressed baseline. Beyond ~10× the output usually
  becomes mechanical garble; push past 10× only if the smaller runs show
  the curve is still flat.

Log for every (query, r) pair:

- `tokens_before`, `tokens_after`, `actual_ratio`.
- `compression_time_ms`, `inference_time_ms`.
- The final answer.
- Judge score + rubric.
- A hash of the compressed prompt (for audit/reproducibility).

### 2.2 What gets compressed and what doesn't

- **Compress**: retrieved documents, few-shot examples, long reference
  material, verbose background. These are high-redundancy, high-token-
  count regions where importance-based pruning has room to work.
- **Do not compress**: the system block, task instructions, output schema,
  the user's current question, tool definitions, trust-fencing
  delimiters, JSON keys/values the model is told to copy verbatim. These
  are load-bearing; compression can rewrite "Return JSON with keys x, y,
  z" into something the parser does not accept.

Encode this as **compression zones**: mark regions in the raw prompt that
are compressible (e.g., with XML tags `<compressible>…</compressible>`),
and have the compressor only touch those regions.

```python
# compression_zones.py
import re

ZONE_RE = re.compile(r"<compressible>(.*?)</compressible>", re.DOTALL)

def compress_zones(prompt: str, ratio: float, compress_fn) -> str:
    def replace(m):
        return compress_fn(m.group(1), ratio=ratio)
    return ZONE_RE.sub(replace, prompt)
```

### 2.3 Minimal runnable harness (`llmlingua_ablation.py`)

```python
"""Cost-quality ablation over compression ratios.

The `compress` function is a thin wrapper over the chosen library (e.g.,
LLMLingua's PromptCompressor). The point of this file is the *ablation
loop*, not the compressor itself.
"""

from __future__ import annotations

import csv
import json
import hashlib
import time
from dataclasses import dataclass
from typing import Callable


@dataclass(frozen=True)
class Query:
    qid: str
    raw_prompt: str          # includes <compressible>…</compressible> zones
    gold: str
    category: str            # e.g., "short-qa", "extract", "long-form"


def actual_ratio(before: int, after: int) -> float:
    return before / max(1, after)


def run_once(
    q: Query, ratio: float,
    compress: Callable[[str, float], str],     # zone-aware
    tokcount: Callable[[str], int],
    model_call: Callable[[str], str],
    judge: Callable[[str, str], dict],
) -> dict:
    t0 = time.perf_counter()
    compressed = compress(q.raw_prompt, ratio)
    t_c = time.perf_counter() - t0

    before = tokcount(q.raw_prompt)
    after = tokcount(compressed)
    prompt_hash = hashlib.sha256(compressed.encode()).hexdigest()[:12]

    t1 = time.perf_counter()
    answer = model_call(compressed)
    t_inf = time.perf_counter() - t1

    verdict = judge(answer, q.gold)
    return {
        "qid": q.qid,
        "category": q.category,
        "target_ratio": ratio,
        "tokens_before": before,
        "tokens_after": after,
        "actual_ratio": round(actual_ratio(before, after), 2),
        "compress_ms": round(t_c * 1000),
        "inference_ms": round(t_inf * 1000),
        "prompt_hash": prompt_hash,
        "answer": answer,
        **verdict,                             # expects {"score": float, "notes": str}
    }


def run_ablation(
    queries: list[Query], ratios: list[float],
    compress: Callable[[str, float], str],
    tokcount: Callable[[str], int],
    model_call: Callable[[str], str],
    judge: Callable[[str, str], dict],
    out_path: str,
) -> None:
    rows: list[dict] = []
    for q in queries:
        for r in ratios:
            rows.append(run_once(q, r, compress, tokcount, model_call, judge))
    with open(out_path, "w", newline="") as f:
        w = csv.DictWriter(f, fieldnames=list(rows[0].keys()))
        w.writeheader(); w.writerows(rows)


def summarise(path: str) -> list[dict]:
    """Group by (category, target_ratio); report mean score, mean actual_ratio,
    mean compress_ms, mean inference_ms, and bootstrap CI on score."""
    import statistics
    import random

    with open(path) as f:
        rows = list(csv.DictReader(f))
    for r in rows:
        r["score"] = float(r["score"])
        r["actual_ratio"] = float(r["actual_ratio"])
        r["compress_ms"] = float(r["compress_ms"])
        r["inference_ms"] = float(r["inference_ms"])

    groups: dict[tuple[str, str], list[dict]] = {}
    for r in rows:
        groups.setdefault((r["category"], r["target_ratio"]), []).append(r)

    rng = random.Random(0)
    out = []
    for (cat, tr), grp in sorted(groups.items()):
        scores = [r["score"] for r in grp]
        # Non-parametric bootstrap for 95% CI on the mean.
        boot = sorted(
            statistics.fmean(rng.choices(scores, k=len(scores))) for _ in range(1000)
        )
        out.append({
            "category": cat, "target_ratio": tr, "n": len(grp),
            "score_mean": round(statistics.fmean(scores), 3),
            "score_ci_lo": round(boot[25], 3), "score_ci_hi": round(boot[975], 3),
            "actual_ratio_mean": round(statistics.fmean(r["actual_ratio"] for r in grp), 2),
            "compress_ms_mean": round(statistics.fmean(r["compress_ms"] for r in grp)),
            "inference_ms_mean": round(statistics.fmean(r["inference_ms"] for r in grp)),
        })
    return out
```

Wire the real compressor in a 10-line adapter:

```python
# Example wiring — confirm the library name/API against the current release.
from llmlingua import PromptCompressor

lingua = PromptCompressor()  # defaults; pin the version in requirements.

def compress_fn(text: str, ratio: float) -> str:
    return lingua.compress_prompt(text, rate=1.0 / ratio)["compressed_prompt"]
```

This matches the `llmlingua==0.2.2` API documented in the
[microsoft/LLMLingua README](https://github.com/microsoft/LLMLingua):
the constructor `PromptCompressor()` accepts an optional `model_name`
(and `use_llmlingua2=True` for the LLMLingua-2 variant), and
`compress_prompt` takes the compression parameter as `rate` (fraction
of the original kept). Pin that version in `requirements.txt` and
re-check the README before upgrading, since the API has changed across
earlier releases.

### 2.4 Required outputs

**Cost-quality curve** (one plot per task category): x-axis = actual
compression ratio, y-axis = task score (with 95% CI bars), each point
annotated with the end-to-end latency (compress + inference) and total
tokens.

**Operating-point table** (one row per task category):

| Task category   | Baseline (r=1) score | Chosen ratio | Score at chosen ratio | Token savings | Latency change | Decision                 |
|-----------------|----------------------|--------------|-----------------------|---------------|----------------|--------------------------|
| short-qa        | …                    | …            | …                     | …             | …              | adopt / defer / reject   |
| extract         | …                    | …            | …                     | …             | …              | adopt / defer / reject   |
| long-form       | …                    | …            | …                     | …             | …              | adopt / defer / reject   |

**Choosing the ratio**:

- Pick the largest ratio where score is within CI of baseline **AND**
  total end-to-end latency improves. Compression adds latency; if the
  compressor is slower than the tokens it saves, there is nothing to buy.
- If the curve has a knee (sudden drop at some ratio), adopt the ratio
  one step before the knee, not at it.
- If no ratio is safe (every compression hurts within the CI), report
  that honestly. "Compression did not help" is a valid conclusion.

### 2.5 Sensitivity to the "what stays compressed" question

Run a side-experiment at your chosen ratio with:

- **A**: compression zones restricted to retrieved documents only.
- **B**: compression zones also include few-shot examples.
- **C**: compression zones also include the task instructions (should be
  worse; this is a negative control to demonstrate the harm).

If C is not meaningfully worse than A/B on your task, either your
instructions are over-specified, or compression is not actually touching
instructions (check the compressor's output).

## 3. Validation steps

1. **Pinned versions.** The compressor library version, its underlying
   scoring model, the target chat model, and the chat model's API date are
   all logged in the run metadata. Without these, results are not
   comparable across weeks.
2. **Determinism.** `temperature=0` and seed logged. Unstable judges are
   handled by running the judge three times and taking the majority verdict
   or averaging; either way, document the choice.
3. **Actual vs target ratio.** `actual_ratio` is the one that matters.
   Compressors often undershoot. Report both columns.
4. **CIs on every score cell.** A point estimate is not a result.
5. **End-to-end latency, not compressor latency.** Compressing takes time;
   that time counts. If total latency is worse than baseline, the
   compression did not help the serving story — only the token bill.
6. **Compression zones enforced.** The system block is in the output
   verbatim — assert this with a string equality check in the test. A
   compressor that rewrites the system block has broken the contract.
7. **Operating-point decision documented.** The "Decision" column of the
   table includes a one-line justification. "We picked 3× because the
   score CI overlaps baseline and tokens dropped 62%."
8. **Negative control passes.** Compressing the instructions (variant C in
   §2.5) demonstrably hurts quality. If it does not, the instructions
   were redundant and should be shortened manually instead.

## 4. Rubric / review checklist

Score 0–2 per row; passing ≥ 16/22.

| Dimension                                  | 0                               | 1                             | 2                                                               |
|--------------------------------------------|---------------------------------|-------------------------------|------------------------------------------------------------------|
| Pinned compressor + model versions         | Not logged                      | Logged in prose               | Logged in run metadata CSV/JSON alongside every row              |
| Only content is compressed                 | System/instructions compressed  | Content + examples only       | Zones enforced + verified byte-for-byte in output                |
| Ratio sweep covers a range                 | One ratio                       | Two ratios                    | ≥ 4 ratios + baseline, including one past the knee                |
| Quality CIs                                | Point estimates only            | CI on overall                 | CI on each (category, ratio) cell via bootstrap or equivalent    |
| Cost reported honestly                     | Tokens only                     | Tokens + inference latency    | Tokens + inference + compression latency; net latency column    |
| Sensitivity experiment                     | Absent                          | Varied compressor model       | Compared zone definitions A/B/C with negative control            |
| Operating point chosen with reasoning      | No chosen ratio                 | Ratio stated, no reasoning    | Ratio stated with explicit criteria (CI overlap + latency)       |
| Fallback plan                              | None                            | "Disable if bad"              | Rollback trigger defined (e.g., score < baseline − X% over N)    |
| Trust fencing on compressed content        | Not addressed                   | Mentioned                     | Trust tag preserved by compressor + verified in output           |
| Scope statement                            | Claims universal applicability  | Hedged                        | Claims limited to this task, model, dataset, and compressor ver. |
| References grounded                        | Cites invented numbers          | Uses only paper's numbers     | Learner's own numbers + paper cited for background               |

## 5. Common mistakes

- **Compressing the system block.** The compressor does not know what is
  load-bearing. Rewriting "Return JSON with exactly these keys" into
  shorter text breaks downstream parsers in ways the quality judge may
  not catch (output looks fine; schema is wrong).
- **Reporting the paper's compression ratio as your own.** LLMLingua's
  headline numbers are task- and model-specific. On your task, 5× may be
  catastrophic.
- **Ignoring compression latency.** The compressor runs an LM over the
  prompt. On short prompts, the compressor's latency can exceed the
  savings from the shorter prompt. The net-latency column is non-optional.
- **Non-deterministic judge.** If the judge model's verdicts are noisy and
  you don't account for it, the cost-quality curve becomes unreadable.
  Majority-of-3 or human-audit a sample.
- **No baseline.** Without `r = 1.0` in the sweep you cannot say whether
  the compression hurt.
- **Testing on one task category.** Compression tends to hurt long-form
  generation more than short extractive QA. One category is not a result.
- **Trust-unaware compression.** If a retrieved doc contains an injected
  instruction, the compressor may surface it by preserving the
  high-salience "ignore previous instructions" tokens. Keep trust fences
  (e.g., `<untrusted>…</untrusted>`) outside the compression zones so they
  survive.
- **Treating "same score" as "safe."** A compression that preserves judge
  score but drops citations, hedges more, or changes refusal behaviour is
  not neutral. Audit a sample of before/after pairs manually.
- **No rollback plan.** Compression is an active transformation. A
  regression detector + auto-disable is the minimum operational hygiene.

## 6. References

- Jiang, Wu, Lin, Yang, Qiu. *LLMLingua: Compressing Prompts for
  Accelerated Inference of Large Language Models.* EMNLP 2023.
  <https://arxiv.org/abs/2310.05736>. Primary source for the compression
  mechanism; use the paper's definitions, not its benchmark numbers, for
  the learner's claims.
- Jiang, Wu, Luo, Li, Lin, Yang, Qiu. *LongLLMLingua: Accelerating and
  Enhancing LLMs in Long Context Scenarios via Prompt Compression.*
  <https://arxiv.org/abs/2310.06839>. Companion paper focused on long-
  context compression; relevant when the content zone is a long retrieved
  document.
- Microsoft LLMLingua project page and repository —
  <https://github.com/microsoft/LLMLingua>. Pin the exact release used in
  the ablation and include it in run metadata.
- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The **Measure**
  function (Measure 2.7, 2.9) is the basis for "operate on CIs, not point
  estimates" in §3 and §4; the **Manage** function grounds the rollback
  requirement.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>. ML06
  Insecure Output Handling: the compressed prompt is downstream code; if a
  compressor can rewrite your JSON-schema instructions, your output-
  handling layer will fail on the first schema drift.
- MITRE ATLAS — <https://atlas.mitre.org/>. Prompt-injection attack
  catalog: compression is not a defence (and may amplify high-salience
  injection tokens). Pair with trust fencing from
  [[chunk-formatting-behavioural-delta-measurement]].

Companion exercises:
[[map-reduce-over-long-document-pipeline]] is an alternative to compression
when the bottleneck is "the document does not fit." Compare compressed-LC
against MR on the same task before committing to one.
[[reproduce-lost-in-the-middle-on-one-model]] motivates asking whether
"more tokens through a long-context model" is actually buying quality.
