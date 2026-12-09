# exercise-05 — Cooperation Contract With Inference Engineer — Solution

> Reference solution for `mod-106/exercise-05`. The learner drafts a short
> *cooperation contract* between the context engineer and the inference
> engineer, scoped to prompt-caching and context-economics work. The
> contract is the document both sides reference during a change, an
> incident, or a quarterly review.

## 1. Solution overview

Context engineering and inference engineering share a surface: the
prompt that goes to the model and the mechanics by which the provider
serves it. Without an explicit contract, three failure modes dominate:

1. **Silent envelope drift.** Context engineering reorders slots to
   improve cache hits; inference engineering's routing or batching
   policy changes the effective prefix the provider sees, and the
   cache misses mysteriously.
2. **Observability split.** Context engineering logs the envelope;
   inference engineering logs the request/response. Neither side has
   enough signal alone to diagnose a cost regression.
3. **Ownership gaps during incidents.** Latency rises after a deploy.
   Context engineering says "the envelope didn't change," inference
   engineering says "the model didn't change," and the user still
   waits.

A cooperation contract fixes these by making the **surface area, the
owners, the interfaces, the SLAs, and the escalation path** explicit.
It is not an SLA agreement in the legal sense — it is an operating
agreement that prevents whole classes of incident.

This solution gives a fully worked contract for the running example
(the support copilot from exercises 03–04), a rubric, and the common
mistakes that make these contracts dead letters.

## 2. Worked answer / implementation

### 2.1 Contract — Context Engineering ↔ Inference Engineering

