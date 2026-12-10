# exercise-01 — Per-Step Envelope Design for One Workflow — Solution

> Reference solution for `mod-110/exercise-01`. The learner picks one
> multi-step agent workflow and designs the **context envelope** at each
> step — system prompt, task slot, retrieved context, memory, tool
> allowlist, output schema, and token budget — so a reviewer can see what
> rotates between steps and why.

## 1. Solution overview

A multi-step agent is not one prompt; it is a *sequence* of envelopes.
Treating every step as "the same context plus whatever tool outputs we've
accumulated so far" is the single most common failure mode we see in
production agents: the window balloons, tools from step 1 are still visible
in step 4 (so the model keeps calling them), and cache prefixes never
stabilise because every step writes into the same slot.

The fix is to design **one envelope per step**, with the same seven slots
from [[envelope-anatomy-and-assembly]], and to be explicit about what
carries forward versus what gets dropped. The deliverable is a short spec
the learner can hand to an implementer: a worked workflow, a per-step
table, and a config skeleton.

This solution picks the **code-fix agent** as the worked example because it
maps cleanly onto IDE-style agents (Claude Code, Cursor, Aider) and has
sharp step boundaries: you cannot *edit* until you have a *plan*, you
cannot *report* until you have *test output*. Other workflows in the
assignment brief (support triage, research) have the same shape; the
rubric generalises.

The three design moves to internalise:

1. **Tool allowlists narrow over time.** Step 1 (plan) sees read-only
   tools. Step 2 (edit) sees `apply_patch`. Step 3 (test) sees the test
   runner. Step 4 (report) sees no tools at all. A narrow allowlist is
   both a prompt-injection containment boundary (see
   [[envelope-anatomy-and-assembly]] and the OWASP/ATLAS references
   below) and a cheap way to reduce tool-choice confusion.
2. **Retrieved context is pinned once and inherited.** Repo map, style
   guide, relevant files — fetched in step 1, serialised into a stable
   block, reused by reference in every later step. Re-fetching the same
   chunks per step is the fastest way to blow a cache prefix. See
   [[hybrid-retrieval-into-context-minimal-stack]] on the retrieval side.
3. **Raw tool outputs get summarised before passing forward.** A 40 kB
   test log does not go into step 4's report envelope; a 400-token
   failure summary does. This is the per-step analogue of the
   compaction policy in [[cross-call-continuity-and-compaction-policy]].

## 2. Worked answer / implementation

### 2.1 The workflow: code-fix agent (4 steps)

| Step | Name | Goal | Produces |
|------|------|------|----------|
| 1 | `plan` | Read the bug report + relevant files, propose a diff-level plan. | `Plan` JSON: list of files to touch, hypothesis, test strategy. |
| 2 | `edit` | Apply the plan as patches. | Unified diff(s) committed to a scratch branch. |
| 3 | `test` | Run the project's test command, capture failures. | `TestReport` JSON: pass/fail, failing test names, short log. |
| 4 | `report` | Summarise what changed and why for a human reviewer. | Markdown PR description. |

A fifth step (`revise` — go back to `edit` if tests fail) is a loop edge,
not a new envelope; it reuses the `edit` envelope with the `TestReport`
appended to the task slot.

### 2.2 Per-step envelope table

Columns are the seven envelope slots from [[envelope-anatomy-and-assembly]].
Token budgets are *targets* for a Claude-Sonnet-class 200 kB window; scale
proportionally for other models.

