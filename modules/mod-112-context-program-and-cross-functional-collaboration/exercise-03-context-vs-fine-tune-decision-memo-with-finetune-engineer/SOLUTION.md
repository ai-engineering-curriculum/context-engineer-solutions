# exercise-03 — Context-vs-Fine-Tune Decision Memo (with Fine-Tune Engineer) — Solution

> Reference solution for `mod-112/exercise-03`. The learner co-authors a
> *decision memo* with a fine-tuning engineer to decide, for one real
> capability, whether to solve it with context engineering (envelope,
> retrieval, memory, tool definitions) or with fine-tuning (LoRA,
> full-weights, preference tuning, distillation). The deliverable is
> the memo itself, the shared rubric used to reach the decision, and
> the review record.

## 1. Solution overview

"Should we fine-tune or just prompt better?" is the single most
expensive question context engineers get wrong. Mistaken fine-tuning
is a multi-week project with a model that still needs context work
after shipping; mistaken context engineering leaves behavioural
problems that only training can fix. Both teams have strong priors,
and without a shared decision rubric, the meeting is political.

A decision memo fixes this by forcing both sides to reason from the
*same* list of facts. The memo has three jobs:

1. **Characterise the problem** the way *both* roles see it, with
   measurements. Not "the model doesn't follow our tone"; rather
   "on N=200 test cases, tone adherence is 0.62 vs. target 0.85."
2. **Score each candidate approach** against a shared rubric that
   includes capability fit, data readiness, iteration cost, latency
   and inference cost, maintainability, risk, and reversibility.
3. **Make an explicit recommendation** with named owners and a kill
   criterion — the measurable condition that would make the team
   revisit the decision.

This solution provides the memo template (§2.1), a worked example
(§2.2), the shared rubric (§2.3), the review protocol with the
fine-tune engineer (§2.4), rubric and failures (§3–§5). The memo is
short (3–5 pages). The win is not length; it is that both sides
sign the same document.

## 2. Worked answer / implementation

### 2.1 The memo template

```markdown
# Context-vs-Fine-Tune Decision Memo: <capability>

Capability:            <one-line statement, user-visible>
Co-authors:            Context engineer <name>; Fine-tune engineer <name>
Status:                Draft | In review | Approved | Rejected | Superseded
Version:               <int>
Last updated:          <ISO date>
Decision horizon:      Re-evaluate on <date> or on kill criterion (see §6)

## 1. Problem characterisation
- What the capability is (user-visible verb).
- The failure mode today, with a baseline measurement
  (metric name, test set, N, numbers). No numbers = no memo.
- Why the status-quo context approach (if any) falls short.
- What a successful outcome looks like (target metric + date).

## 2. Candidate approaches
At least two, at most four. Each gets a one-paragraph description
and a cost sketch.

- A — Context engineering: <scope: prompt rewrite, retrieval change,
  tool definition change, new memory, assembler change>
- B — Fine-tuning (LoRA or full-weights): <base model, data source,
  training recipe, eval harness>
- C — Hybrid: <mostly A with a minimal LoRA for X>
- D — None: ship as-is / downgrade feature scope

## 3. Shared rubric (see §2.3 of this exercise)
A single table scoring each approach on the eight dimensions:
  capability fit, data readiness, iteration cost, latency/
  inference cost, maintainability, security/governance surface,
  reversibility, team readiness.

## 4. Evidence
- For capability fit: eval numbers or spike results.
- For data readiness (fine-tuning only): does labelled data exist,
  how many examples, is licensing cleared, is there drift risk.
- For latency/cost: measured numbers if available; back-of-envelope
  otherwise, with the assumptions stated.
- For risk: named threat classes (prompt injection, output
  integrity, model inversion, data leakage).

## 5. Recommendation
- Chosen approach, named owner.
- Milestones with dates.
- Budget (person-weeks and compute-dollars for fine-tuning).
- How this interacts with existing CDDs (link, do not restate).

## 6. Kill criterion
The measurable condition that would make us revisit this decision:
e.g., "If after 2 weeks of A the tone-adherence metric remains
< 0.80 on the fixed test, we open the memo for revision."

## 7. Sign-offs
- Context engineer:
- Fine-tune / ML engineer:
- Applied AI / product engineer:
- Security / governance:
- Inference / cost owner:
- (Optional) Legal — when training data touches user content.
```

