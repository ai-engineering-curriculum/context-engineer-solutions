# exercise-02 — Code-Review Policy For Context Changes — Solution

> Reference solution for `mod-112/exercise-02`. The learner authors a
> *code-review policy* that governs day-to-day pull requests which
> touch anything that enters the model's window — prompts, tool
> definitions, retrieval, memory, assemblers, serializers, cache
> boundaries. The policy is the lightweight, per-PR counterpart to the
> Context Design Doc from exercise-01.

## 1. Solution overview

A context design doc (CDD, exercise-01) is for *structural* changes
and runs through a panel. A code-review policy covers *ongoing*
changes — the dozens of smaller PRs that reshape wording, add an
example, tweak a tool description, update a chunking parameter, or
re-order retrieved documents. Without an explicit review policy, two
failure modes dominate:

1. **Silent behavioural drift.** PRs that look like typo fixes
   measurably move eval scores because the model is sensitive to
   whitespace, ordering, and example framing in ways reviewers do not
   intuit. Nobody owns catching this.
2. **Reviewer confusion.** Context PRs are not quite application code
   and not quite prose. Reviewers who are great at reviewing Python
   read a `system.md` diff and either rubber-stamp or complain about
   grammar. Neither is the review this needs.

A code-review policy fixes both by defining:

- **Scope.** Which files/paths are "context changes" and therefore
  governed by this policy.
- **Classes of change.** From trivial (typo in a comment) to
  high-blast-radius (new slot, new trust level, new retrieval
  source). Each class routes to a different reviewer set and gate.
- **Required artifacts.** What the PR must carry (eval numbers,
  envelope diff, trace, screenshots) to be reviewable at all.
- **Reviewer checklist.** A short, concrete list a reviewer walks.
- **Enforcement.** How the policy is implemented in CI and `CODEOWNERS`
  so it cannot be bypassed by convention alone.

This solution gives the full policy document (§2.1), a worked
example PR passing the policy (§2.2), the `CODEOWNERS` / CI pieces
that implement it (§2.3), and the rubric and failure modes (§3–§5).

## 2. Worked answer / implementation

### 2.1 The policy document

