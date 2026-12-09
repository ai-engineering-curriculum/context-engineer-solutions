# exercise-02 — Cache-Aware Envelope Ordering Rewrite — Solution

> Reference solution for `mod-106/exercise-02`. The learner is given a
> working envelope that *ignores* cache behavior and is asked to rewrite
> it so cache hits are maximized across normal traffic — without changing
> what the model is allowed to see or reason about.

## 2. 1. Solution overview

Prompt caches are **prefix caches**. A hit happens only when the bytes up
to the cached boundary are byte-identical to a previous request. This
single property dictates every rewrite rule in this exercise:

1. **Stable slots first, volatile slots last.** The system prompt, tool
   definitions, long policy text, and long shared documents must precede
   per-user and per-turn content.
2. **Monotonic order within a slot.** Inside each slot, items must be in
   a deterministic order (sorted keys, canonical JSON) so the bytes match
   across requests that carry the same logical content.
3. **Cache boundaries at semantic seams, not arbitrary byte offsets.**
   Breakpoints go at the end of *system*, end of *tools*, end of *stable
   context*, and end of *history-before-this-turn* — not at every
   paragraph.
4. **Keep the cached segments under reuse pressure.** A segment that
   changes every call is worse than useless once you're paying a cache-
   write premium (Anthropic) or carrying storage (Gemini). If a segment
   isn't reused, don't mark it.

This solution rewrites a representative "day-one" envelope that violates
all four rules into a cache-aware form that honors them, annotates the
moves, and provides a rubric for grading a learner's own rewrite.

## 2. Worked answer / implementation

### 2.1 The before envelope — what we're fixing

```
[system]
Today is {{ today_iso }}. You are an assistant for ACME Corp. Follow the
style guide below. ... (3,000 tokens of policy, style guide, ontology)

[conversation history]
(up to 20 prior turns — may be truncated; summarizer sometimes runs,
sometimes not; order depends on retrieval score)

[retrieved documents]
(top-k from vector search; order = similarity score, descending)

[tools]
{{ tool_catalog_json }}  # fields serialized via Python dict order

[user]
{{ latest_user_turn }}

[task]
"Answer the user. If you lack info, ask a clarifying question."
```

Why this misses every cache:

- **`today_iso` first.** A field that *always changes* sits at the top.
  Every subsequent byte is invalidated at midnight.
- **Tools after conversation.** The tool catalog is stable; the
  conversation is not. Any history edit invalidates the tool prefix.
- **Retrieval ordered by similarity.** Same documents, different order
  → different bytes → cache miss.
- **Non-canonical JSON.** `dict` iteration order (fine in modern Python
  but set-ordered or human-edited fields drift) + whitespace drift kill
  byte matching.
- **No breakpoints declared.** Even if we switched to Anthropic's
  `cache_control`, we'd have nothing to mark.

### 2.2 The after envelope — stability first, volatility last

Target order (top to bottom):

```
[slot 0 — pinned system (immutable across the deploy)]
System prompt + style guide + ontology.
NO dynamic fields. Date/time injected later, NOT here.

[slot 1 — tool catalog]
Tool definitions serialized with canonical JSON
(sort_keys=True, separators=(",", ":"), no trailing whitespace).

[slot 2 — stable shared context]
Policy text, long docs shared across many users/sessions
(e.g., product FAQ, legal boilerplate). Content-addressed:
each doc is prefixed with a short header that includes its hash;
docs are concatenated in hash-sorted order.

===== CACHE BREAKPOINT A =====  (end of long-lived prefix)

[slot 3 — tenant / user profile]
Content that is stable per user over the current session
(role, timezone, locale, feature flags).

[slot 4 — conversation history before this turn]
All completed turns, in chronological order. Summaries, if any,
are deterministic (same input → same summary string).

===== CACHE BREAKPOINT B =====  (end of history up to this turn)

[slot 5 — retrieved documents for this turn]
Top-k retrieved snippets, ordered by (doc_id, chunk_id), NOT score.
A one-line header per snippet names the source and offset.

[slot 6 — ephemeral runtime facts]
Today's date, current time, request-scoped IDs.

[slot 7 — the current user turn]
The user's latest message.

[slot 8 — task / output contract]
Instruction + output schema. Kept short; stable per task type.
```

Why this works:

- **Monotonic staleness.** Each slot is at least as stable as the slot
  above it. A change in slot 5 (retrieved docs this turn) does not
  invalidate the cached bytes of slot 0–4 above it.
- **Two breakpoints are enough.** Breakpoint A cuts the per-deploy
  prefix; breakpoint B cuts the per-session prefix. Finer breakpoints
  would burn Anthropic's limited budget on content that re-invalidates
  together anyway.
- **Canonical serialization.** `json.dumps(obj, sort_keys=True,
  separators=(",", ":"))` is the minimum. For tool catalogs, also strip
  trailing whitespace and normalize description line endings to `\n`.
- **Retrieval is content-ordered, not score-ordered.** Score fluctuates
  across equivalent retrievals. Ordering by `(doc_id, chunk_id)` gives
  byte-identical output whenever the *set* of retrieved chunks is the
  same, even if their relative scores jittered.