### 2.2 Worked example — "Tone adherence on Support Copilot"

A realistic worked memo. The numbers are illustrative but
*internally consistent*; the point is to show what a filled memo
looks like, not to claim these are universal.

```markdown
# Context-vs-Fine-Tune Decision Memo: Tone adherence on Support Copilot

Capability:   Produce draft support replies that match the agreed
              brand tone (friendly, direct, no hedging).
Co-authors:   Pat Rivera (context engineering), Riley Osei (fine-tune
              / ML engineering)
Status:       In review
Version:      1
Last updated: 2026-12-10
Horizon:      Re-evaluate 2027-02-10 or on kill criterion (§6).

## 1. Problem characterisation
Baseline (envelope v2026-12-01, N=200 held-out tickets):
- Tone adherence (LLM-as-judge, 2-of-3 rater panel): 0.62 ± 0.03.
- Draft edit distance to sent reply (p50): 0.41 (target ≤ 0.25).
- Draft-accept rate without edit: 0.48 (target ≥ 0.65).

Qualitative pattern: the model hedges ("I think", "maybe") and
over-apologises. Few-shot examples we have included moved tone
adherence from 0.55 → 0.62 but we are seeing diminishing returns
(each new example adds < 0.01 and increases prefix tokens).

Target outcome: tone adherence ≥ 0.85; draft-accept rate ≥ 0.65.
Deadline: 2027-02-10 (support ops Q1 goal).

## 2. Candidate approaches
- A — Context engineering: deeper style guide in system prompt;
  richer, pruned few-shot set (DSPy signature-driven selection);
  add a small post-generation rewrite tool that revises hedging.
  Estimated: 2 CE person-weeks + 1 Prompt engineer week.
- B — LoRA fine-tune of base model on 4k labelled reply pairs
  (ticket + accepted reply). Estimated: 3 ML person-weeks +
  compute budget for one training run and one re-train.
- C — Hybrid: approach A for scope and retrieval, plus a small
  LoRA ONLY on the rewrite tool's small model (not the main
  draft model). Estimated: A + 1 ML week.
- D — Downgrade feature scope: ship as-is; ask human agents to
  always rewrite drafts. Rejected; UX regression unacceptable to
  product.

## 3. Shared rubric (scored 0–3, 3 is best; see §2.3)

| Dimension                   | A (context) | B (LoRA main model) | C (hybrid: A + small LoRA on rewrite) |
|-----------------------------|:-----------:|:--------------------:|:--------------------------------------:|
| Capability fit              |      2      |          3           |                   3                    |
| Data readiness              |      3      |          1           |                   2                    |
| Iteration cost              |      3      |          1           |                   2                    |
| Latency / inference cost    |      2      |          2           |                   2                    |
| Maintainability             |      3      |          1           |                   2                    |
| Security / governance       |      2      |          1           |                   2                    |
| Reversibility               |      3      |          1           |                   2                    |
| Team readiness              |      3      |          2           |                   3                    |
| **Weighted total (see §2.3)** |   **21**  |        **12**        |                 **18**                 |

## 4. Evidence
- Capability fit (A, measured): a 3-day A/B spike with the
  envelope-variant sweep ([[promptfoo-envelope-variant-sweep]])
  moved tone adherence from 0.62 → 0.72 and edit distance from
  0.41 → 0.34. Progress plateaued after the 8th variant.
- Capability fit (B, modelled): based on vendor and public
  reports for similar scope, LoRA on 4k labelled replies could
  reasonably target 0.80–0.90 tone adherence. Not measured by
  us; this is a projection, not a result.
- Data readiness (B): we have ~4k (ticket, sent reply) pairs,
  but ~35% of them were sent before the tone guide was written.
  Legal clearance pending for using them as training data; the
  tickets themselves are in-scope under existing processing
  agreements (see privacy register), but outbound replies include
  customer-support staff phrasing and must be vetted.
- Iteration cost (A vs B): a context-only change ships weekly
  under the §2 code-review policy. A fine-tune change requires a
  re-train + eval + canary cycle estimated at 7–10 business days
  per iteration.
- Latency/cost (B): hosting a LoRA adapter adds ~5–10% inference
  latency in our stack and ~5% cost, assuming per-request adapter
  swap (per vendor docs; confirm on measured inference before
  final decision).
- Security/governance:
  - B introduces a trained-on dataset that incorporates
    user-adjacent content; this triggers additional controls
    under NIST AI RMF **Govern** (documentation, lineage) and
    **Map** (new risks, incl. training-data poisoning / data
    leakage via memorisation; MITRE ATLAS techniques on data
    poisoning and model inversion apply).
  - A keeps data flows unchanged; same posture as the existing CDD.
- Reversibility: A can be rolled back by `envelope_version` flip
  (< 2 min). B requires swapping the adapter or re-pointing to
  base; rollback is feasible but is a deploy, not a flag flip.
- Team readiness: the CE team has done 3 envelope-variant sweeps
  this quarter; the ML team has two active fine-tunes queued
  already, so B would slip against calendar.

## 5. Recommendation
Approach **C — hybrid: deepen context engineering AND train a
LoRA on the small rewrite model only**, in two phases:

Phase 1 (weeks 1–2, owner: CE / Pat):
- Ship A's envelope rewrite behind a flag; eval against baseline.
- Instrument slot-level token counts and tone-adherence trace.

Phase 2 (weeks 3–5, owner: ML / Riley):
- Clear legal review on 4k replies subset.
- Train LoRA on the rewrite model with explicit data-lineage
  record (dataset hash, training-recipe hash, eval set hash) per
  NIST AI RMF "Map/Measure" artifacts.
- Canary at 5% behind the same flag.

Full ramp gated on: tone adherence ≥ 0.85 **and** draft-accept
≥ 0.65 on the fixed 200-ticket set, with no regression on
injection-corpus walk.

Budget: 2 CE weeks + 1 Prompt week + 1 ML week + ~$1.5k compute
(illustrative; replace with the actual provider quote before merging).

## 6. Kill criterion
- If Phase 1 alone reaches tone ≥ 0.85, Phase 2 is cancelled.
- If Phase 2 after two training runs fails to beat Phase 1 by
  ≥ 5 points on tone, Phase 2 is cancelled and we memo again.
- If the injection-corpus walk regresses at any point, both
  phases pause and route to security.

## 7. Sign-offs
- Context engineer (Pat Rivera): approved 2026-12-10.
- Fine-tune / ML engineer (Riley Osei): approved 2026-12-10.
- Applied AI (Morgan Larsen): approved 2026-12-11.
- Security / governance (R. Delgado): approved pending Phase 2
  data-lineage record.
- Inference / cost (Sam Chen): approved; adapter-swap latency to
  be re-measured before full ramp.
- Legal (D. Patel): approved subset licensing for training data.
```

