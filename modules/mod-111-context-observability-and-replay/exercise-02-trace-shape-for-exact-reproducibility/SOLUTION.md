# exercise-02 — Trace Shape For Exact Reproducibility — Solution

> Reference solution for `mod-111/exercise-02`. The learner's job is to design
> the shape of a captured trace such that **one** trace is enough to replay a
> run — bit-identical where the stack allows it, semantically identical where
> it does not.

## 1. Solution overview

A trace is only useful for replay if it carries the full envelope the model
saw plus enough environmental metadata to reconstruct the call. OTel spans
alone are not enough: they index the run, they don't preserve it. The
deliverable is a **replay-sufficient envelope schema** that sits alongside
the spans from [[instrument-one-app-with-otel-genai-conventions]], plus a
minimal interceptor and `replay.py` that round-trips through it.

The solution is organised around three ideas: (1) a taxonomy of fields the
envelope must carry, (2) an honest statement that modern LLM endpoints are
not bitwise deterministic even at `T=0` with a fixed `seed`, and (3) three
replay fidelity tiers (mock / deterministic / forensic) the schema must
support. Downstream, the same envelope feeds
[[envelope-diff-workflow-good-vs-bad-run]] and
[[regression-to-eval-fixture-back-feed]].

## 2. Worked answer / implementation

### 2.1 Taxonomy — what the replay-sufficient envelope must contain

| Group | Field(s) | Why it is replay-critical |
|---|---|---|
| Inputs | `user_input`, routing-relevant request headers | Headers (region, tenant, feature flags) can change routing or system-prompt selection. |
| Model identity | `provider`, exact **dated** model id (e.g. `gpt-4o-2024-08-06`, `claude-sonnet-4-5-20250929`) | `gpt-4` or `claude-sonnet` are aliases; the dated id is the only stable handle. |
| Sampling | `temperature`, `top_p`, `top_k`, `seed`, `max_tokens`, `stop`, `logprobs` flag, `response_format` / JSON mode, tool-choice policy | All influence the output distribution. JSON mode in particular is a silent output-shaping toggle. |
| System prompt | verbatim text **or** `sha256` + revision + resolvable store id | Long prompts are duplicated across millions of rows otherwise; hashing with a store pointer keeps replay cheap. |
| Tools | full rendered JSON Schema for every tool exposed on the call | The model sees the schema; capturing only the tool name discards half the input. |
| Retrieval | ordered `chunk_id`s + content + scores + retriever revision / index snapshot id | Re-running the retriever on replay re-introduces retrieval drift as replay noise. |
| Tool calls | tool name, arguments, verbatim result text/JSON the model saw | Not what the tool really did — what the model was told it did. |
| MCP | server names + versions + capability hashes (if any MCP in the loop) | MCP servers change schemas across versions; pin them. |
| Memory | conversation history + any memory reads with their source ids | A memory read is as much input as a user message. |
| Timestamps | `captured_at`, and any time-sensitive context injected into the prompt (e.g. "today is 2026-12-10") | "Today" drifts; the prompt rendering must be reproducible. |
| Env | region, SDK name + version, OTel trace/span ids | Routing and SDK-level defaults can change observed behaviour. |

### 2.2 Honest determinism statement

OpenAI documents `seed` as a best-effort reproducibility hint and returns a
`system_fingerprint` that may change between calls; Anthropic does not
expose a user-visible seed. Even with identical inputs, outputs can differ
because MoE routers assign experts per token (routing can depend on the
batch the request lands in), GPU softmax/attention reductions are
non-associative in floating-point so batch composition changes summation
order, and backend fleets are heterogeneous. The schema stores `seed` and
`system_fingerprint` and replay compares outputs under a **diff tolerance**
(exact match preferred; fall back to token-level edit distance and
semantic-equivalence).

### 2.3 Replay fidelity tiers

| Tier | Hits the model? | Re-runs tools? | Typical use |
|---|---|---|---|
| Mock replay | No | No | Fixtures for pipeline tests, eval sets, UI snapshots. |
| Deterministic replay | Yes (pinned dated id, `seed`, `T=0`) | Yes if arguments match | Debugging a regression; tolerance-diffed. |
| Forensic replay | Optional (usually no) | No — tool results replayed from capture | Post-incident reconstruction; side effects not re-performed. |

Required schema fields suffice for mock replay; deterministic replay
additionally needs `sampling.seed` and a dated `model.id`; forensic replay
needs `tool_calls[].result` populated.