- **Date moved to slot 6.** A one-line "Today is 2026-12-09" injected
  immediately above the user turn costs the cache one turn's worth of
  bytes, not the whole system prefix.

### 2.3 Anthropic-flavored sketch (per-block `cache_control`)

Explicit markers at the two breakpoints, using the ephemeral cache type.
This example keeps vendor-neutral by using plain dicts; the production
call would pass these to the SDK.

```python
def build_request(slot0, slot1, slot2, slot3, slot4_turns, slot5, slot6, slot7, slot8):
    system_blocks = [
        {"type": "text", "text": slot0},                         # pinned
        {"type": "text", "text": slot1},                         # tool catalog (if system)
        {"type": "text", "text": slot2,
         "cache_control": {"type": "ephemeral"}},                # end of long-lived prefix
    ]
    # If the provider supports an extended TTL and this prefix is reused
    # across many sessions, promote slot2's cache_control to the extended
    # variant via the provider's documented option.
    #
    # slot4_turns is the list of completed turns (each already serialized
    # to a canonical string). Emit one text block per turn so that
    # appending a new turn next request is purely additive — the
    # cache_control marker on the most recent completed turn still lands
    # on an existing block boundary, which is what Anthropic's
    # prefix-checking requires to find the prior cache entry.
    history_blocks = [
        {"type": "text", "text": turn} for turn in slot4_turns[:-1]
    ]
    if slot4_turns:
        history_blocks.append(
            {"type": "text", "text": slot4_turns[-1],
             "cache_control": {"type": "ephemeral"}},             # end of pre-turn history
        )
    messages = [
        {"role": "user", "content": [
            {"type": "text", "text": slot3},                     # per-user stable
            *history_blocks,
            {"type": "text", "text": slot5},                     # retrieved docs
            {"type": "text", "text": slot6},                     # today's date
            {"type": "text", "text": slot7},                     # user turn
            {"type": "text", "text": slot8},                     # task / schema
        ]},
    ]
    return {"system": system_blocks, "messages": messages}
```

### 2.4 OpenAI-flavored sketch (automatic caching)

OpenAI doesn't accept per-block markers; the same envelope shape wins by
making the *leading prefix* stable and long. The reorder itself is the
change. For an automatic cache to engage:

- The combined slots 0 + 1 + 2 must reliably exceed the platform's
  documented minimum-prefix threshold for your model (verify the current
  number in the OpenAI docs).
- The byte content up to the end of slot 4 must match prior requests in
  the same session — same user, same history, same canonical
  serialization.

Nothing else changes about the call. The envelope *shape* carries the
design; the lack of markers is a feature of the backend, not a reason to
reorder things differently.

### 2.5 Gemini-flavored sketch (`CachedContent` resource)

For the Gemini explicit-cache path, slots 0–2 become the body of a
`CachedContent` resource that's created once per deploy (plus whenever
slot 2 changes), with a TTL matched to the deploy's reuse window.
Subsequent requests reference the resource by name and attach only slots
3–8 as live content.

Key implication: the "end of cached prefix" is not a breakpoint marker
inside a single request — it is the boundary between "contents in the
cached resource" and "contents attached per request." The envelope
ordering rule (stable first, volatile last) is the same; the mechanics
differ.

### 2.6 Validation that the rewrite actually helps

After rewriting, run a controlled before/after comparison on real traffic
replays (not a synthetic benchmark):

1. Capture 100 real requests from the "before" implementation. Record
   the full prompt bytes.
2. Replay those 100 requests, unchanged inputs, through the "after"
   assembler.
