# exercise-01 — Read Three Provider Caching Docs and Compare — Solution

> Reference solution for `mod-106/exercise-01`. The learner is asked to read
> three provider prompt-caching docs end to end and produce a structured
> comparison — not to pick a "winner." The deliverable is a comparison
> matrix the team can point at when envelope ordering, routing, or pricing
> decisions come up.

## 1. Solution overview

Every modern frontier provider now ships a prompt-cache mechanism, but they
differ along axes that *directly change envelope design*:

- **Control surface** — is the cache automatic (OpenAI), explicitly marked
  per-block (Anthropic), or explicitly managed as a separate resource
  (Google Gemini)?
- **Match rules** — does a cache hit require an exact prefix match, and in
  what minimum granularity?
- **Scope of what can be cached** — system message only, or system + tools
  + conversation messages + images?
- **Lifetime** — fixed vs configurable TTL, and whether the TTL is paid for
  as storage.
- **Pricing shape** — a read-discount model (cheaper hits, normal writes)
  vs a write-premium model (surcharge on fresh writes, big discount on
  hits), plus any storage line item.
- **Observability** — what the usage object actually reports back so you
  can measure hit rate.

The three providers below are the practical minimum: one automatic, one
explicit-per-block, one explicit-per-resource. Reading all three is what
lets a context engineer say "our envelope must be reordered so the first
*N* tokens are stable" with confidence that the rule applies across
backends, not just the one in current use.

The solution produces: (a) a comparison matrix along seven dimensions,
(b) the practical envelope-ordering implications that follow, and
(c) the rubric for grading a learner's own matrix.

> **Mechanics only, no invented numbers.** Prompt-cache pricing and token
> minimums change often. This solution states mechanisms at claim level
> and links the primary docs for the current numbers. Learners are
> expected to record the specific numbers in their matrix on the date they
> ran the comparison, with a `verified: YYYY-MM-DD` cell so staleness is
> obvious on re-read.

## 2. Worked answer / implementation

### 2.1 The three providers and why

| Provider          | Caching style                               | Representative doc URL                                                      |
|-------------------|---------------------------------------------|-----------------------------------------------------------------------------|
| Anthropic Claude  | Explicit per-block (`cache_control` marker) | `https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching`      |
| OpenAI            | Automatic prefix caching                    | `https://platform.openai.com/docs/guides/prompt-caching`                   |
| Google Gemini     | Explicit cached-resource API                | `https://ai.google.dev/gemini-api/docs/caching`                            |

Pick these three because their *control surfaces are maximally different*.
An alternative set (e.g., Anthropic on AWS Bedrock, Anthropic on Google
Vertex, native Anthropic) would teach you platform differences but not
caching-design differences — the point of the exercise is the latter.

### 2.2 Comparison matrix — seven axes

Fill one row per provider. The cell content here is the *mechanism*
(stable). Learners add a `numbers` sub-row with the current limits and
prices under each cell, timestamped with `verified: YYYY-MM-DD`.

| Axis                                   | Anthropic (`cache_control`)                                                                                  | OpenAI (automatic)                                                                 | Google Gemini (`CachedContent`)                                                                     |
|----------------------------------------|---------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| **1. Control surface**                 | Client marks specific content blocks with `cache_control: { type: "ephemeral" }` (or an extended variant).    | None — the platform caches eligible prefixes automatically.                        | Client creates a `CachedContent` resource (contents + TTL), then references its name in requests.    |
| **2. Match rule**                      | Exact-prefix match up to the marked breakpoint; up to a small fixed number of breakpoints per request.        | Exact prefix match; eligibility and match granularity are documented minimums (e.g., a token floor and step). | Exact match against the referenced cached resource's contents; non-cached contents are appended.     |
| **3. What can be cached**              | System prompt, tool definitions, messages, and (for multimodal models) image/document blocks.                 | The prompt prefix as sent — primarily system + stable instructions + leading messages. | A full content block including instructions, tools, documents — anything attached when the resource is created. |
| **4. Lifetime / TTL**                  | Short-lived by default (ephemeral, ~minutes); optional longer TTL available on some models via a beta header. | Short-lived, platform-managed; no client-tunable TTL.                              | Client-set TTL on resource create; can be updated/extended; resource can be deleted explicitly.      |
| **5. Pricing shape**                   | Cache **writes** priced above normal input; cache **reads** priced well below. No storage line.               | Cached input tokens billed at a reduced rate vs uncached input. No storage line.   | Cached-token reads billed at reduced rate; separate storage charge per hour of TTL × token count.    |
| **6. Observability (usage object)**    | `cache_creation_input_tokens` and `cache_read_input_tokens` returned per response.                            | `prompt_tokens_details.cached_tokens` returned per response.                       | Usage object reports cached vs non-cached token counts; the resource itself is listable/gettable.    |
| **7. Invalidation**                    | Any content change before a breakpoint invalidates the segments at and after that breakpoint.                  | Any prefix change invalidates the match from the first differing token on.          | Updating the referenced resource's contents (via a new create) invalidates old hits; TTL expiry invalidates.  |