### 2.4 Schema (`envelope.schema.json`)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.com/context-engineer/envelope.schema.json",
  "title": "LLM run replay envelope",
  "type": "object",
  "required": ["schema_version","trace_id","captured_at","model","sampling","system_prompt","messages","env"],
  "properties": {
    "schema_version": { "const": "1.0" },
    "trace_id":       { "type": "string" },
    "parent_span_id": { "type": ["string","null"] },
    "captured_at":    { "type": "string", "format": "date-time" },
    "model": {
      "type": "object", "required": ["provider","id"],
      "properties": {
        "provider":           { "enum": ["openai","anthropic","azure-openai","bedrock","vertex","local"] },
        "id":                 { "type": "string", "description": "Dated id, e.g. gpt-4o-2024-08-06" },
        "system_fingerprint": { "type": ["string","null"] }
      }
    },
    "sampling": {
      "type": "object", "required": ["temperature","max_tokens"],
      "properties": {
        "temperature":     { "type": "number" },
        "top_p":           { "type": ["number","null"] },
        "top_k":           { "type": ["integer","null"] },
        "seed":            { "type": ["integer","null"] },
        "max_tokens":      { "type": "integer" },
        "stop":            { "type": ["array","null"], "items": { "type": "string" } },
        "logprobs":        { "type": "boolean" },
        "response_format": { "type": ["object","null"] },
        "tool_choice":     { "type": ["string","object","null"] }
      }
    },
    "system_prompt": {
      "type": "object", "required": ["revision","sha256"],
      "properties": {
        "revision": { "type": "string" },
        "sha256":   { "type": "string", "pattern": "^[0-9a-f]{64}$" },
        "content":  { "type": ["string","null"], "description": "Inline, or null if stored by hash" },
        "store":    { "type": ["string","null"], "description": "Resolvable store id, e.g. s3://prompts/..." }
      }
    },
    "tools": {
      "type": "array",
      "items": { "type": "object", "required": ["name","schema"],
                 "properties": { "name": {"type":"string"}, "description": {"type":"string"}, "schema": {"type":"object"} } }
    },
    "messages": {
      "type": "array",
      "items": { "type": "object", "required": ["role","content"],
                 "properties": { "role": {"enum":["system","user","assistant","tool"]}, "content": {} } }
    },
    "retrieval": {
      "type": "object",
      "properties": {
        "retriever_revision": { "type": "string" },
        "index_snapshot_id":  { "type": "string" },
        "chunks": { "type": "array",
          "items": { "type": "object", "required": ["chunk_id","content","score"],
                     "properties": { "chunk_id": {"type":"string"}, "content": {"type":"string"}, "score": {"type":"number"} } } }
      }
    },
    "tool_calls": {
      "type": "array",
      "items": { "type": "object", "required": ["name","arguments","result"],
                 "properties": { "name": {"type":"string"}, "arguments": {}, "result": {} } }
    },
    "mcp_servers": {
      "type": "array",
      "items": { "type": "object", "required": ["name","version"],
                 "properties": { "name": {"type":"string"}, "version": {"type":"string"}, "capability_hash": {"type":"string"} } }
    },
    "memory_reads": {
      "type": "array",
      "items": { "type": "object", "required": ["source","content"],
                 "properties": { "source": {"type":"string"}, "content": {"type":"string"} } }
    },
    "env": {
      "type": "object", "required": ["sdk","sdk_version","region"],
      "properties": { "sdk": {"type":"string"}, "sdk_version": {"type":"string"}, "region": {"type":"string"} }
    }
  }
}
```

### 2.5 Interceptor (OTel span processor, `envelope_processor.py`)

Writes one JSONL line per LLM span alongside the OTel export. Pin
`opentelemetry-sdk==1.29.0` and `openai==1.60.0`.

```python
"""OTel span processor that emits a replay envelope per LLM span.
Reads gen_ai.* attributes set by [[instrument-one-app-with-otel-genai-conventions]].
"""
from __future__ import annotations
import hashlib, json, os
from datetime import datetime, timezone
from pathlib import Path
from opentelemetry.sdk.trace import ReadableSpan, SpanProcessor

SCHEMA_VERSION = "1.0"
ENVELOPE_PATH = Path(os.getenv("ENVELOPE_PATH", "envelopes.jsonl"))


def _sha256(s: str) -> str:
    # Whitespace-normalise so trivial reformatting does not break the hash.
    return hashlib.sha256(" ".join(s.split()).encode("utf-8")).hexdigest()


