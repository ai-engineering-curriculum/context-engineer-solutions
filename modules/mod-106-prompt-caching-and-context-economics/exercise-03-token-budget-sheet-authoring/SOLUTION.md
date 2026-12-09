# exercise-03 — Token Budget Sheet Authoring — Solution

> Reference solution for `mod-106/exercise-03`. The learner builds a
> **token budget sheet** for one feature's envelope that models cost,
> latency, and cache behavior on realistic traffic — not a worst-case
> back-of-envelope. The sheet is the artifact that gets reviewed in
> design review and re-checked quarterly.

## 1. Solution overview

A budget sheet turns "the prompt is too big" from an opinion into a
number. The sheet must answer three questions:

1. **Per request, how many tokens go into each slot** (cold vs warm —
   cold is a cache miss, warm is a cache hit)?
2. **What does that cost and how long does it take** at the current
   provider's pricing/latency curve, as a function of cache hit rate?
3. **What assumption would have to break** for the sheet to be wrong —
   i.e., what to re-measure when traffic shape changes?

The deliverable is a single sheet (literally a CSV / spreadsheet) with
**two tabs**:

- **Slot sheet** — one row per envelope slot. Columns: typical tokens,
  stability (can it be cached), cold cost, warm cost, warm share.
- **Scenario sheet** — three columns for realistic request shapes
  (cold start, warm steady state, mixed). Rows: total input tokens,
  tokens billed as cache write, tokens billed as cache read, output
  tokens, total $/req, p95 latency, assumptions.

This solution gives a fully worked example, keeps every numeric input
flagged as an **assumption** the learner must verify, and provides the
rubric for grading a learner's own sheet.

> **Numbers in this solution are illustrative, not pricing.** Use them
> to see the *shape* of the math; refresh them against current
> provider pricing before trusting a dollar figure.

## 2. Worked answer / implementation

### 2.1 The feature we're sheeting

Treat as the running example: a *customer-support copilot* that handles
inbound questions. One session = one user + one conversation across a
day. Typical envelope slots (from `mod-102` + exercise-02 of this
module):

| Slot # | Name                       | Stability class      |
|--------|----------------------------|----------------------|
| 0      | System prompt + style      | Pinned (per-deploy)  |
| 1      | Tool catalog               | Pinned               |
| 2      | Product FAQ (shared)       | Pinned               |
| 3      | User profile               | Per user, per session |
| 4      | Conversation history       | Per session, grows   |
| 5      | Retrieved snippets (top-k) | Per turn             |
| 6      | Date + request IDs         | Per turn             |
| 7      | User turn                  | Per turn             |
| 8      | Task + output schema       | Pinned               |

### 2.2 Slot sheet (worked CSV)

Values below are the example app's assumptions. Replace with your own on
day one; keep the shape.

```
slot,name,typical_tokens,stability,can_cache,note
0,system_prompt,900,pinned,yes,static text
1,tool_catalog,600,pinned,yes,canonical JSON; see exercise-02
2,product_faq,3500,pinned,yes,one shared doc; refreshed on deploy
3,user_profile,200,per_user_session,yes,content-addressed hash
4,conversation_history,0-2000,per_session_growing,yes,grows with turn index
5,retrieved_snippets,1200,per_turn,no,ordered deterministically but set changes each turn
6,date_and_request_ids,30,per_turn,no,volatile
7,user_turn,120,per_turn,no,user-controlled
8,task_and_schema,150,pinned,yes,pinned but tiny
output,model_reply,250,n/a,n/a,assumed average
```

Two columns the learner also records (not shown above because they
depend on the provider):

- `cache_write_multiplier` — total rate for first-time writes relative
  to the normal input rate. Anthropic charges a surcharge over base
  input (e.g. 1.25); OpenAI's automatic caching applies no write
  surcharge, so writes still bill at the normal input rate (1.0). Keep
  this as a total multiplier, not an "extra on top," so the formula in
  §2.3 does not accidentally zero out normal input cost for providers
  with no write surcharge.
- `cache_read_multiplier` — rate for cached reads relative to the
  normal input rate (all three providers discount reads; look up the
  current number).