```markdown
# Code-Review Policy: Context Changes

Owner:         Context Engineering
Version:       1.0
Last updated:  2026-12-10
Applies to:    All PRs that modify files under the "Context surface"
               (see §1 below).

## §1 Scope — what counts as a "context change"

A PR is a *context change* if it modifies any file in:

- `envelopes/**/*.md`           (system prompts, developer messages, examples)
- `envelopes/**/*.j2`, `*.tmpl` (templates)
- `tools/registry/**`           (tool definitions, descriptions, schemas)
- `retrieval/queries/**`        (query construction, rewrite logic)
- `retrieval/ranking/**`        (ranking, reranker, thresholds)
- `assembly/**`                 (envelope assemblers, serializers)
- `memory/policies/**`          (promotion, retention, read/write rules)
- `cache/boundaries.*`          (cache breakpoint configuration)
- `evals/context/**`            (context-side eval sets, thresholds)

If a PR touches one of these paths it is subject to this policy,
even if the diff is cosmetic. "Cosmetic" is a reviewer decision,
not an author decision; whitespace and ordering are behaviourally
significant.

If a PR touches a file **outside** the above but demonstrably moves
the envelope bytes (e.g., a utility function used by an assembler),
the author is expected to label it `context-change` and route it
through this policy.

## §2 Classes of change

| Class | Examples                                                                                           | Required reviewers (minimum)                                 | Required artifacts                                                                                 | Merge gate                                                              |
|-------|----------------------------------------------------------------------------------------------------|--------------------------------------------------------------|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| C1    | Comment / docstring in a prompt; non-user-facing dev note.                                        | 1 × CE                                                       | None extra.                                                                                       | Normal CI only.                                                         |
| C2    | Prompt wording change inside an existing slot; new/removed example.                                | 2 × CE (one may be Prompt engineer)                          | Envelope diff; context evals re-run (pre-merge).                                                  | CI eval job must pass; no regression > 2 points from baseline.          |
| C3    | Tool description edit; tool argument/schema change.                                                | 2 × CE + 1 × Applied AI/AI eng                               | Envelope diff; tool-definition behavioural-delta eval ([[tool-definition-authoring-...]]).        | CI eval + a tool-call regression test.                                  |
| C4    | Retrieval query construction change; k/threshold change; chunking parameter change.                | 2 × CE + 1 × Retrieval/Data                                  | Envelope diff; retrieval precision/recall before/after on the fixed QA set.                       | CI retrieval eval must not regress; retrieval contract version bumped.  |
| C5    | Assembler, serializer, or cache-breakpoint change; whitespace/ordering change.                     | 2 × CE + 1 × Inference eng                                   | Envelope byte-diff; cache-hit-rate shadow run (if available); per-slot token-count snapshot.      | CI envelope-diff test + inference eng sign-off.                         |
| C6    | New slot; new trust level; new retrieval source; new memory tier; new PII class.                   | **CDD required**; panel sign-off; CE + Security + Retrieval + Inference + ML/Eval. | A Context Design Doc under `cdds/`; eval plan pre-registered; security review notes.             | CDD approved; panel sign-offs recorded; shadow + canary rollout plan.   |
| C7    | Emergency rollback (flip a feature flag / revert last envelope version).                           | 1 × CE on-call (post-merge review mandatory within 24h).     | Incident link; which signal fired.                                                                | Emergency approval; post-mortem link within 72h.                        |

Notes:
- **Default class is the highest the diff touches.** A single PR that
  reorders tool definitions (C3) *and* bumps k (C4) is reviewed as C4.
- **The CDD-required rule (C6) is enforced by `CODEOWNERS`** — see §5.
- **C7 is the only post-merge-review class.** Everything else gates
  pre-merge.

## §3 Required artifacts — what a reviewable PR looks like

Any PR above class C1 MUST include, in the PR description or as
committed files under `prs/<id>/`:

1. **Envelope diff.** The byte-exact before/after of the envelope
   for a canonical request. Produced by:
       python tools/envelope_dump.py --fixture canonical --out prs/<id>/envelope.after.txt
       diff -u prs/<id>/envelope.before.txt prs/<id>/envelope.after.txt
2. **Per-slot token counts**, before and after, by slot name.
3. **Context eval results** for the relevant class:
   - C2 → envelope-variant sweep ([[promptfoo-envelope-variant-sweep]]).
   - C3 → tool behavioural-delta eval
     ([[tool-definition-authoring-with-behavioural-delta]]).
   - C4 → retrieval precision/recall
     ([[ragas-context-metrics-on-one-corpus]]) on a frozen QA set.
   - C5 → cache-hit-rate before/after on a replayed set
     ([[cache-aware-envelope-ordering-rewrite]]).
4. **Trace replay** showing one example request producing the new
   envelope end-to-end (link to trace in Phoenix / OTel backend,
   envelope_version pinned). Required for C3–C6.
5. **Threat note** (one paragraph) if the change could affect the
   injection surface. Required for C3, C4, C6; recommended elsewhere.
6. **Rollback statement.** One line. "`envelope_version` flag, flip to
   previous value, < 2 min" is a pass. "Revert the commit" alone is
   not a pass for C4 or higher.

PRs missing a required artifact are marked **`needs-artifact`** by
CI and cannot be merged. Reviewers should not explain what is
missing; the CI check names the exact file.

## §4 Reviewer checklist

The reviewer walks these items in order. Any `no` is a request for
changes.

**Shape**
- [ ] Is the change in scope for this policy (§1)?
- [ ] Is the class label correct? (If in doubt, pick higher.)
- [ ] Are all §3 artifacts present for that class?

**Envelope**
- [ ] Byte-diff reviewed — no unintended whitespace, ordering, or
      serialization changes outside the author's stated intent.
- [ ] Per-slot token counts: no slot blown past its budget without a
      note; totals within the envelope budget.
- [ ] Cache boundary: if moved, is `cache_control` placement still
      correct? If not moved, is the diff upstream of the breakpoint
      only if intended?

**Behaviour**
- [ ] Context eval present and within threshold.
- [ ] Trace replay shows the expected new behaviour.
- [ ] No regression on tool-usage patterns (C3+).

**Trust & security**
- [ ] If the diff adds content into a slot, is the slot's trust
      class still correct?
- [ ] If the diff widens what an untrusted slot can do (e.g.,
      allow a user string to appear closer to a tool-call block),
      is there a threat note?
- [ ] PII: no new PII fields entering the envelope without the
      PII-class column updated in the CDD and a redaction path.

**Operational**
- [ ] Rollback statement present and actionable.
- [ ] Observability unchanged OR the new fields are listed and
      wired into the dashboard.

**Stylistic (last)**
- [ ] Prompt text reads cleanly; no dangling or self-contradicting
      instructions.
- [ ] Examples are consistent with each other (same persona, same
      format, same altitude).

The checklist is intentionally short. If a reviewer finds themselves
writing a 500-word review comment, the PR is likely C5 or C6 and
belongs in a CDD, not a PR comment thread.

## §5 Enforcement

- **`CODEOWNERS`** maps each path in §1 to the CE team as *required*
  reviewers. Paths under `cdds/**` additionally require Security,
  Retrieval, Inference, ML/Eval approvals — this is what enforces the
  C6 rule mechanically.
- **CI jobs** run on every PR that labels a file in §1:
  - `envelope-diff`: produces the byte diff and attaches it.
  - `context-evals`: runs the eval set routed by the PR's label
    (C2/C3/C4/C5); fails if the artifact is missing or the metric
    regresses past the threshold.
  - `trust-lint`: checks that no untrusted slot carries tokens that
    look like tool-call JSON or policy overrides (simple regex +
    guardrail check).
  - `cache-budget`: computes the new prefix hash and warns if the
    cache-eligible prefix shrank.
- **Branch protection** requires:
  - All required reviewers signed off per §2.
  - All CI jobs green (no override on red evals except by the
    CE lead *and* with a logged justification).
  - Linear history on `main` so envelope changes are bisectable.
- **Audit:** `envelope_version` is emitted into traces and tied to
  the merge commit, so a production regression can be bisected to a
  specific PR without reading git history.

## §6 Exceptions

- **Emergency rollback** (C7): on-call can revert with 1 approver
  and post-merge review within 24h. A revert is itself a C7 PR —
  it does NOT bypass policy, it uses the explicit emergency class.
- **Experimental envelopes** behind a feature flag off in prod:
  may be merged under C2 rules even if structurally C6, as long as
  the flag is default-off and has no traffic. Turning the flag on
  escalates to the appropriate class.
- **Doc-only PRs** that touch `envelopes/**/*.md` to add README/
  comment text: author may label C1 only if `envelope-diff` CI
  reports zero byte changes in the assembled envelope. Otherwise
  it is C2.

## §7 Review cadence and metrics

- Policy re-read every 90 days.
- Metrics tracked quarterly:
  - Share of PRs by class.
  - Share of PRs merged with a regressed metric (should be 0).
  - Time-to-first-review per class.
  - Post-merge rollbacks attributable to a missed policy step.
- The policy is updated when any of those metrics drifts (e.g.,
  >10% of C4 PRs merging with no retrieval eval → tighten CI).
```

