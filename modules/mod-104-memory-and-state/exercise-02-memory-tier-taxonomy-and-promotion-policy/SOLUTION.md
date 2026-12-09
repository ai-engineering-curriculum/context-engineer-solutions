# exercise-02 — Memory Tier Taxonomy and Promotion Policy — Solution

> Reference solution for `mod-104/exercise-02`. The learner designs the
> memory tiers for an agent and the policy that moves data between them.

## 1. Solution overview

A memory system without a *taxonomy* devolves into one of two failure
modes: "stuff everything into the system prompt" (window blow-up, context
rot) or "stuff everything into a vector store and retrieve top-k" (wrong
scope, slow, no identity continuity). The fix is to classify memory by
**scope**, **lifetime**, and **trust**, and define promotion/demotion
rules the agent can follow deterministically.

This solution provides:

1. A worked four-tier taxonomy (`working`, `episodic`, `semantic`,
   `profile`) with a clear contract for each tier.
2. A promotion policy table: when an item moves up, when it moves down,
   and the signal that triggers it.
3. The decision rationale — why four tiers and not two, not seven.
4. A rubric for grading a learner's taxonomy proposal.

## 2. Worked answer / implementation — taxonomy + promotion policy

### 2.1 The four tiers

| Tier         | Lives in                | Scope         | Lifetime    | Trust (write path)                     | Typical content                                   |
|--------------|-------------------------|---------------|-------------|----------------------------------------|---------------------------------------------------|
| **Working**  | The prompt, right now   | Current turn  | 1 call      | Assembler-controlled                   | Task, relevant retrieved snippets, recent turns   |
| **Episodic** | External store, keyed by session | Session   | Session end + N days | System-written (append-only log)       | Full conversation log, tool calls, intermediate state |
| **Semantic** | External store, cross-session kv/vector | Account/org | Months–years | Agent-written via explicit tool, user-confirmable | Learned facts, preferences, documents, insights  |
| **Profile**  | External store, pinned to subject | Subject (user/org) | Lifetime of subject | Human-approved or policy-approved writes | Name, role, consents, hard preferences, compliance flags |

**Contracts, per tier:**

- **Working.** Pure function of (profile ∩ relevant) ∪ (episodic ∩ recent)
  ∪ (semantic ∩ retrieved by this turn) ∪ (task). It is **derived**, never
  authoritative — losing it must not lose state.
- **Episodic.** Append-only. Readable via search tools (`conversation_search`
  in the paper), not loaded whole. Subject to a retention policy (see
  exercise-05).
- **Semantic.** The agent's "learned world." Items are structured facts with
  provenance (source, when learned, confidence, last confirmed). Writeable
  only through tools that require a *claim + evidence* pair.
- **Profile.** The smallest, most trusted tier. Edits require either user
  confirmation or an approved policy rule. Never written autonomously from
  retrieved content.

### 2.2 Promotion policy

Signals that move an item *up* a tier (more pinned / trusted / long-lived):

| From → To                     | Triggering signal                                          | Example                                                        |
|-------------------------------|------------------------------------------------------------|----------------------------------------------------------------|
| Working → (none)              | n/a; working is derived every turn                          | —                                                              |
| Episodic → Semantic           | Fact appears or is reaffirmed in ≥ *k* distinct turns across sessions and is structurally extractable | User mentions timezone three times → store `tz=Europe/Berlin` |
| Episodic → Semantic (fast)    | Explicit user "remember X"                                  | "Please remember I use EU date format."                        |
| Semantic → Profile            | Item is identity-grade AND user confirms                    | Moving `preferred_name=Alex` from semantic to profile          |
| Any → Working                 | Relevance signal for this turn (retrieval score / tool call result) | Retrieved doc chunk, profile snippet injected for the turn    |

Signals that move an item *down* (demotion / archival / deletion):

| From → To             | Triggering signal                                                  | Example                                                    |
|-----------------------|---------------------------------------------------------------------|------------------------------------------------------------|
| Working → Episodic    | End of turn; nothing to do, happens implicitly                      | Working block is reassembled next turn                     |
| Semantic → Episodic   | Item unreferenced for *N* days AND low confidence                    | Stale "favorite restaurant" entry demoted                  |
| Semantic → ∅ (purge)  | Item contradicted by a newer authoritative entry (merge+delete)      | Updated job role overwrites old one                        |
| Profile → ∅           | User-initiated erasure (data-subject right under applicable law) OR admin policy | GDPR-style deletion request                   |
| Any tier → quarantine | Item flagged by content filter or safety classifier                  | Prompt-injection string found in a stored "fact"           |

**Required fields for every stored item (any tier above working):**

```
id              # stable identifier
subject         # user id / org id — enables erasure and scoping
tier            # working | episodic | semantic | profile (promotion history kept)
text            # the stored content
source          # tool / user turn / document id
confidence      # [0, 1], updated on reinforcement
first_seen      # timestamp
last_confirmed  # timestamp
provenance      # trace id of the turn that created it
pii_class       # none | pii | sensitive_pii | secret
```

### 2.3 Worked example

Scenario: coding assistant for an EU user named "Alex" who just said
"please use ISO dates and call me Alex."

1. The sentence lands in **episodic** (append-only turn log).
2. The agent's extractor identifies two candidate facts with high
   confidence: `date_format=ISO 8601`, `preferred_name=Alex`.
3. The policy's "explicit remember" rule promotes both to **semantic** in
   the same turn, with `confidence=0.95` and `last_confirmed=now`.