### 2.3 Scenario sheet — three traffic shapes

For each scenario, compute:

- `input_tokens_total` — sum of slot token counts the request actually
  sends.
- `cache_write_tokens` — tokens in slots that are being newly cached
  this request (cold).
- `cache_read_tokens` — tokens in slots the provider matches from
  cache.
- `fresh_input_tokens` — slots that cannot be cached, every request
  (date, user turn, retrieval this turn).
- `output_tokens` — the model's reply (from the slot sheet).

Then:

```
cost_req = (fresh_input_tokens * price_input
          + cache_write_tokens * price_input * cache_write_multiplier
          + cache_read_tokens  * price_input * cache_read_multiplier
          + output_tokens      * price_output)
```

#### Scenario A — cold (first request after a cache-miss window)

Assumptions (example):
- Slots 0+1+2+3+4 are being written to the cache this turn. The last
  breakpoint sits at end-of-slot-4 (exercise-02 §2.2), so anything
  below it isn't part of the cached prefix even on a cold request.
- Slots 5+6+7+8 are fresh. Slot 8 is pinned content, but because it
  sits below the last breakpoint it can't be cached without reordering
  the envelope — the Anthropic prefix-checking rules only write up to
  the marked block.

Token accounting with slot sheet values:
- `cache_write_tokens  = 900 + 600 + 3500 + 200 + 0 = 5200`
  (conversation history empty at first turn)
- `fresh_input_tokens  = 1200 + 30 + 120 + 150 = 1500`
- `output_tokens       = 250`

Shape of cost (one Anthropic-style illustration; verify with current
pricing):
- If cache writes carry a ~25% surcharge over normal input and reads
  carry a ~90% discount, the first turn pays the surcharge on 5200
  tokens plus full price on 1500 tokens plus output. There is **no
  read discount yet** because the cache is just being created.

Expected observability per request (from exercise-01):
- `cache_creation_input_tokens ≈ 5200`
- `cache_read_input_tokens ≈ 0`

#### Scenario B — warm steady state (user mid-conversation, cache hot)

Assumptions:
- Slots 0+1+2+3 hit the cache (long-lived prefix).
- Slot 4 hits the per-session cache up to the pre-turn-history
  breakpoint (exercise-02 breakpoint B).
- Slots 5+6+7+8 are fresh — except 8 which is pinned but *sits below*
  the volatile slots and therefore can't be cached without reordering.

Token accounting (with history grown to ~1500 tokens):
- `cache_read_tokens  = 900 + 600 + 3500 + 200 + 1500 = 6700`
- `fresh_input_tokens = 1200 + 30 + 120 + 150 = 1500`
- `output_tokens      = 250`

Expected observability:
- `cache_read_input_tokens ≈ 6700`
- `cache_creation_input_tokens ≈ 0`

The cost per request in B is dramatically lower than A because 6700
tokens are billed at the read rate rather than the full input rate.
That delta — and the hit rate that gets you into B — is the entire
economic argument for caching.

#### Scenario C — mixed (50% warm, 50% cold)

For planning, assume half of production traffic is in scenario A and
half in B over a representative window (verify by sampling your
production logs).

```
cost_per_req_mixed = 0.5 * cost_A + 0.5 * cost_B
```

This is the number that goes into the capacity/pricing model. Reporting
only B is dishonest marketing; reporting only A is defeatist.

### 2.4 Latency row

Latency is dominated by:

- **Prefill** of uncached input — scales with `fresh_input_tokens`
  plus any cache *writes*.
- **Cache reads** — much cheaper than re-prefilling, but not free.
- **Decode** — scales with `output_tokens`.

Record p50 and p95 from your provider's dashboard or your own tracing
(OpenTelemetry GenAI conventions, `mod-111`). Do not estimate from the
docs — provider latency changes with their own load.

For the three scenarios, p95 ordering is typically A > C > B. If your
measurements show B ≥ A, either the cache isn't hitting (check
`cache_read_input_tokens`) or your envelope changed between runs.

### 2.5 Hit rate as a function of traffic shape

The *minimum* ingredient for a sheet-based decision is an estimate of
hit rate per slot. For the running example:

