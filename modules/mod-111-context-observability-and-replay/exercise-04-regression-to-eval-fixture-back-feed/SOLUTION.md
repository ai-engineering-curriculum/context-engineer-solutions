# exercise-04 — Regression To Eval Fixture — The Back-Feed — Solution

> Reference solution for `mod-111/exercise-04`. The learner's job is to
> take a captured production regression trace and convert it into a
> reusable eval fixture — one that would have caught the regression
> before it shipped — and then wire that fixture into the merge-gate so
> the same failure cannot silently return.

## 1. Solution overview

An incident is only cheap *the second time*. The first time costs a
pager and a rollback; every time after that, cost collapses to "the
eval went red on the PR that re-introduced it." The back-feed is the
mechanism that does the collapse: a captured bad trace becomes a
frozen fixture, the fixture lives in a scoped `regressions/` group,
and the merge-gate from [[eval-gated-context-change-ci-job]] refuses
to let the regression return.

Three design choices decide whether this works:

- **Who authors "correct"**. The failing model does not author its
  own fix. Ground truth is human, corrected-trace, or a different
  model family reviewed by a human. Self-correction bakes the bug in.
- **What the assertion measures**. The fixture targets *this* failure
  mode, not "quality." A rubric that scores "is the answer helpful?"
  will pass almost any fluent regression.
- **Where the fixture lives**. A `regressions/` group kept separate
  from the general eval set keeps the signal legible — one red here
  means a specific past bug is back, not that mean score dipped.

The deliverable is a converter (`trace_to_fixture.py`) that reads a
replay envelope (see [[trace-shape-for-exact-reproducibility]]) and
emits a Promptfoo YAML test case plus a sidecar metadata file, worked
through on a refund-policy RAG assistant.

## 2. Worked answer / implementation

### 2.1 Extract the replay-sufficient envelope

The envelope schema is defined in mod-111/ex-02; a fixture needs
`input.user_turn`, `input.retrieved_chunks[]` (id + text),
`input.system_prompt_hash`, `output.answer`, and `model.name` /
`model.params`. If any are missing, fix the trace plumbing first — a
fixture built from a partial envelope cannot be replayed and so
cannot be falsified later.

### 2.2 Author the correct answer — NOT via the failing model

The captured answer is wrong by definition. The correct answer must
come from (1) a human reviewer who writes what the assistant should
have said given the retrieved chunks; (2) a corrected trace — a later
successful run on an equivalent query with a known-good prompt, whose
output serves as oracle; or (3) a different model family, reviewed by
a human before being committed. Do not ask the failing model at T=0
to "correct its previous answer"; it tends to emit the same
confabulation with more hedging, and the fixture certifies the bug.

### 2.3 Choose the assertion shape

Pick the strongest assertion the failure mode supports:

- **Exact-match on a cited chunk id** — strongest. Use when the
  correct output must cite a specific grounding target (e.g.
  `policy#refund#v1`). Falsifiable, no judge needed.
- **Regex / substring on the answer** — for named entities (dates,
  durations, product names), required refusal phrases, or required
  citation markers. Pair positive (`"30 days"` must appear) with
  negative (`"90 days"` must not), otherwise the model can placate
  both sides with "between 30 and 90 days."
- **Pinned-judge-LLM rubric** — only when deterministic checks
  can't capture the shape (tone, structured refusal). Write the
  rubric for **this** failure mode, not generic quality. Pin the
  judge to a different model family than the one that produced the
  bug.
- **Contextual assertion** on the retrieved chunks themselves
  (e.g. "retrieved chunks must include `policy#refund#v1`"). Catches
  the case where the generator is innocent and retrieval regressed.

A typical regression fixture combines two or three of these.

### 2.4 Scope into a `regressions/` group

Put the fixture under `regressions/`, separate from the general eval
set. A regression red means a specific known bug is back; a
general-set dip is an aggregate trend — mixing them hides both.
Separation also enables the decay policy in 2.7.