3. Compare the two runs on:
   - Cache hit rate (from each provider's usage object — see
     exercise-01's observability axis).
   - Cost per request (uncached-input tokens × rate + cache-read tokens
     × rate + cache-write tokens × rate + output tokens × rate).
   - End-to-end latency (p50, p95).
   - Output quality on your task-specific eval — the rewrite must not
     move it (regression test).
4. Report deltas with confidence intervals. Do **not** report a single
   percent gain from a 3-request spot check.

### 2.7 The rewrite checklist as a one-page rule

Pin this at the top of the context-assembler module:

1. Move every field whose value changes per request out of slot 0.
2. Serialize tool definitions with `sort_keys=True` canonical JSON.
3. Order retrieved snippets by `(doc_id, chunk_id)`, not by score.
4. Place today's date and request-scoped IDs immediately above the
   user turn, not above the system prompt.
5. Declare at most two cache breakpoints (if the provider supports
   them): end-of-deploy-prefix, end-of-pre-turn-history.
6. Canonicalize summaries so "same conversation so far" → same string.
7. If a segment isn't reused across ≥ ~5 requests on your traffic shape,
   don't mark it — you'll pay the write premium with no amortization.

## 3. Validation steps

A rewrite passes when all of these hold:

1. **Diff the two envelopes.** Confirm every slot's position changed as
   described in §2.2. Any unmoved volatile slot (date, request id,
   score-ordered retrieval) is a bug.
2. **Hash-stability test.** For a fixed (user, conversation, retrieval
   set), generate the envelope twice and `sha256` the bytes. They MUST
   match. If not, there is a non-determinism in serialization —
   canonical JSON, sorted keys, or summary determinism is broken.
3. **Breakpoint budget check.** Count declared breakpoints. ≤ 2 is
   recommended for the two-cut design; providers with a hard limit
   (Anthropic) must not exceed their documented maximum.
4. **Replay comparison.** Run §2.6. Record (hit rate, cost/req, p95
   latency, eval score) before and after. The rewrite is successful if
   hit rate rises materially *without* eval-score regression.
5. **Traffic-shape sanity.** For sessions with < ~5 reuse, verify the
   rewrite doesn't *increase* cost by burning cache-write premiums. If
   it does, drop the per-session breakpoint (B) and keep only A.
6. **Security seam check.** Confirm that no user-controlled text (tool
   output included) ends up above breakpoint A. If a user can influence
   the cached prefix, they can both pollute it (`mod-109`) and probe
   its lifetime via cache-hit-timing side channels.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 12/16.

| Dimension                                        | 0                                           | 1                                     | 2                                                                     |
|--------------------------------------------------|---------------------------------------------|---------------------------------------|-----------------------------------------------------------------------|
| Volatile fields below stable fields              | Date/user/task mixed into system            | Mostly moved                          | All volatile slots sit below all stable slots                         |
| Canonical serialization                          | Default `json.dumps`                        | Partial (keys sorted only)            | `sort_keys=True`, fixed separators, normalized whitespace, hash-stable |
| Retrieval ordering is deterministic              | Order = score                               | Order = score with tie-break          | Order = `(doc_id, chunk_id)`; set-equivalent inputs produce identical bytes |
| Breakpoints are semantic                         | Breakpoints at arbitrary offsets or missing | 1 breakpoint, well-placed             | 2 breakpoints: end-of-deploy-prefix and end-of-pre-turn-history       |
| Budget vs reuse                                  | Breakpoints on single-use content           | Mostly matched                        | No breakpoint marks content with < ~5 reuse on expected traffic       |
| Provider-specific mechanics                      | One backend only                            | Two covered                           | Explicit mapping for ≥ 3 providers from exercise-01                   |
| Replay-based validation                          | No measurement                              | Synthetic benchmark                   | Real traffic replay, hit rate + cost + latency + eval reported        |
| Security seam                                    | User-controlled text above breakpoint A     | Mixed                                 | User-controlled text strictly below breakpoint B                      |

## 5. Common mistakes

- **Putting `today_iso` in the system prompt.** This single line costs
  the entire system cache every midnight.
- **Marking a cache breakpoint on every slot.** Either the provider
  rejects it (Anthropic's breakpoint limit) or the write premium
  eats the gain. Two breakpoints are usually right; three is
  defensible; four is almost always wrong.
- **Ordering retrieval by score.** Vector-search scores are
  non-deterministic across minor index changes. Byte-stable envelopes
  require content-deterministic ordering.
- **Summaries that aren't deterministic.** If your summarizer uses
  sampling or a changing summarizer prompt, "same conversation so far"
  produces different strings on different days, and the cached
  pre-turn-history prefix never hits.
- **Canonicalizing *inside* the model prompt only.** If tool metadata
  is produced by one layer and user data by another, both must
  canonicalize or the concat drifts. Canonical JSON must be enforced at
  every boundary.
- **Treating the rewrite as free.** For traffic with low reuse per
  (user, session), prefix caching doesn't amortize the write premium
  (Anthropic) or the storage line (Gemini). Measure, don't assume.
- **Allowing user input above the top breakpoint.** This is both a
  caching bug (every request invalidates) and a security bug (a
  prompt-injection string gets pinned into a long-lived prefix). The
  §2.2 ordering is also the §3 security seam.
- **Treating envelope and model-call separately.** The assembler must
  emit, atomically, both the bytes and the breakpoint positions. If
  these are passed through two layers, drift *will* appear and the
  cache will mysteriously degrade.

## 6. References

- Anthropic. *Prompt caching.* —
  `https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching`.
  Source for `cache_control` block markers and the ephemeral-cache
  semantics used in §2.3.
- OpenAI. *Prompt caching.* —
  `https://platform.openai.com/docs/guides/prompt-caching`. Source for
  the automatic-prefix behavior described in §2.4.
- Google. *Context caching.* Gemini API documentation —
  `https://ai.google.dev/gemini-api/docs/caching`. Source for the
  explicit `CachedContent` resource shape used in §2.5.
- Anthropic. *Effective context engineering for AI agents.* —
  `https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents`.
  Supports the "smallest high-signal envelope" bias that this rewrite
  trades against: don't drop content to maximize hits; reorder it.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  The §3 security seam — "no user-controlled text above a cached
  breakpoint" — is a mitigation for the injection surface this list
  covers.
- MITRE ATLAS — `https://atlas.mitre.org/`. Techniques covering cache
  timing side channels and prompt-injection persistence inform why
  §2.2 keeps user-controlled data strictly below the per-session
  breakpoint.
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The
  *Measure* function requires logged cache-hit metrics (hit rate, cost
  per request) before and after each envelope change; §2.6 is that
  measurement protocol.
