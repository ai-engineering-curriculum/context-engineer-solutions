# exercise-05 — RMF / EU AI Act Crosswalk For Context Controls — Solution

> Reference solution for `mod-112/exercise-05`. The learner builds a
> *crosswalk* that maps the context-engineering controls introduced
> across modules 101–111 onto (a) the NIST AI Risk Management
> Framework (AI RMF 1.0) functions and (b) the EU AI Act (Regulation
> (EU) 2024/1689) high-risk-system requirements. The deliverable is
> the crosswalk table, a short rationale per mapping, and the
> auditor-facing evidence list that proves each control is in place.

## 1. Solution overview

Most context engineers will never read the EU AI Act in full, but
when their product is classified as high-risk or when an auditor
asks "what controls do you have?", the answer needs to be more
specific than "we have prompt reviews." A crosswalk is how you turn
scattered practices (CDDs, eval gates, retention policies, trust
wrappers, trace fields) into a set of controls that an auditor can
read, evaluate, and sign off against.

The crosswalk has three jobs:

1. **Map context-engineering controls onto NIST AI RMF 1.0**
   functions (Govern, Map, Measure, Manage) so the team can plug
   into an existing enterprise AI RMF programme without re-inventing
   categories.
2. **Map the same controls onto EU AI Act high-risk system
   obligations** (Articles 9–15 in Chapter III, Section 2, plus the
   transparency obligations of Article 13 and the human-oversight
   obligations of Article 14) so that teams whose products fall
   under Annex III can show line-by-line compliance.
3. **Enumerate the evidence** — the exact artefact an auditor sees —
   for every control. The goal is that the crosswalk, plus the
   artefacts it points to, is sufficient for an audit without
   constructing a new deck.

Important scope note: this crosswalk is a **practitioner artefact**,
not legal advice. The EU AI Act's precise applicability depends on
risk tier (prohibited / high-risk / limited / minimal), on whether
the system is a GPAI model or an AI system, on the deployer vs.
provider role, and on sector-specific rules. The learner should
confirm applicability with their legal / compliance team before
asserting any specific obligation applies. The crosswalk is the
starting point for that conversation.

## 2. Worked answer / implementation

### 2.1 Context-engineering controls catalogued (the input to the crosswalk)

The controls below come from the preceding modules. Each is an
artefact, not a slogan. The second column is where the artefact
lives in a real repo.

| ID    | Control                                                                 | Where it lives (artefact)                                      |
|-------|-------------------------------------------------------------------------|----------------------------------------------------------------|
| C-01  | Context Design Doc for each feature                                     | `cdds/<feature>.md` (mod-112/exercise-01)                      |
| C-02  | Code-review policy for context changes                                   | `docs/policies/context-code-review.md` (mod-112/exercise-02)   |
| C-03  | Context-vs-fine-tune decision memos                                     | `docs/decisions/*.md` (mod-112/exercise-03)                    |
| C-04  | Context-slice post-mortem template                                       | `docs/post-mortems/template.md` (mod-112/exercise-04)          |
| C-05  | Slot inventory with trust and PII classes                                | CDD §2 (mod-101/exercise-05 feeds it)                          |
| C-06  | Retrieval-to-context contract                                            | `contracts/retrieval.md` (mod-103/exercise-01)                 |
| C-07  | Context-side evaluation harness (Ragas / NIAH / RULER / Promptfoo)       | `evals/context/*` (mod-108)                                    |
| C-08  | Eval-gated CI job for context PRs                                        | CI config + `evals/enforce_thresholds.py` (mod-108/exercise-05)|
| C-09  | Envelope replay + trace fields (OTel GenAI conventions)                  | Tracing instrumentation + dashboards (mod-111)                 |
| C-10  | Envelope diff + reproducibility of a prior run                           | `tools/envelope_dump.py` + `envelope_version` (mod-111)        |
| C-11  | Source-provenance and retention policy                                   | `policies/retention.md` (mod-109/exercise-05)                  |
| C-12  | Guardrail + PII redaction stack                                          | Guardrail service + Presidio rules (mod-109/exercise-04)       |
| C-13  | Indirect-prompt-injection corpus and red-team runs                       | `security/injection-corpus/*` (mod-109/exercise-02,03)         |
| C-14  | Retention-and-forget policy                                              | `policies/retention.md` (mod-104/exercise-05)                  |
| C-15  | Cooperation contract with inference engineering                          | `contracts/inference.md` (mod-106/exercise-05)                 |
| C-16  | Token-budget sheet + cost reconciliation                                 | `budgets/<feature>.sheet` (mod-106/exercise-03)                |