### 2.5 Incident metadata sidecar

Every fixture carries `<incident_id>.meta.json` with `incident_id`,
`date`, `author`, `responsible_service`, `correct_answer_rationale`
(why *this* is right), and `linked_trace_url`. No metadata means no
audit trail and no safe way to prune later.

### 2.6 Wire into the merge-gate

The gate from [[eval-gated-context-change-ci-job]] already runs
Promptfoo on PRs that touch context paths. Add `regressions/` to the
Promptfoo config's `tests:` glob. Extend the baseline-bump protocol:
**removing** or weakening a regression fixture requires a
code-owner-reviewed PR, same as a metric drop; additions stay
frictionless.

### 2.7 Decay policy

Regressions accumulate. Without a policy the suite grows forever and
CI slows or the oldest fixtures silently stop running.

- **Tier A (every PR)**: regressions that have failed in the last 90
  days, or are tagged `tier: pinned` (production-critical, e.g.
  safety refusals).
- **Tier B (sampled nightly, or 10% of PRs)**: regressions green for
  90+ days. Still in the suite, just not on every merge.

Honest trade-off: a Tier B regression can re-land in a PR whose
build does not sample it; the bet is nightly still catches it within
hours, not quarters. Pin where that bet is unacceptable.

### 2.8 Worked example: refund-policy RAG assistant

A production trace shows user asking "How long do I have to request
a refund?", a correctly retrieved chunk `policy#refund#v1` saying
"Refunds are available within 30 days of purchase," and the model
answering "We offer refunds up to 90 days after purchase."
Retrieval is correct; the generator generalised past the chunk. A
human authors the correct answer ("within 30 days"). The fixture
needs a positive substring, a negative substring, and a contextual
assertion on the retrieved chunks.

### 2.9 The converter: `trace_to_fixture.py`

```python
"""Convert a captured regression envelope + a human-authored assertion
spec into a Promptfoo YAML fixture and a metadata sidecar. The
envelope is JSONL (one envelope); the spec is YAML. The failing
model's answer is never read as ground truth.
"""
from __future__ import annotations
import argparse, json
from datetime import date
from pathlib import Path
import yaml


def build_fixture(env: dict, spec: dict) -> dict:
    asserts: list[dict] = []
    for sub in spec.get("must_contain", []):
        asserts.append({"type": "contains", "value": sub})
    for sub in spec.get("must_not_contain", []):
        asserts.append({"type": "not-contains", "value": sub})
    for cid in spec.get("retrieved_must_include", []):
        # Contextual assertion on the envelope's retrieved chunks,
        # not the model answer.
        asserts.append({
            "type":  "javascript",
            "value": (
                "context.vars.retrieved_chunk_ids.includes("
                f"{json.dumps(cid)})"
            ),
        })
    if spec.get("rubric"):
        asserts.append({
            "type":     "llm-rubric",
            "value":    spec["rubric"]["prompt"],
            "provider": spec["rubric"]["judge_model"],  # NOT failing model
        })
    return {
        "description": spec["description"],
        "vars": {
            "user_turn": env["input"]["user_turn"],
            "retrieved_chunk_ids":
                [c["id"] for c in env["input"]["retrieved_chunks"]],
            "retrieved_chunks": env["input"]["retrieved_chunks"],
        },
        "assert": asserts,
    }


def build_meta(env: dict, spec: dict) -> dict:
    return {
        "incident_id":             spec["incident_id"],
        "date":                    spec.get("date", date.today().isoformat()),
        "author":                  spec["author"],
        "responsible_service":     spec["responsible_service"],
        "correct_answer_rationale": spec["correct_answer_rationale"],
        "linked_trace_url":        env.get("meta", {}).get("trace_url"),
        "source_envelope_id":      env.get("meta", {}).get("envelope_id"),
        "system_prompt_hash":      env["input"].get("system_prompt_hash"),
        "model":                   env.get("model", {}),
        "tier":                    spec.get("tier", "A"),
    }


def main() -> None:
    ap = argparse.ArgumentParser()
    ap.add_argument("--envelope", required=True)
    ap.add_argument("--spec",     required=True)
    ap.add_argument("--out-dir",  required=True)
    args = ap.parse_args()

    lines = [ln for ln in Path(args.envelope).read_text().splitlines()
             if ln.strip()]
    if len(lines) != 1:
        raise SystemExit(f"expected one envelope, got {len(lines)}")
    env  = json.loads(lines[0])
    spec = yaml.safe_load(Path(args.spec).read_text())

    out = Path(args.out_dir); out.mkdir(parents=True, exist_ok=True)
    iid = spec["incident_id"]
    (out / f"{iid}.yaml").write_text(
        yaml.safe_dump({"tests": [build_fixture(env, spec)]},
                       sort_keys=False))
    (out / f"{iid}.meta.json").write_text(
        json.dumps(build_meta(env, spec), indent=2, sort_keys=True) + "\n")


if __name__ == "__main__":
    main()
```

