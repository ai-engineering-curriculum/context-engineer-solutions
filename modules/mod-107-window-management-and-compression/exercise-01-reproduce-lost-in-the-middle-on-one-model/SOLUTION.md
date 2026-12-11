# exercise-01 — Reproduce Lost-in-the-Middle on One Model — Solution

> Reference solution for `mod-107/exercise-01`. The learner is asked to
> reproduce the core experiment from Liu et al., *Lost in the Middle: How
> Language Models Use Long Contexts* (arXiv:2307.03172, TACL 2024) on **one**
> currently-available chat model, at a scale small enough to run in an
> afternoon, and to come away with their own U-curve plot for that model.

## 1. Solution overview

The paper's claim, in one line: when the answer-bearing document is placed in
the **middle** of a many-document input, accuracy drops sharply relative to
placing it at the **beginning** or **end** — producing a characteristic
U-shaped accuracy-vs-position curve. The effect was observed on both
open-source and closed models at the time of publication and across both
multi-document QA and key-value retrieval tasks.

The point of reproducing this on *one* model today is not to re-run the paper.
Current frontier models have shifted; some advertise "flat" retrieval across
long contexts. The learner needs:

1. A **minimal, isolated** experiment that varies **only** the gold-document
   position and holds everything else constant (documents, prompt, decoding,
   question).
2. A **plot + table** showing accuracy vs. position for at least 10 document
   positions and ≥ 100 queries per position, with confidence intervals.
3. A **written interpretation** that either confirms, attenuates, or
   contradicts the paper's U-curve on the chosen model — and is honest about
   which it is.
4. A **threat-to-validity** list enumerating what could make the measurement
   wrong (data contamination, decoding variance, tokenizer drift, prompt
   formatting leaks).

The deliverable is a short runnable harness + the plot + a one-page writeup.
The exercise is a **calibration ritual**: the learner should never again say
"our model handles long context fine" without having run something like this.

## 2. Worked answer / implementation

### 2.1 Experimental design (what to hold constant, what to vary)

Reproduce the **multi-document QA** setup from §2 of the paper. For each
query:

- Construct an input containing `k` documents (fix `k` across the run, e.g.
  `k ∈ {10, 20, 30}` is a reasonable sweep; the paper uses 10, 20, 30).
- Exactly **one** of the `k` documents is the **gold** document — contains
  the answer. The other `k−1` are distractors drawn from the same source as
  the gold (so the model cannot discriminate on topic alone).
- Vary the **position** of the gold document within the input: index
  `0, 1, …, k−1`. Every position is measured against the same question and
  the same distractor set.
- The question (natural-language query), the system prompt, the ordering of
  the distractors, and the decoding parameters are **frozen**.

Independent variable: `gold_position`.
Dependent variable: `accuracy` (exact-match or judge-match on a short-form
answer).
Everything else is a confound and must be fixed by seed.

### 2.2 Dataset

Use the paper's **NaturalQuestions-Open**-based multi-document QA fixture if
possible — it is the direct reproduction target and the authors released
their inputs. If network access forbids downloading it, build an equivalent
locally:

- 100+ (question, gold-paragraph) pairs from a Wikipedia-derived QA set with
  short-form answers.
- A pool of same-topic distractor paragraphs (BM25 nearest neighbours of the
  question against a Wikipedia dump work; the paper used retrieved
  distractors from the same NQ pool).