The crosswalk below maps these controls onto the two frameworks.

### 2.2 NIST AI RMF 1.0 crosswalk

NIST AI RMF 1.0 is organised around four functions — **Govern, Map,
Measure, Manage** — each with categories and subcategories. The
NIST Generative AI Profile (released 2024) extends the framework
with GenAI-specific actions; the controls below map cleanly onto
both the base framework and the GenAI Profile's emphases.

| RMF function | Function definition (short)                                                                                 | Context-engineering controls that implement it                                                        | Evidence an auditor looks at                                                                             |
|:-------------|:-----------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------|
| Govern       | Cultivates a culture of risk management; establishes policies, accountability, documentation.              | C-01, C-02, C-03, C-04, C-11, C-14, C-15                                                              | CDDs with named owners; code-review policy with CODEOWNERS enforcement; decision memos; retention policy. |
| Map          | Establishes context of use; identifies risks; frames the AI system's purpose and limits.                   | C-01 (problem + non-goals), C-05 (slot inventory with trust), C-06 (retrieval contract), C-13 (threat corpus) | §1, §2, §6 of CDDs; retrieval contract version; adversarial-corpus coverage report.                       |
| Measure      | Analyses, tracks, assesses risks and benefits (TEVV: test, evaluation, verification, validation).         | C-07 (eval suite), C-08 (CI gates), C-10 (envelope diff), C-16 (cost/latency reconciliation)         | Eval set definitions, thresholds, pre-merge CI logs, envelope-diff artefacts, budget-sheet vs. invoice reconciliation.|
| Manage       | Prioritises and acts on identified risks; includes incident response and continual improvement.           | C-04 (post-mortem slice), C-08 (regression → rollback), C-09 (observability), C-12 (runtime guardrails), C-14 (incident-driven forget) | Post-mortems with eval-fixture updates; rollback flag flips; trace replay; guardrail block rates.         |

**Rationale per function (short):**

- *Govern.* AI RMF's Govern function requires named ownership and
  documented policies. The CDD (C-01) names a doc owner and a panel
  per feature; the code-review policy (C-02) codifies accountability
  per PR class; the retention policy (C-11, C-14) addresses the
  Govern subcategory on data management and disposal.
- *Map.* The slot inventory (C-05) is the single most important
  mapping artefact: each slot's source, trust level, and PII class
  is a "context of use" statement. The retrieval contract (C-06)
  and injection corpus (C-13) extend Map into the data and
  adversarial surfaces specific to retrieval-augmented systems.
- *Measure.* Context-side evals (C-07) and CI enforcement (C-08) are
  the operational form of TEVV at the context layer; they test the
  envelope's effect on model output on a fixed set. Envelope diff
  (C-10) makes a change measurable; without it, Measure is
  theoretical.
- *Manage.* AI RMF's Manage function expects a feedback loop from
  incidents. The post-mortem context slice (C-04) is that loop at
  the envelope layer; every slice adds an eval case to the fixture
  (C-07), which strengthens Measure in the next cycle.

Aspects the NIST GenAI Profile (2024) specifically calls out and
where context-engineering controls land:

- **Data lineage / training data documentation** — primarily a
  model-training concern, but retrieval corpora are first-class
  training-adjacent data in RAG systems. C-06 (retrieval contract)
  and C-11 (source provenance) carry the equivalent lineage for the
  retrieved slot.
- **Content provenance and output marking** — C-09's trace fields
  include `envelope_version` and `retrieval_doc_ids`, enabling
  downstream marking of model outputs with their sources.
- **Human-AI configuration / oversight** — C-01 §6 and §9 (trust
  rules; rollout gates with human sign-off) address the Profile's
  human-oversight expectations at the envelope layer.

### 2.3 EU AI Act crosswalk (high-risk-system obligations)

The EU AI Act (Regulation (EU) 2024/1689) imposes obligations on
providers and deployers that scale with risk tier. For *high-risk*
AI systems (Annex III domains such as employment, essential services,
law enforcement, education, administration of justice, etc.), the
operational requirements live in Chapter III, Section 2
(Articles 9–15). The Act also carries transparency obligations
(Article 50) that apply more broadly, and GPAI model obligations
(Articles 51–55) relevant when the context-engineering system builds
on a GPAI foundation.

The crosswalk below is written at the **high-risk-system**
granularity because that is where context-engineering controls
have the most leverage.