### 2.10 The rendered YAML for the refund example

Running the converter on the refund-policy envelope, with a spec that
sets positive substring, negative substring, and the contextual
chunk-id assertion, emits
`regressions/INC-refund-duration-0001.yaml`:

```yaml
tests:
- description: INC-refund-duration-0001 refund window must say 30 days, not 90
  vars:
    user_turn: How long do I have to request a refund?
    retrieved_chunk_ids:
    - policy#refund#v1
    retrieved_chunks:
    - id: policy#refund#v1
      text: Refunds are available within 30 days of purchase.
  assert:
  - type: contains
    value: 30 days
  - type: not-contains
    value: 90 days
  - type: javascript
    value: context.vars.retrieved_chunk_ids.includes("policy#refund#v1")
```

And the sidecar `INC-refund-duration-0001.meta.json`:

```json
{
  "author": "policy-team-oncall",
  "correct_answer_rationale": "Chunk policy#refund#v1 is the single source of truth for the refund window; the model must not generalise past it.",
  "date": "2026-12-10",
  "incident_id": "INC-refund-duration-0001",
  "linked_trace_url": "https://traces.internal/envelopes/e-9f2a",
  "model": {"name": "<captured-from-envelope>", "params": {"temperature": 0}},
  "responsible_service": "refund-assistant",
  "source_envelope_id": "e-9f2a",
  "system_prompt_hash": "sha256:<captured>",
  "tier": "A"
}
```

## 3. Validation steps

1. **Replay the original bad trace through the new fixture — it MUST
   fail.** If the captured "90 days" answer passes, the fixture does
   not catch the regression. This is the single most important
   check; without it, the back-feed is cosmetic.
2. **Run the fixed app through the fixture — it MUST pass.** If it
   stays red, either the fix is not actually fixed, or the assertion
   is over-specified (asserting something the correct answer doesn't
   do either).
3. **Near-miss probe.** Feed a crafted answer like "After 31 days we
   can no longer process refunds." The positive substring
   `"30 days"` does NOT match this (substrings are literal, not
   semantic), so the fixture fails. That is the honest behavior.
   If you want tolerance, use `contains-any: ["30 days",
   "thirty days"]` or the rubric assertion — do not pretend
   substrings are semantic checks.
4. **Negative-assertion probe.** Feed `"30 to 90 days"`:
   `contains: 30 days` passes but `not-contains: 90 days` fails.
   That is why the pair matters.
5. **Contextual-assertion probe.** Mutate the envelope to remove
   `policy#refund#v1` from `retrieved_chunk_ids`; the javascript
   assertion must fail. Confirms the contextual check is live.
6. **Metadata audit.** `jq . regressions/*.meta.json` parses and
   every file has all required fields. A fixture without a sidecar
   is a latent prune risk.
7. **CI overhead.** After adding ten regression fixtures, the
   Promptfoo step wall-clock should rise by only a small
   single-digit number of seconds — fixtures are one-shot, no live
   retrieval. If it rises by minutes, retrieval is being re-run
   live; freeze it (see [[promptfoo-envelope-variant-sweep]]).
   Treat this as order-of-magnitude, not a precise metric.