### 2.3 The shared rubric

The rubric is where the memo earns its keep. Each dimension has a
short definition and a 0–3 scale. Scores are agreed by *both* authors.

| Dimension                 | 0                                                 | 1                                              | 2                                                                     | 3                                                                                                  |
|---------------------------|---------------------------------------------------|------------------------------------------------|-----------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| Capability fit            | Known to not solve the problem                     | Weak evidence it could help                     | Partial fit, plateau likely                                           | Direct, measured fit at or above target                                                            |
| Data readiness            | No labelled data; licensing blocked                | Partial data, licensing unclear                 | Data exists, some cleanup needed                                      | Data labelled, licensed, versioned, drift-tracked                                                 |
| Iteration cost            | Multi-week cycle, high rollback cost               | 1–2 weeks per iteration                         | Days per iteration                                                    | Hours — same-day shadow and canary                                                                 |
| Latency / inference cost  | > 25% regression or > 25% cost increase            | 10–25% regression                               | < 10% regression with mitigation                                      | No regression or improvement (e.g., cache-hit-rate wins)                                           |
| Maintainability           | Only one engineer can operate it                   | Needs specialist knowledge                      | Generalisable with docs                                               | Fits existing CDD / code-review policy; any CE can maintain                                        |
| Security / governance     | Opens new attack surface; no controls             | New surface, mitigations unclear                | Bounded new surface with named controls                               | No new surface; existing controls cover                                                            |
| Reversibility             | Rollback is a multi-day deploy                     | Rollback requires a deploy                      | Rollback is a config / adapter swap                                   | Rollback is a flag flip in < 5 min                                                                  |
| Team readiness            | Team has no experience here                        | One person could do it                          | Two or more have shipped similar work                                 | Team has an active, documented playbook                                                            |

