# exercise-04 — Read Cognition and Manus Essays and Annotate — Solution

> Reference solution for `mod-110/exercise-04`. The learner reads two public
> practitioner essays on context engineering for agents, annotates them with
> locators, and maps their advice onto this course's envelope vocabulary.

## 1. Solution overview

Two essays sit at opposite ends of the same debate: how much structure should
you impose on an agent's context, and should you ever split work across
subagents?

- **Cognition AI — "Don't Build Multi-Agents"** (Walden Yan).
  `https://cognition.ai/blog/dont-build-multi-agents`. Argues that most
  multi-agent systems are fragile because context does not flow reliably
  across agent boundaries. The specific failure mode is "dispatch work to
  N subagents, then merge": sub-decisions diverge because the subagents
  did not share the originating thread's context, and the merge step cannot
  recover the discarded intent. The recommended default is a **single
  long-context thread** with disciplined compression.
- **Manus — "Context Engineering for AI Agents: Lessons from Building
  Manus"** (Yichao 'Peak' Ji).
  `https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus`.
  Argues that the dominant engineering constraint for a looping tool-using
  agent is the **KV cache**. Keep the prefix stable, don't churn tool
  definitions mid-session, **mask** tools instead of removing them, push
  bulky state to the file system, keep the agent's own errors in-context,
  and diversify examples to avoid few-shot mimicry traps.

Both pieces are **practitioner essays, not peer-reviewed sources**. They
are useful because they are opinionated post-mortems from teams running
real agents at scale, not because they are ground truth. The learner's job
is to study the judgment, cite claims by locator, and decide which parts
translate to their own envelope.

The deliverable is: (a) a tight summary of each essay with load-bearing
claims extracted, (b) a compare/contrast table, (c) a mapping to this
course's envelope vocabulary, (d) an opinionated take on which task
classes each essay dominates, and (e) an annotation table the learner
fills while reading.

## 2. Worked answer / implementation

### 2.1 Cognition — "Don't Build Multi-Agents"

**Summary (2 paragraphs).**

