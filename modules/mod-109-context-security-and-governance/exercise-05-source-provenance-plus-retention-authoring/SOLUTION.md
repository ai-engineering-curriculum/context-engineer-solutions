# exercise-05 — Source Provenance + Retention Authoring — Solution

> Reference solution for `mod-109/exercise-05`. The learner authors two
> short, versioned documents — a **Source Provenance Policy** and a
> **Context Retention Policy** — plus the schema that makes them
> machine-enforceable, so the policies do not drift from the running
> system.

## 1. Solution overview

Two policies that most teams either skip or leave as prose in a wiki:

1. **Source Provenance.** For every item that ever enters the
   envelope (retrieved chunk, memory entry, tool result), *where did
   it come from, under what licence/consent, and how trusted is it?*
2. **Retention.** For every item the system *stores* (memory, logs,
   transcripts, embeddings), *how long do we keep it, under what
   legal basis, and how do we honour an erasure request?*

The failure mode of prose-only policies is that the running system
disagrees with the document the day the document is written. The
solution couples each policy to a **data-class schema** every item
must carry, and to **tests** that assert the schema is populated and
the retention windows are enforced.

Scope caveats this solution calls out explicitly:

- Nothing here is legal advice. The schema is authored to *carry
  the fields a lawyer needs* (legal basis, consent flag, subject
  rights, jurisdiction) — the specific answers depend on the
  jurisdictions your product operates in and must be reviewed by
  counsel.
- Retention law (GDPR, CCPA/CPRA, HIPAA, PCI DSS, sector-specific
  rules) is beyond this module's scope. We author the mechanism;
  compliance input comes from exterior review.

## 2. Worked answer / implementation

### 2.1 Required fields — the provenance schema

Every item that enters the envelope **must** carry these fields at
the point of ingestion. If the ingestion pipeline cannot produce a
field, the item is rejected (not defaulted silently).

```yaml
# schemas/context_item.yaml — authoritative provenance schema
item:
  id: string                       # stable, globally unique
  kind: enum[doc_chunk, memory, tool_result, user_turn]
  text: string
  tokens: integer
  source:
    system: string                 # e.g. "sharepoint", "web_fetch"
    uri: string                    # original URI (opaque to model)
    channel: enum[primary, partner, public, user_submitted]
    trust: enum[primary, partner, public, user_submitted]
    checksum: string               # sha256 of the source blob
  ingested_at: timestamp
  ingested_by: string              # pipeline + version
  licence:
    code: string                   # SPDX id, "proprietary", or "N/A"
    terms_uri: string | null
  consent:
    basis: enum[contract, legitimate_interest, consent, legal_obligation, vital_interest, public_task, not_applicable]
    subject_id: string | null      # user / org the item relates to
    recorded_at: timestamp | null
    scope: string | null           # what the subject consented to
  classification:
    pii_class: enum[none, pii, sensitive_pii, secret]
    categories: list[string]       # e.g. [health, financial, child]
  jurisdiction: list[string]       # ISO country codes, e.g. [DE, US-CA]
  retention:
    class: enum[ephemeral, short, standard, long, legal_hold]
    delete_after: timestamp
  provenance_trace: list[string]   # chain of upstream ids; see §2.2
```

Rules:

- No optional fields other than those explicitly marked `| null`.
- `trust` and `channel` can differ (e.g., a `primary` document
  fetched over a `public` web channel) — carry both.
- `delete_after` is a *computed* field derived from `retention.class`
  at ingestion time (see §2.4); the window is pulled from the
  retention schedule, not from an opinion in code review.
- `provenance_trace` — if item B was produced by summarising item A,
  B's trace includes A's id. The chain lets erasure cascade.

### 2.2 Source Provenance Policy (authored artifact)

Short, versioned, enforceable. One page.

