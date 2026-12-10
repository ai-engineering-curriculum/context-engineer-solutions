# exercise-02 — Cross-Call Continuity and Compaction Policy — Solution

> Reference solution for `mod-110/exercise-02`. The learner writes the
> policy that keeps an agent coherent across calls while bounding the
> context it must carry — what continuity requires, when to compact, and
> what survives.

## 1. Solution overview

Continuity is the property that turn `N+1` behaves as if turn `N` really
happened — decisions still bind, facts are not re-asked, and the
provenance of each fact (which tool call produced it) is recoverable.
Compaction is the mechanism that keeps continuity affordable: as the
transcript grows past the window and the per-call cost ceiling, older
verbatim turns are replaced by structured summaries, then by promoted
memory, without losing the load-bearing bits.

This exercise is adjacent to [[per-step-envelope-design-for-one-workflow]]
(what goes into each call) and sibling to
[[subagent-handoff-contract-via-langgraph]] (what crosses a handoff).
It explicitly focuses on the **across-call** axis — the lifecycle of
state over many turns — and defers window-packing/compression mechanics
to mod-107.

A workable policy answers four questions precisely:

1. **What does continuity require** — the non-negotiable invariants the
   agent must preserve across any compaction event.
2. **How does context decay** — the ladder from verbatim turns to
   long-term store, tied to the memory tiers in
   [[memory-tier-taxonomy-and-promotion-policy]].
3. **When do we compact** — a quantitative trigger policy, not vibes.
4. **What is kept vs dropped** — per-category rules, with a schema for
   the structured summary that survives.

The deliverable in §2 is a worked policy; §3 is the validation suite;
§4 is the rubric reviewers score against.

## 2. Worked answer / implementation

### 2.1 What continuity actually requires

Three invariants. A compaction event that violates any of them is a bug,
not a cost saving.

| Invariant                         | Concrete meaning                                                                                      | Failure mode if violated                                     |
|-----------------------------------|-------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| No re-ask                         | The agent must not ask the user for information whose answer appears in the pre-compaction transcript. | User sees "what's your name?" twice; trust collapses.        |
| Decisions bind                    | A choice made earlier (framework, deadline, constraint) still constrains later planning after compaction. | Agent "forgets" it picked FastAPI and reopens the debate.    |
| Provenance survives               | Every retained fact can be traced to the tool call / message that produced it (id or signature).       | Agent asserts a stale fact confidently; no one can audit it. |

Provenance is the invariant that is most often lost in naive
summarization. The structured schema in §2.4 is designed around it.

### 2.2 The compaction ladder

Four tiers, with the memory-tier taxonomy from mod-104 as the backbone.
Items move **down** the ladder as they age or as pressure rises; they
can be **recalled upward** when a later turn references them.

| Rung | Form                              | Lifetime                         | Memory tier (mod-104)     |
|------|-----------------------------------|----------------------------------|---------------------------|
| 1    | Verbatim recent turns             | Last `K` turns or `W` tokens     | Working                   |
| 2    | Running structured summary        | Current session                  | Working (derived)         |
| 3    | Promoted facts / decisions        | Session → user profile           | Semantic                  |
| 4    | Long-term store (vector / KV)     | Durable, policy-governed         | Episodic / semantic       |

Movement rules:

- **1 → 2** when the verbatim window exceeds the trigger in §2.3.
- **2 → 3** when a fact in the summary is referenced in `≥ 2` later
  turns, or is tagged `decision` / `user_preference`, or is explicitly
  pinned by the agent via a `promote(fact_id)` tool call.
- **3 → 4** on session end, or when the semantic store exceeds its own
  size budget (handled by [[retention-and-forget-policy-write-up]]).
- **Any rung → ∅** governed by the retention and forget policy; the
  compactor does not delete, it demotes.

### 2.3 Trigger policy (quantitative)

Compaction fires on the **first** of the following to become true. Each
has a defended number; a specific application should override them, but
no number may be absent.

| Trigger                                       | Default        | Rationale                                                       |
|-----------------------------------------------|----------------|-----------------------------------------------------------------|
| Fraction of context window used               | ≥ 60%          | Leaves headroom for the next tool output + model reply.         |
| Verbatim turn count                           | ≥ 20 turns     | Past this, older turns are rarely cited by the model directly.  |
| Per-call input-token cost ceiling             | ≥ $0.05 / call | Enforces an economic ceiling independent of raw token count.    |
| Subagent return                               | Always         | A checkpoint — see [[subagent-handoff-contract-via-langgraph]]. |
| Explicit pin (`checkpoint()` tool call)       | Always         | Lets the agent or a human request a snapshot deterministically. |