4. `preferred_name` is identity-grade → the agent emits a confirmation
   message ("I'll call you Alex in future sessions — ok?"). On user "yes"
   it promotes to **profile**.
5. On every subsequent turn, the assembler loads `profile` entirely and
   retrieves relevant `semantic` entries into **working** for the turn.

### 2.4 Decision rationale — why four tiers

- **Why not two (working + "memory").** With no scope distinction between
  "session log" and "cross-session fact," every long-term write pollutes
  retrieval and every retrieval has to sift through transcripts.
- **Why not seven.** More tiers mean more promotion rules to get right.
  Four is the minimum to separate: (a) the prompt vs. storage, (b) session
  vs. cross-session, and (c) learned facts vs. identity-grade facts.
- **Trust is a first-class axis.** Promotion to `profile` requires user or
  policy confirmation. This closes the attack from exercise-05 where a
  prompt-injected retrieval string could otherwise self-promote to a
  pinned, long-lived entry.
- **Provenance is mandatory.** Every non-working item carries a trace back
  to the turn or document that produced it. Promotion without provenance is
  not allowed — it is the mechanism by which forgetting and auditing work.

## 3. Validation steps

A taxonomy proposal passes when all of these hold:

1. **Tier independence check.** For each tier, write one sentence of the
   form "if this tier is cleared, the agent still behaves correctly for
   use cases X and Y." If any two tiers answer the same way, merge them.
2. **Promotion dry-run.** Walk three scenarios end-to-end:
   - a casual "my favourite colour is blue" (should not reach profile);
   - a hard "please remember I'm based in Berlin" (should reach semantic);
   - an admin-set compliance flag (should reach profile directly, not via
     the agent's tool loop).
   Each path must identify the trigger, target tier, and confirmation
   step (if any).
3. **Demotion dry-run.** Insert two contradictory semantic facts; show
   which wins and which is purged — the policy must be deterministic
   (newer + higher confidence + confirmed), not "LLM decides."
4. **Erasure test.** Pick a subject id and show the SQL/API that deletes
   all associated rows across tiers. If this is not a single enumerable
   query, the taxonomy has coupling bugs (e.g., profile rows referenced
   from semantic without foreign keys).
5. **Loader coherence.** The assembler's "load working context" function
   must read from profile + semantic + episodic in that order, with
   explicit budgets per tier. Validate that a per-tier budget exists.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 12/16.

| Dimension                                     | 0                                | 1                               | 2                                                   |
|-----------------------------------------------|----------------------------------|---------------------------------|-----------------------------------------------------|
| Distinct scope per tier                       | Tiers overlap                    | Mostly distinct                 | Scope/lifetime/trust columns all differ             |
| Working tier is declared *derived*            | Writes to working treated as durable | Mixed                          | Working is pure function of other tiers             |
| Promotion rules are deterministic             | "Agent decides"                  | Rule exists, under-specified    | Rule names signal, threshold, and target tier       |
| Demotion/purge rules exist                    | Only promotion covered           | Demotion mentioned              | Demotion rules symmetric to promotion               |
| Identity-grade writes require confirmation    | Agent self-promotes to profile   | Confirmation suggested          | Confirmation required and testable                  |
| Provenance is mandatory                       | Not mentioned                    | Mentioned but not enforced      | Enforced schema field + validated at write time     |
| Erasure is a single enumerable operation      | Scattered deletes                | Partially covered               | One query/API deletes all subject-scoped rows       |
| Pressure path uses the tiers                  | Pressure not addressed           | Mentions eviction               | Pressure path archives to episodic, promotes profile |

A taxonomy below 10/16 should be redone — the point of the exercise is
precisely to force the design choices this rubric measures.

## 5. Common mistakes

- **Collapsing episodic and semantic.** Storing both the turn log and
  learned facts in the same vector index makes retrieval precision
  impossible: either you get verbatim transcript chunks or you get
  summarised facts, never cleanly either.
- **Letting the agent write to profile.** Any path where the model's own
  output modifies pinned identity data without human or policy
  confirmation is a prompt-injection vulnerability (OWASP ML Top 10 and
  MITRE ATLAS cover this surface).
- **Treating "working" as durable.** Learners put the user's name into the
  system prompt once, never persist it to profile, and watch it vanish
  across sessions. Working is derived; only persisted tiers survive.
- **No demotion rules.** Semantic memories accumulate forever and start
  contradicting each other. Without demotion, the agent eventually becomes
  the loudest-wrong version of itself.
- **Mixing retention policy into the taxonomy.** Retention/forget is a
  separate concern (exercise-05). The taxonomy says *where* data lives;
  retention says *how long*. Don't conflate.
- **Inventing k, N, confidence cutoffs as universals.** Thresholds depend
  on the app. Specify them per app; don't carry defaults across workloads
  as if they were law.

## 6. References

- Packer et al., *MemGPT.* arXiv:2310.08560 —
  `https://arxiv.org/abs/2310.08560`. Source of the working-block /
  recall / archival split that inspires the three storage tiers above.
- Letta documentation on core memory, recall, and archival —
  `https://docs.letta.com/`. Practitioner reference for the shape of
  tier-aware tools in production.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  Grounds the "no self-promotion to profile" rule in the injection /
  influence-at-training analogue for RAG and memory.
- MITRE ATLAS — `https://atlas.mitre.org/`. The techniques for
  *LLM Data Leakage* and *LLM Prompt Injection* map directly to why
  provenance and confirmation gates are required.
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The **Govern**
  and **Measure** functions require exactly the schema fields listed in
  §2.2 (identity, source, provenance, PII class) to be auditable.
