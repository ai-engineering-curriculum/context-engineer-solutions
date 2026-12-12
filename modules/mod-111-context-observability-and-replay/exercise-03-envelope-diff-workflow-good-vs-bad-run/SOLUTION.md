# exercise-03 — Envelope Diff Workflow: Good vs Bad Run — Solution

> Reference solution for `mod-111/exercise-03`. The learner's job is to
> turn "one good trace, one bad trace, same user intent" into a
> reproducible procedure — the **envelope diff workflow** — that finds
> which layer of the envelope diverged and names the cause with a
> single verdict line, not a flat JSON dump.

## 1. Solution overview

A flat `jq`/`diff` on two trace blobs is almost always wrong: it shows
timestamp noise, span-id noise, key-order noise, and blames whichever
layer serialises last. The envelope is a **stack of layers** — model,
prompt, tools, retrieval, memory, live data — and regressions
originate at a specific layer. The diff must respect that stack.

The workflow has five tiers, applied in order:

1. **Normalize** both envelopes against the shared schema from
   [[trace-shape-for-exact-reproducibility]] — canonical key order,
   long fields reduced to hashes, timestamps and trace/span ids
   stripped.
2. **Structural diff tier by tier**, top-down: model/sampling →
   system prompt → tools → retrieval → memory/history → live data.
3. **Highest non-empty tier is the leading hypothesis.** Walk down to
   confirm lower tiers are either empty or downstream effects of the
   top diff.
4. **Attribute** the diff to exactly one of: envelope change, data
   drift, retriever drift, model drift, tool contract change, or
   entropy (T>0 sampling noise).
5. **Emit a one-page markdown report** with a single `verdict:` line
   readable without reading the whole report — the artifact that gets
   attached to the bug ticket.

The deliverable is `envelope_diff.py` plus a worked toy example (good
run retrieves `policy#refund#v1`; bad run retrieves `policy#refund#v2`)
that lands cleanly on the retrieval tier.

## 2. Worked answer / implementation

### 2.1 Envelope shape (consumed, not redefined)

The diff consumes the shared schema from mod-111/ex-02. The fields it
relies on are `model` (id, temperature, top_p, seed, response_format),
`prompt` (revision + hash_sha256), `tools[]` (name + schema_hash),
`retrieval` (retriever_revision + chunks[] with id + hash), `memory`
(turns + memory_reads), and `live_data` (user_profile_hash + env).
Long text fields are **already hashed at capture time**, so the diff
compares `prompt.hash_sha256` first and only reaches for raw content
when hashes differ.

### 2.2 Normalization pass

Both envelopes run through the same normalizer. Invariants: sort dict
keys recursively, preserve list order for tool and chunk arrays (order
is semantic), and strip volatile ids — `trace_id`, `span_id`,
`parent_span_id`, `generated_at`, `latency_ms` — which never carry
signal. Keep `retriever_revision`, `prompt.revision`, and tool
`schema_hash`; these carry the verdict.

```python
_VOLATILE = {"trace_id", "span_id", "parent_span_id",
             "generated_at", "latency_ms", "server_received_at"}

def normalize(node):
    if isinstance(node, dict):
        return {k: normalize(v) for k, v in sorted(node.items())
                if k not in _VOLATILE}
    if isinstance(node, list):
        return [normalize(x) for x in node]
    return node
```

### 2.3 `envelope_diff.py` — tiered diff