| EU AI Act article (short name)                          | What it requires (summary — see Act for authoritative text)                                                                                      | Context-engineering controls that contribute                                                                                      | Evidence an auditor looks at                                                                                                              |
|:---------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------|
| Article 9 — Risk management system                       | Continuous, iterative risk-management process across the AI system's lifecycle.                                                                   | C-01 (CDD risk sections §6, §10), C-03 (decision memos with kill criteria), C-04 (post-mortem slice feeding back), C-07/C-08 (TEVV loop), C-13 (red-team runs). | Documented risk register per CDD, decision memos, post-mortem artefacts, red-team reports, eval-gate CI logs.                           |
| Article 10 — Data and data governance                   | Quality criteria for training/validation/testing data; bias examination; lineage; relevance; representativeness.                                 | C-06 (retrieval contract — what enters the context), C-11 (provenance + retention), C-14 (retention-and-forget).                   | Retrieval contract version history; source-provenance register; retention and deletion logs; chunking and indexing documentation.      |
| Article 11 — Technical documentation                     | Comprehensive technical documentation listed in Annex IV — covers system purpose, architecture, data, risks, and controls.                     | C-01 (CDD) as the primary context-layer entry; C-05 (slot inventory); C-15 (inference cooperation contract) for the serving layer.| CDDs linked from the top-level AI system technical file; slot inventory tables; versioned contracts; change log.                       |
| Article 12 — Record-keeping (automatic logging)          | Automatic logs ("event logs") that enable traceability of the system's operation.                                                                | C-09 (OTel GenAI trace fields: envelope_version, retrieval doc ids, cache fields, guardrail outcomes), C-10 (envelope replay).   | Live trace samples; retention policy for traces; a demo of replay from a stored trace id.                                               |
| Article 13 — Transparency and information to deployers  | Clear information to deployers about the system's capabilities, limitations, intended purpose, and performance characteristics.                   | C-01 (CDD §1 scope, §7 eval thresholds, §9 rollout and rollback), C-15 (cost/latency characteristics in the cooperation contract). | Deployer-facing documentation generated from CDD §1/§7/§9; eval report summary; inference contract SLOs.                                 |
| Article 14 — Human oversight                             | Ability for natural persons to oversee the system's operation and intervene.                                                                      | C-01 §9 (rollout gates with human sign-off), C-02 C7 (emergency rollback), C-12 (runtime guardrails with human override), C-04 (post-mortem with human review).| Rollback runbook; guardrail override logs; post-mortem catalogue; evidence that at least one human decision is in each rollout path.     |
| Article 15 — Accuracy, robustness, cybersecurity        | Appropriate levels of accuracy, robustness, and cybersecurity throughout the lifecycle, including resilience to attacks.                         | C-07 (accuracy/robustness evals), C-13 (injection-corpus red-team — resilience to prompt injection), C-12 (guardrails), C-06 (retrieval contract — input hygiene). | Eval set with accuracy thresholds; injection-corpus results; guardrail block-rate dashboards; chunk sanitisation ordering documentation. |

**Rationale per article (short):**

- *Article 9.* The CDD's risk section and the post-mortem slice are
  the continuous side of risk management; eval gates are the
  periodic side. The Act requires the system to iterate on risks
  across the lifecycle; the compound of C-01 + C-04 + C-08 + C-13
  is that iteration.
- *Article 10.* Data governance at the envelope level is retrieval
  governance: what enters the context must have provenance,
  freshness, and retention. C-06 and C-11 carry that. For RAG
  systems in particular, the retrieval corpus *is* operational data
  subject to Article 10 considerations.
- *Article 11.* Technical documentation under Annex IV expects a
  description of risks, lifecycle controls, data, and performance.
  CDDs become the context-layer entry in the overall technical file.
- *Article 12.* Automatic logging that supports traceability is
  precisely the OTel GenAI trace shape (C-09). The combination of
  `envelope_version`, `retrieval_doc_ids`, and guardrail outcome
  fields is the context-layer equivalent of the Act's logging
  expectation.
- *Article 13.* Deployer-facing transparency is often satisfied by
  summarising the CDD's scope and eval sections. C-15 (cooperation
  contract) covers cost and latency expectations that deployers
  need to plan around.
- *Article 14.* Human oversight at the context layer means (a)
  humans gate rollouts, (b) runtime guardrails allow humans to
  override, and (c) incidents trigger human-authored post-mortems
  with human sign-off. The three together are what C-01 §9, C-12,
  and C-04 produce.
- *Article 15.* Accuracy is the eval suite; robustness and
  cybersecurity at the envelope level include resilience to
  prompt injection, which is what C-13 exercises. The injection
  corpus is not optional for high-risk RAG systems.

**Transparency obligations outside the high-risk tier (Article 50):**

