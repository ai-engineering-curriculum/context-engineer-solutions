# exercise-04 — Cost / Latency / Quality Trade-Off Decision Memo — Solution

> Reference solution for `mod-106/exercise-04`. The learner writes a short
> decision memo that proposes a cost/latency/quality move on one feature,
> traces each option to the token budget sheet from exercise-03, and gets
> a cross-functional sign-off. The memo is the artifact that the inference
> engineer, the retrieval owner, and the product partner initial before a
> live change ships.

## 1. Solution overview

A context-engineering decision memo is not a design doc. It has one
purpose: **make a cost/latency/quality trade clear enough that someone
else can say "yes" without re-doing the analysis.** It must therefore:

1. State the decision and the recommendation in the first paragraph.
2. Enumerate the options considered, including the "do nothing" option.
3. Score each option against three axes — cost, latency, quality —
   with numbers from the budget sheet, not vibes.
4. Name the risks and how each would be caught.
5. Define the metric that will prove the decision was right (or
   wrong), and when to re-read the memo.

This solution gives a fully worked memo for the running example from
exercise-03 (a customer-support copilot), covers the three most-common
trade-off shapes, and provides a rubric for grading a learner's own
memo.

> **The dollar figures in the worked memo are illustrative** — the
> shape of the math is what matters. Populate real numbers from the
> exercise-03 budget sheet, using provider-current pricing.

## 2. Worked answer / implementation

### 2.1 Memo template

```
# Decision Memo: <feature> — <change in one line>

Author: <name>, context engineering
Reviewers: <inference engineer> (required), <retrieval owner>
           (required if retrieval slots move), <product>
Status: proposed | accepted | superseded
Decision window: by YYYY-MM-DD
Memo verified: YYYY-MM-DD (re-read every quarter)

## 1. Recommendation (one paragraph)
We should <do X / not do X> for <feature>. Expected cost delta
<per request: $±X.XX>, latency delta <p95 ±Xms>, quality delta
<eval name>: <±X points>. Risk level: <low|med|high>. We'll verify
with <metric> over <window> and roll back if <criterion>.

## 2. Problem
What forcing function brought this up — a spike in cost, a p95 miss,
a quality regression, a new product requirement. Point to the dashboard
or incident; no "we think we could save money."

## 3. Options
List 3–5 options, including "do nothing" and the obvious rejected
alternative. Each option has:
  - What it changes (envelope reorder, model swap, cache TTL,
    retrieval k, output schema, etc.)
  - Cost delta per request (from budget sheet, warm + cold +
    mixed)
  - Latency delta (p50, p95)
  - Quality delta on the agreed eval
  - Implementation effort
  - Reversibility

## 4. Scoring
One matrix row per option; cost / latency / quality / risk /
effort, scored and totalled.

## 5. Risks and mitigations
Per option, name what would make it wrong and how we would see it.

## 6. Verification plan
The metric, the baseline, the window, the roll-back criterion.
The dashboard this landed on.

## 7. Open questions / parked
What we didn't decide, and under what condition we will revisit.

## 8. Sign-off
<name> — context eng — role
<name> — inference eng — reviewed
<name> — retrieval owner — reviewed (if applicable)
<name> — product — aware
```

### 2.2 Worked memo — "Should we enable Anthropic 1-hour extended cache for the support copilot?"

