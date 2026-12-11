# exercise-06 — Context-Engineer Career Portfolio Plan — Solution

> Reference solution for `mod-112/exercise-06`. The learner builds a
> *portfolio plan* for their context-engineer career: what skills to
> demonstrate, what artefacts to assemble, how to describe impact,
> and how to pace the next 12 months. The deliverable is the plan
> itself (a short structured document), a sample portfolio index, and
> a rubric reviewers use when the learner asks for feedback.

## 1. Solution overview

Context engineering is a young enough discipline that the signal
hiring managers and senior leads use to evaluate practitioners is
still being formed. Résumés that read "prompt engineer, shipped
RAG pipeline" are indistinguishable from each other; portfolios
that *show* the slot inventory, the eval harness, the CDD, the
incident post-mortem, and the crosswalk tell a very different
story.

A portfolio plan has three jobs:

1. **Name the competency map** a context engineer should be able
   to demonstrate — tying each cell to one or more artefacts the
   portfolio can hold.
2. **Choose a 12-month growth plan** — the specific artefacts the
   learner will produce or strengthen over four quarters, with
   measurable completion criteria.
3. **Define a shareable portfolio** — the subset that is safe to
   share outside their current employer, respecting NDAs, data
   confidentiality, and privacy.

The plan is practitioner-facing, not HR-facing. It is read by the
learner, their mentor, and their lead. The rubric in §4 is meant
for that review, not for hiring panels.

This solution gives: a canonical competency map (§2.1), a 12-month
plan template with a worked example (§2.2), a sample portfolio
index (§2.3), the shareability / confidentiality decision rubric
(§2.4), and the review rubric (§4).

## 2. Worked answer / implementation

### 2.1 Competency map — what a context engineer should demonstrate

The competency map is organised along two axes: **domain depth**
(what layers of the context stack the engineer can operate) and
**operating altitude** (IC vs. tech lead vs. program-level). Each
cell is tied to artefact classes the portfolio can carry.

Domain-depth axis (the stack):

| Layer                   | Core skills                                                                                      | Portfolio artefacts that show it                                                                                                 |
|-------------------------|--------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| L0 — Foundations        | What context engineering is; how it differs from prompt / app / ML engineering.                 | Annotated essay (mod-101/ex01); deferral contract (mod-101/ex02); slot-inventory for one app (mod-101/ex05).                      |
| L1 — Envelope & assembly| Slot inventory; serialization; altitude; token budget; cross-provider envelope shape.           | Envelope shape walkthrough (mod-102/ex01); assembler (mod-102/ex02); DSPy rewrite (mod-102/ex03); schema strategy (mod-102/ex04). |
| L2 — Retrieval          | Retrieval-into-context contract; hybrid retrieval; selection policies; chunking; citation.      | Retrieval contract (mod-103/ex01); hybrid stack (mod-103/ex02); ablation study (mod-103/ex03); citation scaffold (mod-103/ex05). |
| L3 — Memory             | Tier taxonomy; promotion policies; short-term buffer; long-term stores; retention.              | MemGPT loop reproduction (mod-104/ex01); tier taxonomy (mod-104/ex02); retention policy (mod-104/ex05).                           |
| L4 — Tools & MCP        | Tool definition authoring; selection/pruning; result formatting; MCP server/client.             | Tool definition + delta eval (mod-105/ex01); MCP stand-up (mod-105/ex04); ReAct scratchpad (mod-105/ex05).                        |
| L5 — Caching & economics| Provider-side caching semantics; cache-aware ordering; token-budget sheet; cost/latency memo.   | Three-provider caching comparison (mod-106/ex01); ordering rewrite (mod-106/ex02); budget sheet (mod-106/ex03).                   |
| L6 — Window management  | Compression; summarisation buffers; long-context evaluation.                                    | Compression study artefact (mod-107).                                                                                            |
| L7 — Evaluation         | Context-side metrics (Ragas); NIAH / RULER; promptfoo sweeps; trace-tag attribution; CI gates. | Ragas eval (mod-108/ex01); NIAH/RULER (mod-108/ex02); promptfoo sweep (mod-108/ex03); CI job (mod-108/ex05).                     |
| L8 — Security & governance | OWASP ML / ATLAS framing; prompt-injection corpus; guardrail stack; retention; provenance.  | Injection corpus run (mod-109/ex02,03); guardrail + Presidio stack (mod-109/ex04); provenance policy (mod-109/ex05).              |
| L9 — Agents & workflows | Context for multi-step / planner-executor patterns; subagent context budgets.                  | Agent context artefacts from mod-110.                                                                                            |
| L10 — Observability & replay| OTel GenAI conventions; trace shape for reproducibility; envelope diff; regression feedback.| Instrumented app (mod-111/ex01); replay (mod-111/ex02); envelope diff (mod-111/ex03); fixture back-feed (mod-111/ex04).           |
| L11 — Program & collab  | CDDs; code-review policy; decision memos; post-mortems; RMF / EU AI Act crosswalk.             | mod-112 exercises 01–05.                                                                                                         |

