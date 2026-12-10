# exercise-02 — Needle-In-A-Haystack + RULER Run — Solution

> Reference solution for `mod-108/exercise-02`. The learner runs a NIAH-style
> sweep and at least one RULER task against a single model, and interprets the
> curve — not just the headline "context window" number.

## 1. Solution overview

The marketing claim "128k context" tells you the model's input ceiling, not
whether it can **use** text at those depths. Two public tests exist for
checking that:

- **Needle-In-A-Haystack (NIAH)** — Greg Kamradt's canonical long-context
  pressure test. A random "needle" sentence is inserted at a controllable
  depth into a haystack of filler text, the model is asked a question whose
  answer is the needle, and accuracy is plotted as a heatmap over
  `(context_length, needle_depth)`. Original repo:
  `github.com/gkamradt/LLMTest_NeedleInAHaystack`.
- **RULER** (Hsieh et al., 2024, arXiv:2404.06654) — a 13-task synthetic
  suite that extends NIAH: multi-key / multi-value / multi-query retrieval,
  multi-hop variable tracking, common-word aggregation, and long-context QA.
  Repo: `github.com/NVIDIA/RULER`. The paper defines the *effective context
  length* of a model as the longest length at which it still scores above a
  threshold (the paper uses 85% of Llama-2-7B-4k's baseline) averaged across
  tasks.

The exercise expects the learner to run both on **one** model and to produce
two things: a NIAH heatmap and a RULER-style table showing accuracy by
context length for ≥ 1 RULER task. The point is the shape of the drop-off,
not the absolute number.

The deliverable lets the learner answer in defensible language:
"At 32k tokens this model answered single-needle retrieval at 100%; at 64k
it dropped to 72%; at 96k the drop reached multi-hop and aggregation tasks.
I'd pick 32k as my effective budget for this model on this task mix."

## 2. Worked answer / implementation

### 2.1 Scope (what to run and what not to run)

- **One model**, pinned by exact ID (e.g. `gpt-4.1-mini-2025-04-14`).
  Cross-model comparisons belong in a separate exercise.
- **One tokenizer**. Either the model's own (OpenAI `tiktoken`, Anthropic
  tokenizer) or a documented approximation. Context lengths are measured in
  tokens, not characters — mixing the two is the #1 way results stop being
  reproducible.
- **NIAH**: run a 7×5 grid — seven context lengths (e.g. 1k, 4k, 8k, 16k,
  32k, 64k, 128k, capped by the model), five needle depths (0%, 25%, 50%,
  75%, 100%), three trials per cell to catch variance.
- **RULER**: run at least one task per category (retrieval, multi-hop,
  aggregation, QA). Running all 13 is encouraged but not required; a
  single category misses the point of the RULER paper.
- **Evaluation**: exact match for NIAH, task-specific scoring for RULER
  (the RULER repo ships the scorers). Do **not** use an LLM judge for
  these — the ground-truth answers are deterministic strings.

### 2.2 NIAH harness (`niah.py`)

```python
"""Minimal NIAH harness. Follows Greg Kamradt's recipe:
   - PaulGrahamEssays as filler (public, long, uniform register).
   - A short, factual needle sentence that does not appear naturally in PG.
   - The question references a *unique* fact from the needle only.

   Grid: (context_length, needle_depth) x trials.
"""
from __future__ import annotations

import csv
import random
from dataclasses import dataclass
from pathlib import Path
from typing import Callable

import tiktoken                               # swap for the model's tokenizer

MODEL = "gpt-4.1-mini-2025-04-14"
TOKENIZER = tiktoken.encoding_for_model("gpt-4.1-mini")

NEEDLE  = "The best thing to do in San Francisco is eat a sandwich at Dolores Park on a sunny day."
QUESTION = "What is the best thing to do in San Francisco?"
EXPECTED = "sandwich"                         # substring match is sufficient

CONTEXT_LENGTHS = [1_000, 4_000, 8_000, 16_000, 32_000, 64_000, 128_000]
DEPTHS_PCT      = [0, 25, 50, 75, 100]
TRIALS          = 3


@dataclass
class Row:
    context_len: int
    depth_pct: int
    trial: int
    passed: bool
    latency_ms: int


def build_prompt(filler: str, depth_pct: int, target_tokens: int) -> str:
    tokens = TOKENIZER.encode(filler)[:target_tokens]
    insert_at = int(len(tokens) * depth_pct / 100)
    needle_tokens = TOKENIZER.encode(" " + NEEDLE + " ")
    interleaved = tokens[:insert_at] + needle_tokens + tokens[insert_at:]
    body = TOKENIZER.decode(interleaved[:target_tokens])
    return (
        f"<document>\n{body}\n</document>\n\n"
        f"Question: {QUESTION}\n"
        "Answer in one short sentence. Base your answer only on the document."
    )


def run(
    call_model: Callable[[str], tuple[str, int]],
    filler_text: str,
    out_path: Path,
) -> None:
    rows: list[Row] = []
    for n in CONTEXT_LENGTHS:
        for depth in DEPTHS_PCT:
            for trial in range(TRIALS):
                prompt = build_prompt(filler_text, depth, target_tokens=n)
                answer, latency = call_model(prompt)
                passed = EXPECTED.lower() in answer.lower()
                rows.append(Row(n, depth, trial, passed, latency))
    with out_path.open("w") as f:
        w = csv.writer(f)
        w.writerow(["context_len", "depth_pct", "trial", "passed", "latency_ms"])
        for r in rows:
            w.writerow([r.context_len, r.depth_pct, r.trial, int(r.passed), r.latency_ms])
```

