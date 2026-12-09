# exercise-05 — Retention and Forget Policy Write-up — Solution

> Reference solution for `mod-104/exercise-05`. The learner writes the
> retention-and-forget policy for an agent that keeps long-term memory.
> The output is a policy document other teams can implement against, not
> a philosophical essay.

## 1. Solution overview

A memory system without a retention-and-forget policy is a one-way
pipeline: everything the agent sees eventually becomes something it says.
That is a functional problem (stale facts, drift) and a governance
problem (data-subject rights, incident response, breach scope).

A good policy answers five questions precisely:

1. **What** is kept, by category and tier (ties to exercise-02 taxonomy).
2. **How long** each category is kept, with the clock that starts it.
3. **Who** can trigger a forget, through which surface (user, admin,
   automated policy).
4. **How** forgetting is implemented end-to-end, not just "delete the
   row."
5. **How we know it worked** — the audit, the test, and the escalation.

The deliverable in §2 is a worked policy for a representative agent (an
EU-facing coding assistant), followed by the rubric reviewers use.

## 2. Worked answer / implementation — a retention and forget policy

### 2.1 In-scope data and tiers

Ties to the exercise-02 taxonomy:

| Tier         | What it holds                                    | Default retention clock                           |
|--------------|--------------------------------------------------|---------------------------------------------------|
| Working      | Derived from other tiers at each turn            | n/a (does not persist)                            |
| Episodic     | Full turn-level log (user + agent + tool calls)  | From turn timestamp                               |
| Semantic     | Extracted facts, documents, embeddings           | From `last_confirmed`                             |
| Profile      | Identity-grade facts, consents, compliance flags | From account-close or subject-request event        |

The policy applies to *all three persistent tiers* and to any **derived
artifact** (summary from exercise-03, vector index entries, retrieval
caches, analytics logs). If a byte of user content exists outside the
originating tier, the policy covers it.

### 2.2 Retention schedule (worked defaults)

These are **defaults a specific application should override** based on
its legal basis and product need. The numbers below are illustrative
choices; the required artifact is that *every category has a defended
number*, not that your app uses these specific values.

| Category                         | Example payload                           | Retention | Trigger to start clock | Justification class        |
|----------------------------------|-------------------------------------------|-----------|-----------------------|----------------------------|
| Transient logs (per-turn debug)  | token counts, latencies                   | 7 days    | log emission         | Operational                |
| Episodic turn log                | user message, agent reply, tool outputs   | 30 days   | turn timestamp       | Service quality / debugging|
| Tool-output cache                | cached web results, retrieved chunks      | 24 hours  | cache insert         | Freshness                  |
| Semantic facts                   | user preferences, extracted claims        | 365 days from last_confirmed, bounded by account lifetime | last_confirmed | Personalisation            |
| Profile                          | consents, preferred name                  | Account lifetime                   | account create       | Service continuity         |
| Compliance artifacts             | consent receipts, forget-request records  | Longer of law + audit cycle        | event timestamp      | Legal / audit              |

**Rules that apply across all categories:**

- **No silent extension.** Any retrieval that updates `last_confirmed`
  must be a logged, auditable event. A model "re-reading" a fact into
  context does not extend its clock.
- **Shortest wins.** If two categories cover the same datum (e.g., a
  fact mentioned in the turn log that was also extracted into semantic),
  the shorter retention applies to the longer-lived copy at or before the
  shorter deadline.
- **Legal holds override deletions.** If a legal hold exists on a
  subject, retention becomes "until hold is released," even if that is
  longer than the default. Legal holds are themselves auditable records.
- **PII classification drives encryption at rest.** Fields tagged
  `pii` or `sensitive_pii` are encrypted at rest with a key scoped to
  the subject where feasible, enabling crypto-shredding as a fast forget
  path.

### 2.3 Who can trigger a forget, through which surface

| Trigger                                        | Who                | Surface                                  | SLA for completion |
|------------------------------------------------|--------------------|------------------------------------------|--------------------|
| Scheduled retention sweep                      | System             | Background job (daily)                   | Within 24h of eligibility |
| User "forget what I just said"                 | End user           | Chat command → tool call → write path    | Within 1 turn (immediate from user perspective) |
| User data-subject request (e.g., GDPR erasure) | End user / agent   | Account UI → policy admin                | Within statutory period |
| Admin bulk deletion (account close)            | Admin              | Admin console / script                   | Within 24h |
| Incident / breach response                     | Security on-call   | Runbook                                  | Within 1h for blast radius, within 24h for full purge |
| Model refuses to forget                        | Reviewer           | Any model-mediated path with human gate  | Not applicable — model must not be the sole gate |