Operating-altitude axis:

| Altitude            | What's expected                                                                                     | How the portfolio demonstrates it                                                                                                      |
|---------------------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| IC                   | Ships context changes cleanly; writes understandable envelopes; passes eval gates.                  | PR links; before/after eval reports; envelope diffs; clean commit histories.                                                           |
| Senior IC            | Owns a feature end-to-end; authors CDDs; writes post-mortems; mentors.                             | 2–3 CDDs; post-mortem slices they authored; mentoring notes or 1-pagers.                                                              |
| Tech lead             | Owns a program; writes decision memos; sets code-review policy; drives cross-functional sign-offs. | Decision memos; CODEOWNERS/policy they authored; quarterly reviews they chaired.                                                       |
| Program lead / staff  | Owns a cross-feature programme; owns the RMF/EU AI Act crosswalk; chairs panel reviews.          | Crosswalk; quarterly programme reviews; cross-team contracts (retrieval, inference) they negotiated; incident-review chairs.          |

The map is a **menu**, not a checklist. No single engineer ships
all cells in a year; the point is to see which cells one has
evidence in, and to plan the next moves.

### 2.2 The 12-month plan — template and worked example

The plan is quarterly, with one *focus layer*, one *stretch layer*,
and one *operating-altitude* move per quarter. Each quarter has a
small, countable goal.

#### Template

```markdown
# Context-Engineer Portfolio Plan: <name>

Author:            <name>
Mentor / reviewer: <name>
Horizon:           12 months (<ISO date start> → <ISO date end>)
Current layer coverage:     (list layers with ≥ 1 artefact)
Current operating altitude: IC | Senior IC | Tech lead | Program lead

## Quarter 1 (<month-month>)
- Focus layer: <layer>
- Stretch layer: <layer>
- Altitude move: <none | step toward next>
- Artefacts to produce:
  - <artefact 1>  (owner self; verify: …)
  - <artefact 2>  (owner self; verify: …)
- One cross-functional collaboration:
  - <pair with role on what artefact>

## Quarter 2 (…)
## Quarter 3 (…)
## Quarter 4 (…)

## Learning goals (whole year)
- 2–4 sentences on skills (not artefacts) to grow.

## Portfolio index snapshot (end-of-year target)
- Short list of what will be in the shared portfolio by end of
  year (see §2.3).

## Risk and reset
- What would cause the plan to need revision mid-year.
- Who to talk to if it does.
```

#### Worked example — "Senior IC → tech lead" plan