Add these two columns to the learner's own ledger entry so staleness is
visible:

- `verified: YYYY-MM-DD` (the date they read the doc).
- `doc_url` (the exact page, not the top-level docs home).

### 2.3 What this comparison *buys* the envelope design

Four concrete behaviors fall out of the matrix. These are the operational
deliverables — writing them down is the point of the exercise, not the
table itself.

1. **Order by stability.** The system prompt, tool definitions, and long
   policy text go **first**. User input and task-specific content go
   **last**. This rule survives all three providers — explicit-breakpoint
   caches need a stable prefix to mark, automatic caches need the stable
   prefix to match, cached-resource APIs materialize it as the resource
   body.
2. **Budget breakpoints like budget calls.** The Anthropic model limits
   explicit breakpoints per request. Choose their location deliberately:
   one at end-of-system, one at end-of-tools, one at end-of-long-document
   context, one at end-of-conversation-history-before-this-turn. Any
   finer granularity burns a breakpoint on noise.
3. **Decide where TTL lives.** With Anthropic/OpenAI, TTL is short and
   implicit — **traffic shape** (requests per minute) determines hit
   rate. With Gemini, TTL is explicit and billed — **retention policy**
   determines cost. Different ops decisions.
4. **Instrument the hit rate.** Every provider returns cached-token
   counts; log them per request with the envelope hash. This is the
   observability metric that proves the design change paid off — see
   exercise-03 for the budget sheet that consumes these numbers.

### 2.4 Convergent vs divergent findings

**Convergent across all three** — bake these into the envelope contract
regardless of provider:

- Prefix stability is the lever; everything else is a knob.
- Cached reads are strictly cheaper than uncached; cache *is* a
  cost-reduction mechanism, not a fancy infra feature.
- Measurable: every provider returns a cached-token count.
- Observable invalidation: any change before the end of a cached segment
  kills it.

**Divergent** — isolate per-provider in code:

- *Who holds the cache* — platform (OpenAI), request header + markers
  (Anthropic), explicit resource (Gemini). This affects the SDK call
  shape, and therefore the context-assembler API.
- *Whether TTL is a dial* — Gemini yes, others mostly no.
- *Whether there's a storage line item* — Gemini yes, others no.
- *What exactly counts as "cacheable content"* — tools-and-images is not
  uniformly supported; verify at the time of integration.

## 3. Validation steps

A learner's comparison is "done" when:

1. **All three providers filled in** across all seven axes, no blank
   cells. "N/A" is permitted only where the mechanism genuinely does not
   exist; it must be annotated.
2. **Links are to the specific doc page**, not the docs home. On re-read
   in six months, the link either still works or is the obvious landing
   point for the renamed page.
3. **Each cell has a `verified: YYYY-MM-DD` note** where it cites a
   specific number (token minimums, TTL, pricing multiplier). If a
   number is missing or unclear in the doc, the cell says "see doc page
   §X; number not stated explicitly" rather than inventing.