Yan's core claim is that the multi-agent architectures popular in 2024–25
(orchestrator + N worker subagents, fan-out/fan-in patterns, "manager of
managers") systematically fail on non-trivial tasks. The reason is not
model capability; it is **context propagation**. When a parent agent
dispatches a subtask, the subagent receives only the serialised brief,
not the full thread of intent, failed hypotheses, and unstated
constraints that produced the brief. Subagents therefore make locally
reasonable decisions that are globally inconsistent, and the merge step
cannot reconstruct what was lost.

The prescribed alternative is a **single long-context thread** whose
context is managed deliberately: aggressive compression of resolved
subtasks, careful selection of which tool outputs to retain, and an
explicit decision to pay for longer windows rather than shard work.
Where parallelism is unavoidable, Yan recommends bounded, narrow,
schema-pinned subcalls (not full subagents) so that the parent retains
authority over interpretation. The essay is a reaction to the
"AutoGPT + CrewAI" default and reads as an argument *from production
experience* rather than from theory.

**Load-bearing claims (cite by locator).**

- Context does not reliably propagate across agent boundaries; the
  serialised brief is a lossy summary of the parent's thread.
- Subagent decisions diverge because each subagent re-derives intent
  from different partial views; the merge step cannot recover the gap.
- A single long-context thread with disciplined compression beats
  fan-out/fan-in on most real tasks.
- "Share context, share decisions" — the essay's shorthand: if two
  parts of the system must agree, they must see the same context.
- Multi-agent is not forbidden; it is a last resort after you have
  exhausted single-thread compression and context-management options.
- The failure is architectural, not prompt-engineering: no amount of
  "better subagent prompts" fixes a missing-context problem.

Yan organises the essay under named sections — "Principles of Context
Engineering", "A Theory of Building Long-running Agents", "Applying the
Principles", "Multi-Agents", "Toward a More General Theory" — and
distils two numbered principles: (1) "Share context" and (2) "Actions
carry implicit decisions". Cite by section name or principle number.

### 2.2 Manus — "Context Engineering for AI Agents"

**Summary (2 paragraphs).**

Ji frames context engineering as the dominant lever for a looping agent's
cost, latency, and reliability — above model choice for most production
decisions. The central mental model is the **KV cache**: an agent that
iterates with tools pays per-turn in proportion to the *uncached* portion
of its prefix, so the engineering goal is to keep the prefix byte-stable
across turns. This has concrete consequences: do not rewrite the system
prompt mid-session, do not reorder tool definitions, do not delete tools
that are no longer applicable (which invalidates the cache) — instead
**mask** them at the decoding layer so the prefix is unchanged but the
model cannot select them.

Beyond caching, Ji argues for **externalising state** to the file system
rather than packing everything into the window, keeping the agent's own
**errors** visible in-context so the model can learn mid-trajectory, and
**diversifying** few-shot or recent-action examples to prevent the model
from locking onto a repetitive pattern ("few-shot collapse"). The piece
is an engineering post-mortem: each principle is paired with a concrete
Manus incident or design decision.

**Load-bearing claims (cite by locator).**

- Design around the KV cache; a stable prefix is the single biggest
  cost/latency lever for a looping agent.
- Avoid tool-definition churn mid-session (ordering, additions,
  deletions all invalidate the cache); **mask** tools rather than
  remove them.
- Use the file system as externalised context: let the agent read/write
  files instead of carrying bulky state in the window.
- Do **not** hide the agent's own failed actions / error outputs;
  keeping them in-context materially improves subsequent decisions.
- Diversify few-shot and recent-action examples to avoid pattern
  mimicry that locks the agent into a loop.
- Treat the agent's context window as a **mutable artifact**, not a
  passive log — compaction, re-ordering, and masking are first-class
  engineering operations.

Manus's essay uses named (not numbered) section headings: "Design
Around the KV-Cache", "Mask, Don't Remove", "Use the File System as
Context", "Manipulate Attention Through Recitation", "Keep the Wrong
Stuff In", and "Don't Get Few-Shotted". Cite by section name.

### 2.3 Compare / contrast

| Dimension                     | Cognition (Yan)                                             | Manus (Ji)                                                              | Same problem?                                     |
|-------------------------------|-------------------------------------------------------------|-------------------------------------------------------------------------|---------------------------------------------------|
| Primary unit of analysis      | The **thread** (one agent, one context)                     | The **prefix** (byte-stable cache unit)                                 | Related: prefix stability requires thread stability |
| Main failure mode addressed   | Context loss across agent boundaries                        | Cache invalidation + context bloat within one agent                     | Different layers of the same stack                 |
| Position on subagents         | Avoid as default; use only as last resort                   | Not the essay's focus; implicitly: subagents fracture the cacheable prefix | Converge: both discourage casual fan-out        |
| Position on long context      | Embrace it; pay for the window, compress deliberately       | Externalise to files; the window is not infinite and caching degrades on massive prefixes | Partial disagree: Cognition leans in-window, Manus leans out-of-window |
| Position on tool churn        | Not the central topic                                       | Forbidden mid-session; mask, don't remove                               | Non-overlapping                                   |
| Position on errors in-context | Implicit via "share context, share decisions"               | Explicit: keep errors visible                                           | Converge                                          |
| Position on few-shot          | Not addressed                                               | Diversify to avoid mimicry                                              | Non-overlapping                                   |
| Governance stance             | Architectural: pick the right shape before prompting        | Operational: discipline on every turn                                   | Complementary                                     |

**Where they agree (strongly).** Context is the product. Both authors
treat "what tokens are in the window right now" as the central design
artifact, not an afterthought. Both are hostile to architectures that
move or drop context without a deliberate reason.

**Where they disagree (or lean differently).** Cognition is willing to
pay for very long windows and compress in-window; Manus is willing to
spend engineering effort to keep windows *shorter and cache-friendly*
by externalising to files. For an agent that loops 40 times on tool
calls, Manus's advice dominates; for an agent that reasons once over
a large brief, Cognition's advice dominates.

**Where they're solving different problems.** Cognition is about
*architecture shape* (one agent vs many). Manus is about *per-turn
discipline* within one agent. You can and should apply both.

### 2.4 Mapping to this course's envelope vocabulary

| Essay advice                                       | Envelope translation                                                                                                     | Related exercise                                             |
|----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| Manus: stable prefix for KV cache                  | Put system prompt, tool definitions, and persona in the **cache-prefix block**; mutate only the tail turn.               | [[per-step-envelope-design-for-one-workflow]], mod-106 cache |
| Manus: mask tools, don't remove                    | Keep the tool schema block byte-identical across turns; implement availability as a per-turn allow-list the model reads. | mod-105 tool definitions, mod-106 caching                    |
| Manus: externalise state to files                  | Treat the filesystem (or a scratchpad store) as a context tier below the window; carry only pointers in-prompt.          | mod-104 memory & state                                       |
| Manus: keep errors in-context                      | Do not filter failed tool outputs out of the envelope; include them in the recent-turns block with a clear role.         | [[cross-call-continuity-and-compaction-policy]]              |
| Manus: diversify few-shot                          | When the envelope carries demonstration examples, rotate them; monitor for repeated-action collapse.                     | [[per-step-envelope-design-for-one-workflow]]                |
| Cognition: single long-context thread              | Prefer one agent that compresses in-window over multiple subagents with handoff contracts.                               | [[subagent-handoff-contract-via-langgraph]] (as a *bounded* escape hatch) |
| Cognition: share context, share decisions          | If two components must agree, they must share the envelope — do not paraphrase intent across a handoff.                  | [[subagent-handoff-contract-via-langgraph]]                  |
| Cognition: bounded, schema-pinned subcalls         | Where fan-out is unavoidable, make each subcall return a strict schema; the parent interprets, subagents do not.         | [[subagent-handoff-contract-via-langgraph]]                  |
| Both: context is the product                       | Envelope design is a first-class engineering deliverable; the ownership line sits with the agentic AI engineer.          | [[ownership-line-with-agentic-ai-engineer]]                  |

### 2.5 Opinionated take: when does each dominate?

| Task class                                              | Which essay dominates          | Why                                                                                                                       |
|---------------------------------------------------------|--------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Short loop-tight tool-heavy tasks (40+ tool turns)      | **Manus**                      | Per-turn cost is dominated by uncached prefix; KV-cache discipline pays back every turn. Context divergence is less of a risk because the loop is tight. |
| Deep ambiguous research with long chained reasoning     | **Cognition**                  | The hard problem is retaining intent across many steps of judgment; splitting across subagents loses the shared thread the merge cannot reconstruct. |
| Embarrassingly parallel fan-out (e.g., scan 100 files)  | **Neither strictly forbids**   | The Cognition objection weakens when subagent outputs are small, bounded, and schema-validated; the Manus objection weakens when each subagent runs its own cached prefix. |
| Long-lived assistant with persistent memory             | **Manus** on turn discipline + **mod-104** on memory tiers | KV discipline sets per-turn cost; memory tiers set what crosses sessions. Cognition's single-thread advice applies within a session. |
| Multi-tenant pipeline (team of specialist roles)        | **Cognition** with caveats     | True role specialisation (lawyer/coder/reviewer) is one of the few places explicit subagents may be worth the context cost — but only with schema-pinned contracts. |

The honest synthesis: **default to a single agent with cache-disciplined
context; promote to subagents only for truly independent, schema-bounded
work.** Treat any fan-out/fan-in design as a thing you must defend, not
a thing you reach for.

### 2.6 Annotation template (fill while reading)

Use this three-column table during the read. One row per load-bearing
claim. Target 6–10 rows per essay.

| Quote (short) + locator                                       | Context-engineering implication                                                                 | Where it shows up in your current agent                              |
|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| (paraphrase) "share context, share decisions" — Cognition, section on multi-agent failure | If two components must agree on intent, they must share the thread; handoffs lose context. | Our planner → executor split currently passes only the plan string — intent is lost. Candidate fix: send the last 3 turns, not just the plan. |
| (paraphrase) "mask tools, don't remove" — Manus, section on KV cache / tool definitions | Removing a tool invalidates the cache for the rest of the session. | We currently drop `web_search` after it fails once — that re-costs the whole prefix. Fix: keep the schema, flip an `enabled=false` flag. |

**Rules for the annotation.**

- Cite by paragraph locator or section name, not by line number
  (essays reflow). Format: `Cognition essay, section 'X'` or
  `Manus essay, §N bullet M`.
- Paraphrase in your own words; **do not** fabricate verbatim quotes.
  A paraphrase + locator is more useful than a hallucinated quote.
- The third column is the point of the exercise. If every row's third
  column says "N/A", you haven't done the mapping work.

## 3. Validation steps

1. **Locator discipline.** For every claim in your write-up, there is a
   section/paragraph locator pointing into one of the two essays. No
   locator → remove the claim or mark it as your own synthesis.
2. **No invented quotes.** Grep your document for quoted text. Every
   quoted string must either be verifiable from the source page or be
   reformatted as a paraphrase. When in doubt, paraphrase.
3. **Annotation table is filled.** At least 6 rows per essay, each with
   all three columns populated by the learner's own agent/system (not
   generic "an LLM agent").