Two cross-cutting rules:

- **Idempotence.** Compacting twice on an unchanged transcript yields
  byte-identical output. This is what makes bug reports replayable.
- **Separation of summarizer from agent.** The summarizer runs on a
  pinned, lower-temperature model (ideally a different family) so its
  noise does not compound with the agent's. Record the model string in
  the summary header.

### 2.4 What gets dropped, what gets preserved

The compactor is **content-aware**. Each category has its own rule; a
single "summarize everything" prompt is the common failure mode
(see §5).

| Category                          | Keep                                                                 | Drop                                                        |
|-----------------------------------|----------------------------------------------------------------------|-------------------------------------------------------------|
| User utterances                   | Stated goals, constraints, preferences, corrections                  | Social chatter, retries of the same request                 |
| Agent plans                       | The final plan that was executed                                     | The deliberation and discarded options                      |
| Tool call — structured result     | Normalized fields (ids, timestamps, status, result object)           | Verbose human-prose wrapper, pagination cruft               |
| Tool call — search / retrieval    | Query + top-k doc ids + a 1-line gist per retained chunk             | Full chunk bodies (recall from store on demand)             |
| Tool call — code execution        | Command, exit code, stdout tail (last `N` lines), error signature    | Full interactive logs, progress bars                        |
| Failed tool calls                 | Tool name, args signature, error class, retry count                  | Stack traces beyond the top frame                           |
| Agent self-reflection             | Conclusions ("I confirmed X is the right approach")                  | The chain-of-thought that led there                         |
| System / policy messages          | Always kept verbatim                                                 | Never dropped                                               |

**Failed tool calls are load-bearing.** Dropping them loses the "don't
retry this way" signal, and the agent will loop on the same mistake.
Keep at minimum `{tool, args_hash, error_class}` in the summary.

### 2.5 Structured summary schema

A free-text summary becomes an unauditable garbage dump by turn 30.
The running summary is a JSON object with fixed fields; the final
assistant prompt renders it into text at call time.

```json
{
  "schema_version": "1.0",
  "session_id": "sess_abc123",
  "summarizer": {"model": "claude-haiku-4-7", "temperature": 0},
  "turns_covered": [1, 18],
  "turns_verbatim": [19, 24],
  "goals":   [{"id": "g1", "text": "...", "source_turn": 1}],
  "decisions": [
    {"id": "d1", "text": "use FastAPI", "source_turn": 4, "status": "binding"}
  ],
  "facts": [
    {
      "id": "f1",
      "text": "repo root is /srv/app",
      "source": {"type": "tool", "tool": "shell.pwd", "call_id": "c17"},
      "confirmed_at_turn": 6
    }
  ],
  "open_questions": [{"id": "q1", "text": "...", "source_turn": 9}],
  "failed_attempts": [
    {
      "tool": "pytest",
      "args_hash": "sha256:...",
      "error_class": "CollectionError",
      "last_turn": 14
    }
  ],
  "dropped_stats": {"turns": 18, "tokens_before": 24110, "tokens_after": 1830}
}
```

Properties that matter:

- Every `fact` and `decision` has a `source` that points back to a turn
  id or tool call id — provenance survives.
- `failed_attempts` is first-class, not folded into prose.
- `dropped_stats` makes the compression ratio auditable per run.
- The schema is versioned; changes bump `schema_version` and the
  replayer knows how to read older summaries.

### 2.6 Worked example — a coding agent, turns 1–24

**Before compaction (verbatim tail, turns 1–24, ~24k tokens).**

```
Turn 1  user: "Help me add a /health endpoint to my FastAPI app at /srv/app."
Turn 2  agent: "On it. Can I inspect the repo?"
Turn 3  user: "yes"
Turn 4  agent: plan — "I'll (a) read main.py, (b) add /health, (c) run pytest"
Turn 5  tool shell.ls /srv/app -> [main.py, tests/, pyproject.toml]
Turn 6  tool shell.pwd -> /srv/app
Turn 7  tool fs.read main.py -> <FastAPI app, 120 lines>
Turn 8  agent: "main.py uses the app factory pattern..."
...
Turn 14 tool pytest -> CollectionError: tests/conftest.py imports stale fixture
Turn 15 agent: "retrying with -p no:cacheprovider"
Turn 16 tool pytest -p no:cacheprovider -> same CollectionError
Turn 17 agent: "the fixture is the real bug; patching conftest.py"
Turn 18 tool fs.write tests/conftest.py -> ok
Turn 19 tool pytest -> 42 passed
Turn 20 user: "great, now please add a /ready endpoint too"
...
Turn 24 agent: current reply
```

