# exercise-02 — Role Scope And Deferral Contract Vs Peers

> Reference solution for `mod-101/exercise-02`. The exercise asks the learner
> to position the **context engineer** role against adjacent roles (prompt
> engineer, applied AI / AI engineer, ML engineer, product engineer, data
> engineer, security/governance) and to produce a written *deferral contract*
> — a short agreement that names, for each adjacent role, what the context
> engineer owns, what they share, and what they explicitly defer.

## 1. Solution overview

Role boundaries fail quietly. When nobody writes them down, the context
engineer ends up either (a) silently owning everything token-shaped, or
(b) being routed around because peers assume they handle "just the system
prompt." Both failure modes burn weeks.

A deferral contract fixes this by producing two artifacts:

1. A **scope map** — a one-page table listing the context-engineer role's
   mandate across the agent lifecycle (design, build, run, change).
2. A **deferral contract** — one short block per adjacent role, written in
   the first person ("I will…", "I will not…", "I will route to…"), signed
   off by the adjacent role's lead.

The point of the contract is not legalism; it's that both sides can later
point to it when something falls through the cracks.

Scope for this module: the *context engineer* role described in the paired
learning track. No claims here extend to a specific company's titles.

## 2. Implementation — worked answer

### 2.1 Scope map

Columns: **Lifecycle phase** × **What the context engineer owns / shares /
defers**.

| Phase    | Owns (decision rights sit here)                                                                                                        | Shares (co-authored, context engineer on review)                                                                 | Defers (another role decides; context engineer consulted)                                                                   |
|----------|----------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| Design   | Context envelope shape, slot inventory, token/altitude budgets, retrieval contract, memory policy                                      | Agent control flow, tool catalog, evaluation plan, latency/cost targets                                         | Model choice, product requirements, legal/compliance constraints                                                             |
| Build    | Context assembly code, templates, few-shot curation, tool description text, retrieval query construction, compaction/summarization code | Tool implementations, memory store schema, structured output schemas, prompt caching strategy                   | Base model deployment, inference infra, data lake schemas, authentication/authorization                                      |
| Run      | Context observability: slot-level logging, envelope replay artifacts, token accounting                                                 | Production evals, drift detection, cost dashboards                                                              | SLO/SLI definitions, on-call rotation, incident command                                                                     |
| Change   | Envelope diffs, context-level rollback plan, context eval regression gates                                                            | Model upgrades (impact on prompt caching, behavior changes), safety evals                                       | Pricing/packaging, roadmap prioritization, external communication                                                            |

The *Owns* column is the shortest answer to "what am I hired to do?"
Everything in *Defers* is where the deferral contract matters most.

### 2.2 Deferral contracts (worked examples)

Each block follows the same template so peers can review in parallel.

---

**↔ Prompt engineer / "prompt owner" (if the role exists on the team)**

- I own the **envelope** (system prompt, tool descriptions, retrieved
  content, memory, examples, developer messages) as a composed artifact.
- I share **system-prompt authoring** with the prompt owner. They are the
  domain voice; I enforce altitude, token budget, and eval coverage.
- I defer **copywriting tone and brand voice** to the prompt owner.
- I will **not** change a system prompt in production without the prompt
  owner's review.
- They will **not** add examples or tool text without routing through the
  envelope's assembly pipeline.

---

**↔ Applied AI engineer / AI engineer (app side)**

- I own the **context pipeline** (assembly, retrieval query, memory reads,
  compaction).
- I share **agent control flow** (plan/act loops, tool choice). They write
  the orchestrator; I write the per-call context.
- I defer **model selection and provider SDK choice** to them.
- They will route to me **before** changing retrieval, memory, or system
  prompt code paths.
- I will route to them **before** changing tool-choice behavior or
  orchestration loops.

---

**↔ ML engineer / model/eval engineer**

- I own **context evals** (slot ablations, retrieval precision / grounding,
  envelope regression gates).
- I share **end-to-end task evals** (where the signal fuses model and
  context quality).
- I defer **fine-tuning, RLHF, and model training** entirely.
- They will send me **envelope artifacts** from any failing eval so I can
  bisect to a slot.
- I will **not** attribute a regression to "the model" without running an
  envelope replay first.

---

**↔ Product engineer / application developer**

- I own the **shape of the context the product passes to the model**
  (schemas, required fields, invariants).
- I share **feature scoping** where the feature depends on model behavior
  (e.g., "summarize this ticket" — I define the envelope, they define the
  UI).
- I defer **UX, client-side state, and non-model features** to them.
- They will route to me **before** piping new user-visible fields into the
  model.
- I will **not** change what the product is expected to pass without a
  migration window.

---

**↔ Data engineer**

- I own **last-mile data shaping** into the envelope (chunking, truncation,
  field selection, PII redaction at the context layer).
- I share **retrieval index design** (embedding model choice, chunk size,
  metadata).
- I defer **upstream ETL, data warehouse schemas, data quality SLAs** to
  them.
- They will inform me when **source schemas change** at least one release
  before the change ships.
- I will **not** read raw tables; I consume the data engineer's contract.

---