- Slot 0 (system): hit rate ≈ (sessions after deploy / all sessions).
  Approaches 1 between deploys.
- Slot 1 (tools): same as slot 0, assuming tool catalog is pinned.
- Slot 2 (FAQ): same as slots 0–1 if refreshed only on deploy. If the
  FAQ changes mid-day via some ETL job, hit rate collapses — model it
  with the ETL cadence.
- Slot 3 (profile): hit rate ≈ (sessions with ≥ 2 turns within the
  cache TTL) / all sessions.
- Slot 4 (history): ≈ hit rate of slot 3 × fraction of turns that are
  not the first turn.
- Slots 5–7: always 0.
- Slot 8: cacheable in principle; realized hit rate depends on whether
  the envelope places it above the per-turn volatile slots.

### 2.6 The sheet's "assumptions" section

Every budget sheet ends with a short block of assumptions, each
timestamped. On every review, the reviewer's job is to pick an
assumption that's probably stale.

```
assumption,source,value,verified_on
price_input_per_1k,provider pricing page,<value>,YYYY-MM-DD
price_output_per_1k,provider pricing page,<value>,YYYY-MM-DD
cache_write_multiplier,provider pricing page,<value>,YYYY-MM-DD
cache_read_multiplier,provider pricing page,<value>,YYYY-MM-DD
cache_ttl_minutes,provider doc,<value>,YYYY-MM-DD
avg_turns_per_session,production log sample,<value>,YYYY-MM-DD
fraction_sessions_multiturn,production log sample,<value>,YYYY-MM-DD
expected_warm_fraction,derived (0.5 example),N/A,N/A
```

A sheet without a `verified_on` column is not a budget — it's a wish.

### 2.7 One-page summary the sheet produces

The reader of the sheet sees three deliverables:

1. **Cost per request** at the current cache hit rate.
2. **Cost if cache went to zero** (worst-case) and **cost at 100%
   warm** (best-case). The real operating point is between these; the
   sheet draws the bounds.
3. **The top three assumptions** whose change would move the cost by
   > 10%. For most apps these are: hit rate on slot 2 (FAQ), output
   token length, and provider pricing.

### 2.8 Decision prompts that only the sheet can answer

Hard questions a budget sheet makes answerable (and that `mod-106`
exercise-04 reuses):

- "Is a 1-hour extended cache worth it?" — compute cost with the
  short-TTL hit rate vs the long-TTL hit rate × the write-surcharge
  frequency. If sessions span > 5 minutes and your deploy cadence is
  daily, extended TTL usually wins — verify with the sheet.
- "Should we switch providers?" — populate the sheet twice, one per
  provider, same slot sheet, provider-specific multipliers. Cost per
  request is directly comparable.
- "Can we afford to add a 2k-token policy block?" — add a row to the
  slot sheet; recompute; the delta is the honest answer.
- "What's the break-even cache hit rate?" — set
  `cost_warm = cost_cold` and solve for hit rate; anything above is a
  savings, anything below is a regression. Note that this neglects
  latency wins; for latency-sensitive features the hit-rate threshold
  is lower.

## 3. Validation steps

A budget sheet is "done" when:

1. **Slot sheet covers every slot** the envelope actually ships, and
   its `typical_tokens` match a measured sample (not an estimate).
   Validate with 20 real requests: for each, tokenize and compare to
   the sheet value. Mean within ±10%.
2. **Scenario cost formula reconciles** with provider usage objects.
   Pick 20 requests; for each, compute predicted cost from the sheet
   using `cache_creation_input_tokens` and `cache_read_input_tokens`
   returned by the provider, then compare to the provider's invoice
   line for those requests. Match within rounding.
3. **Hit rate estimates are grounded.** For each cacheable slot, cite
   the production log query (or sample) that produced the number. If
   the number is "we think," rerun the measurement before trusting
   the sheet.
4. **`verified_on` present** for every assumption. No undated numbers.
5. **Bounds are explicit.** The sheet reports cost at 0% warm and 100%
   warm as bookends, and the mixed-scenario C estimate between them.