- Users must be informed when they are interacting with an AI
  system; AI-generated or AI-manipulated content must be marked.
  Context-engineering contributes by ensuring the envelope carries
  a stable system-prompt instruction to disclose when asked, and
  by instrumenting output marking in the response layer (not
  covered by context alone — note the hand-off).

**GPAI model obligations (Articles 51–55):**

- Applicable when the context-engineering system builds on a GPAI
  model. Providers of the GPAI model carry the primary obligations;
  downstream deployers (the team using the GPAI model via API)
  have obligations to document system use, cooperate with the
  provider, and (for systemic-risk GPAI) implement additional
  safeguards. Context-engineering contributions are indirect: the
  CDD's §1 names which GPAI model is used (so the documentation
  trail is linkable), and C-16 tracks cost signals that often
  correlate with GPAI model usage.

### 2.4 Composite view — one line per control

A single table the team can keep pinned. For each control, where it
lands across both frameworks and the one piece of evidence an
auditor would expect to see first.

| Control | NIST AI RMF function(s) | EU AI Act article(s)        | First evidence                                            |
|:--------|:------------------------|:----------------------------|:-----------------------------------------------------------|
| C-01    | Govern, Map              | Art. 9, 11, 13, 14          | CDD document                                               |
| C-02    | Govern                    | Art. 9                       | Policy doc + CODEOWNERS file                               |
| C-03    | Govern, Manage            | Art. 9                       | Decision memo                                              |
| C-04    | Manage                    | Art. 9, 14                   | Post-mortem catalogue                                      |
| C-05    | Map                       | Art. 10, 11                  | Slot inventory in CDD §2                                   |
| C-06    | Map, Measure              | Art. 10                      | Retrieval contract                                         |
| C-07    | Measure                   | Art. 15                      | Eval set definition + results                              |
| C-08    | Measure, Manage           | Art. 9, 15                   | CI config and recent eval-gate pass/fail log               |
| C-09    | Measure, Manage           | Art. 12                      | Example trace with required fields                         |
| C-10    | Measure                   | Art. 12                      | Envelope-diff artefact for a recent PR                     |
| C-11    | Govern, Map               | Art. 10                      | Source-provenance register                                 |
| C-12    | Manage                    | Art. 14, 15                  | Guardrail block log                                        |
| C-13    | Measure                   | Art. 15                      | Injection-corpus run report                                |
| C-14    | Govern, Manage            | Art. 10                      | Retention policy + deletion audit                          |
| C-15    | Govern, Measure           | Art. 13, 15                  | Cooperation contract + SLO dashboard                       |
| C-16    | Measure                   | Art. 13                      | Budget sheet vs. invoice reconciliation report             |

### 2.5 How to use the crosswalk

- **In audits.** The auditor is given the composite table (§2.4) and
  then follows the "first evidence" links. Every control has a
  single artefact that is enough to start the conversation.