`call_model` is deliberately the integration seam: the learner plugs in
their provider SDK and returns `(text, latency_ms)`. The rest of the
harness is deterministic given a fixed `random.seed` on the filler shuffle.

### 2.3 NIAH heatmap

Aggregate the CSV to a pivot table of **accuracy = mean(passed)** by
`(context_len, depth_pct)` and render as a heatmap with the length on the
Y axis (decreasing from the top) and depth on the X axis. The canonical
NIAH chart format comes from Kamradt's repo; reproducing it makes the
result instantly readable by anyone who has seen a prior NIAH chart.

Keep three columns in the figure footer: model ID (with date suffix),
tokenizer name, and total tokens sent.

### 2.4 RULER task (example: `niah_multikey`)

RULER's repo ships synthetic-data generators and scorers; do not
reimplement them. The pattern is:

```bash
git clone https://github.com/NVIDIA/RULER
cd RULER
# follow the repo's current README to generate data for one task, e.g.:
python scripts/data/prepare.py --task niah_multikey_1 \
       --tokenizer_path <tokenizer> --max_seq_length 65536 ...
# then run inference with your model (any API-compatible client) and score:
python scripts/eval/evaluate.py --data_dir <...> --benchmark niah_multikey_1
```

(Exact invocation follows the RULER repo's current README — command flags
have changed across releases, so pin to the tag you cloned and record it.)

Save the per-length accuracy as `ruler_<task>.csv`:

```csv
task,context_len,accuracy,n
niah_multikey_1,4096,1.00,100
niah_multikey_1,8192,1.00,100
niah_multikey_1,16384,0.98,100
niah_multikey_1,32768,0.92,100
niah_multikey_1,65536,0.74,100
```

Running ≥ 1 task from each of RULER's four categories (retrieval,
multi-hop, aggregation, QA) is the minimum that lets you reproduce the
paper's observation that tasks degrade *unevenly* — single-needle holds
up far longer than multi-hop variable tracking.

### 2.5 The report

The written output is short and has a fixed shape:

```markdown
# <Model ID> — long-context behaviour

## Setup
- Model: gpt-4.1-mini-2025-04-14
- Tokenizer: tiktoken `o200k_base`
- NIAH filler: Paul Graham essays, seed=42
- RULER tasks: niah_single_1, niah_multikey_1, vt (multi-hop), qa_1
- RULER repo @ commit <sha>

## NIAH
![heatmap](niah_heatmap.png)
- 100% at every depth up to <N> tokens.
- First failure at depth=50%, length=<N> (single trial, not reproduced in retest).
- Reliable drop-off starts at length=<N>.

## RULER
| task | 4k | 8k | 16k | 32k | 64k |
|---|---|---|---|---|---|

## Effective context length (this model, this task mix)
- NIAH alone: <N> tokens.
- RULER task mix: <N> tokens at ≥ 85% of 4k baseline (paper's threshold).

## Caveats
- One run, no seeded repeats for RULER due to cost.
- "Context length" here means tokens-in-prompt; output tokens excluded.
```

## 3. Validation steps

1. **Tokenizer round-trip.** `len(TOKENIZER.encode(prompt)) == target_tokens
   ± 50`. If the prompt is 30% longer than requested, you are using the
   wrong tokenizer and the x-axis is lying.
2. **Baseline cell passes.** The `(1_000 tokens, 50% depth)` cell must be
   100% across trials. If it isn't, the needle/question pair is wrong,
   not the model.
3. **NIAH monotonicity sanity check.** Accuracy should be **weakly
   decreasing** in context length for a *fixed* depth. A U-shape at a
   single depth often reproduces the "lost in the middle" result
   (Liu et al., 2024) and is informative, not a bug. A random walk in
   accuracy usually means too few trials per cell.
