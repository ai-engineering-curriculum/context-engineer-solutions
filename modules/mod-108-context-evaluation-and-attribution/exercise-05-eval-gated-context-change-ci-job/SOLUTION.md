# exercise-05 — Eval-Gated Context-Change CI Job — Solution

> Reference solution for `mod-108/exercise-05`. The learner wires a CI job
> that runs the module's evals (Ragas / Promptfoo / optionally RULER) on a
> PR that changes anything in the envelope, and blocks merge if the metrics
> regress.

## 1. Solution overview

Once the evals from the prior exercises exist, the next failure mode is
**drift via unreviewed prompt edits** — someone edits a system prompt or a
chunker, no eval runs, and the regression lands in production. A CI gate
turns the evals from a local habit into a merge-blocking policy.

The job must be:

- **Scoped**: only run on PRs that touch "context surface" paths
  (prompts, retrieval config, chunking code, envelope templates). A gate
  that runs on every PR gets disabled within a week.
- **Deterministic**: pinned judge model, frozen fixtures, cached runs.
  Flaky gates get bypassed with `[skip ci]` and the problem is worse.
- **Cheap enough**: a baseline eval under 10 minutes and under a
  predictable dollar amount. If the gate costs $30/PR, it won't survive
  budget review.
- **Interpretable**: when it fails, a comment on the PR names the
  metric, the delta, and the five worst questions. Not "eval failed."

The deliverable is a GitHub Actions workflow plus the supporting scripts
to compute metric deltas vs. a committed baseline and to post the diff
back to the PR.

## 2. Worked answer / implementation

### 2.1 What counts as a "context change" (path filter)

Decide the paths that trigger the gate; commit the list so it's
auditable. Example:

```yaml
# .github/eval-paths.yaml
trigger_paths:
  - "prompts/**"
  - "templates/**"
  - "retrieval/**"
  - "chunking/**"
  - "config/envelope*.yaml"
```

Anything in that list on a PR fires the gate. Code paths that change
model wiring (SDKs, auth) are **not** context changes and shouldn't
trigger — keep this list tight.

### 2.2 Baseline artefact (`eval/baseline.json`)

The gate compares against a committed baseline, not a live rolling
average. The baseline is regenerated manually and committed when:

- An intentional metric improvement is accepted.
- The eval dataset changes.
- The judge/model is rebumped.

Shape:

```json
{
  "generated_at_commit": "e1fb13c",
  "corpus_rev":          "acme-policies@2025-11-17",
  "judge_model":         "gpt-4.1-mini-2025-04-14",
  "n_questions":         40,
  "metrics": {
    "ragas": {
      "context_precision":    { "mean": 0.84, "ci95_half": 0.03 },
      "context_recall":       { "mean": 0.78, "ci95_half": 0.04 },
      "context_entity_recall":{ "mean": 0.81, "ci95_half": 0.04 }
    },
    "promptfoo": {
      "v_current.pass_rate":  0.88,
      "v_current.cites_rate": 0.95
    }
  },
  "gates": {
    "ragas.context_precision":    { "fail_below_delta": -0.03 },
    "ragas.context_recall":       { "fail_below_delta": -0.03 },
    "ragas.context_entity_recall":{ "fail_below_delta": -0.05 },
    "promptfoo.v_current.pass_rate":  { "fail_below_delta": -0.02 }
  }
}
```

Gate on **delta**, not absolute threshold. The absolute number is
corpus-dependent; the delta measures regression specifically. Allow a
small tolerance (e.g. 2–3 points) that is wider than the metric's own
CI half-width, so judge noise doesn't fail PRs.

### 2.3 GitHub Actions workflow (`.github/workflows/eval-gate.yml`)

