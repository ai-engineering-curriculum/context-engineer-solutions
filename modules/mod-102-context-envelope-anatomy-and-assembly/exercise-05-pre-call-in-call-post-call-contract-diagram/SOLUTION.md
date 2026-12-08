# Exercise 05 — Pre-Call / In-Call / Post-Call Contract Diagram — Solution

## 1. Solution overview

A context-engineered LLM call has three distinct phases, each with its own inputs, invariants, failure modes, and owners:

- **Pre-call** — assemble a well-formed envelope from typed inputs. Fail *before* spending tokens.
- **In-call** — hand off to the provider; the engineer owns the request/response contract, not the model's internals.
- **Post-call** — parse, validate, log, and either return a value or drive a repair loop.

This exercise produces a **contract diagram** that names the artifacts crossing each boundary and the invariants that must hold at each. The diagram is both a design document (new engineers read it first) and a checklist for incident review (which boundary failed?).

The deliverable is: one Mermaid diagram, a boundary-by-boundary artifact table, a failure-mode table keyed to the diagram, and a worked trace of one call through all three phases.

## 2. Worked answer / implementation

### 2.1 The diagram

```mermaid
flowchart TD
    subgraph PRE[Pre-call]
        A[Caller inputs<br/>typed by Pydantic] --> B[Policy + safety checks<br/>input length, PII, injection filters]
        B --> C[Context resolution<br/>retrieval, memory, tool catalog]
        C --> D[Envelope assembly<br/>system / messages / tools / schema]
        D --> E{Envelope valid?<br/>schema + budget}
        E -- no --> F[Reject early<br/>no provider call]
    end

    subgraph IN[In-call]
        E -- yes --> G[Provider request<br/>model id + envelope + caching hints]
        G --> H[Network: provider API]
        H --> I[Provider response<br/>content + stop_reason + usage]
    end

    subgraph POST[Post-call]
        I --> J[Content extraction<br/>text vs tool_use vs refusal]
        J --> K[Schema parse<br/>Pydantic model_validate_json]
        K --> L[Semantic validation<br/>business rules, citation check]
        L --> M{Pass?}
        M -- yes --> N[Emit result + trace log]
        M -- no --> O[Bounded repair:<br/>re-call with error]
        O --> G
    end

    F --> X[Observability log:<br/>reject reason, envelope hash]
    N --> X
    O --> X
```

### 2.2 Artifacts crossing each boundary

| Boundary | What crosses | Type / shape | Owner |
|---|---|---|---|
| Caller → Pre-call | `AssemblyRequest` | Pydantic model, `extra="forbid"` | API layer |
| Pre-call → In-call | `Envelope` | Pydantic model: `system`, `messages[]`, `tools[]`, `response_format`/schema, `cache_markers`, `generation_controls` | Context engineer |
| In-call → Provider | Provider-shape JSON | OpenAI / Anthropic / Gemini request body (exercise-01 mapping) | Context engineer + provider SDK |
| Provider → In-call | Provider-shape response | `choices[0].message` / `content[]` / `candidates[0].content.parts[]` | Provider SDK |
| In-call → Post-call | `RawResponse` | Normalized: `text` or `tool_use` or `refusal`, plus `stop_reason`, `usage`, `cache_read_tokens` if present | Context engineer |
| Post-call → Caller | Validated typed result (or `TriageError`-shaped failure) | Pydantic model from exercise-04 | Context engineer |
| All phases → Observability | Trace record | Envelope hash, schema hash, model id, usage, attempt number, outcome class | Platform |

### 2.3 Invariants per phase

**Pre-call must guarantee** (before any token is spent):

- `AssemblyRequest` passes schema validation (Pydantic `extra="forbid"`, length caps, enum domains).
- Retrieved context is **labeled** with source ids and kept *separate* from system persona — the prompt-injection control.
- The envelope's total token budget is bounded; a conservative estimator rejects envelopes above a configured ceiling before the provider sees them.
- Tool schemas are provider-valid (JSON Schema → provider format).
- The schema hash and envelope hash are computed and attached to the trace record.

**In-call must guarantee**:

- The outgoing payload matches the provider's current contract (per exercise-01 mapping).
- Timeouts and retries on network errors are bounded and classified (retry 5xx/timeouts, do **not** retry 4xx validation errors from the provider).
- Response is captured in full, including `stop_reason` and `usage` — never discard those fields.