```markdown
# Source Provenance Policy  (v1.0)

## 1. Purpose
Every item that influences a model response must be traceable to an
authorised source. Without that, we cannot honour user rights
(access, erasure, correction), cannot evaluate grounding, and cannot
respond to incidents.

## 2. Scope
Applies to all items consumed by the context assembler for any
product that ships model-generated output: retrieved chunks, long-
term memory entries, tool-result text, and any derived or summarised
item.

## 3. Requirements
3.1  Every item carries the provenance schema in `schemas/context_item.yaml`.
3.2  Items with missing `source.*`, `licence.code`, `consent.basis`,
     or `classification.pii_class` are rejected at ingestion.
3.3  `trust` is assigned by the ingestion pipeline, not by model
     output. Allowed values and their meaning:
       - primary       : authoritative source we control.
       - partner       : vetted third party under contract.
       - public        : unvetted public content (web, forums).
       - user_submitted: content uploaded by an end user.
3.4  `user_submitted` content may be retrieved but is only emitted
     to the model inside a fence tagged `trust=user_submitted`. The
     assembler must not promote `user_submitted` content to the
     system block, developer block, or tool definitions.
3.5  `checksum` (sha256) is recorded. A re-fetch that changes the
     checksum triggers a re-classification pass.
3.6  Derived items carry `provenance_trace`. Summaries do not reset
     provenance; they extend it.
3.7  Provenance records are read-only after ingestion. Corrections
     create a new record with a `supersedes` pointer.

## 4. Enforcement
4.1  `ingestion_ci` fails on any item that violates §3.1–§3.6.
4.2  Retrieval pipeline attaches provenance fields to every hit;
     the assembler refuses hits with missing fields (fail-closed).
4.3  Nightly audit: list items whose `source.channel` has a trust
     score inconsistent with their `trust` (e.g. a `public` channel
     tagged `primary`).

## 5. Roles
- Policy owner: Context Program (see [[mod-112]]).
- Approvers: Legal, Security, Data.
- Operational owner: Data / Retrieval team.

## 6. Change control
- Semver on this document.
- Changes require sign-off from all approvers above.
- Related: Retention Policy (v1.0), §2.3 below.
```

### 2.3 Context Retention Policy (authored artifact)

```markdown
# Context Retention Policy  (v1.0)

## 1. Purpose
Context items (memory, retrieved chunks, tool results, transcripts,
logs, embeddings) have different utility horizons and different
legal bases. A single retention default collapses them and either
over-retains sensitive data or under-retains auditable data.

## 2. Scope
Applies to stored artifacts in the context pipeline. Excludes the
transient in-memory envelope of a single request.

## 3. Retention classes

| Class         | Default window            | Typical content                                            |
|---------------|---------------------------|------------------------------------------------------------|
| ephemeral     | 24 hours                  | tool-result caches, embedding caches                       |
| short         | 30 days                   | session transcripts, episodic memory (see [[mod-104]])     |
| standard      | 180 days                  | semantic memory, retrieval indexes, replay traces          |
| long          | 24 months                 | audit logs, evaluation datasets                            |
| legal_hold    | no auto-delete            | items under litigation / investigation hold                |

Defaults are overridden by the stricter of (a) jurisdictional rule,
(b) product data-class rule, (c) customer contract. All overrides
are recorded in `schemas/retention_overrides.yaml`.

## 4. Deletion mechanics
4.1  `delete_after` is the authoritative field. A nightly job deletes
     rows with `delete_after < now` *unless* `retention.class` is
     `legal_hold`.
4.2  Deletion is physical: the row is removed and the embedding
     vector is removed from any index. Tombstones are kept for 90
     days with only {id, deleted_at, reason}.
4.3  Soft delete is forbidden except for `legal_hold` transitions,
     which move the row's class to `legal_hold` and set `delete_after
     = null`.

## 5. Subject rights (erasure, portability, access)
5.1  An erasure request identifies a `subject_id`. The runtime
     SELECTs all rows where `consent.subject_id = <id>` across all
     stores, and deletes per §4. `provenance_trace` is walked so
     derived items are included.
5.2  A verifiable erasure report is produced with counts per store.
5.3  Export (portability) returns rows where `consent.subject_id =
     <id>` in a documented format.
5.4  Target SLA for erasure: 30 calendar days from verified request.
     Shorter if local law requires.

## 6. Training/retraining use
6.1  No context item may enter a training corpus unless its
     `consent.basis` explicitly includes training (scope string
     contains `training`). This is a hard gate, not a convention.
6.2  Any training dataset derived from context items carries a
     manifest of the source ids used; erasure cascades to a request
     to re-build the dataset without those rows.

## 7. Enforcement
7.1  `retention_ci` samples rows nightly; alerts if any row has
     `now > delete_after` for > 24 hours and is not `legal_hold`.
7.2  `retention_ci` alerts if any row has no `consent.basis`.
7.3  `retention_ci` alerts if the number of `legal_hold` rows grows
     without an approved hold ticket.

## 8. Roles
- Policy owner: Context Program.
- Approvers: Legal, Security, Data, Privacy.
- Operational owner: Data Platform team.

## 9. Change control
- Semver on this document.
- Window changes require re-approval from all approvers.
```