```python
"""envelope_diff.py — compare two normalized envelopes tier by tier
and emit a one-page markdown report with a named verdict.
Usage: python envelope_diff.py good.json bad.json --out report.md
"""
import argparse, json, sys
from pathlib import Path

TIERS = ["model", "prompt", "tools", "retrieval", "memory", "live_data"]
ATTR  = {"model": "model_drift", "prompt": "envelope_change",
         "tools": "tool_contract_change", "retrieval": "retrieval_drift",
         "memory": "envelope_change", "live_data": "data_drift"}

def model_diff(a, b):
    keys = ("id", "temperature", "top_p", "seed", "response_format")
    return {k: {"good": a.get(k), "bad": b.get(k)}
            for k in keys if a.get(k) != b.get(k)}

def prompt_diff(a, b):  # Hash-first; raw text consulted out-of-band.
    if a.get("hash_sha256") == b.get("hash_sha256"):
        return {}
    return {"revision": {"good": a.get("revision"), "bad": b.get("revision")},
            "hash":     {"good": a.get("hash_sha256"), "bad": b.get("hash_sha256")}}

def tool_diff(a, b):
    A, B = {t["name"]: t for t in a}, {t["name"]: t for t in b}
    gained, lost = sorted(set(B) - set(A)), sorted(set(A) - set(B))
    changed = {n: {"good": A[n]["schema_hash"], "bad": B[n]["schema_hash"]}
               for n in set(A) & set(B)
               if A[n]["schema_hash"] != B[n]["schema_hash"]}
    return {"gained": gained, "lost": lost, "schema_changed": changed} \
        if (gained or lost or changed) else {}

def retrieval_set_diff(a, b):
    """Ordered chunk-ids + set membership. Gained / lost / reordered
    reported separately so a reshuffle doesn't read as a wholesale swap."""
    rev = a.get("retriever_revision") != b.get("retriever_revision")
    ia = [c["id"] for c in a.get("chunks", [])]
    ib = [c["id"] for c in b.get("chunks", [])]
    sa, sb = set(ia), set(ib)
    gained, lost, kept = sorted(sb - sa), sorted(sa - sb), sa & sb
    reordered = [c for c in ia if c in kept] != [c for c in ib if c in kept]
    ha = {c["id"]: c.get("hash") for c in a.get("chunks", [])}
    hb = {c["id"]: c.get("hash") for c in b.get("chunks", [])}
    hash_drift = sorted(c for c in kept if ha.get(c) != hb.get(c))
    if not (rev or gained or lost or reordered or hash_drift):
        return {}
    return {"retriever_revision": ({"good": a.get("retriever_revision"),
                                    "bad": b.get("retriever_revision")} if rev else None),
            "gained": gained, "lost": lost,
            "reordered": reordered, "hash_drift": hash_drift}

def memory_diff(a, b):
    if a == b: return {}
    return {"turn_count":        {"good": len(a.get("turns", [])),
                                  "bad":  len(b.get("turns", []))},
            "memory_read_count": {"good": len(a.get("memory_reads", [])),
                                  "bad":  len(b.get("memory_reads", []))}}

def live_data_diff(a, b):  # Timestamps stripped upstream.
    return {k: {"good": a.get(k), "bad": b.get(k)}
            for k in ("user_profile_hash", "env") if a.get(k) != b.get(k)}

DIFFERS = {"model":     lambda a,b: model_diff(a.get("model",{}),         b.get("model",{})),
           "prompt":    lambda a,b: prompt_diff(a.get("prompt",{}),        b.get("prompt",{})),
           "tools":     lambda a,b: tool_diff(a.get("tools",[]),           b.get("tools",[])),
           "retrieval": lambda a,b: retrieval_set_diff(a.get("retrieval",{}), b.get("retrieval",{})),
           "memory":    lambda a,b: memory_diff(a.get("memory",{}),        b.get("memory",{})),
           "live_data": lambda a,b: live_data_diff(a.get("live_data",{}),  b.get("live_data",{}))}

def verdict_line(leading, diffs):
    if leading is None: return "verdict: no_diff"
    cause = ATTR[leading]
    if leading == "retrieval":
        r = diffs["retrieval"]
        if r.get("lost") and r.get("gained"):
            return f"verdict: {cause} ({r['lost'][0]} -> {r['gained'][0]})"
        if r.get("retriever_revision"):
            rv = r["retriever_revision"]
            return f"verdict: {cause} (retriever_revision {rv['good']} -> {rv['bad']})"
        if r.get("hash_drift"):
            return f"verdict: {cause} (chunk hash drift on {r['hash_drift'][0]})"
    if leading == "prompt":
        p = diffs["prompt"]["revision"]
        return f"verdict: {cause} (prompt {p['good']} -> {p['bad']})"
    if leading == "model":
        key, d = next(iter(diffs["model"].items()))
        return f"verdict: sampling_layer_only ({key} {d['good']} -> {d['bad']})"
    return f"verdict: {cause} (see {leading} tier)"

def render(diffs, leading, good_p, bad_p):
    out = ["# envelope diff report", "", f"- good: `{good_p}`",
           f"- bad:  `{bad_p}`", "", verdict_line(leading, diffs), ""]
    if leading is None:
        out.append("_envelopes are structurally identical after normalization._")
        return "\n".join(out) + "\n"
    for tier in TIERS:
        d = diffs.get(tier)
        if not d: continue
        marker = " <-- leading" if tier == leading else ""
        out += [f"## {tier} tier{marker}", "", "```json",
                json.dumps(d, indent=2, sort_keys=True), "```", ""]
    return "\n".join(out) + "\n"