### 2.2 Worked example — a passing PR

To show what the policy looks like in practice, below is a condensed
PR that meets the bar for a class C4 change.

```markdown
# PR #4812 — Reduce retrieval k from 10 to 8 for Support Copilot

Class:          C4 (retrieval parameter change)
Labels:         context-change, retrieval
Reviewers:      Pat Rivera (CE), Jo Okoye (CE), Sun Kim (Retrieval/Data)
Linked CDD:     cdds/support-copilot-v1.md (no new slot; §4 param only)

## Summary
Dropping k from 10 to 8 after observing the reranker reliably
discards positions 9–10. Expected effect: ~15% reduction in
retrieved-context tokens with no recall drop.

## Envelope diff
See prs/4812/envelope.{before,after}.txt. Diff summary:
- retrieved_docs slot: −640 tokens (median), −950 (p95).
- Other slots: unchanged bytes.
- `cache_control` marker: position unchanged (still at end of
  style_examples); prefix hash unchanged.

## Per-slot tokens
| Slot             | before p50 | after p50 | before p95 | after p95 |
|------------------|-----------:|----------:|-----------:|----------:|
| retrieved_docs   |       3120 |      2480 |       3480 |      2530 |
| (others)         |   unchanged |

## Retrieval eval (frozen QA, N=50)
| Metric                | baseline | this PR | Δ       |
|-----------------------|---------:|--------:|---------|
| context_precision     |    0.74  |   0.81  |  +0.07  |
| context_recall        |    0.69  |   0.69  |   0.00  |
| context_entity_recall |    0.71  |   0.70  |  −0.01  |

Threshold: no regression > 2 points vs. baseline → PASS.

## Trace replay
Phoenix trace: <link>. envelope_version = 2026-12-10.k8. Shows
8 chunks retrieved, same top-3 ids as k=10 on the sample query.

## Threat note
No change to trust classes or PII flow. Retrieved docs still
semi-trusted, still wrapped in "untrusted content follows"
preamble.

## Rollback
`retrieval_k` is a config value; revert by flipping to previous
value in the config repo. < 2 min.

## Open questions
None.
```