6. **Changing one assumption changes the output in the obvious
   direction.** Set `cache_read_multiplier = 1.0` and confirm cost
   rises back to the uncached baseline. If not, the formula is wrong.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 12/16.

| Dimension                                       | 0                                   | 1                                 | 2                                                                            |
|-------------------------------------------------|-------------------------------------|-----------------------------------|------------------------------------------------------------------------------|
| Slot sheet completeness                         | Missing slots                       | All slots listed                  | All slots listed with stability class *and* measured typical tokens          |
| Cost formula separates writes / reads / fresh   | One flat input rate                 | Partial                           | Three distinct terms matching provider usage fields                          |
| Scenario coverage                               | Only one scenario                   | Cold + warm                       | Cold + warm + mixed, with measured mix fraction                              |
| Latency row present                             | Not covered                         | Mentioned qualitatively           | p50 and p95 for each scenario, from real traces                              |
| Hit rate per cacheable slot                     | Global guess                        | Per slot, but unsourced            | Per slot, each number traceable to a log query                               |
| Assumptions timestamped                         | No dates                            | Some dated                        | Every number has `verified_on`                                               |
| Reconciles with provider billing                | Not checked                         | Spot-checked                      | 20-request reconciliation within rounding                                    |
| Bounds + sensitivity                            | Point estimate only                 | Includes 0% and 100% warm bounds  | Bounds *and* ranked top-3 assumptions by $$ sensitivity                      |

## 5. Common mistakes

- **Estimating tokens by character count.** Rough proxies drift by
  model. Use the provider's tokenizer. For OpenAI, use `tiktoken` for
  the matching encoding; for Anthropic, use the SDK's token counting
  endpoint; for Gemini, use the SDK's `countTokens` method. Record
  the method you used.
- **Double-counting cache writes.** On the warm scenario, slots 0–4
  should appear as reads, not writes. Confusing the two inflates the
  warm cost estimate.
- **Reporting only steady state.** A deploy that resets the cache
  means every session's first request pays scenario A. If the
  deploy cadence is daily and median sessions have 3 turns, 33% of
  turns are cold — the sheet must say so.
- **Ignoring output tokens.** For many apps, output tokens dominate
  cost and caching the input doesn't help with that. The sheet must
  track both.
- **Ignoring storage (Gemini).** On the explicit-cache path, the
  per-hour × token storage line can outweigh the read savings if the
  cache sits mostly idle. Add a `cache_storage_cost_per_hour` row
  for providers that bill it.
- **Treating hit rate as a constant.** Hit rate varies by hour of
  day, deploy, and user segment. Report it as a distribution for the
  busy-hour and off-peak windows.
- **Skipping reconciliation.** A sheet that predicts $X/req and an
  invoice that says $3X is not a budget — it's fiction. Reconcile.
- **Burying assumptions in prose.** The assumptions block exists so
  the reviewer can challenge each number without reading paragraphs.
  Keep it a table.

## 6. References

- Anthropic. *Prompt caching.* —
  `https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching`.
  Source for `cache_creation_input_tokens` and
  `cache_read_input_tokens` used in §2.3's accounting.
- OpenAI. *Prompt caching.* —
  `https://platform.openai.com/docs/guides/prompt-caching`. Source
  for the `prompt_tokens_details.cached_tokens` field used to
  reconcile scenario B.
- Google. *Context caching.* Gemini API documentation —
  `https://ai.google.dev/gemini-api/docs/caching`. Source for the
  storage-hour pricing term that appears for the explicit-cache
  path only.
- Anthropic. *Effective context engineering for AI agents.* —
  `https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents`.
  Motivates keeping the budget sheet's slot inventory narrow —
  larger prompts are not better, and caching does not make them
  free.
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The
  *Measure* function requires an auditable record of cost and
  latency per feature; the budget sheet *is* that record for the
  context component.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  The sheet's slot boundaries (what sits above vs below a cache
  breakpoint) are also security boundaries; cost modeling and risk
  modeling share the same partition.
- MITRE ATLAS — `https://atlas.mitre.org/`. Techniques around model
  resource abuse motivate the per-request cost cap decisions that
  the budget sheet enables.