```yaml
name: context-eval-gate

on:
  pull_request:
    paths:
      # keep in sync with eval-paths.yaml
      - "prompts/**"
      - "templates/**"
      - "retrieval/**"
      - "chunking/**"
      - "config/envelope*.yaml"

permissions:
  contents: read
  pull-requests: write   # for the PR comment

concurrency:
  group: eval-gate-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  eval:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    env:
      OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
      PROMPTFOO_CACHE_ENABLED: "true"
      # pin the judge so PR-to-PR comparisons are stable
      RAGAS_JUDGE_MODEL: "gpt-4.1-mini-2025-04-14"
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 2       # we need HEAD and the merge base

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - run: pip install -r eval/requirements.txt

      - name: Restore Promptfoo cache
        uses: actions/cache@v4
        with:
          path: ~/.promptfoo
          key: promptfoo-${{ hashFiles('eval/promptfooconfig.yaml',
                                       'eval/tests.yaml',
                                       'prompts/**',
                                       'fixtures/**') }}

      - name: Run Ragas context eval
        run: python eval/run_ragas.py --out eval/.out/ragas.json

      - name: Run Promptfoo sweep
        run: |
          npx promptfoo@latest eval \
            --config eval/promptfooconfig.yaml \
            --output eval/.out/promptfoo.json

      - name: Compare to baseline & gate
        id: gate
        run: |
          python eval/compare.py \
            --baseline eval/baseline.json \
            --ragas    eval/.out/ragas.json \
            --promptfoo eval/.out/promptfoo.json \
            --out      eval/.out/report.md
        continue-on-error: true    # we want to always post the comment

      - name: Post PR comment with report
        uses: marocchino/sticky-pull-request-comment@v2
        with:
          header: context-eval-gate
          path: eval/.out/report.md

      - name: Fail the job if the gate failed
        if: steps.gate.outcome == 'failure'
        run: exit 1
```

Three choices worth calling out:

- **`paths:` filter at workflow level**, not inside the job. A job that
  starts and immediately exits still consumes a job slot and still
  flakes; filtering at trigger time avoids both.
- **`concurrency: cancel-in-progress`**. Pushing a fixup commit should
  cancel the previous eval — otherwise two runs post two comments and
  the reviewer gets confused.
- **`continue-on-error` + a separate `exit 1` step**. The comment is
  posted whether the gate passes or fails, so the reviewer sees *why*
  the gate failed, not just the red X.

### 2.4 Compare script (`eval/compare.py`)