**Post-call must guarantee**:

- A `stop_reason` of `max_tokens` is surfaced as a truncation failure, not treated as a successful answer.
- A refusal (`refusal` field on OpenAI, text refusal on Anthropic/Gemini) is detected and routed to a policy-handling path, not parsed as business content.
- The output passes the full validation ladder from exercise-04 (schema parse → Pydantic → semantic rules).
- Repair loops are bounded (≤ 2 attempts); the final attempt failure is logged with the full validation error, not silently retried into oblivion.

### 2.4 Failure-mode table

| # | Where | Symptom | Root cause | Correct response |
|---|---|---|---|---|
| F1 | Pre-call (B) | Prompt injection takes over tool use | Retrieved text inlined into system persona unlabeled | Reject at B via injection filter; fence retrieved text with source labels in D |
| F2 | Pre-call (E) | Call dies with "context length exceeded" from provider | Envelope exceeded budget; no pre-flight check | Estimate token budget in E; reject early |
| F3 | In-call (G) | 400 from provider, valid locally | Local schema allowed a shape the provider rejects (e.g., hyphen in tool name on OpenAI) | Add provider-shape lint to the pre-call step; do not auto-retry |
| F4 | In-call (I) | `stop_reason == "max_tokens"` but output looks fine | Output was truncated mid-JSON; downstream parse will fail unpredictably | In J, treat truncation as a failure before parsing |
| F5 | Post-call (K) | Pydantic validation fails on `extra` field | Model hallucinated a field; schema didn't forbid extras | `extra="forbid"` + re-call with error (bounded) |
| F6 | Post-call (L) | Schema-valid output references nonexistent evidence span | Semantic rule missing | Add `ticket[start:end] == quote` rule (see exercise-04) |
| F7 | Post-call (O) | Repair loop converges on a wrong answer | Model repeating the same mistake | Cap at 2 attempts; log both failures; escalate |
| F8 | Observability (X) | Cannot reproduce a historical incident | Envelope and schema hashes not logged | Log both on every call; pin schema version in traces |

### 2.5 Worked trace of one call

Using the triage scenario from exercise-04:

1. **Pre-call A→B.** API hands over `{ticket: "...", user_id: "..."}`; `AssemblyRequest.model_validate` runs. Empty ticket → 400 to caller, no provider call. ✓ F2, F5 pre-empted.
2. **Pre-call B→C.** Injection filter runs over ticket text (regex + heuristic). Suspicious content is annotated, not stripped, so the auditor can review.
3. **Pre-call C→D.** Retrieval runs (if enabled); knowledge chunks are fetched as typed `RetrievedChunk` objects with `source_id`.
4. **Pre-call D→E.** Envelope assembled. Token estimate: 1,420 tokens, under the 4k ceiling — proceed.
5. **In-call G→H.** Provider request sent with `response_format: {type: "json_schema", strict: true, ...}`. Timeout = 30s, retry only on 5xx/timeouts.
6. **In-call I.** Response `{content: "{...}", stop_reason: "stop", usage: {...}}` arrives.
7. **Post-call J→K.** Content extracted; `TriageDecision.model_validate_json(raw)` runs. Suppose model emitted `severity: "urgent"`. Pydantic rejects (not in enum).
8. **Post-call O.** First repair: re-call with the appended message "Previous output invalid: severity must be one of {low, medium, high, critical}." Model returns `severity: "high"`.
9. **Post-call K.** Second parse succeeds.
10. **Post-call L.** Semantic rules: `ticket[span.start:span.end] == span.quote` — one span mismatches by one char. Rule fails.
11. **Post-call O.** Repair budget already used once; a second repair pass is allowed (`max_attempts=2`). After that, failure is surfaced to caller as `TriageError`.
12. **X.** Trace record written: envelope hash, schema hash, model id, 2 attempts, final outcome class (`semantic_rule_failed`).

This trace shows every boundary doing exactly one thing, and every failure caught at the boundary that owns it.

## 3. Validation steps