4. **Mapping is specific.** The envelope-mapping column names a concrete
   block in the learner's envelope (e.g., "tool definitions block",
   "recent-turns FIFO", "scratchpad file"), not a vague "context".
5. **Opinionated take is argued, not hedged.** The learner must pick a
   dominant essay per task class and give a one-sentence reason. "It
   depends" with no criterion is a fail.
6. **Disagreements preserved.** The compare/contrast table must have at
   least one row where the two essays genuinely lean different ways.
   If everything is "they agree", the learner is papering over the
   substance.
7. **Practitioner framing.** The write-up opens with a sentence that
   says these are practitioner essays, not peer-reviewed sources. This
   is a governance expectation (NIST AI RMF, *Govern*: practitioner
   judgment is an input, not a ground truth).

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 10/14.

| Dimension                               | 0                                             | 1                                             | 2                                                                                      |
|-----------------------------------------|-----------------------------------------------|-----------------------------------------------|----------------------------------------------------------------------------------------|
| Claims extracted, not vibes             | Vague takeaways ("be careful with context")   | Some concrete claims, no locators             | ≥ 4 load-bearing claims per essay, each with a section/paragraph locator                |
| No invented quotes                      | Quoted text that can't be verified            | Paraphrases mixed with unverified quotes      | All quotes verifiable or reformatted as paraphrases with locator                       |
| Compare/contrast is honest              | Only "they agree" rows                        | Agreement table with weak disagreement row    | Explicit agree / disagree / different-problem rows, each with a reason                 |
| Envelope mapping is specific            | "Apply to prompts"                            | Named envelope blocks, no exercise cross-links| Specific blocks + `[[kebab-slug]]` links into the module                                |
| Opinionated take present                | "It depends" with no criterion                | A take, but no task-class breakdown           | Task-class table with a named dominant essay and a one-line reason per row             |
| Annotation table filled                 | Empty / 1–2 rows                              | 3–5 rows, mixed completeness                  | ≥ 6 rows per essay, all three columns populated against the learner's actual agent     |
| Practitioner framing                    | Essays cited as if peer-reviewed              | Framing present but weak                      | Explicit "practitioner, not peer-reviewed" statement + governance hook                 |