The reviewer walks §4's checklist against the PR; every item
passes; merge is approved.

### 2.3 Implementation — `CODEOWNERS` + CI stub

A minimal `CODEOWNERS` that enforces the §1 scope and the C6 panel
rule:

```text
# .github/CODEOWNERS
envelopes/**         @org/context-eng
tools/registry/**    @org/context-eng @org/applied-ai
retrieval/queries/** @org/context-eng @org/retrieval
retrieval/ranking/** @org/context-eng @org/retrieval
assembly/**          @org/context-eng @org/inference
memory/policies/**   @org/context-eng @org/security
cache/boundaries.*   @org/context-eng @org/inference
evals/context/**     @org/context-eng @org/ml-eval

# CDDs — the C6 rule. Every panel team is listed so each gets review
# requested, but CODEOWNERS alone does NOT require each team to
# approve: GitHub treats all owners on a single line as OR'd
# ("an approval from any of the owners is sufficient"). See
# https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners#codeowners-and-branch-protection.
# Separate enforcement (below) checks each team actually approved.
cdds/**              @org/context-eng @org/security @org/retrieval @org/inference @org/ml-eval @org/product
```

Because CODEOWNERS is OR-semantics per line, the C6 panel rule is
enforced by a CI check that runs on PRs touching `cdds/**` and
fails unless every listed panel team has at least one approving
review. Pseudocode:

```python
# tools/check_panel_approvals.py — invoked by CI on cdds/** PRs.
REQUIRED_TEAMS = [
    "context-eng", "security", "retrieval",
    "inference", "ml-eval", "product",
]
approvals = gh_api(f"repos/{repo}/pulls/{pr}/reviews")
approving_teams = {team_of(r["user"]) for r in approvals if r["state"] == "APPROVED"}
missing = [t for t in REQUIRED_TEAMS if t not in approving_teams]
sys.exit(1 if missing else 0)
```

The equivalent is available as prebuilt GitHub Actions (e.g.
`require-team-approvals`) or as a GitHub Ruleset with
"Require review from Code Owners" plus one required-reviewer slot
*per team* — the point is that panel membership is checked
outside CODEOWNERS, not inferred from it.