```
# Decision Memo: Support Copilot — Enable extended cache on the pinned prefix

Author: Pat Rivera, context engineering
Reviewers: Sam Chen (inference), Dana Park (retrieval), J. Lee (product)
Status: proposed
Decision window: by 2026-12-19
Memo verified: 2026-12-09 (re-read 2027-03-09)

## 1. Recommendation
Enable the extended-TTL cache marker on slots 0–2 of the support
copilot envelope (system + tool catalog + product FAQ). Expected
blended cost delta: -$0.0038 / request (-22%). Expected latency
delta: p95 -140 ms on cache-hit turns. Quality delta: 0
(eval unchanged — this is a pure caching change). Risk: medium
(stale FAQ exposure for up to 1 hour between deploys); mitigated
by refreshing on every FAQ-content deploy. Verify over 14 days
with cost_per_request and cache_read_input_tokens from provider
telemetry; roll back if cost_per_request does not fall by ≥10%
blended or if any FAQ-staleness incident is filed.

## 2. Problem
Over the last 28 days:
- blended cost/request on the copilot = $0.017 (budget sheet,
  warm share ≈ 0.6)
- p95 latency = 2100 ms, primarily prefill of the 5000+ token
  cached prefix on cold starts after ~5 minute idle gaps (this
  is the current ephemeral TTL)
- The product FAQ is 3500 tokens, redeployed on average every
  2.4 days (from CI logs).
Users return mid-conversation after short idle gaps; a non-
trivial share of the per-session second turn is currently cold
because the 5-minute cache has expired.

## 3. Options

### Option A — Do nothing
- Cost: 0
- Latency: 0
- Quality: 0
- Effort: 0
- Reversibility: n/a
- Why considered: the cheapest option is always on the slate.

### Option B — Enable extended (1-hour) cache on slots 0–2
- Cost delta per request (blended):
  - Warm turns in the session (hit rate up from ~0.60 to ~0.90
    for slots 0–2 based on session-idle distribution):
    additional read savings on ~30% of previously-cold turns.
  - Write surcharge paid less often (1/hour, not every 5 min of
    idle): write cost falls accordingly.
  - Net blended: ≈ -$0.0038 / request (-22%) — populate exact
    value from the budget sheet (`verified_on`: 2026-12-09).
- Latency delta: p95 -140 ms on the ~30% of turns that now hit
  instead of miss (provider's cache-read prefill is ~10x faster
  than fresh prefill for the same token count).
- Quality delta: 0 (envelope bytes unchanged; same system,
  tools, FAQ).
- Effort: ~1 dev-day to add the extended-TTL marker and wire
  the FAQ-deploy invalidation; no retrieval changes.
- Reversibility: high — flip a config flag to revert to the
  ephemeral marker.

### Option C — Switch provider to the cheapest cached-read rate
- Cost delta: potentially larger savings, see budget sheet
  Scenario B swap-out.
- Latency delta: unknown without a day of A/B traffic.
- Quality delta: non-zero — eval would need to be re-run end to
  end on the alternative model.
- Effort: ~2 weeks (model eval + routing changes + SDK swap +
  telemetry parity).
- Reversibility: medium — rolling back a model swap takes
  deliberate work.
- Why considered: forced slate item; pure cost comparisons
  always include the "swap vendors" option.

### Option D — Shrink the FAQ to < 1500 tokens and drop caching
- Cost delta: ≈ -$0.0022 / request on uncached cost (fewer
  input tokens), but foregoes current cache savings; net
  smaller than B.
- Latency delta: smaller prefill but no cache acceleration.
- Quality delta: -2 to -4 points on the "cites correct policy"
  eval, per a prior shrink experiment (ticket #CX-2117).
- Effort: ~1 week + product review.
- Reversibility: medium — restoring pruned content requires
  re-review.

## 4. Scoring

Scale 0 (bad) — 3 (best); weights in parentheses.

| Option | Cost (3) | Latency (2) | Quality (3) | Risk (2, inverse) | Effort (1, inverse) | Weighted |
|--------|----------|-------------|-------------|-------------------|---------------------|----------|
| A      | 0        | 0           | 2           | 3                 | 3                   | 15       |
| B      | 2        | 2           | 2           | 2                 | 3                   | 23       |
| C      | 3        | 1           | 1           | 1                 | 1                   | 17       |
| D      | 1        | 1           | 0           | 2                 | 2                   | 13       |

Option B wins on blended score.

## 5. Risks and mitigations

- **Stale FAQ served for up to 1 hour.** Risk: user gets the
  wrong policy answer immediately after a FAQ update.
  Mitigation: bust the extended cache on every FAQ-deploy via
  a programmatic invalidation step (document the exact SDK
  call in the runbook).
- **Write surcharge spike on sparse traffic.** Risk: on low-
  traffic hours, the write happens but never amortizes.
  Mitigation: monitor daily blended cost; if it ever exceeds
  the ephemeral-TTL baseline, revert the flag.
- **Side-channel risk from a long-lived prefix.** Risk: the
  cache lifetime is a signal that a given prefix is "popular."
  For this feature the prefix is non-sensitive (product FAQ);
  no mitigation needed. Flag for review when any PII-bearing
  slot gets promoted to extended TTL.
- **Observability drift.** Risk: provider rounds or renames
  the usage-object field we rely on, and the budget sheet
  silently drifts. Mitigation: exercise-03 reconciliation
  runs weekly, not just on memo verification day.

## 6. Verification plan

- Metric: blended cost_per_request (sum over all turns, divided
  by turn count) and p95 latency on cache-hit turns.
- Baseline: 28-day pre-change window.
- Window: 14 days post-enable.
- Dashboard: <link to the context-engineering cost dashboard>.
- Roll-back criteria:
  - cost_per_request does not fall by ≥10% blended, OR
  - any FAQ-staleness incident is filed in the first 14 days,
    OR
  - p95 latency on uncached turns rises by >5% (indicates the
    write surcharge is dominating on cold starts beyond what
    we modeled).

## 7. Open questions / parked

- Should we also move slots 3–4 (user profile + conversation
  history) to a longer TTL? Deferred to the next memo — the
  per-session hit-rate numbers are not yet logged at the
  granularity required; exercise-03 sheet needs a new row
  first.
- Provider swap (Option C) is parked as a standing alternative
  that would be revisited if blended cost rises >50% from the
  baseline.

## 8. Sign-off
Pat Rivera   — context eng     — author
Sam Chen     — inference eng   — reviewed: ok with extended
                                  marker + invalidation hook
Dana Park    — retrieval owner — n/a (no retrieval change)
J. Lee       — product         — aware, confirms FAQ invalidation
                                  runbook is sufficient
```

