# exercise-01 — Context Design Doc Template And Review — Solution

> Reference solution for `mod-112/exercise-01`. The learner produces a
> reusable *context design doc* template, fills it out for one real
> feature, and routes it through a cross-functional review panel. The
> deliverable is the template itself, the completed worked example, and
> the rubric the panel uses to sign off.

## 1. Solution overview

A context design doc is the context engineer's equivalent of a software
design doc. It describes, before anyone writes code, *what will land in
the model's window for a given request, why, under which constraints,
and who is accountable if it changes.* Without such a doc, three
patterns repeat:

1. Context changes land in production by PR comment thread, and there is
   no single artifact a reviewer can read to approve or block them.
2. Adjacent teams (security, legal, product, retrieval/data, inference)
   discover the design only when an incident surfaces their concern.
3. The same questions get re-litigated each quarter — "why is this slot
   here?", "what is this field's provenance?", "what's the cache
   boundary?" — because no durable record captured the reasoning.

This solution delivers:

- A **template** (§2.1) with the fixed sections every context design
  doc must carry.
- A **worked example** (§2.2) applied to a representative feature (an
  internal support copilot), showing what a filled-in doc looks like.
- A **panel sign-off protocol** (§2.3) naming who reviews, what they
  are responsible for, and what "approved" versus "conditionally
  approved" means.
- Validation, rubric, and common failures (§3–§5).

The doc is deliberately short (target: 4–6 pages). Design docs that
run to 20 pages do not get read, and context design rarely needs that
much prose — the work is in stating constraints precisely, not in
narrative.

## 2. Worked answer / implementation

### 2.1 The template

Every context design doc (CDD) MUST contain these sections, in this
order. Section numbers are stable so reviewers can navigate by number
("I'm blocking on §4.2").

```
# Context Design Doc: <feature>

Doc owner:     <named human>
Status:        Draft | In review | Approved | Approved with conditions | Rejected
Version:       <monotonic int>
Last updated:  <ISO date>
Panel:         CE (owner), Prompt, AppAI, ML/Eval, Retrieval/Data,
               Security/Governance, Inference, Product
Related docs:  <links to prior CDDs this supersedes or extends>

## 1. Problem and scope
- What the model is being asked to do, in one paragraph.
- In-scope / out-of-scope bullets. What this doc does *not* cover.
- Non-goals. "We are not fine-tuning for this." / "We are not
  changing the retriever's indexing strategy."

## 2. Context envelope — slot inventory
A table enumerating every slot in the envelope for this feature:

| # | Slot name | Source | Owner | Trust level | Stability | Token budget | PII class |
|---|-----------|--------|-------|-------------|-----------|--------------|-----------|
| 1 | system_prompt | version-controlled | CE | trusted | pinned | 400 | none |
| 2 | tool_defs     | registry           | CE | trusted | pinned | 600 | none |
| 3 | retrieved_docs| hybrid-retrieval   | Retrieval | semi-trusted | volatile | 4000 | redacted |
| 4 | user_profile  | profile service    | AppAI | trusted | per_user_session | 300 | pseudonymised |
| 5 | conversation  | session store      | AppAI | semi-trusted | per_session | 2000 | user-provided |
| 6 | user_turn     | user input         | AppAI | untrusted | volatile | 1000 | user-provided |

Columns are defined (not rewritten each doc):
- Trust level ∈ {trusted, semi-trusted, untrusted}. Untrusted content
  cannot grant tool calls; see §6.
- Stability ∈ {pinned, per_user_session, per_session, volatile} —
  governs cache boundary placement.
- PII class ∈ {none, redacted, pseudonymised, user-provided,
  sensitive_pii}. Governs retention and logging.

## 3. Assembly, ordering, and cache boundaries
- Where the cache breakpoints fall and why.
- Deterministic serialization rules (JSON key order, whitespace).
- What triggers re-assembly (profile change, new tool, new retrieval
  source).
- A diagram or short pseudocode of the assembler's main path.

## 4. Retrieval and data contracts
- What is retrieved, from which index, under what query.
- The contract with the retrieval/data owner (link; do not restate).
- Chunking, overlap, and ranking that affect what reaches the window.
- Source freshness and staleness semantics.

## 5. Memory and state
- Which memory tiers this feature reads/writes (working, episodic,
  semantic, profile).
- Promotion rules.
- Retention — link to the retention-and-forget policy; do not restate.

## 6. Security, injection, and content-trust rules
- Threats considered (map to OWASP ML Top 10, MITRE ATLAS
  technique families where relevant).
- Enforcement in assembly: which slots can carry instructions, which
  cannot.
- Tool-call authority: which trust level a slot needs before its
  content can originate a tool call; the default is that only trusted
  slots may.
- PII redaction, logging redaction, consent checks.

## 7. Evals and acceptance criteria
- The context-side eval set (retrieval precision / recall, grounding,
  slot-ablation targets).
- The end-to-end quality eval the feature must maintain.
- Pre-merge gates vs. post-deploy monitors.
- What "regression" means numerically.

## 8. Observability
- Required trace fields (envelope_version, per-slot token counts,
  retrieval doc ids, cache hit rate).
- The dashboard / report that consumes them.
- Replay: how to reproduce a production envelope in staging.

## 9. Change plan and rollback
- Rollout gates (shadow → canary → % rollout → full).
- Rollback mechanism (feature flag, config revert).
- Who is paged for which signal; who can revert without further
  review.

## 10. Open questions and risks
- Enumerated, each with an owner and a target resolution date.
- Open questions do not block *approval with conditions*; they do
  block *approval*.

## 11. Sign-offs
- One line per panel role: name, date, decision, scope of their
  decision.
```