Weighting: in practice, teams weight *capability fit* and *security /
governance* at ×2 compared to the others. The template above shows
the unweighted sum; a weighted version can be used if the memo
explicitly states the weights. Do not change weights per-memo without
recording the reason.

Rubric guard-rails:

- **Scores require evidence** — a cell's score of 3 must point to a
  concrete artifact (eval, measurement, dataset record). Scores
  without evidence are capped at 1.
- **Scores are agreed by both roles.** If the CE and ML scores differ
  by ≥ 2 on any dimension, the memo is blocked until they resolve.
- **Hybrid is not a hedge.** A hybrid approach is worth considering
  only when it genuinely improves the rubric total — not as a
  politically convenient compromise.

### 2.4 Review protocol with the fine-tune / ML engineer

The memo is a two-author artifact; the review protocol is how the
two roles reach alignment:

1. **Framing meeting (30 min).** Both authors agree on §1 (problem
   characterisation) only. No candidate approaches yet. If they can't
   agree on the problem, no decision is possible.
2. **Independent drafts of candidate approaches** (CE drafts A; ML
   drafts B; both draft C if useful). 48 hours.
3. **Joint scoring session (60 min).** Walk the §3 rubric line by
   line. Record disagreements with ≥ 1-point spread in a side table
   so reviewers can see the live disagreement.
4. **Panel review (async, 72 hours).** Applied AI, security,
   inference, legal (if applicable) read §1–§6 and comment. Any
   panel block returns the memo to joint scoring.
5. **Decision recorded.** The chosen approach, owner, milestones,
   and kill criterion are written in §5 and §6. Both authors sign.
6. **Post-decision check-in** at the kill-criterion date. Not a
   celebration meeting; a 15-minute "has the kill condition
   triggered?" standup.

The protocol is deliberately small. The hard work is in §1 and §3;
everything else is meeting hygiene.

## 3. Validation steps

A decision memo is "done" when:

1. **Baseline numbers exist.** §1 names the metric, test set, N,
   and current value. Without this, §3 is opinion, not evidence.
2. **Target numbers are explicit.** §1 names the measurable target
   and a date. "Better" is not a target.
3. **At least two candidate approaches are described.** Single-option
   memos are not decisions.
4. **Rubric is filled by both authors.** No empty cells; no cells
   where CE and ML disagree by ≥ 2 without a note.
5. **Evidence per score.** Every 3 is backed by a named artifact.
6. **Recommendation names an owner and a budget.** "The team will
   decide" is not a recommendation.
7. **Kill criterion is measurable.** "If it doesn't work we'll
   stop" is not a kill criterion; "tone < 0.85 on fixed set after
   2 weeks" is.
8. **Security and inference have signed off** when the chosen
   approach introduces a new surface or a cost regression.
9. **Memo is linked from the CDD** (exercise-01) for the affected
   feature, and vice versa.
10. **Horizon date is set** and in-calendar.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 14/18.