## 5. Common mistakes

- **Treating the essays as gospel.** Both are opinionated post-mortems
  from one team each. They are evidence about what worked at Cognition
  and Manus, not laws of context engineering. Weight them accordingly
  and cite your own experience when it conflicts.
- **No locators.** Writing "Cognition says multi-agents are bad" with
  no section pointer is ungradeable — the reader can't check you, and
  you can't check yourself later. Every claim gets a locator.
- **False synthesis.** It is tempting to say "both essays agree that
  context matters, so here is a unified framework." They lean
  differently on long-window-vs-externalise and on how much
  subagent-ing is acceptable. Preserve the disagreement; your
  task-class table is where the disagreement earns its keep.
- **Conflating "multi-agent" with "tool-using agent".** Cognition's
  target is **subagent orchestration** (one agent dispatching to
  others), not a single agent calling tools. Both essays endorse
  single-agent-with-tools; the debate is about whether to add a
  second *agent*.
- **Inventing dates or affiliations.** If you don't know whether
  Yichao Ji is at Manus full-time or a specific publication date,
  leave it out. A missing date is better than a wrong one.
- **Skipping the envelope mapping.** The point of reading these in
  *this* module is to change how you build your agent. If your
  write-up doesn't touch your current envelope, you've written a
  book report, not an exercise solution.
- **Over-generalising from two essays.** Two data points is not a
  field. Treat the pair as *stimuli for judgment*, not a literature
  review.

## 6. References

- Cognition AI — Walden Yan. "Don't Build Multi-Agents" (2025-06-12).
  `https://cognition.ai/blog/dont-build-multi-agents`. Practitioner
  essay from Cognition AI (makers of Devin). Argues against subagent
  orchestration as a default architecture; distils two numbered
  principles — (1) "Share context" and (2) "Actions carry implicit
  decisions".
- Manus — Yichao 'Peak' Ji. "Context Engineering for AI Agents:
  Lessons from Building Manus."
  `https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus`.
  Practitioner essay from the Manus team on KV-cache discipline, tool
  masking, filesystem-as-context, and keeping errors visible —
  organised under named (not numbered) section headings: "Design Around
  the KV-Cache", "Mask, Don't Remove", "Use the File System as Context",
  "Manipulate Attention Through Recitation", "Keep the Wrong Stuff In",
  "Don't Get Few-Shotted".
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The
  **Govern** function treats practitioner judgment and documented
  industry experience as a legitimate governance input, provided it is
  cited and its provenance is explicit. This exercise's "practitioner,
  not peer-reviewed" framing is the operational form of that
  expectation.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  Relevant when Manus's "errors stay in-context" advice meets
  untrusted inputs: a visible failure log is useful signal for the
  model, but it must not echo attacker-controlled prompt-injection
  payloads back into the next turn verbatim.
- MITRE ATLAS — `https://atlas.mitre.org/`. The Cognition essay's
  "share context, share decisions" principle has a security corollary:
  context that crosses a trust boundary (subagent, external tool) is
  also an attack surface. ATLAS's prompt-injection and
  indirect-injection techniques apply at every handoff the essays
  warn against.
- Companion exercises in this module:
  [[per-step-envelope-design-for-one-workflow]],
  [[cross-call-continuity-and-compaction-policy]],
  [[subagent-handoff-contract-via-langgraph]],
  [[ownership-line-with-agentic-ai-engineer]].