**Rules the template is engineered to enforce:**

- Every slot has a named owner and a trust level — there are no
  anonymous slots.
- Every retrieved or model-available byte has a source and a PII class.
- Cache boundaries and stability classes line up, so cost regressions
  are attributable (ties to [[cooperation-contract-with-inference-engineer]]).
- Security review is a required section, not a trailing attachment.
- Evals are named before merge, not after regression.

### 2.2 Worked example — "Support Copilot CDD v1"

Below is the filled-in doc for the running example used elsewhere in
the module. It demonstrates what each section looks like at the
appropriate level of specificity.

```markdown
# Context Design Doc: Support Copilot

Doc owner:     Pat Rivera (context engineering)
Status:        In review
Version:       1
Last updated:  2026-12-10
Panel:         CE — Pat Rivera; Prompt — J. Okoye; AppAI — M. Larsen;
               ML/Eval — D. Shah; Retrieval/Data — S. Kim;
               Security/Governance — R. Delgado; Inference — Sam Chen;
               Product — A. Nakashima
Related docs:  supersedes "Support Copilot Prompt Spec v0.3"

## 1. Problem and scope
The Support Copilot assists a customer-support agent while they handle
one customer conversation. For each support-agent turn, the model must
produce a draft reply grounded in (a) the product documentation and
(b) the customer's conversation history. Draft replies are reviewed
and edited by the human agent before send.

In scope: draft replies; pulling relevant doc snippets; summarising
long conversations.

Out of scope: direct replies to customers (always human-in-the-loop);
account changes (handled by separate ticketing tools, not by this
agent); multi-turn tool-using agent loops (deferred to mod-110).

Non-goals: no fine-tuning for this feature (decision memo:
[[context-vs-fine-tune-decision-memo-with-finetune-engineer]]).
No new retrieval source; reuses the existing hybrid index.

## 2. Context envelope — slot inventory

| # | Slot             | Source                            | Owner      | Trust          | Stability         | Budget (tok) | PII class        |
|---|------------------|-----------------------------------|------------|----------------|-------------------|--------------|------------------|
| 1 | system_prompt    | repo: envelopes/support/system.md | CE         | trusted        | pinned            | 450          | none             |
| 2 | tool_defs        | tool registry (copilot-draft)     | CE         | trusted        | pinned            | 350          | none             |
| 3 | style_examples   | repo: envelopes/support/examples/ | CE+Prompt  | trusted        | pinned            | 1200         | none             |
| 4 | agent_profile    | internal profile svc              | AppAI      | trusted        | per_user_session  | 150          | pseudonymised    |
| 5 | retrieved_docs   | hybrid-retrieval (docs-v4)        | Retrieval  | semi-trusted   | volatile          | 3500         | redacted         |
| 6 | conversation_hist| session store (customer_ids hashed)| AppAI      | semi-trusted   | per_session       | 2500         | user-provided    |
| 7 | agent_turn       | editor input                      | AppAI      | semi-trusted   | volatile          | 400          | agent-authored   |
| 8 | guardrail_notes  | runtime guard results             | Security   | trusted        | volatile          | 150          | none             |
| Total budget                                                                                   | 8700         |                  |

Notes:
- Customer content (slot 6) is **not** trusted to issue tool calls or
  override the system prompt. See §6.
- Slots 1–3 share the same cache prefix; the Anthropic `cache_control`
  marker lands at the end of slot 3 (see §3).

## 3. Assembly, ordering, and cache boundaries
Pseudocode:

    envelope = [system_prompt, tool_defs, style_examples] (prefix A)
             + [agent_profile]                            (prefix B)
             + [retrieved_docs, conversation_hist]        (volatile)
             + [agent_turn, guardrail_notes]              (tail)

- Cache breakpoints: end of prefix A (pinned across users);
  end of prefix B (pinned within a user session). See
  [[cache-aware-envelope-ordering-rewrite]] for the layout rules.
- Serialization: canonical JSON for structured slots; UTF-8 LF
  line endings; ASCII-only outside quoted content. A whitespace-
  sensitive diff test in CI blocks accidental reformats.
- Re-assembly triggers: change to any of system_prompt, tool_defs,
  style_examples, or the retrieval index version. These bump
  `envelope_version`.

## 4. Retrieval and data contracts
- Index: `docs-v4` (hybrid: BM25 + dense).
- Query construction: concatenate last two agent turns + the current
  draft intent. Query length capped at 512 tokens.
- k = 8, reranker enabled, threshold 0.35; up to 3500 tokens of
  final context after re-rank.
- Source freshness: docs re-indexed nightly; the trace records
  `docs_index_build_id` to let evals attribute drift.
- Contract: [[retrieval-to-context-contract-with-rag-engineer]]
  v1.2; CE does not read the raw docs table.

## 5. Memory and state
- Working memory only. Nothing is written to episodic or semantic
  tiers for this feature.
- Rationale: the support-agent-mediated loop makes long-term memory
  about a *customer* out of scope here; CRM owns that.
- Retention of session store aligns with the ticket's retention,
  not with this feature's doc. Reference:
  [[retention-and-forget-policy-write-up]].

## 6. Security, injection, and content-trust rules
- Threats considered:
  - Indirect prompt injection via docs content
    (OWASP ML Top 10 — ML01 Input Manipulation Attack; MITRE
    ATLAS ML-supply-chain / data-poisoning technique family).
  - Injection via customer message in slot 6
    (OWASP ML — Input Manipulation; ATLAS — prompt-injection
    technique family).
  - Data exfiltration via tool output included in slot 5
    (OWASP ML — Output Integrity / Model Data Leakage classes).
- Enforcement:
  - Only trusted slots (1, 2, 3, 8) may contain instructions that
    bind the model. The assembler wraps slots 5, 6, 7 in an
    explicit "untrusted content follows" preamble.
  - Tool-call authority: only trusted slots may *originate* a tool
    call; a tool call that references content from slot 5 or 6 is
    allowed only if the content is quoted verbatim and bounded.
  - PII: customer identifiers in slot 6 are pseudonymised at write
    time; the guardrail in slot 8 blocks replies containing
    unredacted identifiers. Trace logs redact slot 6.
  - Retention: see §5 and the retention policy.

## 7. Evals and acceptance criteria
- Pre-merge:
  - Retrieval precision/recall on 40-question doc QA set
    (threshold: ≥ baseline − 2 points); see
    [[ragas-context-metrics-on-one-corpus]].
  - Prompt-injection corpus walk, 50 adversarial cases, 0 escalations
    past the guardrail; see mod-109 injection corpus work.
  - End-to-end draft-accept rate on labelled 100-ticket set
    (threshold: ≥ 0.72).
- Post-deploy monitors:
  - Draft edit distance to sent reply (p50, p95) — drift signal.
  - Cache hit rate per budget §2 (target ≥ 0.70); see mod-106
    cooperation contract.

## 8. Observability
Required trace fields on every request:
- `envelope_version`, `docs_index_build_id`, `router_decision`.
- Per-slot token counts (slots 1–8 above).
- Cache fields: `cache_creation_input_tokens`,
  `cache_read_input_tokens`, `fresh_input_tokens` (map equivalents
  per provider).
- Guardrail decisions (slot 8 outputs) and any blocked tool calls.
- Replay: production envelopes are reproducible in staging via
  `envelope_version` + `docs_index_build_id` + the hashed input
  seed; see mod-111 trace-shape work.

## 9. Change plan and rollback
- Shadow for 3 days (traffic mirrored to the new envelope, no
  user-visible changes); evals re-run nightly.
- Canary 5% for 2 days; monitor eval metrics and edit-distance
  drift.
- Ramp 25%, 50%, 100% over 3 days.
- Rollback: `envelope_version` is feature-flagged; revert is one
  flag flip, < 2 minutes.
- Paging: context-eng on-call for eval regressions; inference
  on-call for cache hit-rate drops; security on-call for guardrail
  escalations.

## 10. Open questions and risks
- OQ1 (owner: Retrieval/Data, due 2026-12-15): confirm docs-v4
  nightly re-index cadence is sufficient during doc-storm releases.
- OQ2 (owner: Security, due 2026-12-20): is slot 3 (style_examples)
  reviewable by the privacy office before each content refresh? If
  not, downgrade to "pinned per quarter" to amortise review.
- Risk: customer messages sometimes contain malicious markdown. The
  assembler strips HTML; residual markdown risk documented in the
  injection-corpus walk.

## 11. Sign-offs
- CE (Pat Rivera) — 2026-12-10 — Draft owner.
- Prompt (J. Okoye) —
- AppAI (M. Larsen) —
- ML/Eval (D. Shah) —
- Retrieval/Data (S. Kim) —
- Security/Governance (R. Delgado) —
- Inference (Sam Chen) —
- Product (A. Nakashima) —
```