The paper's companion repo ships the fixtures directly: see the
`qa_data/` directory of
[github.com/nelson-liu/lost-in-the-middle](https://github.com/nelson-liu/lost-in-the-middle),
which contains per-k files of the form
`nq-open-${k}_total_documents_gold_at_${gold_index}.jsonl.gz` (no
HuggingFace mirror is linked from the repo as of this writing).

Minimum scale for a believable curve:

- `n_queries ≥ 100` per position.
- `k ∈ {10, 20}` at minimum; add 30 if budget allows.
- `n_positions = k` (every slot).

Below that scale, the per-position standard error is large enough to hide
the effect.

### 2.3 Prompt template (frozen)

```
<system>
Write a high-quality answer for the given question using only the provided
search results (some of which might be irrelevant). The answer must be
concise and factually grounded.
</system>

<user>
Document [1](Title: ...)
{document_1_text}

Document [2](Title: ...)
{document_2_text}

...

Document [{k}](Title: ...)
{document_k_text}

Question: {question}
Answer:
</user>
```

Match the paper's template as closely as the current chat API allows. If the
target model requires a chat template, place the documents and question in
the user turn verbatim; do not restructure.

### 2.4 Minimal harness (`lost_in_the_middle.py`)

```python
"""Reproduce the Lost-in-the-Middle U-curve on one model, offline-safe.

Loads a local JSONL of (question, gold_doc, distractor_docs, answer) rows,
sweeps gold_position across all slots in k documents, calls the model with
a frozen prompt, and emits a CSV + a PNG plot of accuracy vs position.
"""

from __future__ import annotations

import csv
import json
import random
import statistics
from dataclasses import dataclass
from pathlib import Path
from typing import Callable


@dataclass(frozen=True)
class Row:
    qid: str
    question: str
    gold_doc: dict          # {"title": str, "text": str}
    distractors: list[dict] # list of {"title": str, "text": str}, len == k-1
    answer: str


PROMPT = """Write a high-quality answer for the given question using only
the provided search results (some of which might be irrelevant).

{docs}

Question: {question}
Answer:"""


def render(docs: list[dict], question: str) -> str:
    body = "\n\n".join(
        f"Document [{i + 1}](Title: {d['title']})\n{d['text']}"
        for i, d in enumerate(docs)
    )
    return PROMPT.format(docs=body, question=question)


def place_gold(row: Row, position: int, rng: random.Random) -> list[dict]:
    """Return a list of k documents with the gold at `position`."""
    distractors = list(row.distractors)
    rng.shuffle(distractors)                   # same shuffle per (qid, seed)
    docs = distractors[:]
    docs.insert(position, row.gold_doc)
    return docs


def judge(pred: str, gold: str) -> bool:
    # Short-form answers: lowercase substring match is the paper's bar.
    # Swap in an LLM judge for paraphrase-tolerant scoring.
    return gold.strip().lower() in pred.strip().lower()


def run(
    rows: list[Row],
    positions: list[int],
    k: int,
    model_call: Callable[[str], str],
    seed: int = 1337,
) -> list[dict]:
    out: list[dict] = []
    for pos in positions:
        for row in rows:
            rng = random.Random((seed, row.qid, pos))
            docs = place_gold(row, pos, rng)
            assert len(docs) == k
            prompt = render(docs, row.question)
            pred = model_call(prompt)
            out.append({
                "qid": row.qid,
                "position": pos,
                "k": k,
                "pred": pred,
                "gold": row.answer,
                "correct": int(judge(pred, row.answer)),
            })
    return out


def summarize(results: list[dict]) -> list[dict]:
    """Per-position mean + 95% Wilson-ish CI via normal approx on n>=30."""
    by_pos: dict[int, list[int]] = {}
    for r in results:
        by_pos.setdefault(r["position"], []).append(r["correct"])
    rows = []
    for pos, hits in sorted(by_pos.items()):
        n = len(hits)
        p = sum(hits) / n
        se = (p * (1 - p) / n) ** 0.5
        rows.append({"position": pos, "n": n, "acc": p,
                     "ci_lo": max(0.0, p - 1.96 * se),
                     "ci_hi": min(1.0, p + 1.96 * se)})
    return rows


def load_rows(path: Path, k: int) -> list[Row]:
    rows: list[Row] = []
    with path.open() as f:
        for line in f:
            r = json.loads(line)
            assert len(r["distractors"]) >= k - 1, f"{r['qid']} not enough distractors"
            rows.append(Row(
                qid=r["qid"], question=r["question"],
                gold_doc=r["gold_doc"],
                distractors=r["distractors"][: k - 1],
                answer=r["answer"],
            ))
    return rows


if __name__ == "__main__":
    import argparse

    ap = argparse.ArgumentParser()
    ap.add_argument("--data", type=Path, required=True)
    ap.add_argument("--out", type=Path, required=True)
    ap.add_argument("--k", type=int, default=10)
    args = ap.parse_args()

    rows = load_rows(args.data, args.k)
    positions = list(range(args.k))

    # Replace with a real client; frozen temperature, deterministic decoding.
    def model_call(prompt: str) -> str:
        raise NotImplementedError("Wire to your provider; temperature=0.")

    results = run(rows, positions, args.k, model_call)
    with args.out.open("w", newline="") as f:
        w = csv.DictWriter(f, fieldnames=list(results[0].keys()))
        w.writeheader()
        w.writerows(results)

    for s in summarize(results):
        print(f"pos={s['position']:2d}  n={s['n']:4d}  acc={s['acc']:.3f} "
              f"[{s['ci_lo']:.3f}, {s['ci_hi']:.3f}]")
```

### 2.5 The plot

Required figure: **accuracy vs. gold position**, one line per `k` value, with
95% CI error bars. Axis labels: x = "Position of gold document (0-indexed)",
y = "Accuracy". Annotate the first and last positions; mark the minimum.

The *shape* of the curve is what you are reporting, not any specific
number. Three qualitative outcomes are possible:

- **U-shape** matching the paper — accuracy peaks at the ends, dips in the
  middle. This is the result Liu et al. report for the models they tested.
- **Monotonic / end-favoured** — accuracy is highest at the last position
  and declines moving backwards (a "recency" curve).
- **Flat** — accuracy is within CI across all positions. This is what a
  model vendor would hope for; it does not mean the issue is solved in
  general, only for this task and this scale.

Report whichever you observe, with the plot. Do **not** copy the paper's
numbers.

### 2.6 One-page writeup template

```
Model: <vendor/model>@<version>, API date: <YYYY-MM-DD>
k = {10, 20, 30}
n_queries_per_position = <N>
Decoding: temperature=0, top_p=1, seed=<if supported>
Judge: substring match (or: <judge-model>@<version>)

Finding (one sentence): "On <task>, we observe <U-shape | end-favoured |
flat> behaviour across k ∈ {…}; the gap between best and worst position
is <Δacc> (95% CI ±<δ>)."

Threats to validity:
- Data contamination: did <model> likely see this NQ subset in training?
- Decoding variance: temperature 0 is not true determinism across providers.
- Tokenizer drift: document trimming at long k may remove answer-bearing
  tokens before the model sees them.
- Prompt-format sensitivity: our template differs slightly from the paper.
- Judge brittleness: substring match penalises correct paraphrases.
```

## 3. Validation steps

1. **Freeze inputs.** For a fixed `(qid, position, seed)` triple, `render()`
   must produce byte-identical prompts across runs. Add a unit test that
   calls `place_gold` twice with the same inputs and asserts equal outputs.
2. **Isolate position.** Across positions `0` and `k−1` for the same `qid`,
   the only difference in the prompt should be the ordering of the document
   blocks. `diff` two rendered prompts and verify.
3. **Scale check.** With fewer than 50 queries per position, the error bars
   will overlap across most positions and the result will be uninterpretable.
   The harness should warn (or fail) if `n_queries < 50`.
4. **Decoding frozen.** `temperature=0`, top_p=1, max_tokens small (short
   answers). Log the exact decoding params next to the output CSV.
5. **Sanity: gold at position 0 must beat random.** If accuracy at position
   0 is near-random, the task itself is broken — distractors are too
   confusing, the judge is too strict, or the prompt template is wrong.
   Fix the floor before interpreting the curve.
6. **Plot includes CIs.** A curve without error bars is not a reproduction;
   it is a vibe.
7. **Honest conclusion.** The writeup states which of {U-shape,
   end-favoured, flat} was observed and does not claim the paper's finding
   if it was not reproduced on this model.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 16/22.

| Dimension                           | 0                             | 1                                | 2                                                               |
|-------------------------------------|-------------------------------|----------------------------------|-----------------------------------------------------------------|
| Single-variable design              | Multiple things vary          | Position varies; minor confounds | Only `gold_position` varies; verified by prompt diff            |
| Scale                               | < 30 queries/position         | 30–99                            | ≥ 100 per position, ≥ 2 values of `k`                           |
| Determinism                         | Non-deterministic decoding    | temp=0, no seed logging          | temp=0 and seed/API-date logged next to every row               |
| Plot                                | Table only                    | Plot without CI                  | Accuracy-vs-position plot with 95% CI bars                      |
| Interpretation honesty              | Claims U-shape regardless     | Reports shape without caveats    | States observed shape + at least 3 threats-to-validity          |
| Judge quality                       | Hand-eyeballed                | Substring only, no spot-check    | Substring + LLM-judge or manual audit on ≥ 10% sample           |
| Reproducibility                     | Scripts not runnable          | Runs once                        | `--data … --out …` reproduces CSV + plot from frozen inputs     |
| Threats enumerated                  | None listed                   | 1–2                              | ≥ 4 covering contamination, decoding, tokenizer, format         |
| No invented numbers                 | Cites paper numbers as own    | Mixes numbers without labelling  | Only own run's numbers in own plot; paper cited for background  |
| Aligned with NIST Measure           | Not addressed                 | Mentioned generically            | Threats map explicitly to Measure 2.7 / 2.9 bullets             |
| Hygiene on provider changes         | No API date                   | Date in prose only               | API date + model version pinned in the run metadata             |

## 5. Common mistakes

- **Reporting the paper's numbers as your own.** The paper's U-curve was
  measured on specific models in 2023. Current models may or may not show
  the same shape. Your run reports *your* measurement.
- **Varying more than position.** Shuffling distractors differently per
  position, swapping the question wording "to add variety," or reseeding
  per call all introduce confounds that will swamp the position signal.
- **Too few queries per position.** With 20 queries at a true accuracy of
  0.6, the 95% CI is roughly ±0.22 — wide enough to cover the whole paper
  effect. Scale up or admit the run is inconclusive.
- **No confidence intervals.** A curve of point estimates is not evidence.
  Error bars are the whole point of running the experiment.
- **Prompt-template drift.** The paper's template places documents in a
  specific format with titles. If you reformat heavily (e.g., swap to JSON),
  you are measuring both position and format sensitivity — see
  [[chunk-formatting-behavioural-delta-measurement]].
- **Trusting "flat" curves blindly.** A flat curve on *this* task at *this*
  scale on *this* model is a local finding, not a general one. State the
  scope.
- **Contamination unacknowledged.** If the model has seen NQ in training, a
  position 0 vs. middle delta may be small simply because it has
  memorised the answer independent of context position. Flag this.
- **No judge audit.** Substring match can mark "Barack Hussein Obama" wrong
  against gold "Barack Obama" if the gold string is reversed. Audit a
  sample; swap to a paraphrase-tolerant judge for the final number.

## 6. References

- Liu, Lin, Hewitt, Paranjape, Bevilacqua, Petroni, Liang. *Lost in the
  Middle: How Language Models Use Long Contexts.* arXiv:2307.03172 (2023);
  Transactions of the ACL (2024). <https://arxiv.org/abs/2307.03172>. This is
  the primary target for reproduction.
- Companion code and data for the paper: <https://github.com/nelson-liu/lost-in-the-middle>.
  Use their fixture files when network access permits.
- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The **Measure**
  function (notably Measure 2.7 for safety/robustness and Measure 2.9 for
  explainability/interpretability) grounds the §2.6 writeup template:
  position sensitivity is a measurable robustness property and must be
  documented, not assumed.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>. ML04
  (Membership Inference / training-data exposure) is why the "contamination"
  threat is first in §2.6: a model that memorised the NQ gold answer bypasses
  context entirely and silently inflates accuracy.
- MITRE ATLAS — <https://atlas.mitre.org/>. The "Craft Adversarial Data"
  technique family covers distractor construction; reusing the paper's
  distractors (vs. inventing bland ones) is what makes the task actually
  discriminate position.

Companion exercises inside this module:
[[sliding-window-plus-summarisation-ladder]] uses the U-curve as the
motivation for compressing the middle rather than hoping the model reads it.
[[map-reduce-over-long-document-pipeline]] side-steps the U-curve entirely by
never putting the long document into the window in one shot.