A minimal CI job (illustrative; adapt to the project's CI system).
Note that gating on an author-applied `context-change` label would
mean a PR opened without the label skips the whole workflow, and
skipped jobs report success — i.e., silent bypass. Scope is instead
detected from the diff by a `classify` job that always runs; every
downstream job depends on its output and runs iff the diff touched a
§1 path (or `cdds/**` for `panel-approvals`):

```yaml
# .github/workflows/context-policy.yml
name: context-policy
on: [pull_request]
jobs:
  # Always runs. Detects in-scope paths from the diff itself so an
  # author who forgets (or deliberately omits) the `context-change`
  # label still trips the policy. Emits booleans downstream jobs
  # branch on; also auto-applies the label for humans reading the PR.
  classify:
    runs-on: ubuntu-latest
    outputs:
      in_scope:   ${{ steps.detect.outputs.in_scope }}
      touches_cdd: ${{ steps.detect.outputs.touches_cdd }}
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - id: detect
        run: |
          # Diff base..head; match §1 paths exactly.
          CHANGED=$(git diff --name-only \
            ${{ github.event.pull_request.base.sha }}...${{ github.sha }})
          echo "$CHANGED" | grep -Eq \
            '^(envelopes/|tools/registry/|retrieval/queries/|retrieval/ranking/|assembly/|memory/policies/|cache/boundaries\.|evals/context/|cdds/)' \
            && echo "in_scope=true"   >> $GITHUB_OUTPUT \
            || echo "in_scope=false"  >> $GITHUB_OUTPUT
          echo "$CHANGED" | grep -Eq '^cdds/' \
            && echo "touches_cdd=true"  >> $GITHUB_OUTPUT \
            || echo "touches_cdd=false" >> $GITHUB_OUTPUT
      - if: steps.detect.outputs.in_scope == 'true'
        run: gh pr edit ${{ github.event.pull_request.number }} --add-label context-change
        env: { GH_TOKEN: ${{ secrets.GITHUB_TOKEN }} }
  envelope-diff:
    needs: classify
    if: needs.classify.outputs.in_scope == 'true'
    steps:
      - uses: actions/checkout@v4
      - run: python tools/envelope_dump.py --fixture canonical --out out/envelope.after.txt
      - run: python tools/envelope_dump.py --rev ${{ github.event.pull_request.base.sha }} --fixture canonical --out out/envelope.before.txt
      - run: diff -u out/envelope.before.txt out/envelope.after.txt > out/envelope.diff || true
      - uses: actions/upload-artifact@v4
        with: { name: envelope-diff, path: out/ }
  context-evals:
    needs: [classify, envelope-diff]
    if: needs.classify.outputs.in_scope == 'true'
    steps:
      - run: python evals/run.py --class $(python tools/classify_pr.py)
      - run: python evals/enforce_thresholds.py --baseline main --max-regression 2
  trust-lint:
    needs: classify
    if: needs.classify.outputs.in_scope == 'true'
    steps:
      - run: python tools/trust_lint.py --paths envelopes tools/registry
  # C6 panel enforcement — compensates for CODEOWNERS OR-semantics.
  # Only runs when the diff touches cdds/**; when it runs, it fails
  # until every listed panel team has at least one approving review
  # on the PR. In-scope detection comes from `classify`, not from
  # author labels, for the same reason the other jobs do.
  panel-approvals:
    needs: classify
    if: needs.classify.outputs.touches_cdd == 'true'
    steps:
      - uses: actions/checkout@v4
      - run: python tools/check_panel_approvals.py --pr ${{ github.event.pull_request.number }}
```

The point is not that these exact jobs exist in every repo; it is
that *the policy is implemented in CI and CODEOWNERS*, not kept as a
wiki page nobody reads.

## 3. Validation steps

A policy is "done" when all of these hold:

1. **Scope is enumerated by path.** A newcomer can grep `§1` and
   decide, for any PR, whether the policy applies, without judgment.
2. **Classes are mutually exhaustive and have examples.** Every real
   PR the team has merged in the last month can be labelled C1–C7;
   none fall outside the scheme.
3. **Each class names required reviewers AND required artifacts AND
   a merge gate.** Missing any of the three is a half-policy.
4. **The policy is enforced mechanically.** `CODEOWNERS` references
   the §1 paths; at least `envelope-diff` and `context-evals` run
   on labelled PRs. A policy that relies on "reviewers should check"
   decays within a quarter.
5. **Emergency class is present (C7).** A policy with no emergency
   escape is a policy people bypass on bad days.
6. **Rubber-stamp paths are closed.** No class has fewer than 2
   reviewers except C1 and C7.
7. **Reviewer checklist is < 20 items.** Longer checklists are not
   applied in practice.
8. **90-day re-read cadence.** Dated, owned, and scheduled.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 14/18.

| Dimension                                        | 0                                 | 1                                     | 2                                                                      |
|--------------------------------------------------|-----------------------------------|---------------------------------------|------------------------------------------------------------------------|
| Scope enumerated by path                         | Prose only                        | Path list but gaps                    | Path list covers prompts, tools, retrieval, assembly, memory, cache, evals |
| Classes complete and example-driven              | 1–2 classes                       | 3–5 classes                           | 6–7 classes with examples                                              |
| Reviewer set per class                           | Missing                           | Named but not required                | Required via `CODEOWNERS`                                              |
| Required artifacts per class                     | Named but optional                | Partial list                          | Full list, enforced by CI                                              |
| CI enforcement                                   | None                              | One job                               | Envelope-diff + eval + trust-lint                                      |
| Emergency / rollback class                       | None                              | Mentioned                             | Explicit C7 with post-merge review SLA                                 |
| Observability tie-in                             | None                              | Mentioned                             | `envelope_version` in traces + merge-commit link                       |
| Exceptions scoped                                | Loose                             | Named                                 | Named, bounded, with reversion rules                                   |
| Metrics / re-read cadence                        | None                              | Cadence only                          | Cadence + quarterly metrics tracked                                    |

## 5. Common mistakes

- **Reviewer-list only, no artifacts.** "Needs 2 approvals" does not
  constrain quality. The artifacts are what make the review real.
- **No class for structural changes.** When a new slot or new
  retrieval source can land through the same path as a wording tweak,
  design-doc discipline collapses. Keep C6 strict.
- **Trusting labels authors apply.** Authors routinely under-label.
  CI picks the class from the diff (or defaults high); the label is
  advisory.
- **Whitespace / ordering treated as cosmetic.** Model behaviour
  changes with whitespace and ordering. C5 exists for this reason.
- **No `envelope-diff` CI.** Without a byte-level diff, reviewers
  read source-template diffs and miss the compiled change. CI must
  produce the compiled envelope.
- **Over-long reviewer checklists.** A 50-item checklist is skipped.
  The §4 checklist is deliberately < 20 items.
- **Policy without CODEOWNERS.** The policy becomes advisory, which
  means it is ignored during incidents and sprints.
- **No emergency class.** Teams revert through whatever path is
  fastest and stop following the policy under pressure. Build C7 in.
- **Forgetting security on retrieval and tool changes.** A retrieval
  change can introduce a new injection source; a tool-description
  change can widen the authority of a tool. Security should be at
  least suggested on C3/C4, required on C6.
- **"We'll run evals after merge."** Post-merge eval is not an eval
  gate; it is a monitor. Gates run pre-merge.

## 6. References

- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The
  **Govern** function requires documented, accountable change
  processes; **Manage** requires that risks be re-assessed after
  changes. The policy's class table and CI gates implement those
  for context-level changes.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  Input Manipulation (ML01) and Output Integrity (ML09) map onto
  the `trust-lint` CI job and the threat-note requirement for
  C3/C4/C6 PRs.
- MITRE ATLAS — `https://atlas.mitre.org/`. ML supply-chain / data
  poisoning technique families map onto retrieval and tool-change
  review. A retrieval change that widens the index without security
  review is where these techniques become reachable in production.

Companion exercises:

- [[context-design-doc-template-and-review]] (mod-112/exercise-01)
  is the panel-reviewed design doc that governs C6 changes; the
  code-review policy delegates to it instead of re-litigating
  structural changes in a PR thread.
- [[promptfoo-envelope-variant-sweep]] (mod-108/exercise-03) is
  the C2 eval harness.
- [[ragas-context-metrics-on-one-corpus]] (mod-108/exercise-01)
  is the C4 retrieval eval harness.
- [[cache-aware-envelope-ordering-rewrite]] (mod-106/exercise-02)
  defines the cache-hit-rate shadow run referenced in C5.
- [[instrument-one-app-with-otel-genai-conventions]] (mod-111/
  exercise-01) wires `envelope_version` into traces so merges are
  bisectable.