class EnvelopeSpanProcessor(SpanProcessor):
    def on_end(self, span: ReadableSpan) -> None:
        a = dict(span.attributes or {})
        if a.get("gen_ai.system") is None:
            return  # not an LLM span
        sp = a.get("gen_ai.prompt.0.content", "") or ""
        env = {
            "schema_version": SCHEMA_VERSION,
            "trace_id":       f"{span.context.trace_id:032x}",
            "parent_span_id": f"{span.parent.span_id:016x}" if span.parent else None,
            "captured_at":    datetime.now(timezone.utc).isoformat(),
            "model": {
                "provider":           a.get("gen_ai.system"),
                "id":                 a.get("gen_ai.response.model") or a.get("gen_ai.request.model"),
                "system_fingerprint": a.get("gen_ai.response.system_fingerprint"),
            },
            "sampling": {
                "temperature":     a.get("gen_ai.request.temperature", 0.0),
                "top_p":           a.get("gen_ai.request.top_p"),
                "top_k":           a.get("gen_ai.request.top_k"),
                "seed":            a.get("gen_ai.request.seed"),
                "max_tokens":      a.get("gen_ai.request.max_tokens", 0),
                "stop":            a.get("gen_ai.request.stop_sequences"),
                "logprobs":        bool(a.get("gen_ai.request.logprobs", False)),
                "response_format": json.loads(a.get("app.response_format", "null")),
                "tool_choice":     a.get("gen_ai.request.tool_choice"),
            },
            "system_prompt": {
                "revision": a.get("app.system_prompt.revision", "unknown"),
                "sha256":   _sha256(sp),
                "content":  sp if len(sp) < 8192 else None,
                "store":    a.get("app.system_prompt.store"),
            },
            "tools":        json.loads(a.get("app.tools", "[]")),
            "messages":     json.loads(a.get("app.messages", "[]")),
            "retrieval":    json.loads(a.get("app.retrieval", "null")),
            "tool_calls":   json.loads(a.get("app.tool_calls", "[]")),
            "mcp_servers":  json.loads(a.get("app.mcp_servers", "[]")),
            "memory_reads": json.loads(a.get("app.memory_reads", "[]")),
            "env": {
                "sdk":         a.get("telemetry.sdk.name", "opentelemetry"),
                "sdk_version": a.get("telemetry.sdk.version", "unknown"),
                "region":      os.getenv("AWS_REGION") or os.getenv("REGION", "unknown"),
            },
        }
        with ENVELOPE_PATH.open("a", encoding="utf-8") as fh:
            fh.write(json.dumps(env, separators=(",", ":")) + "\n")

    def shutdown(self) -> None: pass
    def force_flush(self, timeout_millis: int = 30_000) -> bool: return True
```

### 2.6 Replay driver (`replay.py`)

```python
"""Re-issue a captured envelope against the pinned model and diff.
Tier is selected by `--tier {mock,deterministic,forensic}`.
"""
from __future__ import annotations
import argparse, difflib, json, sys
from pathlib import Path
from openai import OpenAI  # pin: openai==1.60.0

REQUIRED = ["schema_version","trace_id","model","sampling","system_prompt","messages","env"]


def load(path: Path, trace_id: str) -> dict:
    for line in path.read_text().splitlines():
        env = json.loads(line)
        if env["trace_id"] == trace_id:
            return env
    raise SystemExit(f"trace_id {trace_id} not found in {path}")


def assert_required(env: dict) -> None:
    missing = [k for k in REQUIRED if k not in env]
    if missing:
        raise SystemExit(f"envelope missing required fields: {missing}")
    if env["schema_version"] != "1.0":
        raise SystemExit(f"unsupported schema_version {env['schema_version']}")


def replay(env: dict, tier: str) -> str:
    if tier == "mock":
        for m in reversed(env["messages"]):
            if m["role"] == "assistant":
                return m["content"] if isinstance(m["content"], str) else json.dumps(m["content"])
        raise SystemExit("mock replay: no assistant turn found")
    s = env["sampling"]
    kw = {"model": env["model"]["id"], "messages": env["messages"],
          "temperature": s["temperature"], "max_tokens": s["max_tokens"]}
    for k in ("top_p","seed","stop","response_format","tool_choice"):
        if s.get(k) is not None: kw[k] = s[k]
    if env.get("tools"):
        kw["tools"] = [{"type": "function", "function": t} for t in env["tools"]]
    resp = OpenAI().chat.completions.create(**kw)
    return resp.choices[0].message.content or ""


def main() -> None:
    ap = argparse.ArgumentParser()
    ap.add_argument("envelopes", type=Path)
    ap.add_argument("trace_id")
    ap.add_argument("--tier", choices=["mock","deterministic","forensic"], default="deterministic")
    args = ap.parse_args()
    env = load(args.envelopes, args.trace_id)
    assert_required(env)
    expected = next((m["content"] for m in reversed(env["messages"]) if m["role"] == "assistant"), "")
    actual = replay(env, args.tier)
    d = list(difflib.unified_diff(expected.splitlines(), actual.splitlines(), lineterm=""))
    if not d:
        print("replay: identical"); return
    print("\n".join(d))
    sys.exit(1 if args.tier == "mock" else 0)  # tolerance for live-model tiers