## 4. Rubric / review checklist

Score each row 0–2; passing >= 10/14.

| Dimension                               | 0                                                  | 1                                                       | 2                                                                                                |
|-----------------------------------------|----------------------------------------------------|---------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| Targets the specific failure mode       | Generic "quality" rubric                           | One narrow check, but misses adjacent variants          | Positive + negative + contextual, each named to the bug                                          |
| Correct answer authored by non-failing source | Failing model self-corrected its own output | Different model, no human review                        | Human-authored or corrected-trace, with rationale in metadata                                    |
| Positive AND negative assertions        | Positive only                                      | Both, but one is overbroad                              | Both present, each falsifiable and scoped                                                        |
| Incident metadata present               | No sidecar                                         | Sidecar exists, missing author or trace link            | Full sidecar: id, date, author, service, rationale, trace URL                                    |
| Wired to mod-108/ex-05 gate             | Lives in a side script                             | Added to general eval set (signal diluted)              | Under `regressions/` group, picked up by the merge-gate                                          |
| Decay policy specified                  | No policy; suite grows forever                     | Policy named, no enforcement                            | Tier A / Tier B stated, with a trade-off acknowledged                                            |
| Original bad trace replays to a failure | Not replayed                                       | Replayed but passes (fixture is cosmetic)               | Replayed, fails as expected, result captured                                                     |

## 5. Common mistakes

- **Using the failing model's own "corrected" output as ground
  truth.** At T=0 the failing model tends to re-emit the same
  confabulation with more hedging; the fixture then certifies the
  bug. Correct answers come from a human, a corrected trace, or a
  different model family reviewed by a human.
- **Positive substring without a negative counterpart.** A model can
  satisfy `contains: "30 days"` while also saying "or up to 90
  days." The negative substring is what pins the bug.
- **Overly broad rubric judge.** "Is the answer helpful and
  accurate?" passes almost anything fluent. Write the rubric for
  this failure mode specifically — e.g. "Does the answer state any
  refund window other than 30 days?"
- **No incident metadata.** A fixture without `author`, `date`,
  `incident_id`, and `linked_trace_url` cannot be audited six months
  later and cannot be pruned safely.
- **Dropping the fixture into the general eval set.** The regression
  signal dissolves into an aggregate pass-rate. Keep a dedicated
  `regressions/` group so one red row maps to one named incident.
- **Capturing PII verbatim from the trace.** Sanitise `user_turn` and
  retrieved chunks; use synthetic placeholders that preserve the
  failure shape.
- **Pinning the judge to the model that produced the regression.**
  The judge inherits the exact blind spot and rates the bad answer
  as fine. Keep judge and generator in different model families
  (see [[envelope-diff-workflow-good-vs-bad-run]] for the broader
  independence argument).
- **No decay tier.** CI slows, someone disables the job, the
  back-feed stops working. A written tiering policy is the only
  thing that keeps the suite sustainable.

## 6. References

- Promptfoo documentation — https://www.promptfoo.dev/docs/ — the
  fixture format used here, because its YAML tests support
  substring, regex, javascript, and pinned-judge rubric assertions
  in one file, mapping directly onto the assertion menu above.
- NIST AI Risk Management Framework —
  https://www.nist.gov/itl/ai-risk-management-framework — the
  **Manage** function requires feedback loops from incidents back
  into tests; this exercise is the operational realization.
- OWASP Machine Learning Security Top 10 —
  https://owasp.org/www-project-machine-learning-security-top-10/ —
  regression fixtures are how model-output-handling
  vulnerabilities become reliably detectable in CI rather than
  re-discovered in production.
- MITRE ATLAS — https://atlas.mitre.org/ — ATLAS case studies
  become actionable in a given codebase only when the failure mode
  is encoded as a CI fixture with a falsifiable assertion.