def run(good, bad):
    diffs = {t: fn(good, bad) for t, fn in DIFFERS.items()}
    return diffs, next((t for t in TIERS if diffs[t]), None)

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("good"); ap.add_argument("bad")
    ap.add_argument("--out", required=True)
    args = ap.parse_args()
    good = json.loads(Path(args.good).read_text())
    bad  = json.loads(Path(args.bad).read_text())
    diffs, leading = run(good, bad)
    Path(args.out).write_text(render(diffs, leading, args.good, args.bad))
    print(verdict_line(leading, diffs))

if __name__ == "__main__":
    sys.exit(main() or 0)
```

Two design choices worth naming: it is **grouped by tier, not flat**
(a reviewer reading a bug ticket needs "retrieval layer" and a
verdict, not `deepdiff`-style jsonpaths), and **redaction-aware by
construction** (the diff never sees raw prompt text — it compares
`hash_sha256` values; raw text is pulled out-of-band when hashes
differ).

### 2.4 Worked toy example

`good.json` retrieves `policy#refund#v1`; `bad.json` is identical
except the retrieved chunk is stale (`policy#refund#v2`). Running:

```
$ python envelope_diff.py good.json bad.json --out report.md
verdict: retrieval_drift (policy#refund#v1 -> policy#refund#v2)
```

The report walks model/prompt/tool tiers (all empty) and lands on
retrieval with `lost=[policy#refund#v1]`, `gained=[policy#refund#v2]`.
One page. One verdict. Attachable to the ticket as-is.

### 2.5 Walk-down confirmation

The leading-tier rule has one exception: a top-tier diff that *caused*
the lower-tier diffs (e.g. a prompt revision that legitimately added a
new tool). The report surfaces both but attributes to the top. On
ambiguous cases the learner re-runs the good trace against the new
prompt only; if the lower-tier diffs vanish, they were downstream;
if they persist, the lower tier is a second independent change and
needs its own ticket.

## 3. Validation steps

Four contrasting fixtures, run against `envelope_diff.py`:

1. **Only temperature changed.** `good.model.temperature=0.0`,
   `bad.model.temperature=0.7`; everything else identical. Expected:
   `verdict: sampling_layer_only (temperature 0.0 -> 0.7)`. Report has
   one `## model tier` section; prompt/tools/retrieval are absent.
   Attribution is `entropy` — nondeterminism at T>0 is a *known*
   variance source and shouldn't be re-investigated as a regression.
2. **System prompt hash changed.** Every tier identical except
   `prompt.hash_sha256` and `prompt.revision`. Expected:
   `verdict: envelope_change (prompt sysprompt@a1b2c3 -> sysprompt@d4e5f6)`.
   Only the prompt section is rendered. Critically the script does
   **not** blame retrieval for the different answer — attribution lives
   at the layer that actually changed, not the layer closest to output.
3. **Retriever revision changed + chunks reshuffled.** `good` uses
   `bm25@2025-11-30` returning `[A, B, C]`; `bad` uses
   `hybrid@2025-12-02` returning `[C, A, D]`. Expected:
   `verdict: retrieval_drift (B -> D)`. Retrieval tier shows
   `retriever_revision` old/new, `gained=[D]`, `lost=[B]`,
   `reordered=true`, `hash_drift=[]`. Reshuffle rendered explicitly —
   a reviewer sees A and C are stable members but reordered.
4. **Two identical envelopes.** Same file on both sides. Expected:
   `verdict: no_diff`. Report body says "envelopes are structurally
   identical after normalization." No tier sections. This is the
   silent-case check — stray `trace_id`/`generated_at` must not leak
   through the normalizer and produce false diffs.

Sanity check: a pair differing only in `trace_id`/`span_id`/
`generated_at` must still produce `verdict: no_diff`. If it doesn't,
`_VOLATILE` is missing an id — fix the normalizer, not the diff.

## 4. Rubric / review checklist

Score each row 0–2; passing >= 10/14.