**Important constraint:** the model is **never** the last mile of a
forget. The agent may *trigger* a forget path by calling a tool, but the
tool must enforce the deletion at the data layer. "The agent promised to
forget it" is not forgetting.

### 2.4 How forgetting is implemented

A forget of subject `S` for category `C` must:

1. **Resolve scope.** Enumerate every storage system that holds `S`-scoped
   `C` data: primary DB, vector index, cache, backup, derived summaries,
   metrics logs.
2. **Delete authoritative records.** Hard-delete rows in the primary DB
   (not a soft-delete flag — that leaves recoverable content on disk and
   in backups).
3. **Purge derived artifacts.**
   - **Vector index.** Delete embeddings; re-index if the vector store
     doesn't support row deletion.
   - **Summaries.** Mark the containing conversation summary stale; the
     next turn triggers re-summarisation from remaining data. If the
     summary cannot be regenerated without the deleted data, the summary
     itself is deleted.
   - **Caches.** Invalidate by key; bulk-purge if keying isn't known.
4. **Backups.**
   - Mark `S` for exclusion on next backup.
   - For existing backups, record a *forget-pending* marker; on restore
     the deletion is replayed before the restored data is reachable.
   - Crypto-shred where available: destroy the subject-scoped key so
     ciphertext in older backups is unrecoverable.
5. **Audit.** Emit a signed record: `subject`, `category`, `surfaces`,
   `operator`, `timestamp`, `request_id`. Retain audit records per
   §2.2 "Compliance artifacts."
6. **Propagate to the model's tool loop.** On the subject's next session,
   the assembler must *not* retrieve anything deleted. The agent's own
   "I remember X about you" is a bug if X was just forgotten.

**Soft delete is not forget.** A tombstone row is useful for staged
rollouts and reversibility windows, but the policy must specify a
hard-delete deadline (e.g., 7 days) after which the tombstone is purged.
If the tombstone deadline is "never," you have not implemented erasure.

### 2.5 How we know it worked

Three mechanisms, all required:

- **Query-after-delete test.** For every surface in §2.4, a deterministic
  query by subject id returns zero rows. In the vector index, the
  smallest reconstructable fragment (e.g., the user's name) retrieves no
  hits under the subject's scope.
- **Agent-recall test.** Spin up a fresh agent for the subject and pose
  each probe used in exercise-04. No probe recovers deleted content. If
  it does, the deletion was incomplete (likely a cache or summary).
- **Audit-trail test.** Every forget emits a record; auditors can
  reconstruct who deleted what and when. Missing audit entries are
  incidents.

### 2.6 Edge cases the policy must address explicitly

- **Shared facts across users.** "Alice told me Bob's phone number."
  Deleting Bob's data must not require Alice's consent, but the policy
  needs to say where the fact lives (Alice's turn log vs. Bob's profile)
  and which subject's scope governs its retention.
- **Incidents leaking memory.** When a prompt injection poisons semantic
  memory, the fix is a forget scoped to the injected items (ideally by
  provenance/trace-id, not by subject). This is why every non-working
  item requires provenance (exercise-02 §2.2).
- **Minors / sensitive categories.** If the agent ingests data about
  minors, special-category personal data, or regulated content, the
  policy applies tighter retention and may forbid semantic promotion
  entirely.
- **Requests the agent receives but cannot honor.** "Forget my data
  everywhere" must route to admin; the agent should not invent a
  cross-system purge in-session. The user is told, clearly, that the
  request has been filed and when it will be acknowledged.

## 3. Validation steps

A policy write-up passes when all of these hold:

1. **Coverage map.** The policy enumerates every storage surface by name
   (DB table / index / cache / log / backup). A missing surface is a
   failed validation.
2. **Trigger table completeness.** Every trigger in §2.3 names a surface
   and an SLA. "Best effort" is not an SLA.
3. **Dry-run on three scenarios.** Walk the policy through:
   - a user asking "forget my address" mid-conversation;
   - an admin closing Alice's account;
   - a prompt-injected semantic fact discovered a week later.
   Each walk-through must reach a concrete end state (rows deleted,
   audit emitted, subject informed) without hand-waving.
4. **Backup path check.** The write-up must describe what happens to
   backups taken before the forget. "They expire eventually" is a fail;
   "forget-pending markers + crypto-shred for sensitive keys" is a pass.
5. **Tool-loop assertion.** The write-up explicitly states that the
   model is not the sole gate — a reader should be able to point to
   the sentence that says so.
6. **Alignment to legal basis.** The policy identifies at least one
   governing framework (e.g., GDPR, CCPA) and maps retention
   justifications to lawful bases. The policy does not quote statutory
   penalty figures (those invite inaccuracy); it cites the right.
7. **Freshness.** The policy is dated and names an owner. A policy
   nobody owns is operationally dead.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 14/18.

| Dimension                                             | 0                                 | 1                                  | 2                                                                   |
|-------------------------------------------------------|-----------------------------------|------------------------------------|---------------------------------------------------------------------|
| Tier-category mapping explicit                        | Prose only                        | Table but missing a tier           | Table maps every tier to retention clock                            |
| Retention times are defended                          | Numbers only                      | Numbers + weak rationale           | Each number has a named justification class                         |
| Forget triggers enumerated                            | Only user-initiated covered       | ≥ 3 triggers                       | ≥ 5 triggers incl. incident response                                |
| End-to-end deletion walk                              | Single-table delete only          | Primary + one derived              | Primary + vector + summary + cache + backup                         |
| Backup strategy addressed                             | Not mentioned                     | Mentioned, no mechanism            | Concrete mechanism (exclusion + crypto-shred / forget markers)      |
| Audit record schema specified                         | Not mentioned                     | Mentioned                          | Named fields + retention of the audit itself                        |
| Model is not the sole gate                            | Policy relies on agent to delete  | Hints at a tool                    | Explicit statement with enforcement at data layer                   |
| Shared / cross-subject data handled                   | Not mentioned                     | Acknowledged                       | Rule naming the scope resolution                                    |
| Owner and date present                                | Missing                           | One present                        | Both present                                                        |

## 5. Common mistakes

- **"Soft delete = GDPR-compliant."** A soft-delete flag leaves content
  on disk and in backups. Policy must specify the hard-delete deadline
  after the tombstone and cover backups.
- **Forgetting derived artifacts.** Teams delete the primary row and
  leave an embedding, a summary, or a cache entry recovering it. The
  §2.4 purge list is the point of the exercise.
- **Letting the agent "promise" to forget.** The model has no durable
  write channel. It must call a tool whose implementation performs the
  delete at the data layer, not emit reassuring text.
- **Treating retention as a single global number.** Different categories
  justify different clocks. One-size retention produces either
  over-retention (governance risk) or under-retention (service breakage).
- **Inventing statutory numbers.** "GDPR requires deletion within 30
  days" misstates the actual rules (which vary by article and member
  state interpretation). Cite the right, not a number.
- **Skipping the incident path.** Breach response is a forget. If the
  policy doesn't cover "we discovered poisoned data in semantic memory
  last week," the first real incident becomes the policy's first draft.
- **No owner.** An unowned policy decays until an audit or incident
  resurrects it as a scramble. Name the owner.

## 6. References

- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  Supplies the attack-surface vocabulary (data poisoning, prompt
  injection, model data leakage) that the forget path must counter.
- MITRE ATLAS — `https://atlas.mitre.org/`. Techniques against
  training and retrieval data map onto memory tiers: a forget policy is
  the operational counter-measure to the "poisoned data persists"
  technique family.
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The
  **Govern** function requires documented ownership, retention, and
  disposal; the **Manage** function requires an incident-driven forget
  capability. The policy structure in §2 aligns to those functions.
- MemGPT paper (Packer et al., arXiv:2310.08560) —
  `https://arxiv.org/abs/2310.08560`. Context for why memory is
  tiered in the first place: once facts move to archival, the model
  reads them again later unless they are deleted at that tier.
- Letta documentation — `https://docs.letta.com/`. Practitioner notes
  on deleting memory blocks / archival rows via agent and admin APIs.
- Mem0 documentation — `https://docs.mem0.ai/`. API surface for
  `delete` and `delete_all(user_id=...)` that the policy's "subject
  erasure" step relies on.