1. **Diagram compiles.** `mmdc` or any Mermaid renderer must render the diagram without syntax errors. Commit the rendered PNG/SVG next to the source for review.
2. **Artifact table is complete.** For every edge in the diagram, there is a row in §2.2. A grader checks edge-to-row correspondence.
3. **Each invariant has a test anchor.** For every bullet in §2.3, name the test (from exercise-02 / exercise-04 tests) that enforces it. Invariants without tests are aspirational; call them out as such.
4. **Each F# has a repro.** The learner provides a minimal failing input (fixture or hand-crafted envelope) for each F1-F8 and a trace of where the boundary catches it.
5. **Trace is end-to-end.** The §2.5 trace must mention every labeled node (A-O) in sequence, or explicitly state why a node was skipped.
6. **Boundary ownership is explicit.** Every arrow in the diagram has a named owner (API layer / context engineer / provider SDK / platform). This is not decorative — it decides who gets paged when the boundary fails.

## 4. Rubric / review checklist

| Criterion | Weight | Passing bar |
|---|---|---|
| Diagram cleanly separates pre / in / post phases | 10% | Three distinct subgraphs; no edge skips a phase. |
| Early-reject path exists in pre-call | 10% | An explicit "reject before provider call" node (F in the diagram) and a condition that routes to it. |
| In-call phase is thin | 10% | In-call contains only the request/response hop and normalization — no business logic. |
| Post-call has the full validation ladder | 10% | Schema parse → semantic rules → bounded repair are all distinct nodes. |
| Artifact table covers every edge | 15% | No unlabeled artifact; every type is named (`Envelope`, `RawResponse`, etc.). |
| Invariants listed per phase | 15% | At least 4 per phase; each is testable, not aspirational. |
| Failure-mode table with 6+ F# entries | 15% | Each entry has symptom + root cause + correct response; at least two are pre-call failures (not everything is a post-call bug). |
| Worked trace exercises all three phases including a repair | 10% | Trace shows a Pydantic validation failure AND a semantic failure resolved by repair. |
| Boundary ownership named | 5% | Every arrow has a human/team owner. |

Threshold: **80%** to pass. Below 65% is a re-do — the whole point of this exercise is the shared contract between phases; a diagram that collapses phases together misses the purpose.

## 5. Common mistakes

- Collapsing pre-call and in-call into "make the API call." The early-reject path is the single highest-leverage control in the whole pipeline.
- Putting business logic in the in-call phase (e.g., "if usage > X, truncate and re-call"). In-call should only normalize the response; business decisions belong to post-call.
- Treating `stop_reason == "max_tokens"` as success. The output is truncated; the downstream parse will fail unpredictably.
- Allowing unbounded repair loops. 2 attempts is the usual ceiling; more hides a structural prompt/schema mismatch.
- Logging the full LLM output. Log the hashes, the validation error class, and the `stop_reason` — not raw text, which can contain PII or policy violations.
- Forgetting the refusal path. A model-issued refusal is not a business answer; it must be routed to a policy handler, not parsed.
- Naming only the happy path on the diagram. The failure edges are the diagram's point; without them it is a flowchart of the one case that doesn't matter.
- Owners missing or vague ("the team"). On-call rotations need a boundary owner, not a reporting line.

## 6. References

- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework>. The phase decomposition maps directly: **Govern** (who owns each boundary), **Map** (artifact table), **Measure** (invariants + traces), **Manage** (failure-mode table + repair policy).
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>. Relevant: prompt injection (pre-call B), insecure output handling (post-call K/L).
- OWASP Top 10 for LLM Applications — <https://genai.owasp.org/llm-top-10/> (LLM-specific identifiers for prompt injection and insecure output handling).
- OpenAI Chat Completions API — <https://platform.openai.com/docs/api-reference/chat> (`stop_reason`, `usage`, `refusal` fields referenced by this diagram).
- Anthropic Messages API — <https://docs.anthropic.com/en/api/messages> (`stop_reason`, content block types referenced by this diagram).
- Google Gemini `generateContent` — <https://ai.google.dev/api/generate-content> (`finishReason`, `usageMetadata` referenced by this diagram).
- MITRE ATLAS — <https://atlas.mitre.org/>. The failure-mode table F1-F8 overlaps the ATLAS technique catalog for LLM-backed systems (prompt injection, output manipulation, resource abuse). Use ATLAS to pressure-test additions to the F-list.
- Companion solutions:
  - Exercise 01 (cross-provider envelope mapping) — defines the "In-call → Provider" shape.
  - Exercise 02 (Jinja + Pydantic assembler) — implements the Pre-call phase.
  - Exercise 04 (structured output + validation) — implements the Post-call validation ladder.