```markdown
# Context-Engineer Portfolio Plan: Pat Rivera

Author:            Pat Rivera
Mentor / reviewer: J. Okoye (Prompt lead)
Horizon:           2027-01-01 → 2027-12-31

Current layer coverage:
  L0, L1, L2, L5, L7 (shipped within the last year)
  L3 (shallow — one memory policy, no live system)
  L8 (shallow — injection corpus run, no guardrail stack)
Current operating altitude: Senior IC. Target by Q4 2027: Tech lead.

## Quarter 1 (Jan–Mar)
- Focus layer: L8 — Security & governance
- Stretch layer: L10 — Observability & replay
- Altitude move: author my first CDD end-to-end (not co-author)
- Artefacts:
  - Guardrail + Presidio stack for Support Copilot (production).
    Verify: deployed and emitting block/allow metrics.
  - OTel GenAI trace fields added to the Support Copilot pipeline.
    Verify: a replay-from-trace demo recorded (mod-111/ex02 pattern).
  - My first CDD, "Support Copilot v2" (expanding tool coverage).
    Verify: panel sign-off from all 8 roles.
- Cross-functional collaboration:
  - Co-write §6 of the CDD with security lead; co-sign.

## Quarter 2 (Apr–Jun)
- Focus layer: L4 — Tools & MCP
- Stretch layer: L9 — Agents & workflows
- Altitude move: lead the quarterly review of the code-review
  policy (C-02); recommend adjustments.
- Artefacts:
  - Tool definition behavioural-delta eval across the 12 tools
    the copilot exposes. Verify: eval report with before/after
    numbers for each tool.
  - MCP server stand-up for the internal docs surface. Verify:
    deployed; MCP client in a staging agent reads from it.
  - Recommendation memo on code-review-policy adjustments after
    reading the last quarter's incident post-mortems.
- Cross-functional collaboration:
  - Co-author a decision memo with the fine-tune engineer about
    tool-use instruction fine-tuning for the copilot's small
    rewrite model (use the mod-112/ex03 template).

## Quarter 3 (Jul–Sep)
- Focus layer: L3 — Memory
- Stretch layer: L11 — Program & collab (lead-adjacent)
- Altitude move: chair my first incident review as the
  context-slice author; sign off on the prevention actions.
- Artefacts:
  - Memory tier policy for a new "engineer assistant" feature.
    Verify: policy doc approved; implemented promotion rules
    behind a feature flag with dashboards.
  - RMF / EU AI Act crosswalk for the team (adapt mod-112/ex05
    to our specific controls). Verify: reviewed by legal and
    security.
- Cross-functional collaboration:
  - Pair with retrieval lead to write a joint retrieval contract
    revision reflecting the new memory tier.

## Quarter 4 (Oct–Dec)
- Focus layer: L7 — Evaluation (depth: judge-pinning, confidence
  intervals, worst-case surfacing)
- Stretch layer: L11 — Program lead
- Altitude move: formally take the tech-lead title or decline it
  and document why.
- Artefacts:
  - Eval maturity report for the two features I've been on,
    covering N, judge versions, drift over the year, and gaps.
  - Quarterly program review that I run (not co-run).
- Cross-functional collaboration:
  - Write up this year's plan's learnings and share with the
    discipline.

## Learning goals (whole year)
- Reading: three foundational papers in long-context evaluation
  (NIAH, RULER, LongBench or a successor). Add each to a
  reading ledger in the mod-101/ex03 shape.
- Writing: ship one long-form piece (internal or external) that
  frames the context engineer's role in incident response.
  Tech-lead-track hinges on being able to write for an audience
  wider than one's immediate team.
- Mentoring: pair with one IC on a CDD; target their first full
  authorship by Q3.

## Portfolio index snapshot (end-of-year target)
- 4 CDDs (2 first-author, 2 co-author).
- 2 decision memos.
- 2 post-mortem slices authored.
- 1 crosswalk adapted to the team.
- 1 eval maturity report.
- 1 reading ledger (3+ papers).
- 1 public-safe write-up.

## Risk and reset
- The team re-orgs and the feature I lead changes hands → revise
  the plan with the new owner; keep the layer focus unchanged
  where possible.
- A high-impact incident consumes Q2 → the Q2 memo becomes a
  real post-mortem; remove one of the Q2 artefacts to compensate.
- Tech-lead opportunity opens earlier than Q4 → accept and move
  Q3's altitude goal up; shift Q4 to "stabilise."
```

### 2.3 Portfolio index — what to show, what to link

The portfolio has two layers: an **internal index** (full fidelity;
employer-only) and an **external index** (what is shareable).

#### Internal index — top-of-funnel for the mentor/lead