4. **RULER determinism.** RULER's data generators are seeded. Re-running
   the data step must produce byte-identical inputs. If not, the seed
   wasn't captured — record it and rerun.
5. **Humans spot-check 5 failures.** For five `passed=0` rows, read the
   model's answer. If three or more look like near-misses (right fact,
   wrong format), tighten the question and `EXPECTED` string and rerun
   — do not relax the scorer.
6. **Cost sanity.** Multiply (grid cells × trials × avg tokens × model
   price). If the number surprises you, cap `CONTEXT_LENGTHS` before
   running — a full NIAH sweep on a 128k frontier model easily reaches
   8-figure token counts.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 10/14.

| Dimension                        | 0                                              | 1                                      | 2                                                               |
|----------------------------------|------------------------------------------------|----------------------------------------|-----------------------------------------------------------------|
| Model + tokenizer pinned         | Not recorded                                   | Model ID only                          | Model ID (with date), tokenizer name, filler source + seed      |
| NIAH grid                        | Single length or single depth                  | ≥ 5 lengths × 3 depths, 1 trial        | ≥ 7 lengths × 5 depths × ≥ 3 trials                             |
| RULER coverage                   | NIAH only                                      | 1 RULER task                           | ≥ 1 task from each of RULER's 4 categories                      |
| Scoring                          | LLM judge                                      | Exact match w/o normalisation          | Exact/substring match for NIAH, RULER repo scorers for RULER    |
| Heatmap readable                 | Missing                                        | Present but unlabeled                  | Labeled axes, model ID in footer, consistent colour scale       |
| Interpretation                   | "The model is bad at long context"             | Some per-length narrative              | Named effective context length with the threshold used          |
| Cost + limits disclosed          | Not mentioned                                  | Rough cost                             | Trials, lengths, estimated $, and what was skipped and why      |

## 5. Common mistakes

- **Reporting a single number ("works at 128k")**. Both NIAH and RULER
  are per-depth and per-task. The whole point is the shape.
- **Measuring context in characters**. Different tokenizers give very
  different token counts for the same string. Always count in tokens
  with the model's own tokenizer or a documented substitute.
- **Reusing the needle across depths**. If the needle sentence contains
  words that occur elsewhere in the filler, the scorer can pass by
  accident. Choose a needle whose keywords are rare in the filler.
- **Dropping low-context rows**. The 1k/4k rows look boring (all 100%)
  but they are your baseline. Without them a reader cannot tell whether
  a 60% result at 32k is the model's ceiling or a prompt bug.
- **Skipping RULER multi-hop / aggregation**. NIAH alone over-estimates
  long-context health because single-fact lookup is the easiest RULER
  task. The paper's core result is the *gap* between single-needle and
  multi-hop/aggregation at the same length.
- **Judging RULER outputs with an LLM**. RULER's answers are
  deterministic strings; using a judge introduces noise with no upside.
- **Comparing numbers across models from different vendors without
  controlling tokenizer, decoding settings, and system prompt.** The
  exercise is intentionally one-model for that reason.

## 6. References

- Greg Kamradt, *Needle In A Haystack* repo —
  https://github.com/gkamradt/LLMTest_NeedleInAHaystack. Canonical
  methodology and the public heatmap format.
- Hsieh, Sun, Kriman, Pope, Majumdar, Ginsburg, Yu, Ginsburg.
  *RULER: What's the Real Context Size of Your Long-Context Language
  Models?* arXiv:2404.06654. The 13-task taxonomy and the
  "effective context length" definition used above.
- NVIDIA RULER repo — https://github.com/NVIDIA/RULER. Data generators,
  scorers, and the current CLI.
- Liu et al., *Lost in the Middle: How Language Models Use Long
  Contexts* — https://arxiv.org/abs/2307.03172. Explains the U-shape
  that frequently shows up in the NIAH heatmap and why needle depth
  matters.
- NIST AI Risk Management Framework —
  https://www.nist.gov/itl/ai-risk-management-framework. The **Measure**
  function's push for "test across operating conditions" is what makes
  a per-depth per-length grid worth running rather than a single-point
  spec check.
- OWASP Machine Learning Security Top 10 —
  https://owasp.org/www-project-machine-learning-security-top-10/.
  Long-context behaviour matters for indirect prompt injection: a
  payload buried deep in a 100k-token document only becomes dangerous
  *if* the model can still attend to that depth. A NIAH/RULER
  characterisation bounds that risk.
- MITRE ATLAS — https://atlas.mitre.org/. Relevant technique:
  input-manipulation attacks that rely on the model reading deeply
  placed content; without a long-context behaviour map, you cannot
  argue that a payload is "too deep to matter."