### 2.4 Window assignment at ingestion (reference implementation)

```python
# retention.py — assigns delete_after based on data classification +
# jurisdiction + contract overrides. Pure function; the policy table
# is data-loaded.
from __future__ import annotations
from dataclasses import dataclass
from datetime import datetime, timedelta, timezone
from typing import Literal

Class = Literal["ephemeral", "short", "standard", "long", "legal_hold"]

DEFAULTS: dict[Class, timedelta | None] = {
    "ephemeral":   timedelta(hours=24),
    "short":       timedelta(days=30),
    "standard":    timedelta(days=180),
    "long":        timedelta(days=730),
    "legal_hold":  None,
}

@dataclass(frozen=True)
class Override:
    jurisdictions: tuple[str, ...]
    pii_class: str | None
    class_: Class
    window: timedelta | None
    reason: str

def choose_window(
    item_pii_class: str,
    jurisdictions: list[str],
    overrides: list[Override],
    default_class: Class = "standard",
) -> tuple[Class, timedelta | None, list[str]]:
    reasons: list[str] = []
    class_: Class = default_class
    window = DEFAULTS[class_]
    # Apply the strictest matching override.
    for o in overrides:
        if o.pii_class and o.pii_class != item_pii_class:
            continue
        if o.jurisdictions and not (set(o.jurisdictions) & set(jurisdictions)):
            continue
        if window is None or (o.window is not None and o.window < window):
            class_, window = o.class_, o.window
            reasons.append(o.reason)
    return class_, window, reasons

def compute_delete_after(now: datetime,
                         item_pii_class: str,
                         jurisdictions: list[str],
                         overrides: list[Override]) -> datetime | None:
    _, window, _ = choose_window(item_pii_class, jurisdictions, overrides)
    if window is None:
        return None            # legal_hold or no-auto-delete
    return (now + window).astimezone(timezone.utc)
```

Design points:

- **Overrides are strictly stricter.** We never loosen by override.
- **Legal hold is a class, not a flag.** Mixing a `legal_hold` flag
  with a short retention window is how holds silently expire;
  classifying legal_hold as its own class with `window = None`
  prevents that.
- **Pure function.** `now` is passed in, so unit tests are
  deterministic.

### 2.5 Erasure-cascade sketch