```
PORTFOLIO (internal) — <name>

- Layer coverage snapshot (self-scored):
  L0 ●●●  L1 ●●●  L2 ●●○  L3 ●○○  L4 ●●○  L5 ●●●  L6 ○○○
  L7 ●●●  L8 ●●○  L9 ○○○  L10 ●●○  L11 ●●○

- Live CDDs owned or co-owned:
  - cdds/support-copilot-v1.md (co-author)
  - cdds/support-copilot-v2.md (first author)

- Post-mortem slices authored:
  - 2026-12 — injection via retrieval (link)

- Decision memos authored or co-authored:
  - 2026-12 — tone adherence (co-author with ML)

- Evals I own or maintain:
  - evals/context/support-copilot/ragas.yml
  - evals/context/support-copilot/injection-corpus.yml

- Policies I authored or edited:
  - docs/policies/context-code-review.md (Q4 2026 revisions)

- Cross-functional contracts I'm named on:
  - contracts/retrieval.md (v1.2 co-signer)
  - contracts/inference.md (v1.0 co-signer)

- Talks / write-ups (internal):
  - 2027-04 — "Reading the envelope diff" (internal tech talk)

- Reading ledger: docs/reading/ledger.md
```

#### External index — what is safe to share

```
PORTFOLIO (external) — <name>

- Mod-101–112 solutions I authored for the public
  context-engineering curriculum (these notebooks/write-ups
  contain no proprietary data).
- An open-source eval harness stub I contributed to
  (ragas / promptfoo / phoenix community PR links).
- Public blog posts or talks I've given at meetups /
  conferences; no client data.
- A redacted sample CDD, with all feature names, numbers,
  and system-specific details replaced with placeholders,
  and the redaction explicitly labelled.
- A reading-notes doc on 3–5 foundational papers.
```

The external index is **curated**, not just "everything I did,
redacted." Redaction is lossy; a portfolio that is primarily
redacted work reads as such. Prefer public curriculum solutions,
open-source contributions, and clearly abstracted write-ups.

### 2.4 Shareability / confidentiality rubric

Before anything goes in the external index, the artefact passes
this filter:

| Check                                                                                               | Required answer       |
|-----------------------------------------------------------------------------------------------------|-----------------------|
| Does the artefact contain customer data, user content, or PII in any form (incl. embeddings)?       | No. If yes, do not share even in redacted form. |
| Does it reveal a specific unreleased product name, roadmap item, or org-internal policy?           | No, or company has approved public reference.   |
| Does it contain secrets, keys, endpoints, or infrastructure identifiers?                            | No.                   |
| Is there a published policy on technical write-ups and has it been followed?                        | Yes.                  |
| Have you asked your manager / legal (whoever is named in the policy)?                              | Yes (for non-trivial pieces). |
| Does the artefact include eval numbers that could be used to game evaluations?                      | Prefer no, or framing emphasises methodology over specific thresholds. |
| Does it accurately represent collaborative work (co-authors named)?                                  | Yes.                  |

The guiding principle is: *the portfolio is a demonstration of
craft, not a dump of artefacts*. A single CDD-style write-up based
on the public curriculum demonstrates more than ten lightly
redacted internal docs.

### 2.5 Review cadence and feedback loop

- **Monthly self-check (10 min).** Mark artefacts shipped against
  the quarter's plan; flag drift.
- **Quarterly review with mentor (30 min).** Walk the quarter's
  artefacts and the plan for the next. Use the rubric in §4.
- **Mid-year reset.** At month 6, re-score layer coverage; the
  plan can change layer focus but not the operating-altitude
  move (altitude moves need a sustained push).
- **Year-end.** Produce the external portfolio index snapshot
  (§2.3); schedule the next 12 months with the mentor.

## 3. Validation steps

A portfolio plan is "done" when:

1. **Layer coverage is self-scored.** The current state is
   visible. A plan without a current-state snapshot is a wish
   list.
2. **Each quarter has a focus layer, a stretch layer, and an
   altitude move.** "Learn stuff" is not a plan.
3. **Each artefact has a verification condition.** "Ship a CDD"
   becomes "panel sign-off from all 8 roles."
4. **At least one cross-functional collaboration per quarter.**
   The role is a cross-functional role; the plan must reflect
   that.
5. **Year-end portfolio index is sketched** — the plan knows
   where it is driving.
6. **Risk-and-reset section is present.** Re-orgs happen;
   incidents consume quarters; the plan must bend without
   breaking.
7. **Confidentiality filter has been applied** to anything in
   the external index (§2.4).
8. **Mentor / reviewer named** and has read the plan.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 14/18. Rubric is for the plan
review with the mentor, not for hiring panels.