```
# Cooperation Contract: Context Engineering ↔ Inference Engineering
Scope:          mod-106 topics — prompt caching, envelope layout,
                token economics, provider selection.
Feature:        Support Copilot (running example)
Owners:         Context Eng — Pat Rivera
                Inference Eng — Sam Chen
Version:        1.0
Verified:       2026-12-09 (re-verify every quarter)

## 1. Shared surface

The following artifacts are jointly owned. A change to any of them
requires a review from BOTH sides before merge.

- The envelope assembler (produces prompt bytes + cache breakpoint
  markers).
- The provider SDK adapter layer (translates breakpoints into
  provider-specific markers / cached-resource references).
- The per-request telemetry schema (fields the usage object maps
  into).
- The budget sheet (exercise-03 artifact).
- The decision memo log (exercise-04 artifacts).

Changes to these without a dual review are an incident, not a bug.

## 2. Division of responsibility

### Context engineering OWNS
- Slot inventory and ordering within the envelope.
- Canonical serialization (JSON key order, whitespace, line
  endings).
- Cache breakpoint positions in the envelope (which slot boundary
  gets a marker).
- Retrieval ordering within the retrieved-docs slot.
- Deterministic summarization of conversation history.
- The quality eval that any envelope change must pass.
- The budget sheet.

### Inference engineering OWNS
- Model selection and routing (which model handles which traffic
  shape).
- Batching, queueing, and concurrency limits.
- Request retry policy and timeout policy.
- Rate-limit handling and provider failover.
- Translation from the context-engineering `cache_breakpoint`
  signal to the specific provider markers (Anthropic
  `cache_control`, Gemini `CachedContent` resource name, no-op
  on OpenAI).
- Per-request telemetry emission (populating the schema above).

### Jointly owned
- The provider roster (adding or removing a backend).
- Cache TTL policy (short ephemeral vs extended) — context eng
  proposes, inference eng signs off on operational risk.
- The cache-hit-rate SLO for the feature.
- Incident ownership when hit rate drops without an envelope change.

## 3. Interfaces (the handoff is explicit)

### 3.1 The envelope handoff (CE → IE)

Context engineering MUST produce, atomically per request:
- `prompt_bytes`: the final byte-exact prompt.
- `cache_hints`: a list of integer byte offsets where context eng
  wants cache breakpoints, with a stability class per segment
  ("pinned" | "per_user_session" | "per_session" | "volatile").
- `envelope_version`: a short hash of the envelope *template*
  (not the final bytes) so drift between slots is detectable.
- `slot_token_counts`: { slot_name: token_count } for the budget
  sheet reconciliation.

Inference engineering MUST:
- Honor the cache_hints positions (or document a deviation in
  the trace).
- Translate the hints to the current provider's markers without
  reordering bytes.
- Not inject or append tokens in front of the prompt bytes. If
  the SDK or routing requires leading content (e.g., a vendor
  prelude), that content must be visible to context engineering
  and included in the slot inventory.

### 3.2 The telemetry handoff (IE → CE)

Per request, inference engineering MUST emit:
- `provider`, `model`, `envelope_version`.
- `cache_creation_input_tokens` (Anthropic naming — map
  equivalents).
- `cache_read_input_tokens` (map equivalents).
- `fresh_input_tokens` (input not matched by cache).
- `output_tokens`.
- `prefill_latency_ms`, `decode_latency_ms`,
  `total_latency_ms` (p* aggregated at the dashboard layer).
- `routing_decisions`: which model, which region, which retry.

Context engineering MUST:
- Keep the budget-sheet columns in sync with the field names
  above.
- Weekly reconciliation: predict cost from the sheet, compare to
  invoice line for a sampled window, log the delta.

### 3.3 Change notifications

Each side MUST notify the other BEFORE merging any of:

- Context eng → Inference eng:
  - Slot reorder / new slot / dropped slot.
  - Canonical serialization change (whitespace, key ordering).
  - Cache breakpoint changes.
  - Envelope-size changes > 10% total tokens.
  - Addition of a new retrieval source.

- Inference eng → Context eng:
  - Model swap or routing-policy change.
  - Batching change that could coalesce requests across users
    (affects cache key semantics).
  - Any provider-side prelude added (vendor-forced leading
    text).
  - Retry policy change that could re-send envelopes.
  - Provider SDK upgrade that changes the shape of usage fields.

The notification mechanism is a PR tag on the counterpart's
reviewer group PLUS a note in the running change log in this
contract's repo.

## 4. SLAs / SLOs

Targets for the Support Copilot (populate numbers from the
budget sheet; these are illustrative shape):

| Metric                                                 | Target                           | Owner       |
|--------------------------------------------------------|----------------------------------|-------------|
| cache_hit_rate (weighted by tokens, slots 0–4)         | ≥ 0.70 weekly rolling            | Shared      |
| cost_per_request (blended, 28-day)                     | ≤ $0.020                         | Shared      |
| p95 total_latency_ms                                   | ≤ 2000                           | Inference   |
| quality eval score                                     | ≥ baseline − 2 points            | Context     |
| budget-sheet-to-invoice delta                          | ≤ 5% per week                    | Shared      |
| time-to-ack on a change notification                   | ≤ 1 business day                 | Each side   |
| time-to-rollback for a change gone wrong               | ≤ 15 minutes (flag flip)         | Inference   |

Hitting a target is not optional; missing one triggers the
response in §5.

## 5. Incident response

Who leads which incident, by the first observed signal:

| First signal                                       | Lead on-call             | Co-responder           |
|----------------------------------------------------|--------------------------|------------------------|
| Cost per request up > 20%                          | Inference (telemetry)    | Context (envelope)     |
| Cache hit rate drop > 20%                          | Context (envelope)       | Inference (routing)    |
| Quality eval regression after envelope deploy      | Context                  | Inference              |
| Latency p95 regression                              | Inference                | Context (if envelope grew) |
| Provider outage                                     | Inference                | Context (fallback envelope shape, if any) |
| Cache poisoning / injection (see mod-109)           | Context                  | Inference (block + rotate) |

The on-call lead opens the incident channel, pastes the budget
sheet and the last decision memo (exercise-04) relevant to the
feature, and invites the co-responder. Both sides stay in the
channel until the metric returns to the SLO or a decision memo
accepts the new baseline.

## 6. Reviews

- Quarterly: both sides re-read the contract, re-run §4 numbers,
  and update the budget sheet's `verified_on` dates.
- Each decision memo (exercise-04) updates §4 if it moves a
  metric.
- Each incident produces at least a one-line entry in the change
  log with the signal, the lead, and the fix.

## 7. Signatures

Pat Rivera  — context engineering
Sam Chen    — inference engineering
```