| Slot | 1. plan | 2. edit | 3. test | 4. report |
|------|---------|---------|---------|-----------|
| **System prompt** | "You are a planning agent. Produce a `Plan` JSON. Do not edit files." | "You are an editing agent. Apply the approved plan as minimal diffs. Do not run tests." | "You are a test-runner agent. Run the project's test command once and summarise failures." | "You are a reviewer-facing writer. Produce a PR description from the inputs. No tool calls." |
| **User / task slot** | Bug report + acceptance criteria. | Approved `Plan` JSON from step 1. | Diff summary from step 2 + test command. | `Plan` + diff summary + `TestReport`. |
| **Retrieved context** | Repo map, top-k relevant files (k≈6), style guide. **Pinned block.** | Same pinned block, *by reference* (reuse cache prefix). Plus full text of files in `Plan.files_to_touch`. | Same pinned block by reference. No file bodies. | Same pinned block by reference. No file bodies. |
| **Memory / state** | Prior failed attempts on this issue (if any), from `[[memory-tier-taxonomy-and-promotion-policy]]` session tier. | Session memory + `Plan` from step 1. | Session memory + `Plan` + diff hash. | Full session memory of this run. |
| **Tool allowlist** | `read_file`, `grep`, `list_dir`. | `apply_patch`, `read_file`. | `run_tests`, `read_file`. | *(none)* |
| **Output schema** | `Plan` JSON (Pydantic / JSON Schema). | Unified diff + `EditResult` JSON (`{files_changed, diff_hash}`). | `TestReport` JSON (`{passed: bool, failing: [str], log_excerpt: str}`). | Markdown with required sections: *Summary*, *Changes*, *Test results*, *Risks*. |
| **Token budget** | ~12 k in / 1 k out. | ~20 k in / 4 k out (diffs are wide). | ~8 k in / 1 k out. | ~6 k in / 2 k out. |

The *pinned block* is the key move. It is a single serialised string —
repo map, style guide, retrieved file chunks — written once at the end of
step 1 and reused verbatim as the leading content of every subsequent
envelope. This is what lets the provider's prefix cache hit on steps 2–4;
see [[prompt-caching-stack-with-one-provider]] for the caching mechanics.

### 2.3 What rotates between steps

| Dimension | Rotates? | Why |
|-----------|----------|-----|
| System prompt | Yes (per-step persona) | Each step has a different job; a single omnibus system prompt makes all tools look equally applicable at all times. |
| Pinned retrieved context | **No** — identical bytes, step 1 → 4 | Stable prefix for prompt caching; also prevents retrieval drift between steps. |
| File bodies (step 2 only) | Yes — appear in step 2, dropped after | They are large and no longer needed once the diff exists; the diff is the compressed form. |
| Tool allowlist | Yes — strictly narrowing | Containment: step 4 cannot call `apply_patch` by construction. |
| Raw tool outputs | **No** — summarised before forwarding | A 40 kB pytest log becomes a 400-token `TestReport`. |
| Memory / state | Appended, never rewritten | Each step gets the prior state plus its own output. |

### 2.4 Why this beats a monolithic envelope

| Property | Monolithic (one prompt, all tools, growing window) | Per-step envelope |
|----------|----------------------------------------------------|-------------------|
| Cache prefix | Breaks on every tool-call cycle (new tool result = new prefix). | Pinned block is stable across steps 2–4; cache hit rate climbs. |
| Tool-choice confusion | Model sometimes calls `run_tests` during planning. | Can't — tool is not in the allowlist. |
| Blast radius of a prompt-injection payload in retrieved text | Full tool surface (`apply_patch`, `run_tests`, shell). | Step-1 allowlist is read-only; an injection in step 1 cannot write. |
| Per-step cost attribution | One opaque cost per task. | Each step has its own token budget and log row; regressions localise. |
| Debuggability | Have to re-read the entire transcript to see what the planner saw. | Each step has a named envelope dumped to disk. |
| Output contract | Free-form; parser fragile. | Explicit schema per step; validation failures are caught locally. |

### 2.5 Envelope-per-step config skeleton

The learner's config is the contract an implementer builds against. YAML
is fine; a Pydantic model is better. Keep it under 80 lines.