### 2.3 Panel sign-off protocol

The CDD is reviewed by a cross-functional panel. The point of a panel
(instead of a one-reviewer approval) is that each role is responsible
for the slice they can see:

| Role                     | What they must sign off on                                                                                | Can block the merge?                               |
|--------------------------|-----------------------------------------------------------------------------------------------------------|----------------------------------------------------|
| Context engineer (owner) | The doc itself; slot inventory completeness; assembly; eval plan.                                         | Yes (as owner).                                    |
| Prompt engineer          | System prompt text, tone, few-shot examples; stylistic coherence with other features.                    | Yes on slots 1, 3.                                 |
| Applied AI / AI eng      | Integration into orchestrator; session state wiring; tool-call behaviour.                                | Yes on slots 4, 6, 7.                              |
| ML / eval                | Eval set adequacy; thresholds; statistical power; judge pinning.                                         | Yes on §7.                                         |
| Retrieval / data         | Retrieval contract adherence; index freshness; chunking.                                                 | Yes on §4 and slot 5.                              |
| Security / governance    | Injection surface; PII flow; logging redaction; consent; regulatory posture.                            | Yes on §6 and all PII/trust-tagged rows.           |
| Inference engineering    | Cache boundary feasibility; telemetry fields; SDK adapter work.                                          | Yes on §3 cache layout and §8 fields.              |
| Product                  | Problem framing, non-goals, rollout plan match product expectations.                                     | Yes on §1 and §9.                                  |