```python
"""Compare current eval results against baseline.json and emit a PR-ready
report. Exits non-zero iff any gate fails.
"""
from __future__ import annotations

import argparse
import json
import sys
from pathlib import Path


def ragas_summary(path: Path) -> dict[str, float]:
    data = json.loads(path.read_text())
    # run_ragas.py writes {"means": {"context_precision": ..., ...}}
    return data["means"]


def promptfoo_summary(path: Path) -> dict[str, float]:
    data = json.loads(path.read_text())
    out: dict[str, float] = {}
    for prompt in data["results"]["table"]["head"]["prompts"]:
        label = prompt["label"]
        rows  = [r for r in data["results"]["table"]["body"]
                 if r["prompt"] == label]
        out[f"{label}.pass_rate"]  = sum(r["success"]  for r in rows) / len(rows)
        out[f"{label}.cites_rate"] = sum(r["named_metrics"].get("cites", 0)
                                         for r in rows) / len(rows)
    return out


def main() -> int:
    ap = argparse.ArgumentParser()
    ap.add_argument("--baseline", required=True)
    ap.add_argument("--ragas",     required=True)
    ap.add_argument("--promptfoo", required=True)
    ap.add_argument("--out",       required=True)
    args = ap.parse_args()

    base = json.loads(Path(args.baseline).read_text())
    current: dict[str, float] = {}

    for k, v in ragas_summary(Path(args.ragas)).items():
        current[f"ragas.{k}"] = v
    for k, v in promptfoo_summary(Path(args.promptfoo)).items():
        current[f"promptfoo.{k}"] = v

    failures: list[str] = []
    rows: list[tuple[str, float, float, float, str]] = []

    for gate_name, cfg in base["gates"].items():
        baseline_val = _lookup(base["metrics"], gate_name)
        current_val  = current.get(gate_name)
        if current_val is None:
            failures.append(f"{gate_name}: missing in current run")
            rows.append((gate_name, baseline_val, float("nan"),
                         float("nan"), "MISSING"))
            continue
        delta = current_val - baseline_val
        if delta < cfg["fail_below_delta"]:
            status = "FAIL"
            failures.append(f"{gate_name}: {delta:+.3f} "
                            f"(limit {cfg['fail_below_delta']:+.3f})")
        else:
            status = "ok"
        rows.append((gate_name, baseline_val, current_val, delta, status))

    report = [
        "## context-eval-gate",
        "",
        f"- baseline commit: `{base['generated_at_commit']}`",
        f"- judge: `{base['judge_model']}`",
        f"- N: {base['n_questions']}",
        "",
        "| metric | baseline | current | delta | gate |",
        "|---|---:|---:|---:|:---:|",
    ]
    for name, b, c, d, s in rows:
        report.append(f"| `{name}` | {b:.3f} | "
                      f"{'—' if c != c else f'{c:.3f}'} | "
                      f"{'—' if d != d else f'{d:+.3f}'} | {s} |")

    if failures:
        report.append("")
        report.append("### Regressions")
        report.extend(f"- {f}" for f in failures)
        report.append("")
        report.append("Re-approve by (a) justifying the regression in the PR "
                      "description, or (b) regenerating `eval/baseline.json` "
                      "in a separate baseline-bump PR.")

    Path(args.out).write_text("\n".join(report) + "\n")
    return 1 if failures else 0


def _lookup(d: dict, dotted: str) -> float:
    cur = d
    for part in dotted.split("."):
        cur = cur[part]
    if isinstance(cur, dict):
        return cur["mean"]
    return float(cur)


if __name__ == "__main__":
    sys.exit(main())
```

### 2.5 The baseline-bump protocol

A gate that only ever fails is noise. Baselines go up legitimately. The
protocol:

1. On a dedicated **baseline-bump PR**, run the evals locally with
   the new prompt / retriever / chunker in place.
2. Regenerate `eval/baseline.json` and commit it in the same PR.
3. The gate still runs on that PR, but it compares current vs. the
   new baseline — so it passes trivially. The *review* is on the
   baseline diff itself, not on the gate output.
4. Put a code owner on `eval/baseline.json` so a baseline bump always
   gets reviewed.

This is the mechanism that keeps the gate honest: nobody can bump the
baseline silently, but legitimate improvements aren't blocked.

## 3. Validation steps

1. **Trigger scoping.** Push a cosmetic README change on a branch; the
   workflow must not run. Push a prompt edit; it must run. `paths:` is
   doing the gating.
2. **Pass case.** Open a PR that touches a prompt but keeps behaviour
   identical (e.g. reword a comment inside the prompt file). The gate
   must post a report with `delta ≈ 0` and all rows `ok`.
3. **Fail case.** Replace the system prompt with one that drops the
   "cite your sources" line. The gate must fail with
   `promptfoo.v_current.cites_rate` regressing beyond the delta limit,
   and the PR comment must name that metric specifically.
4. **Missing metric.** Delete an assertion block in `tests.yaml`. The
   gate must fail with a clear `MISSING` row (not an `exit 0`).
5. **Flakiness check.** Rerun the same PR twice without pushing new
   commits. The report must be byte-identical (deterministic contexts
   + T=0 + prompt cache). If not, something in the eval is still
   nondeterministic — find it before anyone relies on the gate.
6. **Cost sanity.** Record run time and API spend from the first three
   runs. If run time is > 10 min or spend > $1 per run, the gate will
   be disabled; shrink the test set or cache aggressively.
7. **Dry-run the baseline bump.** Change a prompt in a way that
   legitimately improves recall, regenerate `baseline.json`, and
   confirm the gate passes on that PR *and* that the metric in the
   report reflects the new baseline.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 10/14.