```yaml
# envelope.yaml — code-fix agent, 4 steps
workflow: code_fix
version: 1

shared:
  # The pinned block: assembled at end of step 1, reused verbatim later.
  pinned_context_slot: retrieved.pinned_block
  memory_tier: session        # see memory-tier-taxonomy-and-promotion-policy
  judge_model: claude-sonnet-4-5  # record for cache-key stability

steps:
  - id: plan
    system_prompt: prompts/plan.system.md
    tools: [read_file, grep, list_dir]
    retrieval:
      sources: [repo_map, top_k_files, style_guide]
      k: 6
      writes_pinned_block: true
    output_schema: schemas/plan.json
    budget: { input_tokens: 12000, output_tokens: 1000 }

  - id: edit
    system_prompt: prompts/edit.system.md
    tools: [apply_patch, read_file]
    retrieval:
      reuse_pinned_block: true
      extra: file_bodies_from_plan   # not persisted past this step
    output_schema: schemas/edit_result.json
    budget: { input_tokens: 20000, output_tokens: 4000 }

  - id: test
    system_prompt: prompts/test.system.md
    tools: [run_tests, read_file]
    retrieval: { reuse_pinned_block: true }
    output_schema: schemas/test_report.json
    budget: { input_tokens: 8000, output_tokens: 1000 }
    summarise_tool_output:
      max_tokens: 400
      keep: [failing_test_names, first_error_frame]

  - id: report
    system_prompt: prompts/report.system.md
    tools: []
    retrieval: { reuse_pinned_block: true }
    output_schema: schemas/pr_description.md.tmpl
    budget: { input_tokens: 6000, output_tokens: 2000 }

loops:
  - from: test
    to:   edit
    when: "output.passed == false"
    max_iters: 2
```

Two details worth calling out:

- `writes_pinned_block: true` on `plan` and `reuse_pinned_block: true`
  everywhere else makes the inheritance explicit. A reviewer can scan the
  config and confirm no later step is secretly re-fetching retrieval.
- `summarise_tool_output` on `test` is the compaction point. Without it,
  pytest logs leak into the report step.

### 2.6 Instrumentation each step must emit

For the exercise to be auditable, each step logs one JSON row:

```json
{
  "run_id": "...",
  "step": "edit",
  "model": "claude-sonnet-4-5",
  "input_tokens": 18342,
  "output_tokens": 3120,
  "cache_read_tokens": 11880,
  "tools_offered": ["apply_patch", "read_file"],
  "tools_called":  ["read_file", "apply_patch"],
  "output_schema_valid": true,
  "wall_ms": 7421
}
```

Those rows are what the rubric's "per-step budget discipline" line is
checked against. They also let you compute cache hit rate per step, which
is the quantitative signal that the pinned block is working.

## 3. Validation steps

1. **Trace one real task end-to-end.** Pick a small real bug. Run the
   agent. For each step, dump the exact envelope that was sent to the
   model (system prompt + messages + tools) to `traces/<step>.json`. A
   reviewer must be able to read those four files and understand what
   the model saw at each step without replaying the run.
2. **Tool-allowlist audit.** Grep the trace: `tools_offered` for `plan`
   must not contain any write-capable tool; `tools_offered` for `report`
   must be empty. If either check fails, the envelope wiring is broken.
3. **Pinned-block byte-equality check.** Hash the pinned retrieved-context
   block in each of steps 2, 3, 4. All three hashes must match the hash
   emitted by step 1. If they diverge, retrieval is re-running and the
   cache prefix is dead.
4. **Budget adherence.** For each step, `input_tokens` must be under the
   configured budget on at least 90% of runs over a sample of 10 tasks.
   Chronic overruns mean the budget is wrong or the retrieval `k` is too
   high — fix the config, don't just raise the budget.
5. **Output-schema validation.** Every step that declares an
   `output_schema` must reject malformed outputs locally and retry once
   before escalating. A silent "invalid JSON" that gets passed to the
   next step is a worse failure than a loud rejection.
6. **Cache-hit smoke test.** On a second run of the same task, steps 2–4
   should report `cache_read_tokens` > 50% of `input_tokens`. If not, the
   pinned block is not actually prefix-stable (common cause: timestamps
   or run IDs embedded in it).

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 10/14.