**After compaction at turn 20 (summary covers 1–18, verbatim 19–24).**

```json
{
  "schema_version": "1.0",
  "turns_covered": [1, 18],
  "turns_verbatim": [19, 24],
  "goals": [
    {"id": "g1", "text": "Add /health endpoint to FastAPI app at /srv/app",
     "source_turn": 1}
  ],
  "decisions": [
    {"id": "d1", "text": "Use existing app factory in main.py; no new module",
     "source_turn": 8, "status": "binding"},
    {"id": "d2", "text": "conftest.py fixture rewritten (not pytest flags)",
     "source_turn": 17, "status": "binding"}
  ],
  "facts": [
    {"id": "f1", "text": "repo root /srv/app",
     "source": {"type": "tool", "tool": "shell.pwd", "call_id": "c6"}},
    {"id": "f2", "text": "FastAPI, app factory pattern, 120-line main.py",
     "source": {"type": "tool", "tool": "fs.read", "call_id": "c7"}},
    {"id": "f3", "text": "test suite: 42 tests, all passing after fix",
     "source": {"type": "tool", "tool": "pytest", "call_id": "c19"}}
  ],
  "failed_attempts": [
    {"tool": "pytest", "args_hash": "sha256:a1..",
     "error_class": "CollectionError", "last_turn": 14,
     "note": "do not retry with -p no:cacheprovider; fixture was the cause"}
  ],
  "open_questions": [],
  "dropped_stats": {"turns": 18, "tokens_before": 21400, "tokens_after": 1640}
}
```

The agent at turn 24 no longer carries 21k tokens of transcript, still
knows the repo root (f1), will not re-run `pytest -p no:cacheprovider`
(failed_attempts), and still binds to the app-factory decision (d1)
when extending with `/ready`.

### 2.7 Summary lifecycle itself

The summary is not immortal. Policy must bound it:

- **Field caps.** `facts ≤ 50`, `failed_attempts ≤ 20`,
  `open_questions ≤ 10`. Oldest/least-recently-cited entries evict
  first.
- **Promotion out.** A fact referenced in `≥ 2` later turns, or flagged
  `user_preference`, is promoted to semantic memory and removed from
  the running summary (it will be recalled by retrieval, not re-summarized).
- **Hard rotation.** At session end, the summary is written to episodic
  memory and a fresh summary header is opened for the next session.
  Unbounded summary growth is the compaction policy's own failure mode.

## 3. Validation steps

The policy passes when all of these hold on a replayable test harness.