### 2.3 Where each number came from (map to the budget sheet)

Every quantity in the memo traces to the exercise-03 budget sheet:

| Memo field                                   | Budget sheet source                                                     |
|----------------------------------------------|-------------------------------------------------------------------------|
| Cost delta per request (blended)             | Scenario C (mixed) cost with new hit-rate inputs                        |
| Hit rate change ~0.60 → ~0.90                | Slot-sheet §2.5 — slots 0–2, recomputed with new TTL                    |
| Write surcharge frequency                    | Slot-sheet cache-write column × new TTL                                 |
| p95 latency delta                            | Scenario sheet latency row                                              |
| "Eval unchanged" claim                       | Quality eval (bytes identical pre/post, no envelope content change)     |

If any memo number doesn't trace to a sheet cell, it's a vibe —
remove it or add the cell first.

### 2.4 Three common trade-off shapes (patterns the memo can cover)

1. **Cheaper by caching.** Change: reorder / mark cache boundaries /
   extend TTL. Cost down, latency down on hits, quality unchanged.
   The exercise-04 running example is this shape.
2. **Cheaper by shrinking.** Change: smaller model, smaller
   retrieval k, trimmed system prompt. Cost down, latency down,
   quality *at risk* — must be covered with an eval.
3. **Faster or better by spending.** Change: bigger model, larger
   top-k, more cache storage. Cost up, latency variable (bigger
   model = slower generally; more top-k = more prefill), quality up
   if attribution improves. Memo must prove the quality lift is
   real on the eval, not just visible in cherry-picked outputs.

The memo structure stays the same; only the direction of the deltas
flips.

### 2.5 What the inference engineer wants to see

Sign-off from the inference engineer (role covered more fully in
exercise-05) typically requires:

- Which slots change bytes and which don't.
- Whether cache write-pressure will concentrate during a specific
  hour (e.g., a nightly deploy).
- Any effect on batching or routing policy.
- A roll-back flag they can flip without a redeploy.

Inability to supply any of these is a signal the memo isn't ready
for sign-off.

## 3. Validation steps

A memo is "done" when:

1. **Recommendation fits in one paragraph** and names cost, latency,
   quality deltas plus the roll-back criterion.
2. **Options include "do nothing"** and at least one obvious rejected
   alternative. Memos that reach a single-option recommendation are
   more often "sell the plan" than "weigh the plan."
3. **Every number traces to the budget sheet.** Reviewers can point
   at any dollar figure and get the sheet cell.