**↔ Security / governance / privacy**

- I own **context-level safety controls**: what the model is *allowed to
  see*, what gets redacted, what gets logged in envelope replay.
- I share **threat modeling** for prompt injection, data exfiltration
  through tools, and untrusted retrieval content (relevant frames: OWASP ML
  Top 10, MITRE ATLAS, NIST AI RMF).
- I defer **policy definition, auditing, DPIA, external compliance** to
  them.
- They will route to me **before** issuing a policy that constrains what
  can enter the envelope, so I can write the enforcement into assembly.
- I will **not** ship a new retrieval source without a security review of
  what can land in the window.

---

**↔ SRE / platform / inference infra**

- I own **context-side instrumentation** (per-slot token counts, cache hit
  rate, envelope ID in traces).
- I share **cost and latency SLOs** that are attributable to context size
  and cache strategy.
- I defer **capacity planning, failover, provider routing** to them.
- They will expose **provider-side usage and cache metrics** to me per
  request.
- I will **not** change prompt-caching boundaries without their review
  (cache boundary changes affect their cost model).

---

### 2.3 Escalation rules (apply to any contract above)

- If two owners disagree about which contract covers a change, it defaults
  to **blocked** until a joint decision is recorded, with a written tie
  breaker (usually the role listed in *Owns*).
- Any change to the envelope assembly pipeline requires a one-line note in
  the envelope replay log; the context engineer owns that log.
- Contracts are reviewed quarterly or whenever the agent's architecture
  changes (new tool class, new memory store, new retrieval source).

## 3. Validation steps

A learner's submission is "done" when:

1. **Scope map is filled for all four lifecycle phases.** Owns / Shares /
   Defers columns are all populated; no "TBD."
2. **At least five adjacent roles are covered** by individual deferral
   contracts. Prompt / AI eng / ML eng / product / data is the minimum;
   security and SRE are strongly recommended.
3. **Each contract is written in first person** and uses the
   "will / will not / will route to" structure.
4. **Each contract names a specific hand-off artifact** (envelope replay
   log, retrieval contract, schema contract) — not just "we'll talk."
5. **Escalation rules are explicit** and name what "blocked" means.

A reviewer should be able to pick any realistic change ("we want to add a
new retrieval source") and read a single contract to know who leads and
who signs off.

## 4. Rubric or review checklist

Score each contract on a 0–2 scale on each dimension.

| Dimension                       | 0                                                    | 1                                                   | 2                                                                     |
|---------------------------------|------------------------------------------------------|-----------------------------------------------------|-----------------------------------------------------------------------|
| Owns / shares / defers coverage | Missing a column                                     | All three present, boundaries soft                  | All three present, boundaries actionable                              |
| First-person "will / will not"  | Written in the abstract                              | Partial                                             | Both sides written in the first person                                |
| Named hand-off artifact         | No artifact                                          | Artifact named but not scoped                       | Artifact + when it's used + where it lives                            |
| Escalation                      | None                                                 | "Escalate to lead"                                  | Named tie-breaker role + default-blocked rule                         |
| Realism                         | Contradicts how real teams work                      | Plausible but team-size-dependent                   | Works at 3 engineers and at 30                                        |

Pass threshold: ≥7/10 per contract; all five minimum contracts pass.

## 5. Common mistakes

- **Owning everything.** The learner writes "context engineer decides the
  envelope, the model, the orchestrator, the tools, the evals." This is
  the role eating its peers. Call out explicitly what's deferred.
- **Deferring too much.** The opposite failure: the context engineer ends
  up owning nothing hard, just reviewing prompts. If "Owns" is empty, the
  role isn't a role.
- **Soft boundaries.** "We'll collaborate closely on prompts." Not a
  contract. Collaboration without a decision rule is the absence of a
  contract.
- **No artifact.** Contracts that don't reference an envelope replay log,
  a retrieval contract, or a schema contract rot quickly — there's nothing
  to point to when the hand-off goes wrong.
- **Treating prompt engineer and context engineer as synonyms.** The
  essay in exercise-01 argues against this. Mark it as a `partial`
  overlap, not a merge.
- **Ignoring security/governance until an incident.** OWASP ML Top 10 and
  MITRE ATLAS both call out prompt injection and data-boundary classes
  that specifically touch the envelope. Deferring the policy decision is
  correct; deferring the *enforcement* into assembly is not.

## 6. References

- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/` —
  grounding for the security contract (untrusted content entering the
  envelope, tool exposure, model output validation).
- MITRE ATLAS — `https://atlas.mitre.org/` — adversary technique catalog
  that cuts across the security contract (prompt injection, data
  exfiltration via tools).
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework` — used to align
  governance language in the security/governance contract; the "Govern"
  and "Manage" functions map cleanly onto the deferral to policy owners.
- Anthropic. *Effective context engineering for AI agents.* —
  `https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents`
  — supports the framing of the context engineer's mandate as broader
  than prompt authorship.

Companion exercises: exercise-01 (annotation) produces the thesis that
justifies the role's existence; exercise-05 (slot inventory) is the
operational artifact the context engineer uses to execute the *Owns*
column.