| Dimension                       | 0                                             | 1                                                 | 2                                                                            |
|---------------------------------|-----------------------------------------------|---------------------------------------------------|------------------------------------------------------------------------------|
| Layered output                  | Flat `deepdiff` dump or JSON diff             | Grouped by tier but no ordering                   | Top-down tiers, highest non-empty marked `<-- leading`                       |
| Retrieval set-diff correctness  | Treats a swap as one blob replacement         | Reports gained/lost but not reorder               | Gained, lost, reordered, hash_drift reported separately                      |
| Hashed-field handling           | Compares raw prompt text                      | Mixes raw + hash                                  | Hash-first; raw text consulted only when hashes differ                       |
| Stable under volatile ids       | `trace_id`/timestamps produce spurious diffs  | Partial stripping                                 | `_VOLATILE` set documented; identical envelopes produce `no_diff`            |
| One-page report + verdict       | Multi-page JSON spew, no verdict              | Verdict buried in report body                     | Single `verdict:` line at top; one-page markdown; attachable to a ticket     |
| Attribution verdict exists      | "Something changed" style output              | Attribution present but ad-hoc                    | Verdict names one of six canonical attributions (envelope / data / retriever / model / tool / entropy) |
| Consumes mod-111/ex-02 schema   | Redefines fields ad-hoc                       | Reads schema fields but doesn't rely on hashes    | Operates on normalized envelope from ex-02; relies on capture-time hashes    |

## 5. Common mistakes

- **Running a textual diff on JSON.** `diff good.json bad.json` flags
  whitespace, key order, and trailing commas — every run looks
  "different." Normalize to a canonical form first; diff the
  structure, not the bytes.
- **Not canonicalizing message lists and chunk arrays.** Sorting
  chunks before diffing hides real reorderings; not canonicalizing
  dict keys invents diffs that aren't there. Canonicalize dicts;
  preserve list order where order is semantic.
- **Ignoring `retriever_revision`.** Two chunks with different ids
  might be the new retriever picking a different winner from the same
  corpus. Without the revision line in the verdict, the diff gets
  mis-blamed on the corpus.
- **Including timestamps and trace/span ids in the diff.** These
  change every run by construction. Strip them in the normalizer, not
  by hand later; every run looks "different" otherwise.
- **Reporting "something changed" with no tier.** A diff that doesn't
  name the leading tier is not actionable — the next engineer has to
  redo the analysis. The verdict line is the whole point.
- **Treating stochastic output noise as a real difference.** If the
  only tier that differs is `model.temperature > 0` with everything
  else equal, the attribution is `entropy`, not a regression. Re-run
  with T=0 before escalating.
- **Comparing raw system prompts rather than their hashes.** A
  trailing newline or a cosmetic reformat will diff but doesn't
  change behaviour. Hash-first comparison avoids that class of false
  positive.
- **Blaming the layer closest to the output.** The symptom lives in
  the answer; the cause lives higher in the stack. Walk top-down and
  resist attributing to the last-touched field (usually retrieval or
  memory).

## 6. References

- OpenTelemetry Semantic Conventions for GenAI —
  https://opentelemetry.io/docs/specs/semconv/gen-ai/. Defines the
  `gen_ai.*` span attributes (model, request parameters, prompt and
  completion events) that make up the normalized envelope this diff
  consumes.
- NIST AI Risk Management Framework —
  https://www.nist.gov/itl/ai-risk-management-framework. Under the
  **Manage** function (incident response and remediation), the
  envelope diff is the triage artifact that converts a user-reported
  bad trace into a named, attributable regression.
- OWASP Machine Learning Security Top 10 —
  https://owasp.org/www-project-machine-learning-security-top-10/.
  Data-poisoning and supply-chain regressions in the retriever index
  surface here as a `retrieval` tier diff — specifically as
  `retriever_revision` drift or `hash_drift` on a kept chunk id.
- MITRE ATLAS — https://atlas.mitre.org/. The per-layer attribution
  (envelope / data / retriever / model / tool / entropy) maps onto
  ATLAS's stage taxonomy for ML-system incidents, so a diff verdict
  translates directly into an ATLAS tactic when the regression turns
  out to be adversarial rather than accidental.

Cross-links:

- [[trace-shape-for-exact-reproducibility]] — mod-111/ex-02, the
  schema this diff consumes.
- [[regression-to-eval-fixture-back-feed]] — mod-111/ex-04, what to
  do with the confirmed diff once it has a verdict.
- [[phoenix-trace-tag-attribution-walkthrough]] — mod-108/ex-04, how
  the good/bad traces were captured in the first place.
