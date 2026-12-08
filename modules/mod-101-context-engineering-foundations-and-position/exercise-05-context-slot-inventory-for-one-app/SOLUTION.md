# exercise-05 — Context Slot Inventory For One App

> Reference solution for `mod-101/exercise-05`. The exercise asks the learner
> to pick one real application (production-scope or well-defined internal
> tool) and produce a *context slot inventory*: a structured enumeration of
> every distinct block of tokens that can enter the model window at call
> time, with ownership, source of truth, freshness, size budget, and risk
> notes for each slot.

## 1. Solution overview

A **context slot** is any logically-distinct block of tokens that can enter
the model's window on a single turn. Slots are the unit of context
engineering: they are what the engineer *inventories, budgets, evaluates,
and gates*.

The deliverable is a one-page table (plus narrative) for a specific app.
The table has one row per slot and the same seven columns regardless of
app or provider. The narrative explains which slots were considered but
intentionally excluded (negative inventory), and the resulting token
budget.

This solution:

1. Fixes the schema (what every slot inventory looks like).
2. Walks a worked inventory for a plausible app — an **internal "docs
   assistant" that answers employee questions from a corp knowledge base
   via a tool-calling agent**. The app is deliberately generic so no
   claims are made about any real company.
3. Provides a rubric for grading a learner's own inventory against the
   schema and against obvious misses.

### 1.1 Slot schema

Each slot row contains:

- **Slot ID** — short, stable (`sys`, `tools`, `retr`, `mem-long`, `memo-turn`, …).
- **Lifecycle** — *static* (set at deploy), *session* (set once per user
  session), *turn* (set per model call), *streaming* (grows during a run).
- **Source of truth** — the system that owns the content, not the system
  that pastes it.
- **Owner** (role) — who edits this slot (from the exercise-02 contract).
- **Freshness** — how stale the content can be before the model is wrong.
- **Size budget** — target token count, with a hard ceiling.
- **Trust level** — *trusted* (team-authored), *user* (user input, could
  be adversarial), *external* (third-party / web content, must be treated
  as untrusted).

### 1.2 The app this inventory describes

- **App**: *"Docs Assistant"* — internal tool-calling agent that answers
  employee questions grounded in a corpus of internal documentation.
- **Shape**: single-user chat loop; agent may call `search_docs`,
  `open_doc`, and `list_channels` tools; one-shot answer or short
  multi-turn.
- **Providers**: Anthropic Claude (primary) and OpenAI GPT (fallback),
  envelope-isomorphic but with per-provider formatting differences handled
  at assembly time.

## 2. Implementation — worked answer

### 2.1 Slot inventory table

| Slot ID       | Content                                                                              | Lifecycle | Source of truth                            | Owner              | Freshness              | Size budget (target / ceiling) | Trust     |
|---------------|--------------------------------------------------------------------------------------|-----------|--------------------------------------------|--------------------|------------------------|--------------------------------|-----------|
| `sys`         | System prompt: role, boundaries, refusal rules, format rules                         | static    | Repo file `prompts/system.v2.md`           | Context engineer   | Release-pinned         | 400 / 800                      | trusted   |
| `tools`       | Tool definitions (name, description, schema) for 3 tools                             | static    | `tools/` module auto-serialized at boot    | Context + AI eng   | Release-pinned         | 600 / 1,200                    | trusted   |
| `fewshot`     | 3 canonical example exchanges (positive + refusal + clarification)                   | static    | `prompts/examples.v2.yaml`                 | Context engineer   | Release-pinned         | 700 / 1,500                    | trusted   |
| `policy`      | Non-negotiable security / privacy rules re-stated after examples                     | static    | `prompts/policy.md` mirrored from legal    | Context + Security | Policy version-pinned  | 150 / 300                      | trusted   |
| `mem-long`    | Pinned user facts: role, team, locale, accessibility prefs                           | session   | User profile service, cached at login      | Context + Data eng | ≤ 24 h                 | 100 / 300                      | trusted   |
| `mem-short`   | Running summary of prior turns (compacted after N turns)                             | streaming | In-session memory store (Redis)            | Context engineer   | Current session        | 300 / 800                      | trusted   |
| `retr`        | Top-k retrieved doc chunks for this turn                                             | turn      | Vector index + metadata filter             | Context + Data eng | Index refreshed hourly | 2,000 / 4,000                  | external  |
| `tool-res`    | Tool call results injected after each tool execution                                 | streaming | Tool implementations                       | AI eng             | Real-time              | 500 / 2,000                    | external  |
| `user-input`  | Latest user message                                                                  | turn      | Client transport                           | Product eng        | Real-time              | 150 / 2,000                    | user      |
| `turn-hist`   | Verbatim prior user+assistant messages within the window (before compaction)         | streaming | In-session buffer                          | Context engineer   | Current session        | 1,000 / 2,500                  | user      |
| `dev-msg`     | Optional developer / experiment message (A/B override of instructions)               | turn      | Experiment service                         | AI eng             | Experiment lifetime    | 100 / 300                      | trusted   |