| Dimension                                          | 0                                      | 1                                 | 2                                                                      |
|----------------------------------------------------|----------------------------------------|-----------------------------------|------------------------------------------------------------------------|
| Problem characterised with numbers                 | No baseline                            | Baseline but no target            | Baseline + target + test set + N                                       |
| Candidate approaches enumerated                    | 1 option                               | 2 options                         | 2–4 options incl. "do nothing" / "downgrade"                           |
| Rubric filled by both authors                      | One-sided                              | Filled, large unresolved deltas   | Filled, deltas < 2 or annotated                                        |
| Evidence per score                                 | No evidence                            | Partial                           | Each 3 has a cited artifact                                            |
| Latency / cost quantified                          | None                                   | Hand-wave                         | Measured or back-of-envelope with stated assumptions                   |
| Security surface addressed                         | Not mentioned                          | Mentioned                         | OWASP ML / ATLAS / NIST AI RMF frames mapped to new controls           |
| Recommendation specific                            | Vague                                  | Owner only                        | Owner, milestones, budget, kill criterion                              |
| Reversibility stated                               | Not addressed                          | Mentioned                         | Explicit mechanism + SLA                                               |
| Sign-offs complete                                 | < 3 roles                              | 3–4 roles                         | ≥ 5 roles incl. security and inference                                 |

## 5. Common mistakes

- **Arguing before measuring.** CE thinks "a better prompt would
  fix it"; ML thinks "we need to fine-tune." Without §1's numbers,
  this is religion. Measure first; memo second.
- **Treating fine-tuning as the "serious" solution.** It is often
  the more expensive solution. Context work that reaches the target
  with smaller blast radius wins — a 3 on reversibility beats a 3
  on capability fit when the capability-fit margin is small.
- **Treating context work as "just prompting."** The reverse bias.
  Context changes can introduce injection surface, cache cost
  regressions, and eval regressions. Score them honestly on
  security and cost.
- **Blurring A and B on cost.** A context change is usually cheap
  per iteration; a fine-tune has per-iteration cost PLUS per-training-
  run compute cost PLUS re-eval cost. Make these distinct.
- **Ignoring data readiness.** Fine-tuning without labelled, licensed,
  versioned, lineage-tracked data is a NIST AI RMF **Govern**
  violation and an ATLAS data-poisoning risk. If data isn't ready,
  B's score on data readiness is 0 or 1 — not "we'll label it."
- **No kill criterion.** Open-ended projects on either side become
  sunk-cost monuments. A measurable kill criterion makes the next
  decision mechanical.
- **Skipping security sign-off on fine-tunes.** Training data
  introduces inversion and membership-inference risks (OWASP ML
  ML03 Model Inversion, ML04 Membership Inference). Context memos
  that recommend fine-tuning must route to security.
- **Not linking back to the CDD.** The memo is a decision; the CDD
  is the design. If the memo recommends a context approach, it
  updates the CDD; if a fine-tune, it creates a parallel ML design
  doc. Floating memos rot.
- **Hybrid as a political dodge.** If the hybrid's rubric total is
  not better than at least one single-approach option, call it a
  dodge and pick one.

## 6. References

- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  Grounding for the security-surface row of the rubric (ML01 Input
  Manipulation, ML02 Data Poisoning, ML03 Model Inversion, ML04
  Membership Inference, ML09 Output Integrity). Fine-tuning changes
  which of these are reachable; the memo must note which.
- MITRE ATLAS — `https://atlas.mitre.org/`. ATLAS catalogs
  adversarial techniques for ML systems; the memo's §4 evidence
  for fine-tuning should name the ATLAS technique families that the
  training data / adapter introduces (e.g., data-poisoning
  technique family, model-inversion technique family). For a
  context-engineering-only path, prompt-injection techniques stay
  dominant; for a fine-tuning path, training-time techniques become
  relevant.
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The
  **Govern** function requires documented, accountable decisions
  about how an AI system is built — the memo is precisely that
  artifact for the context-vs-fine-tune axis. **Map** and
  **Measure** functions define the baseline/target discipline of
  §1 and §4.

Companion exercises:

- [[context-design-doc-template-and-review]] (mod-112/exercise-01)
  — the CDD is updated or spawned based on this memo's decision.
- [[code-review-policy-for-context-changes]] (mod-112/exercise-02)
  — governs the Phase 1 context changes if A or C is chosen.
- [[promptfoo-envelope-variant-sweep]] (mod-108/exercise-03) and
  [[ragas-context-metrics-on-one-corpus]] (mod-108/exercise-01) —
  provide the §1 baseline measurements.
- [[cost-latency-quality-trade-off-decision-memo]] (mod-106/
  exercise-04) — adjacent memo shape for cost/latency choices;
  the two memos should not disagree about assumptions.