- **In CDDs.** The CDD's §6 (security) and §7 (evals) cite the
  controls (e.g., "retrieval content is subject to C-06; the
  eval gate is C-08"). The crosswalk is the index.
- **In PRs.** High-impact PRs under the code-review policy (C-02)
  note which controls they affect, so a reviewer can quickly
  check the control's evidence artefact.
- **In quarterly reviews.** The team walks the composite table and
  marks each control as green/yellow/red for the quarter; red rows
  turn into decision memos (C-03) or new work items.

The crosswalk is **not** a compliance claim. It is a map that lets
the team speak the language of enterprise AI governance when
asked — faster than inventing the mapping during the audit week.

## 3. Validation steps

A crosswalk is "done" when:

1. **All controls present.** Every context-engineering control the
   team has stood up appears in §2.1 with a real file path.
2. **Every NIST AI RMF function has at least one control** mapped
   to it. If Measure is empty, either the team has no evals (fix
   that first) or the mapping is incomplete.
3. **Every high-risk EU AI Act article (9–15)** has at least one
   control mapped, or an explicit "N/A because" note.
4. **Every control has a named evidence artefact.** "We have a
   policy" is not evidence; a file path or URL is.
5. **Scope note is present.** The practitioner caveat (not legal
   advice; applicability depends on tier and legal review) is
   on the document.
6. **The composite table in §2.4 fits on one screen.** Auditors
   expect a one-page overview.
7. **Dated and owned.** The crosswalk is reviewed quarterly and
   when any underlying control changes.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 14/18.

| Dimension                                             | 0                              | 1                                  | 2                                                                      |
|-------------------------------------------------------|--------------------------------|------------------------------------|------------------------------------------------------------------------|
| Controls catalogued with file paths                   | Prose only                     | List, no paths                     | Table with file paths                                                  |
| NIST RMF functions covered                            | 1–2 functions                  | 3 functions                        | 4 functions each with a control                                        |
| EU AI Act high-risk articles covered                  | ≤ 3 articles                   | 4–5 articles                       | Articles 9–15 covered or N/A noted                                     |
| Evidence artefact per control                         | None                           | Partial                            | Every control has a first-evidence link                                |
| Rationale sentences per mapping                       | Absent                         | Some                               | Short rationale for each row                                           |
| Scope note / disclaimer                               | Missing                        | Partial                            | Scope and "not legal advice" note on doc                               |
| Composite one-page view                               | Missing                        | Multi-page                         | One screen                                                             |
| Quarterly re-review cadence                           | None                           | Cadence stated                     | Cadence + owner + traffic-light per quarter                            |
| Links to source frameworks                            | None                           | One framework linked               | Both frameworks linked, with Act article names                         |

## 5. Common mistakes

- **Mapping a control to every row.** If C-07 is listed under all
  seven high-risk articles, the mapping is diluted. Pick the
  strongest mappings; narrower is more useful than exhaustive.
- **Describing instead of pointing.** A row that says "we test
  robustness" is not evidence of Article 15. A row that says
  "`security/injection-corpus/report-2026-11.html`" is.
- **Conflating GPAI model obligations with high-risk system
  obligations.** They apply to different legal persons (provider
  of the GPAI model vs. provider/deployer of the AI system) and
  via different articles. Keep them in separate sections.
- **Treating the crosswalk as compliance.** The crosswalk shows
  *mapping*; whether the controls as implemented actually meet the
  legal requirement is a legal determination. Don't claim
  conformity in the crosswalk.
- **Ignoring the AI RMF GenAI Profile.** For RAG and agent systems,
  the Profile adds concrete actions that the base framework
  describes abstractly. Cite it where relevant (provenance, content
  authenticity, data lineage).
- **No "N/A because" rows.** An article that doesn't apply still
  deserves a sentence of why — the auditor will ask.
- **Not keeping the crosswalk in sync with the CDDs.** A control
  that was decommissioned is still listed; a new control (new
  eval suite, new red-team corpus) is missing. Quarterly re-review
  is the fix.
- **Writing it as a one-time document.** Regulations and practice
  both evolve. An unowned crosswalk from 18 months ago is worse
  than no crosswalk because it misleads.
- **Omitting trace/record-keeping evidence under Article 12.** Of
  all the obligations, this is the one where context engineers
  have the most direct responsibility and the clearest evidence
  (trace samples with named fields). Do not skip it.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0) —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The
  framework pages define the four functions (Govern, Map,
  Measure, Manage) and their categories/subcategories, plus the
  Generative AI Profile that adds GenAI-specific actions.
- EU AI Act — Regulation (EU) 2024/1689 — official text and
  recitals are published on EUR-Lex. The crosswalk cites article
  names and numbers; authoritative text is at
  `https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=OJ:L_202401689`.
  The practitioner should confirm the current consolidated text
  before any assertion of conformity.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  Frames the robustness/cybersecurity sub-expectations of Article
  15 and the data-governance sub-expectations of Article 10
  (data poisoning, input manipulation, model inversion,
  membership inference).
- MITRE ATLAS — `https://atlas.mitre.org/`. Supplies the
  threat-technique vocabulary used in C-13 (injection corpus) and
  the post-mortem slice (C-04); feeds into Article 15 evidence.

Companion exercises:

- [[context-design-doc-template-and-review]] (mod-112/exercise-01)
  — C-01, the central piece of the crosswalk.
- [[code-review-policy-for-context-changes]] (mod-112/exercise-02)
  — C-02, Govern function implementation.
- [[context-vs-fine-tune-decision-memo-with-finetune-engineer]]
  (mod-112/exercise-03) — C-03, Manage and Govern.
- [[incident-post-mortem-context-slice]] (mod-112/exercise-04) —
  C-04, Manage and Article 9.
- [[retention-and-forget-policy-write-up]] (mod-104/exercise-05)
  and [[source-provenance-plus-retention-authoring]]
  (mod-109/exercise-05) — C-11, C-14, Article 10.
- [[instrument-one-app-with-otel-genai-conventions]]
  (mod-111/exercise-01) and [[trace-shape-for-exact-reproducibility]]
  (mod-111/exercise-02) — C-09, Article 12.
- [[indirect-prompt-injection-corpus-walk]] (mod-109/exercise-02)
  and [[guardrail-plus-presidio-stack-stand-up]]
  (mod-109/exercise-04) — C-12, C-13, Article 15.