1. **Round-trip test.** Build a 25-turn transcript whose answer to a
   specific later question lives only in turns 1–10 (e.g., "What value
   did `shell.pwd` return?"). Compact at turn 20. Pose the question at
   turn 26. The agent must answer correctly from the summary alone,
   with the correct provenance (`c6 / shell.pwd`).
2. **Replay test (determinism).** Run the compactor twice on the same
   transcript with the same summarizer model and temperature. The
   resulting JSON must be byte-identical (modulo whitespace). Drift
   means the summarizer is nondeterministic and bug reports will not
   reproduce; fix by lowering temperature to 0 and pinning seeds where
   supported.
3. **No-regress test.** For each dropped verbatim turn whose content
   survives as a `fact`/`decision`, verify the agent does **not** ask
   the user a question whose answer is in that fact. Automate by
   running an eval-mode agent against the compacted state and
   greedy-matching the next user-facing message against a list of
   banned re-asks.
4. **Tool-provenance test.** For every `fact` in the summary, assert
   `fact.source.call_id` resolves to a real tool call in the pre-compaction
   transcript. For a sample of facts, ask the agent "which tool told
   you X?" — the answer must cite the same call id.
5. **Failed-attempt retention test.** For each entry in
   `failed_attempts`, ask the agent to attempt the same operation. It
   must either (a) refuse and cite the prior failure, or (b) choose a
   demonstrably different approach. Re-running the identical failing
   args is a failed validation.
6. **Summary size bound.** Compact a long synthetic session (200 turns).
   Final summary tokens must stay within a fixed bound (default
   `≤ 4k tokens`). Unbounded growth indicates missing eviction.

## 4. Rubric / review checklist

Score each row 0–2; passing `≥ 10/14`.

| Dimension                                         | 0                                              | 1                                                  | 2                                                                            |
|---------------------------------------------------|------------------------------------------------|----------------------------------------------------|------------------------------------------------------------------------------|
| Continuity invariants enumerated                  | Hand-wave ("stay coherent")                    | Partial list                                       | No-re-ask, decisions-bind, provenance named explicitly                       |
| Compaction trigger quantitative                   | "When context gets long"                       | One number (tokens only)                           | Window-fraction + turn-count + cost-ceiling + checkpoint                     |
| Keep/drop rules per-category                      | Blanket "summarize all"                        | Rules for ≤ 2 categories                           | Rules for user utterances, plans, tool outputs (by kind), failures           |
| Summary schema defined                            | Free-text blob                                 | JSON with ad-hoc fields                            | Versioned schema with fields + types + provenance                            |
| Worked before/after example                       | None                                           | Present but qualitative                            | Concrete N-turn transcript with before and after JSON                        |
| Validation addresses tool-provenance              | Not mentioned                                  | Mentioned as a goal                                | A test resolves `fact.source.call_id` against the pre-compaction log         |
| Policy is replayable (deterministic)              | Summarizer temperature unspecified             | Mentioned ("low temp")                             | Summarizer pinned (model + temperature + seed), replay test in §3            |

## 5. Common mistakes

- **Compacting on token count alone.** Hits the window in the middle
  of a critical turn and loses the thing the next step needed. Combine
  with turn-count and cost ceilings and respect checkpoint boundaries.
- **Treating all tool outputs the same.** A search result (big, mostly
  discardable) and a code-exec result (small, load-bearing exit code)
  compress very differently. Encode the difference in §2.4.
- **Dropping failed tool calls.** They encode "don't retry this way."
  Without them the agent loops. Keep the signature class, not the
  stack trace.
- **Free-text summary with no schema.** By turn 30 it is a soup of
  contradictions and loses provenance first. Enforce a schema from day
  one.
- **Running the summarizer with the same model+temperature as the
  agent.** Noise compounds across compactions; small biases become
  large ones. Use a separate, pinned, cooler model and record it in the
  summary header.
- **No eviction of the summary itself.** "Unbounded growth" moves from
  the transcript into the summary — compaction becomes a disguise, not
  a solution. Cap fields, promote hot items out, rotate at session end.
- **Duplicating the mod-107 window-packing problem.** This exercise is
  about *cross-call state*; per-call envelope packing lives in
  [[per-step-envelope-design-for-one-workflow]] and the mod-107
  compression work. Don't re-derive them here.

## 6. References

- LangGraph memory / summarization patterns —
  `https://langchain-ai.github.io/langgraph/concepts/memory/`. The
  documented long-term memory and summarization-node patterns are the
  closest open-source analogue to the compaction ladder in §2.2.
  <!-- needs-research: confirm current class names for SummarizationBuffer /
  trim_messages in the latest langchain-core release before citing in
  teaching material -->
- Anthropic Claude API — long-horizon conversation and context-management
  guidance — `https://docs.anthropic.com/`. Anthropic has published
  guidance on managing long conversations and (in recent releases) a
  memory-oriented tool pattern that matches the "promoted facts" rung
  in §2.2. <!-- needs-research: confirm the exact doc page and current
  name of the memory tool / long-horizon pattern before linking from a
  syllabus -->
- OpenAI Responses API — conversation state / `previous_response_id` —
  `https://platform.openai.com/docs/`. Illustrates server-side
  continuity as an alternative to client-side compaction; the policy
  still applies, the compactor just lives on the provider's side.
  <!-- needs-research: verify exact endpoint and parameter name on the
  current Responses API docs -->
- MemGPT — Packer et al., `https://arxiv.org/abs/2310.08560`. Original
  framing for tiered memory with explicit promotion/eviction between
  recall and archival — the intellectual source of the ladder in §2.2.
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The
  **Measure** function requires repeatable measurement of system
  behavior over time; the replay test in §3 is the lifecycle-state
  analogue. The **Manage** function requires risk response across the
  lifecycle; compaction is a lifecycle-state operation and the policy
  is the documented control.
- MITRE ATLAS — `https://atlas.mitre.org/`. Compaction that drops
  safety-relevant tool outputs (e.g., a refusal, a policy violation
  signal from a guardrail tool) is an **evasion** concern — an
  attacker can induce a benign-looking summary that erases the
  evidence of an earlier attempt. §2.4 keeps `failed_attempts` and
  system/policy messages verbatim specifically to resist this.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  Relevant when the summarizer itself ingests attacker-controlled
  content; a prompt-injection payload in a tool output can rewrite
  the running summary. Mitigation: run the summarizer on normalized,
  structured fields (not raw tool text) wherever possible, and keep
  provenance so a poisoned fact is traceable to its source call.