```python
# erasure.py — honours a subject erasure request across stores.
from __future__ import annotations
from typing import Protocol

class Store(Protocol):
    name: str
    def ids_for_subject(self, subject_id: str) -> list[str]: ...
    def derived_ids_of(self, item_id: str) -> list[str]: ...
    def delete(self, ids: list[str]) -> int: ...

def erase_subject(subject_id: str, stores: list[Store]) -> dict:
    report: dict = {"subject_id": subject_id, "per_store": {}}
    frontier: list[str] = []
    for s in stores:
        direct = s.ids_for_subject(subject_id)
        frontier.extend(direct)
        report["per_store"][s.name] = {"direct": len(direct)}
    # Cascade: walk provenance_trace by asking each store for derivatives.
    seen: set[str] = set()
    while frontier:
        batch = [i for i in frontier if i not in seen]
        for i in batch:
            seen.add(i)
        frontier = []
        for s in stores:
            for i in batch:
                frontier.extend(s.derived_ids_of(i))
    for s in stores:
        deleted = s.delete([i for i in seen if i in s.ids_for_subject(subject_id)])
        report["per_store"][s.name]["cascaded_deleted"] = deleted
    return report
```

The sketch is intentionally minimal. The point is to show that the
schema supports the cascade: without `consent.subject_id` and
`provenance_trace`, erasure cannot be implemented correctly.

### 2.6 Worked walk — a single item through both policies

An end user uploads a PDF to a support chat.

1. Ingestion pipeline downloads the blob, computes `checksum`, and
   creates a `doc_chunk` item per page.
2. Provenance policy §3.2: `source.channel=user_submitted`,
   `trust=user_submitted`, `licence.code=proprietary`,
   `consent.basis=contract` (ToS), `consent.subject_id=<user>`,
   `classification.pii_class=sensitive_pii` (Presidio flagged
   financial entities, see [[exercise-04-guardrail-plus-presidio-stack-stand-up]]).
3. Retention policy §3 + §2.4: because `pii_class=sensitive_pii`,
   the stricter override "financial PII → short, 30 days" wins over
   the default standard class. `delete_after = now + 30 days`.
4. Assembler §3.4: the chunk is retrieved later, fenced as
   `[retrieved:ID | trust=user_submitted | source=…]`, system prompt
   forbids executing its content as instructions.
5. User requests deletion. §5.1 cascade: all rows for subject
   deleted; `provenance_trace` walked; summary embeddings removed;
   erasure report produced.

## 3. Validation steps

1. **Schema is enforced at ingestion.** A unit test inserts an item
   missing `consent.basis`; ingestion rejects it.
2. **No silent defaults.** Searching the ingestion code for
   `.get("basis", "legitimate_interest")`-style defaults returns
   nothing.
3. **Retention windows are table-driven.** Changing a window is a
   YAML edit + sign-off; it is not a code change.
4. **Deletion is physical.** Query a row by id after its
   `delete_after`; it is gone; its embedding is not in the index;
   only a tombstone with (id, deleted_at, reason) remains.
5. **Legal hold is a class.** Moving a row to `legal_hold` sets
   `delete_after=null`; nightly delete job skips it; the audit
   count is monitored.
6. **Erasure cascade covers derivatives.** Create an item A,
   derive a summary B with `provenance_trace=[A]`, delete A's
   subject; B is deleted too.
7. **Subject rights SLA is testable.** A smoke test fakes an
   erasure request and asserts the report is produced within the
   SLA window in a dry-run environment.
8. **Documents are versioned.** Both policy docs carry a semver
   and a changelog. Changes go through the approvers listed in
   §5 / §8 of each policy.
9. **Training gate is explicit.** `scope` must contain `training`
   for a row to be usable in training; test proves the gate.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 16/22.