### 2.2 Why this shape (decision rationale)

- **Single shared surface, clearly listed.** A common failure is
  "context engineers edit the envelope, inference engineers edit
  the SDK adapter, nobody reviews both." Listing the artifacts
  (§1) makes the dual-review rule concrete.
- **Owns / jointly-owns, not RACI.** A RACI chart with four roles
  per task doesn't survive contact with an incident. Two columns
  (one per side) + a short "jointly owned" row is enough.
- **Interfaces are typed, not described.** §3 lists the exact
  fields that cross the handoff, not "enough telemetry."
  Reconciliation (budget sheet vs invoice) becomes a mechanical
  check instead of a debate.
- **Change notifications go both ways.** A one-way "CE tells IE
  about envelope changes" leaves incidents where IE's provider
  upgrade silently changes a usage field.
- **SLOs are jointly owned where they share the metric.** Cache
  hit rate is a product of envelope design *and* routing choices;
  pretending only one side owns it causes a blame vacuum during
  incidents.
- **Incident leads are keyed to the first signal, not the root
  cause.** Root cause is only known after the fact. The signal is
  known at page time.
- **Quarterly re-read is the default.** The contract has the same
  shelf life as the budget sheet and the decision memos — they
  decay in sync.

### 2.3 The one-page summary (what both sides keep pinned)

The contract is long on first read and should be referenced in
full during incidents and memos. For daily use, keep this one-page
summary at the top of the shared channel:

```
Rule 1. Slot inventory & cache breakpoint positions: CE.
Rule 2. Model routing & batching: IE.
Rule 3. Telemetry fields and budget-sheet reconciliation: shared.
Rule 4. Any envelope reorder or SDK/model swap requires a PR
        with the counterpart tagged.
Rule 5. SLOs in §4; miss any → run §5; update §4 only via a
        signed decision memo (exercise-04).
```

Five rules are enough to resolve ~90% of in-flight ambiguity.

### 2.4 Adapting the contract to other features

The template above is tuned for one shared feature. For teams
with many features:

- Keep §1–§3 identical across features (shared surface, owners,
  interfaces). Only §4 (SLOs) and §5 (incident leads if feature-
  specific) vary.
- Maintain one feature SLO table per feature in a single
  appendix; one contract per team, not one per feature.
- If a feature's SLO isn't monitored, delete the row — a listed
  SLO with no dashboard is a false promise.

### 2.5 Adapting the contract to other provider mixes

The interfaces stay identical. The adapter layer (§2 under
inference engineering) is where provider-specific markers live.
A provider addition or removal is an §3.3 change notification and
usually triggers one row updates in §4 (the cost and hit-rate
numbers shift).

## 3. Validation steps

A contract is "done" when:

1. **Named humans in the signatures.** "The context team" and "the
   inference team" are not owners. Two people are.
2. **Every jointly-owned artifact exists.** The budget sheet from
   exercise-03 exists. The envelope assembler and SDK adapter
   boundary is a real module boundary, not a prose sentence.
3. **Each interface field maps to a real column in telemetry.**
   Open the dashboard; every field in §3.2 must be present and
   populated. Fields in the contract that aren't logged are
   theater.
4. **SLO numbers are from the budget sheet, not from memory.**
   Open §4; for each row, point at the sheet cell that produced
   the target.
5. **Incident drill runs.** Twice a quarter, inject a synthetic
   signal (e.g., simulate a 25% cost spike in a staging dashboard)
   and walk §5. The drill works if the lead and co-responder
   identify themselves within 15 minutes without rereading the
   contract.
6. **Change log is populated.** The last three merges to the
   shared surface have corresponding entries in the change log.
   An empty change log in an active repo is a sign the
   notification rule isn't being followed.