| Dimension                       | 0                                            | 1                                                     | 2                                                                      |
|---------------------------------|----------------------------------------------|-------------------------------------------------------|------------------------------------------------------------------------|
| Trigger scoping                 | Runs on every PR                             | Path filter exists but too broad                      | Tight `paths:` list committed; justified in docs                       |
| Baseline committed              | Compared against last run / live average     | Baseline exists, not version-controlled               | `baseline.json` committed, with judge/corpus/commit metadata           |
| Delta-based gating              | Absolute thresholds only                     | Mixed absolute + delta                                | Delta-based with tolerance > judge CI half-width                       |
| Deterministic                   | Rerun yields different numbers               | Mostly stable, no fixtures                            | Frozen contexts + cache + T=0; byte-identical reruns demonstrated      |
| Reviewer feedback               | Red X only                                   | Comment posted on pass only                           | Sticky comment on pass **and** fail, naming metric + delta + worst-N   |
| Baseline-bump protocol          | Not described                                | Mentioned but not enforced                            | Dedicated PR shape + code owner on `baseline.json`                     |
| Cost + time guardrails          | No time/cost info                            | One recorded                                          | Timeout set, cache used, per-run cost documented                       |

## 5. Common mistakes

- **Gating on absolute numbers.** "Context precision ≥ 0.85" sounds
  firm but breaks when the corpus changes. Gate on the delta against a
  committed baseline; absolute numbers are context-dependent.
- **Running the eval on every PR.** A gate that wakes up for a
  dependabot patch loses the benefit of the doubt immediately. Narrow
  `paths:` aggressively; typo-level changes are not context changes.
- **No PR comment on failure.** A red X next to "context-eval-gate" is
  useless; an author needs to know whether it was recall, precision,
  or a flaky judge call. Post the whole comparison table.
- **Hidden retriever drift.** If the CI job re-runs retrieval from a
  live index, the gate measures retriever drift *and* envelope change
  together. Freeze the fixtures (see
  [[ragas-context-metrics-on-one-corpus]]).
- **Baseline never bumped.** A gate whose baseline is six months old
  blocks every improvement. Make the baseline-bump PR workflow
  explicit and ergonomic.
- **No tolerance.** Judge-LLM variance is real; a strict "no drop at
  all" gate will fail half the time for noise. Set the tolerance
  slightly wider than the eval's own confidence interval.
- **Gating on a judge-based rubric only.** Rubric asserts drift as the
  judge changes. Anchor the gate on deterministic metrics
  (substring, regex, pass-rate) and let rubric be observed but not
  merge-blocking.
- **Secrets in logs.** `OPENAI_API_KEY` must come from Actions
  secrets; never `echo` it, never `set -x` the eval script. GitHub
  masks `${{ secrets.* }}` only if it never flows into `stdout`
  verbatim.

## 6. References

- GitHub Actions workflow syntax —
  https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions
  — authoritative for `paths:`, `concurrency:`, and `permissions:`.
- `actions/cache` — https://github.com/actions/cache. Backs the
  Promptfoo cache that keeps the gate cheap.
- Promptfoo CI integration docs —
  https://www.promptfoo.dev/docs/integrations/github-action/ — for the
  native action, if preferred over an npx call.
- Ragas docs — https://docs.ragas.io/ — current metric names used in
  the baseline JSON.
- NIST AI Risk Management Framework —
  https://www.nist.gov/itl/ai-risk-management-framework. The **Govern**
  and **Manage** functions call for "regular testing" and "repeatable
  deployment controls"; a merge-gate is the concrete control.
- OWASP Machine Learning Security Top 10 —
  https://owasp.org/www-project-machine-learning-security-top-10/.
  Relevant for LLM03-style risks (training-data / context manipulation)
  — a context-change gate is a direct mitigation for unreviewed prompt
  edits that could expand the model's attack surface.
- MITRE ATLAS — https://atlas.mitre.org/. ATLAS's emphasis on
  development-pipeline attribution is operationalised here: every
  merge that affects context carries a signed metric delta.