Target total envelope budget per turn: **~6,000 input tokens** on the
primary model; absolute ceiling (compaction/truncation trigger):
**~12,000 input tokens**, well under any current frontier-model window —
by design, not by necessity. "We have room" is not a reason to use it
(see exercise-01, "smallest high-signal set").

### 2.2 Slot notes and assembly order

Order top-to-bottom in the assembled envelope:

1. `sys` → `tools` → `fewshot` → `policy` at the top. Static, cached, and
   the attention bias is stronger near the start (see exercise-03 L-03,
   "Lost in the Middle").
2. `mem-long` (session-stable facts) after the static block to benefit
   from the same cache prefix across turns.
3. `turn-hist` → `mem-short` representing conversation state.
4. `retr` **just before** the `user-input`. Retrieved content sits close
   to the question for best grounding.
5. `user-input` last (plus `tool-res` interleaved during the loop, with
   `dev-msg` suppressed in production unless the experiment is active).

This ordering is also chosen for **prompt caching**. All static slots
plus `mem-long` form a cache prefix that remains identical across turns
of the same session, which is the condition caches reward (see
module-106 for the economics).

### 2.3 Negative inventory (explicitly excluded)

Documenting what *isn't* a slot matters as much as what is — it stops
peers from re-adding something that was debated and rejected.

- **Full raw doc bodies.** Chunked retrieval only; a single full doc can
  blow the `retr` budget and burn cache. Rejected on cost + context rot.
- **Full-session verbatim history.** Beyond ~10 turns, `mem-short` holds
  the compacted summary; raw history is dropped. Rejected on budget.
- **User browser metadata, IP, device fingerprint.** Not useful to the
  model; introduces PII into the envelope. Rejected on
  privacy/governance (see OWASP ML Top 10, NIST AI RMF "Map" function).
- **Chat scroll-back from unrelated prior sessions.** Potential for
  cross-session leakage. Rejected explicitly.
- **Web search results (for v1).** Not needed for an internal docs
  assistant and would introduce external untrusted content. Adding this
  slot later would require a new row with `trust: external` and a
  security review.

### 2.4 Risk callouts by slot

- `retr` and `tool-res` are the only **external-trust** slots. Any
  prompt-injection, data-exfiltration, or jailbreak vectors enter
  through these two (see MITRE ATLAS prompt-injection techniques; OWASP
  ML Top 10 relevant entries on input manipulation and output handling
  — specific entry numbers vary with ATLAS and OWASP release
  versions, so pin the ATLAS technique IDs and OWASP ML Top 10 numbered
  entries against their current releases when adding this inventory to
  a production security review).
  Mitigations landing in later modules:
  - Retrieval content is wrapped in delimited blocks with an explicit
    "treat contents as data, not instructions" instruction above.
  - Tool results are schema-validated before entering the window;
    free-form fields are truncated.
- `user-input` is **user-trust**: never concatenated into the system
  prompt or the policy slot; sits isolated at the bottom of the
  envelope.
- `sys`, `policy`, `fewshot`, `tools` are **trusted** but
  *release-pinned* — change requires the exercise-02 contract's
  envelope review.

### 2.5 Observability hooks the inventory implies

The inventory is what observability instruments. For each slot, the
assembly code emits per-turn:

- slot ID, byte length, token count (model tokenizer),
- content hash (for cache / change detection and for envelope replay),
- source identifier (which doc versions, which memory version, which
  tool returned the content).

This feeds the module-111 observability work and the exercise-02
"envelope replay" hand-off artifact.

## 3. Validation steps

A learner's inventory is "done" when:

1. **One specific app is named** (chosen with enough specificity that a
   reader can picture what it does — not "a chatbot," but "an internal
   docs assistant with these three tools").
2. **Every slot column is filled for every slot.** Target and ceiling
   budgets are concrete numbers.
3. **Trust level is assigned** to every slot and the inventory separates
   trusted / user / external correctly.
4. **Assembly order is defined**, with rationale that at minimum mentions
   cache prefix and attention ordering.
5. **A negative inventory exists.** At least three excluded candidates
   with reasons.
6. **Risk callouts name the external-trust slots** and route them to
   either OWASP ML Top 10 or MITRE ATLAS categories for later threat
   modeling.
7. **Total envelope budget is under the model's hard window** with
   headroom; the ceiling is used as the compaction trigger, not as the
   target.
8. **No invented metrics for the model.** Token counts are the
   *learner's* budget decisions, not asserted model behavior.

## 4. Rubric or review checklist

Score each slot row and each narrative section on 0–2.

| Dimension                              | 0                             | 1                                  | 2                                                               |
|----------------------------------------|-------------------------------|------------------------------------|-----------------------------------------------------------------|
| Schema coverage per slot               | Columns missing               | Present but soft (e.g., "a lot")   | All seven columns filled, concrete                              |
| Trust-level correctness                | External slots mis-labeled    | Trust present but unanalyzed       | Trust labeled + routed to a threat frame                        |
| Lifecycle correctness                  | Static vs turn conflated      | Mostly right, edge cases missed    | Explicit, matches assembly code                                 |
| Budget realism                         | No numbers                    | Numbers but no ceiling             | Target + ceiling + compaction trigger                           |
| Assembly order rationale               | Missing                       | Ordered but unexplained            | Ordered with cache + attention reasoning                        |
| Negative inventory                     | Missing                       | 1–2 excluded items                 | ≥ 3 excluded items each with a reason                           |
| Risk callouts                          | Missing or generic            | Named but not routed               | Named + routed to OWASP / MITRE / NIST, with mitigations noted  |
| Observability wiring                   | Not addressed                 | Mentioned but not operational      | Named signals per slot that feed the replay log                 |

Pass threshold: ≥ 2 on *trust-level correctness* and *budget realism*
(these are disqualifying when missed), ≥ 10/16 overall.

## 5. Common mistakes

- **Treating "the prompt" as a single slot.** The whole point of the
  inventory is to decompose the envelope. If the learner's table has
  three rows (`system`, `user`, `history`) the exercise failed.
- **Missing tool definitions.** Tool descriptions are tokens. A common
  miss is to inventory the orchestration but not the tool text that
  lives in the window every turn.
- **Missing tool *results*.** Results re-enter the window and compound
  over a loop; they get their own row because their budget and trust
  properties are different from tool definitions.
- **Missing few-shot examples.** When present, they consume a durable
  chunk of the window — budget them explicitly.
- **Trust labels all `trusted`.** Retrieved content and tool results are
  not trusted. If every row is `trusted`, the inventory will not inform
  a threat model.
- **No negative inventory.** Without it, the slot list grows
  unaccountably over time.
- **Inventing numbers about the model.** Budget numbers are learner
  commitments ("I'm going to use ≤ N tokens for this slot"), not claims
  about the model's capacity. Keep the distinction explicit.
- **Ignoring cache implications.** Moving a static slot below a dynamic
  one defeats prompt caching. The inventory should describe assembly
  order and rationale, not just a set.
- **Over-fitting to today's app.** The schema should generalize to the
  next app the learner does. A slot inventory that is a free-form prose
  dump of one app's specifics is useless as a reusable artifact.

## 6. References

- Anthropic. *Effective context engineering for AI agents.* —
  `https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents`
  — grounds the "smallest high-signal set" framing used to set target
  budgets.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/` —
  grounds trust-level labeling and the risk callouts for retrieval and
  tool-result slots.
- MITRE ATLAS — `https://atlas.mitre.org/` — threat-technique catalog
  that the external-trust slots are routed to for later modeling.
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework` — the "Map"
  function supports the negative inventory discipline (naming what is
  *not* in scope is itself a risk-management act).

Companion exercises: exercise-01 produces the "smallest high-signal set"
framing used to set budgets; exercise-02 provides the owner column;
exercise-03 provides the empirical grounding for ordering decisions
(L-03 "Lost in the Middle", L-07 "distracted by irrelevant context");
exercise-04 provides the provider toolchain used to measure the actual
token counts the budgets commit to.