7. **Re-verification date set.** The contract's `verified` line
   is < 90 days old.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 12/16.

| Dimension                                        | 0                                  | 1                               | 2                                                                   |
|--------------------------------------------------|------------------------------------|---------------------------------|---------------------------------------------------------------------|
| Shared surface listed as concrete artifacts      | Prose only                         | Mix of prose and modules        | Concrete, buildable artifacts named                                 |
| Owner columns are humans                         | Team names only                    | One side named                  | Both sides named with roles                                         |
| Interfaces are typed (field names)               | Described abstractly               | Field names partial             | All fields named, mapped to telemetry columns                       |
| Change-notification is two-way                   | One-way                            | Two-way but informal            | Two-way with mechanism (PR tag + change log)                        |
| SLO list grounded in the budget sheet            | SLOs invented                      | Some grounded                   | Every SLO traceable to sheet / dashboard                            |
| Incident leads keyed to signal                   | Keyed to root cause                | Partial                         | Table by first-observed signal + co-responder                       |
| Re-verification cadence                          | Missing                            | Loose                           | Quarterly re-read + per-memo updates + per-incident log entry       |
| Drill or dry-run specified                       | None                               | Mentioned                       | Two drills per quarter with success criterion                       |

## 5. Common mistakes

- **Writing it as a legal SLA.** The contract is operating
  guidance between peers, not a vendor agreement. Legalese drives
  adherence down.
- **One-way notification.** Context engineers often write
  contracts where only *they* owe disclosure. Inference changes
  (model swap, SDK upgrade, retry policy) can wreck caching
  silently.
- **Treating cache hit rate as one side's SLO.** It is a product
  of envelope *and* routing; either side alone can wreck it.
  Joint ownership is the only honest arrangement.
- **"Enough telemetry" instead of named fields.** The reconciliation
  check in exercise-03 only works if the fields are specified by
  name and present in the dashboard. Hand-wave language doesn't
  survive a cost regression.
- **No drill.** Contracts that are never rehearsed are
  unknown-untested at 3am. The twice-a-quarter drill is cheap
  insurance.
- **Signatures by team.** The contract has to be *defendable* by
  the two humans who signed it. Team-only signatures hide where
  decisions actually get made.
- **No change log.** The §3.3 notification rule is enforced via
  the log. Without it, notifications slip to Slack, where they
  get buried.
- **SLOs without dashboards.** Any row in §4 whose metric is not
  on a live dashboard is a false promise.
- **Scoping the contract to one provider.** Provider changes are
  routine; the interfaces in §3 must survive a swap.
- **Treating the inference engineer as an implementation detail.**
  The envelope's cost, latency, and reliability all depend on
  decisions the inference engineer owns. The contract makes that
  dependence visible.

## 6. References

- Anthropic. *Prompt caching.* —
  `https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching`.
  Source for the `cache_control` marker shape that the
  SDK-adapter interface (§3.1) translates into.
- OpenAI. *Prompt caching.* —
  `https://platform.openai.com/docs/guides/prompt-caching`.
  Grounds the "SDK adapter is a no-op on OpenAI" case in §2
  (inference eng duties).
- Google. *Context caching.* Gemini API documentation —
  `https://ai.google.dev/gemini-api/docs/caching`. Grounds the
  "cached resource reference" case in §2 and the storage-line
  observability field in §3.2.
- Anthropic. *Effective context engineering for AI agents.* —
  `https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents`.
  Supports the "smallest high-signal envelope" bias that this
  contract preserves across provider changes.
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The
  *Govern* function requires named owners for AI system
  decisions; §1 and §2 of the contract are the implementation of
  that requirement for the context/inference seam.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  The §5 incident-response row on cache poisoning / injection
  comes directly from this list's prompt-injection category.
- MITRE ATLAS — `https://atlas.mitre.org/`. Techniques around
  resource abuse and model manipulation inform the incident-lead
  assignments in §5.