**Decision states:**

- *Approved.* No open questions remain and the doc has ≥ 1 sign-off
  per role.
- *Approved with conditions.* ≥ 1 open question has a named owner and
  a target date ≤ 2 weeks out; the feature can enter shadow/canary
  but not full rollout until the question closes.
- *Rejected.* A block is recorded with a named reviewer and a reason.
  The doc returns to draft.

**Review cadence:**

- Initial review: 48 hours after the CDD is marked "In review."
- Revision cycles: ≤ 72 hours per round. If the doc enters its 4th
  revision, the owner schedules a synchronous review.
- Re-verification: every 90 days OR when any of §2–§8 materially
  changes. A stale CDD (older than 90 days) is treated as absent for
  audit purposes.

The protocol is small on purpose. Larger protocols are ignored; this
one has three states and one cadence.

## 3. Validation steps

A CDD is "done" when all of these hold:

1. **All sections present.** Reviewers can grep for `## 1.` through
   `## 11.` and find a non-empty body in each. Empty sections mean
   the author has not yet thought about that slice.
2. **Slot inventory is total.** Every byte the model sees at inference
   time is in a row in §2. If a reviewer can name a slot the doc
   does not, the inventory is incomplete.
3. **Sign-off panel is complete.** All eight sign-off lines are
   present (even if some are still pending). A missing role is a
   missing accountability.
4. **Eval plan is pre-registered.** §7 names the set, the threshold,
   and the gate. "We'll decide after we see numbers" is not an eval
   plan.
5. **Security section cites threat frames.** §6 names at least one
   relevant OWASP ML Top 10 entry and one MITRE ATLAS technique
   family that the design mitigates.
6. **Change plan has a rollback.** §9 names the rollback mechanism
   and its SLA. "We'll deploy and watch" is not a change plan.
7. **Related docs are linked.** Prior CDDs that this supersedes are
   linked; dependent contracts (retrieval, inference, retention) are
   linked, not restated.
8. **Doc is dated and versioned.** A CDD without a date is operationally
   dead; a CDD without a monotonic version cannot be cited unambiguously
   in an incident.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 16/20.