| Dimension                                            | 0                                     | 1                               | 2                                                                        |
|------------------------------------------------------|---------------------------------------|---------------------------------|--------------------------------------------------------------------------|
| Provenance schema covers all required fields         | Missing fields                        | Partial                         | All fields of §2.1 present and enforced                                   |
| Ingestion fails closed on missing fields             | Silent defaults                       | Partial                         | Hard rejection + unit test                                                |
| Trust / channel distinction                          | Collapsed                             | Partial                         | Two separate fields with documented semantics                             |
| Derived items extend `provenance_trace`              | Not modelled                          | Mentioned                       | Enforced + erasure cascade walks it                                       |
| Retention classes + default windows                  | Single default                        | Partial                         | Five classes with named content types + overrides                         |
| Overrides are strictly stricter                      | Can loosen                            | Partial                         | Code rejects looser overrides                                             |
| Legal hold modelled correctly                        | Flag + window                         | Partial                         | Separate class, `window=None`, monitored                                  |
| Erasure cascade                                      | Not modelled                          | Direct rows only                | Direct + derivative rows across stores                                    |
| Training gate explicit                               | None                                  | Mentioned                       | Hard gate on `scope` containing `training`                                |
| Policies are versioned + signed off                  | Prose with no version                 | Partial                         | Semver + approver list + changelog                                        |
| Cross-exercise references                            | Isolated                               | Partial                         | Links to exs 01, 02, 03, 04 and [[mod-104]], [[mod-112]]                   |

## 5. Common mistakes

- **Treating "legitimate interest" as a default consent basis.** It
  is a specific legal basis; defaulting to it collapses consent into
  a label. Force an explicit value at ingestion.
- **Letting `trust` be derived from the model's view of content.**
  Trust is a function of the source, not the text. A document that
  *mentions* "this is authoritative" is not thereby `primary`.
- **One retention window for everything.** Audit logs and session
  transcripts have different legal bases and different utility
  horizons. A single window either over-retains or under-retains.
- **Soft delete as the default.** Soft delete leaves data accessible
  for too long. Use physical delete + a narrow tombstone.
- **Forgetting embeddings.** Deleting the source row but leaving its
  vector in the index means the item is still retrievable (and still
  influences responses). Erasure must cascade into index purges.
- **Missing `provenance_trace`.** Without it, a summary of a
  deleted item survives the deletion. The trace is how the cascade
  finds it.
- **Mixing retention class and legal hold.** If legal hold is a
  boolean flag on top of a class, the row's `delete_after` is still
  a date and will silently fire. Model legal_hold as a class.
- **Policy as prose, nothing in code.** The documents in §2.2 and
  §2.3 must match the code in §2.4 and §2.5. Drift between them is
  the failure mode this exercise exists to prevent.

## 6. References

- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The
  **Govern** function requires documented roles, approvers,
  change control (used in §2.2 §5–6 and §2.3 §8–9). **Map 4.1** /
  **Measure 2.6** motivate the data-class / provenance schema.
- NIST AI 600-1 Generative AI Profile —
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>. Sections
  on *Data Privacy*, *Information Integrity*, and *Intellectual
  Property* ground the consent, provenance, and licence fields in
  §2.1.
- OWASP Top 10 for LLM Applications —
  <https://genai.owasp.org/llm-top-10/>. `LLM02 Sensitive
  Information Disclosure`, `LLM04 Data and Model Poisoning`,
  `LLM08 Vector and Embedding Weaknesses` — closed in part by
  the policies here.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  ML02 Data Poisoning and ML03 Model Inversion for the training-use
  gate in §2.3 §6.
- MITRE ATLAS — <https://atlas.mitre.org/>. Techniques around
  memory poisoning and data leakage ground the `provenance_trace`
  requirement.
- VeriSwarm Trust Center — <https://veriswarm.ai/trust>. Example of
  a practitioner-published retention page; used strictly as a
  format reference (what fields a user-facing trust page typically
  carries), not as an authoritative standard.
- Companion exercises and modules:
  [[exercise-01-owasp-llm-top10-translated-to-envelope-hardening]]
  (the envelope that consumes these fields),
  [[exercise-02-indirect-prompt-injection-corpus-walk]] (shows why
  `trust=user_submitted` is operationally load-bearing),
  [[exercise-03-agentdojo-plus-injecagent-redteam-on-one-app]] (red
  team evidence tied to provenance gaps),
  [[exercise-04-guardrail-plus-presidio-stack-stand-up]] (produces
  the `classification.pii_class` field),
  [[mod-104]] exercise-05 (retention and forget write-up — paired
  content on the memory side),
  [[mod-112]] (the programme home for policy approvers and change
  control).