| Dimension                                             | 0                                      | 1                                 | 2                                                                     |
|-------------------------------------------------------|----------------------------------------|-----------------------------------|-----------------------------------------------------------------------|
| Current-state coverage                                | No self-scoring                        | Self-scored, uncalibrated          | Self-scored, backed by artefact links                                 |
| Quarterly plan specificity                            | Themes only                            | Themes + goals                     | Focus/stretch/altitude + concrete artefacts per quarter                |
| Verification conditions per artefact                  | None                                   | Partial                            | Every artefact has a measurable "done"                                |
| Cross-functional collaboration planned                | None                                   | 1 collaboration total              | ≥ 1 per quarter                                                       |
| Altitude move intentional                             | None                                   | Named, vague                       | Named with a specific change in responsibility                        |
| External portfolio sketched                           | None                                   | Mentioned                          | Listed items + confidentiality filter applied                         |
| Reading / writing goals                               | None                                   | One mentioned                      | Reading + writing commitments named                                   |
| Risk-and-reset                                        | None                                   | Mentioned                          | Named scenarios with named responses                                  |
| Mentor review commitment                              | None                                   | Reviewer named                     | Reviewer named + cadence scheduled                                    |

## 5. Common mistakes

- **Pure skills list; no artefacts.** "Learn more about memory"
  cannot be reviewed. "Ship memory tier policy for engineer
  assistant; verify via live promotion metrics" can.
- **All altitude, no depth.** Chasing the tech-lead title without
  depth in L7 (evals) or L8 (security) leads to a lead who cannot
  make calls on the hard parts of the job. Depth first, then
  altitude.
- **Stretch layer identical to focus layer.** The stretch should
  be a layer the engineer touches less often. Doubling up on the
  focus layer narrows growth.
- **No cross-functional work.** Context engineers who ship purely
  within their own repo plateau at mid-level. The role's value
  compounds through contracts, memos, and reviews with peers.
- **Dumping redacted internal docs as "the portfolio".** Readers
  can tell. A single clean public-safe write-up out-signals ten
  redacted artefacts.
- **Confidentiality filter skipped.** Privacy, NDA, and competitive
  information must be handled before anything is shared. Failure
  here is career-impacting; skip no check in §2.4.
- **No risk-and-reset.** Plans without a reset path become stale
  within a quarter. Plans with a reset path survive re-orgs and
  incidents.
- **Treating public curriculum solutions as "not real work".**
  They are the strongest shareable artefacts because they are
  by definition public-safe and demonstrate exactly the practice
  the role requires.
- **Mentor not named.** The accountability loop collapses. Name
  a named human; schedule the quarterly 30 minutes.
- **No post-mortem on the plan itself.** At year-end, review
  what happened: which artefacts shipped, which didn't, why.
  Feed into the next plan the way the eval fixture feeds back
  from each incident (compounding is the point).

## 6. References

- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The
  framework's explicit emphasis on named owners and lifecycle
  accountability is why "operating altitude" is a dimension of
  this plan at all — being able to speak the Govern / Map /
  Measure / Manage language is table stakes for tech-lead and
  program-lead roles.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  The L8 (security & governance) layer expects fluency with this
  catalogue; a portfolio demonstrating context engineering
  without evidence of security-side work is incomplete.
- MITRE ATLAS — `https://atlas.mitre.org/`. Same point as above
  for adversarial-threat vocabulary; L8 depth is demonstrated by
  having actually run red-team exercises against your own
  envelopes and documented the findings.

Companion exercises:

- All of mod-101 through mod-111 feed the §2.1 layer map; the
  specific artefacts those exercises produce are what populates
  a portfolio.
- [[context-design-doc-template-and-review]] (mod-112/exercise-01),
  [[code-review-policy-for-context-changes]] (mod-112/exercise-02),
  [[context-vs-fine-tune-decision-memo-with-finetune-engineer]]
  (mod-112/exercise-03), [[incident-post-mortem-context-slice]]
  (mod-112/exercise-04), and
  [[rmf-euaiact-crosswalk-for-context-controls]] (mod-112/exercise-05)
  together make up the L11 artefacts the plan uses as altitude
  evidence.