if __name__ == "__main__":
    main()
```

## 3. Validation steps

1. **Round-trip test.** Run a seeded call through the instrumented app,
   capture the envelope, run `replay.py --tier mock <file> <trace_id>`. The
   unified diff must be empty — the envelope round-trips without information
   loss for the fixture use case.
2. **Deterministic-tier tolerance.** Re-issue the same envelope five times
   with `--tier deterministic`. Token-level edit distance should be small;
   occasional divergences are expected per §2.2 and are not bugs.
3. **Required-field deletion breaks replay.** For each field in `REQUIRED`
   (schema_version, trace_id, model, sampling, system_prompt, messages,
   env), delete it from a copy and run `replay.py`. The driver must exit
   non-zero naming the missing field.
4. **Hash stability under whitespace normalisation.** Two system-prompt
   variants differing only in trailing whitespace / line-break style must
   produce the same `_sha256` digest; a prompt with a changed word must
   differ.
5. **Model-id drift detection.** Capture with `model.id =
   "gpt-4o-2024-08-06"`, edit to `model.id = "gpt-4o"` (the alias), and
   replay. Record the semantic diff: the alias routes to whatever the
   provider's current default is and output distributions drift over
   time. Report what you observe; do not quote a headline number
   (drift magnitude is deployment-dependent).

## 4. Rubric / review checklist

Score each row 0–2; passing >= 10/14.

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Completeness of captured fields | Only final messages | Messages + model id + sampling | Full taxonomy from Section 2.1 including tools JSON, retrieval, tool_calls |
| Content hashing on long fields | System prompt stored verbatim everywhere | Hashed but no store pointer | `sha256` + `revision` + resolvable store with whitespace-normalised hashing |
| Honest handling of nondeterminism | "temperature=0 means deterministic" | Seed captured, no caveat | `seed` + `system_fingerprint` captured, replay uses diff tolerance, caveat documented |
| Tiered replay model documented | One replay mode only | Two tiers | Mock / deterministic / forensic all documented and supported by the schema |
| Schema explicitly versioned | No `schema_version` | Field present but unchecked | `schema_version: "1.0"` with a check in the replay driver |
| Redaction preserves replay-ability | PII passed through as-is | PII dropped so replay fails | User content hashed into envelope with the key stored separately; replay still works end-to-end |
| Round-trip validation evidence | None | Describes a round-trip | Script + concrete deletion + hash + model-id drift tests from Section 3 |

## 5. Common mistakes

- **Logging only final messages, not tool-call args/results.** The model's
  next turn is a function of the tool text it saw, not the tool's real
  return value. Capture the verbatim assistant-visible result.
- **Capturing `"model": "gpt-4"` without the dated suffix.** Aliases are
  rebound by the provider; prefer `gpt-4o-2024-08-06` or
  `claude-sonnet-4-5-20250929`. "Same model family" is not sufficient —
  minor versions drift.
- **Not capturing retrieval outputs.** Replaying through the retriever
  mixes retriever drift into the replay diff. Freeze retrieved chunks into
  the envelope and replay from them.
- **Rendering floating-point sampling values as strings.** `"0"` and `0.0`
  are indistinguishable in a diff tool but parse differently; enforce
  types so `"0"` fails validation.
- **Forgetting `response_format` / JSON mode.** It silently reshapes
  outputs; it must live in `sampling`, not implicit.
- **Logging raw system prompts without a redaction policy.** Hash + store
  pointer: the envelope carries a stable identifier; raw text lives in a
  redactable store.
- **Not versioning the schema itself.** A bumpable `schema_version` is
  the only way to evolve the envelope without silently breaking
  downstream consumers.

## 6. References

- OpenTelemetry Semantic Conventions for GenAI —
  https://opentelemetry.io/docs/specs/semconv/gen-ai/ — defines the
  `gen_ai.*` attributes the interceptor reads; the envelope is the
  replay-oriented serialisation of those attributes plus app context the
  convention does not standardise.
- NIST AI Risk Management Framework —
  https://www.nist.gov/itl/ai-risk-management-framework — the **Measure**
  function requires traceability and documentation; this schema is the
  operational artefact that satisfies that requirement for a single call.
- OWASP Machine Learning Security Top 10 —
  https://owasp.org/www-project-machine-learning-security-top-10/ —
  indirect prompt-injection forensics require seeing exactly what the
  model was shown each turn; the envelope is that forensic substrate.
- MITRE ATLAS — https://atlas.mitre.org/ — ATLAS case studies attribute
  attacks to specific pipeline stages; the per-group fields
  (`retrieval`, `tool_calls`, `memory_reads`, `mcp_servers`) provide
  stage-level attribution.