4. **Quality claim has an eval name.** "Unchanged" or "+X points on
   <eval name>." A memo that says "quality should be fine" fails.
5. **Roll-back criterion is binary.** "A clear miss on the metric"
   does not work. "cost_per_request does not fall ≥ 10% blended
   over 14 days" works.
6. **Required reviewers initial.** Inference engineering sign-off is
   non-optional for any change that affects routing, batching, or
   cache markers. Retrieval sign-off is required if slot content
   changes.
7. **Verification date set.** A memo without a next re-read date
   decays into folklore.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 12/16.

| Dimension                                   | 0                                   | 1                              | 2                                                                   |
|---------------------------------------------|-------------------------------------|--------------------------------|---------------------------------------------------------------------|
| Recommendation leads the memo               | Buried or missing                   | Present but vague              | One paragraph with cost/latency/quality + roll-back                 |
| Options include "do nothing"                | No                                  | Present but not scored         | Present, scored, and in the matrix                                  |
| Numbers traceable to budget sheet           | Prose only                          | Some linked                    | Every number traces to a cell with `verified_on`                    |
| Quality delta on a named eval               | Vibes                               | Eval named                     | Eval named, baseline + expected delta, regression plan              |
| Risks named and mitigated                   | None or generic                     | Partial                        | Per-option risks + mitigation + detection signal                    |
| Roll-back criterion                         | Missing                             | Soft                           | Binary, time-boxed, metric-based                                    |
| Reviewer sign-off                           | Missing                             | Context-eng only                | Context + inference + retrieval (if applicable) initial              |
| Re-read date set                            | No                                  | Vague ("later")                | Concrete next-review date                                           |

## 5. Common mistakes

- **Selling a decision instead of weighing it.** A memo that lists
  one option and three reasons to approve it is not a memo. The
  "do nothing" row forces a real comparison.
- **Treating quality as "probably fine."** A caching change that
  only reorders bytes is quality-neutral. A content change — fewer
  retrieved docs, different system prompt, smaller model — is not.
  Any of the latter requires the eval name and a pass bar.
- **Missing the inference engineer.** Changes that affect routing,
  batching, model selection, cache markers, or TTL need their
  sign-off. A memo that bypasses this will get rolled back after
  the first on-call page.
- **Latency as a p50 claim.** p50 looks great on every caching
  memo. p95 is where cold starts live and where the actual user
  pain shows up. Report p95 (and tail: p99 if available).
- **"Reversible" claims not matched to runbook.** If reverting the
  change requires a product decision (e.g., restoring deleted FAQ
  content), it is not a config flip. Reversibility goes to medium.
- **Verification plan without a dashboard.** The memo must point at
  the real dashboard where the new metric lives. Otherwise
  verification happens by nobody.
- **Treating cost per token as the whole picture.** Output tokens,
  tail latency, and quality regressions dwarf input-rate savings
  for many apps. The memo must weight them.
- **No re-read date.** The world around the memo (prices, hit
  rates, deploy cadence, model versions) changes faster than most
  memos. Treat the memo like the budget sheet: it has a
  `verified_on` field.

## 6. References

- Anthropic. *Prompt caching* — the Anthropic doc on extended
  cache TTL and the surcharge/discount mechanics used in the
  worked recommendation —
  `https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching`.
- OpenAI. *Prompt caching* —
  `https://platform.openai.com/docs/guides/prompt-caching`.
  Baseline for the "swap providers" option in §2.2.
- Google. *Context caching* —
  `https://ai.google.dev/gemini-api/docs/caching`. Memo must
  include per-hour storage cost when considering this path.
- Anthropic. *Effective context engineering for AI agents.* —
  `https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents`.
  Grounds the "quality unchanged if bytes unchanged" claim in
  §2.3.
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The
  *Govern* function requires decisions of this kind to be
  recorded with attribution, dates, and verification criteria —
  exactly the memo structure above.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  Risks around cached prefixes containing sensitive content
  feed the Risks section when extended TTL is on the table.
- MITRE ATLAS — `https://atlas.mitre.org/`. Techniques for
  resource abuse and model manipulation inform the roll-back
  criteria for memos that lower cost by weakening safeguards.