4. **Section 2.3 translation exists.** Four concrete envelope-design
   rules, each one traceable to a cell in the matrix. If any rule is
   not traceable, it was invented.
5. **Re-reading check.** Ask the learner to point at one axis and
   explain, in a sentence, how the matrix would change if the team
   switched providers. If they can't, the matrix isn't yet an
   operational artifact.
6. **No invented prices or SLAs.** If a specific price appears, it must
   trace to a provider pricing page cited with a verified date.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 12/16.

| Dimension                                     | 0                                    | 1                                      | 2                                                                   |
|-----------------------------------------------|--------------------------------------|----------------------------------------|---------------------------------------------------------------------|
| Providers chosen have distinct control styles | Three of the same style              | Two different styles                   | Automatic + per-block explicit + per-resource explicit              |
| Matrix completeness                           | ≥ 3 cells blank                      | 1–2 cells blank                        | All seven axes filled for all three providers                       |
| Mechanism vs numbers kept separate            | Numbers mixed into prose, undated    | Numbers mostly flagged                 | Every number has `verified: YYYY-MM-DD`; mechanism prose is numberless |
| Observability axis is concrete                | "Yes/no"                             | Names the field                        | Names the field *and* how it's logged per request                   |
| Envelope-design implications                  | None listed                          | Listed but not traceable               | 3–4 rules each traceable to a specific cell                         |
| Doc links                                     | Missing or top-level                 | Partially specific                     | Each row links the exact doc page                                   |
| Convergent / divergent framing                | Only convergent (or only divergent)  | Both present, imbalanced               | Both present with examples; divergent items flagged as per-provider adapters |
| Honest about gaps                             | Invented numbers or TTLs             | Some "N/A" without explanation         | Every missing cell annotated; nothing invented                      |

## 5. Common mistakes

- **Treating the matrix as the product.** The table is the enabling
  artifact. The product is the four envelope-design rules in §2.3.
- **Comparing prices as if they were apples.** Cached-read discounts,
  cache-write surcharges, and per-hour storage charges are three different
  billing shapes. A naïve "cheapest cached read price wins" ignores two of
  them. Always compute a *cost per 1M effective input tokens at expected
  hit rate* before claiming one is cheaper — see exercise-03.
- **Confusing extended TTL with "persistent memory."** None of these
  caches are a memory store. They are prefix caches with time- or
  reference-bounded lifetime; if the prefix changes, the cache dies.
  Persistent facts belong in the memory tiers from `mod-104`, not here.
- **Assuming automatic caching means "free and effortless."** Automatic
  caching still has a minimum-prefix constraint and still depends on
  stable ordering; unstable envelopes miss just as badly as with an
  explicit API.
- **Inventing minimum token sizes.** The model minimums change per
  model generation. Record the *specific model + date* when you note a
  number; otherwise state the rule qualitatively.
- **Picking three providers with the same control style.** Three
  automatic-caching providers teach the learner nothing about explicit
  control.
- **Skipping Gemini's storage line item.** The storage charge changes
  break-even math entirely — a cache that saves on reads but costs more
  in idle storage than it ever amortizes is a loss. The matrix must make
  this visible.

## 6. References

- Anthropic. *Prompt caching.* Build-with-Claude documentation —
  `https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching`.
- OpenAI. *Prompt caching.* Platform documentation —
  `https://platform.openai.com/docs/guides/prompt-caching`.
- Google. *Context caching.* Gemini API documentation —
  `https://ai.google.dev/gemini-api/docs/caching`.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`. The
  cache boundary is also a trust boundary: content promoted into a cached
  system prefix is pinned for every subsequent read, so injection via
  retrieved content (see `mod-109`) must be fenced *before* it enters a
  cached segment.
- MITRE ATLAS — `https://atlas.mitre.org/`. The techniques for *LLM
  Prompt Injection* and *LLM Data Leakage* inform the §2.3 rule to keep
  user input out of cached prefixes.
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The *Measure*
  function requires per-request hit-rate logging; the *Govern* function
  requires knowing which provider holds a cached copy of policy text and
  for how long.