| Dimension | 0 | 1 | 2 |
|-----------|---|---|---|
| Workflow has clear, named steps | One blob labeled "agent" | Steps described in prose only | 3–5 named steps with explicit inputs/outputs |
| Per-step envelope table present | Missing | Table has some slots but not all seven | All seven slots filled for every step |
| Tool allowlist narrows across steps | Same giant tool list everywhere | Some steps restrict tools, inconsistently | Strictly narrowing; final step has empty or near-empty allowlist |
| Retrieved context pinned, not re-fetched | Re-fetched every step | Reused informally, no hash check | Single pinned block, byte-equal across steps, validation check specified |
| Raw tool output is summarised before forwarding | Full logs carried forward | Ad-hoc truncation | Explicit `summarise_tool_output` policy with token cap and kept fields |
| Per-step token budget declared | No budgets | One global budget | Budget per step with monitored adherence |
| Output schema per step | Free text everywhere | Schema on the final step only | Schema (JSON or markdown template) on every non-terminal step, validated |

## 5. Common mistakes

- **One giant tool list across all steps.** The planner ends up calling
  `apply_patch` mid-plan, the reporter tries to run tests. Narrow per
  step; the config is the place to enforce it, not the system prompt.
- **Re-fetching the same retrieval chunks every step.** Breaks the cache
  prefix, triples retrieval cost, and introduces drift (the retriever
  returns slightly different neighbours on rerun). Fetch once in step 1,
  pin the result, inherit by reference.
- **Letting raw tool outputs accumulate.** A multi-step run with a chatty
  test runner will have 30 kB of pytest log sitting in step 4's context
  for no reason. Summarise at the step boundary; the structured
  `TestReport` is what downstream steps need.
- **No per-step token budget.** Without a budget per step, there is no
  signal when retrieval `k` or memory size is drifting up. Budgets are
  the per-step analogue of a service's latency SLO.
- **Monolithic system prompt that tries to cover all roles.** "You are
  a planner-editor-tester-reporter" collapses the step boundary and
  reintroduces tool confusion. One persona per step.
- **No output schema until the last step.** The handoff between `plan`
  and `edit` is where most bugs live; a schema on `Plan` catches
  hallucinated file paths before they become patches.
- **Embedding a timestamp or run ID in the pinned block.** Kills the
  prefix cache silently. Keep volatile metadata out of the pinned bytes
  and in a trailing (uncached) block instead.
- **Looping back to `plan` instead of `edit` when tests fail.** Replanning
  on every test failure destroys the diff context the editor built up.
  The loop edge belongs on `edit`, with `TestReport` as added input.

## 6. References

- Anthropic — *Context engineering: rethinking how we build with LLMs* —
  https://www.anthropic.com/engineering/context-engineering — the
  provider-side framing of per-step envelope hygiene for agents.
- Anthropic — *Prompt caching* —
  https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching —
  for how a pinned retrieved-context block translates into cache hits;
  see also [[prompt-caching-stack-with-one-provider]].
- NIST AI Risk Management Framework —
  https://www.nist.gov/itl/ai-risk-management-framework. The **Measure**
  function expects documented, repeatable measurement of AI system
  behaviour; per-step token budgets and the instrumentation row in §2.6
  are the measurement surface for an agent workflow. The **Manage**
  function's guidance on prioritising and allocating resources maps onto
  per-step budget discipline.
- OWASP Machine Learning Security Top 10 —
  https://owasp.org/www-project-machine-learning-security-top-10/.
  Narrowing the tool allowlist per step is a direct mitigation for
  prompt-injection payloads smuggled in via retrieved content: a payload
  that reaches the planning step cannot invoke `apply_patch` because the
  step does not have it.
- MITRE ATLAS — https://atlas.mitre.org/. Tool-abuse techniques (ATLAS
  families covering agent-tool misuse and data exfiltration via
  tool-calling) show up as tool calls outside the expected per-step
  allowlist — the instrumentation in §2.6 is the detection surface.

<!-- needs-research: current ATLAS technique IDs for agent-tool misuse; the
family exists but the exact IDs shift between ATLAS revisions, so leaving
it unlabelled is safer than citing a stale ID. -->