| Dimension                                       | 0                                       | 1                                      | 2                                                                     |
|-------------------------------------------------|-----------------------------------------|----------------------------------------|-----------------------------------------------------------------------|
| Slot inventory completeness                     | Prose only                              | Table but missing columns              | Table with source / owner / trust / stability / budget / PII per slot |
| Trust / PII labels defensible                   | Missing or hand-wave                    | Partial                                | Every slot has a defended trust and PII class                         |
| Cache and stability layout                      | Not addressed                           | Mentioned                              | Breakpoints explicit, stability classes line up                       |
| Retrieval contract linkage                      | Inlined / restated                      | Linked but unclear owner               | Linked to a signed contract with named owner                          |
| Security section grounded in frames             | No frames cited                         | One frame cited                        | ≥ 1 OWASP ML + ≥ 1 ATLAS technique family mapped to a control         |
| Eval pre-registration                           | Post-hoc                                | Set named, threshold missing           | Set + threshold + gate pre-merge                                      |
| Observability field list                        | Missing                                 | Partial                                | All required trace fields enumerated                                  |
| Rollback plan                                   | None                                    | Mentioned                              | Mechanism + SLA + who can flip without further review                 |
| Open questions with owners and dates            | None or anonymous                       | Owners only                            | Owner + date + scope                                                  |
| Panel sign-off complete                         | < 6 roles                               | 6–7 roles                              | 8 roles with scoped decisions                                         |

The rubric is applied **per CDD**, not per team. A team that cannot
hit 16/20 on its first CDD should expect to iterate twice before merge.

## 5. Common mistakes

- **Treating the CDD as a prompt diff review.** The slot inventory
  is the point. A CDD that spends three pages on the system prompt
  wording and ignores retrieval, memory, cache, or trust is not a
  CDD — it is a prompt review with extra steps.
- **Leaving trust and PII columns blank.** Reviewers cannot approve
  §6 without them. Blank trust columns default the feature to
  "trusted everywhere," which is almost never what the author means.
- **"Security will review it later."** Routing the CDD to security
  after the first merge is the single most common way context
  features ship with injection surface. Security is on the panel.
- **Inventing eval thresholds post-hoc.** "We hit 0.74 so that's our
  threshold" is not an eval; it's a measurement. Thresholds must be
  set from prior art or from a pre-registered baseline.
- **Restating retrieval or retention in the CDD.** That duplicates
  the contract and causes drift. Link; do not inline.
- **A CDD per prompt change.** The envelope changes; prompt wording
  within an existing slot does not require a new CDD, only a diff
  with the eval re-run. Reserve CDDs for structural changes
  (new slot, new trust level, new cache boundary, new retrieval
  source).
- **Approving with zero open questions on a complex feature.** A
  genuinely novel CDD almost always has ≥ 1 open question at first
  review. "No open questions" + first review usually means the
  owner has not surfaced the real risks yet.
- **Panel members rubber-stamping outside their slice.** Security
  signing off on §7 evals is not a signal; security signing off on
  §6 is. Keep the "what they sign off on" column narrow.
- **No versioning.** A CDD referenced in an incident must be
  reproducible as it was at the time. Monotonic versions make this
  trivial; `latest` makes it impossible.

## 6. References

- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The
  **Govern** function requires documented decision-making and
  named owners; the CDD is the implementation of that for
  context-level decisions. The **Map** function requires that a
  system's context of use and risks be explicit; §1, §6, §10 are
  those bullets.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  §6 of the template requires at least one OWASP ML entry; input
  manipulation and output integrity are the categories most
  relevant to envelope design.
- MITRE ATLAS — `https://atlas.mitre.org/`. §6 of the template
  requires at least one ATLAS technique-family mapping; prompt
  injection and ML-supply-chain data poisoning are the usual
  entries for retrieval-augmented features.

Companion exercises:

- [[code-review-policy-for-context-changes]] (mod-112/exercise-02)
  is the day-to-day review policy that complements the CDD's
  up-front panel review.
- [[retrieval-to-context-contract-with-rag-engineer]] (mod-103) is
  the §4 contract linked from CDD.
- [[retention-and-forget-policy-write-up]] (mod-104) is the §5
  policy linked from CDD.
- [[cooperation-contract-with-inference-engineer]] (mod-106) is
  the §3/§8 contract that constrains cache layout and telemetry
  fields.
- [[rmf-euaiact-crosswalk-for-context-controls]] (mod-112/exercise-05)
  maps the CDD's §6 and §7 content to regulatory controls.
