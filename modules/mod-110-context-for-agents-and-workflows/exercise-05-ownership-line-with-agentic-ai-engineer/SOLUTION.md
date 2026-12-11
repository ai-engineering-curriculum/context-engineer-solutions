# exercise-05 — Ownership Line with Agentic-AI-Engineer — Solution

> Reference solution for `mod-110/exercise-05`. The learner draws a defensible
> ownership line between the Context Engineer (CE) and the Agentic AI Engineer
> (AE) roles, codifies it in a RACI, and shows it holds up under two scenarios.

## 1. Solution overview

The Context Engineer and the Agentic AI Engineer work the same system from two
different ends. The parent curriculum ships a parallel `agentic-ai-engineer`
track for a reason: these are distinct skill sets that co-own one agent in
production. Without a written ownership line the usual failure modes are
duplicate work on envelopes, orphaned tool schemas, and incident calls where
no one owns the pager.

The solution is four artifacts:

1. A **RACI table** across ~18 concrete agent-platform artifacts, with exactly
   one Accountable per row.
2. A **"where the line shifts" by org size** note (startup / mid-size /
   enterprise) so the RACI is portable.
3. A **handshake doc template** the two roles fill out on day one of a
   project.
4. A **decision checklist** that resolves ambiguous artifacts by rule rather
   than vibes.

The ownership criterion is a single rule, applied everywhere:

> **If the artifact changes what the model SEES this turn, CE owns it.
> If it changes what the model DOES with its output, AE owns it.**

Everything else in §2 is that rule, applied.

## 2. Worked answer / implementation

### 2.1 RACI across the 18 artifacts

Columns: **R** = Responsible (does the work), **A** = Accountable (one per
row, signs off), **C** = Consulted (two-way input), **I** = Informed
(one-way notification). Roles: **CE** = Context Engineer, **AE** = Agentic
AI Engineer, **Plat** = Platform / MLE, **Sec** = Security.

| # | Artifact                                                 | CE | AE | Plat | Sec | Rule-of-thumb reason                                                 |
|---|----------------------------------------------------------|----|----|------|-----|----------------------------------------------------------------------|
| 1 | Envelope template per step ([[per-step-envelope-design-for-one-workflow]]) | A/R | C  | I    | C   | Changes what the model sees. Pure CE.                                |
| 2 | Memory tier taxonomy ([[memory-tier-taxonomy-and-promotion-policy]])       | A/R | C  | C    | C   | Memory is a read into the envelope; CE owns what reaches the model.  |
| 3 | Compaction policy ([[cross-call-continuity-and-compaction-policy]])        | A/R | C  | I    | I   | Decides what survives into the next turn's envelope.                 |
| 4 | Retrieval index + chunking                               | A  | I  | R    | C   | CE sets contract; Plat runs the index.                               |
| 5 | Tool definitions and MCP server registration             | C  | A/R | C    | C   | Defines what the model does. Pure AE.                                |
| 6 | Tool allowlist per step                                  | A/R | C  | I    | C   | Appears in the envelope / system prompt per step. CE owns.           |
| 7 | Subagent handoff contract ([[subagent-handoff-contract-via-langgraph]])    | C  | A/R | I    | I   | Shape of the handoff is an action between nodes. AE owns.            |
| 8 | Prompt caching strategy                                  | A/R | C  | C    | I   | Caching is a property of the envelope layout. CE owns design.        |
| 9 | Caching infra (KV store, TTLs, invalidation)             | C  | I  | A/R  | I   | Operation of the cache, not its contents, is Plat.                   |
| 10 | Context-quality evals (Ragas, needle-in-haystack)       | A/R | C  | I    | I   | Measures envelope quality. CE owns.                                  |
| 11 | Agent-outcome evals (success rate, task completion)     | C  | A/R | I    | I   | Measures the control loop. AE owns.                                  |
| 12 | Safety filters at envelope boundary                     | A/R | C  | C    | C   | Pre-model input sanitization — CE owns; Sec consulted.               |
| 13 | Orchestration graph (LangGraph wiring)                  | C  | A/R | I    | I   | How the model's output becomes the next action. AE owns.             |
| 14 | Control loop (plan / act / observe)                     | C  | A/R | I    | I   | Behavior of the agent, not of its inputs. AE owns.                   |
| 15 | Retry and backoff policy                                | I  | A/R | C    | I   | Reacts to tool/model output. AE owns.                                |
| 16 | Trace / replay infra                                    | C  | C  | A/R  | C   | Cross-cutting platform concern; both roles consume it.               |
| 17 | Cost dashboards per step                                | C  | C  | A/R  | I   | Observability surface; Plat owns the pipeline, CE/AE consume.        |
| 18 | Incident response for prompt injection                  | R  | R  | C    | A   | Sec is accountable for the response; CE owns envelope-side mitigation; AE owns loop-side mitigation. |
| 19 | Deprecation / model rotation                            | R  | R  | A    | I   | Platform owns the rollout lever; both roles do the per-side work.    |

Invariants the table satisfies:

- Exactly one `A` per row.
- `CE` is `A` on every row that changes what the model sees (envelope,
  memory, compaction, caching design, step allowlists, context evals,
  envelope-boundary safety filters). Seven rows.
- `AE` is `A` on every row that changes what the model does (tools, graph,
  control loop, subagent handoff, retry, outcome evals). Six rows.
- `Plat` is `A` on infra operation rows (index, cache infra, traces,
  dashboards, model-rotation rollout). Five rows.
- `Sec` is `A` on the injection-incident row. One row. Security is `C` on
  envelope boundary and tooling to avoid gatekeeping routine work.

### 2.2 Where the line shifts by org size

| Org shape                     | Who holds which role                                                                                       | Dominant failure mode                                                                 |
|-------------------------------|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| Startup (1 person)            | One engineer wears CE and AE hats; Plat and Sec are informal.                                              | Forgetting to produce the artifact at all — no envelope template, no eval harness.    |
| Mid-size (CE + AE split)      | Two distinct roles. CE owns rows 1-4, 6, 8, 10, 12. AE owns 5, 7, 11, 13-15. Plat/Sec partial, part-time.  | Tug-of-war on rows 6, 8, 10 (step allowlists, caching, evals). Use §2.4 to resolve.   |
| Enterprise (+ Plat, + Sec)    | Dedicated platform team under CE for retrieval and caching infra (rows 4, 9, 16, 17). Sec owns row 18.     | Diffusion of accountability — the table above must be checked into the repo, not the wiki.|

The RACI does not change across org sizes. What changes is **how many
humans sit in each column.** In a startup, one person signs off on every
row; in an enterprise, four teams do. The rule in §1 still produces the
same column assignments.

### 2.3 Handshake doc template

Two roles fill this in on day one of a project. One page, two columns.

```
# Agent <name> — CE/AE handshake
Date: <YYYY-MM-DD>   CE owner: <person>   AE owner: <person>

## From CE to AE (what AE needs to build against)
- Envelope schema per step:
    - step_id, system_prompt_slot, memory_reads[], retrieved_chunks[],
      tool_allowlist[], budget_tokens, cache_breakpoints[]
- Token-budget contract: hard cap per step, soft cap per section,
  overflow policy (compact / drop / error).
- Compaction trigger: when (turn count / token threshold / step id),
  what survives (summary + last-N turns + pinned facts), what is dropped.
- Memory read/write API: function names, argument schemas, which tiers
  AE may write to directly vs. must route through the assembler.

## From AE to CE (what CE needs to build against)
- Tool catalog: name, JSON input schema, JSON output schema, side-effect
  class (read / write / external), typical latency, cost-per-call.
- Graph shape: node list, edges, which nodes are LLM nodes vs. tool
  nodes vs. subagent calls, handoff payload at each edge.
- Cost-per-call targets per node: token budget and $ budget, so CE can
  size envelopes against the AE-side budget.
- Control-loop behavior: retry counts, backoff, error-propagation shape
  (does a tool error reach the model as context, or short-circuit?).

## Joint
- Trace schema (Plat owns the pipeline; CE+AE agree on fields).
- Who files for new tools (AE) vs. new envelope slots (CE).
- Incident on-call rotation (CE for envelope-side, AE for loop-side,
  Sec for injection).

## Review cadence
- Weekly: review deltas against this doc. Any field change is a
  handshake-doc commit with both roles as reviewers.
```

The doc lives in-repo (not a wiki) and is reviewed when the agent
materially changes shape — a new step, a new tool class, a model rotation.

### 2.4 Decision checklist for ambiguous cases

Primary rule, restated:

> **See vs. do.** If the artifact changes what the model **sees** this
> turn, CE owns it. If it changes what the model **does** with its
> output, AE owns it.

Secondary tie-breakers, in order:

1. **Who writes the failing eval?** If a regression is caught by a
   context-quality metric (Ragas, needle-in-haystack), CE. If by an
   outcome metric (task success, trajectory length), AE.
2. **Where is the diff when the artifact changes?** If the diff is in
   the prompt template or memory assembler, CE. If in the graph file
   or tool registry, AE.
3. **Who gets paged when it breaks?** If the model hallucinates because
   context is missing, CE. If the agent loops forever or picks the
   wrong tool, AE.

Walked through four classically-ambiguous rows:

| Row                                  | Naive argument                                  | Resolution via rule                                                                                                                             | Owner |
|--------------------------------------|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|-------|
| Tool allowlist per step (row 6)      | "Tools are AE, so allowlist is AE."             | The allowlist *appears in the envelope* — it changes what the model sees as its action space this turn. **See**, not do.                         | CE    |
| Prompt caching strategy (row 8)      | "Caching is infra, Plat owns it."               | Which prefix is cached is a layout decision about the envelope; the KV store is Plat (row 9). Design vs. operation.                              | CE / Plat split |
| Context-quality vs. outcome evals    | "One eval harness, one owner."                  | Two different metrics — one scores the input, one scores the behavior. Different owners. Keep them in one repo but with separate gate thresholds.| CE / AE split |
| Incident response for injection (row 18) | "Sec owns all security, so A=Sec, R=Sec."   | Sec is A because they own the response runbook, but **the mitigation lands in two places**: envelope-boundary filters (CE) and tool-use policy (AE). Both roles are R. | Sec A, CE+AE R |

## 3. Validation steps

A good ownership line survives real changes. Dry-run the RACI against two
representative scenarios and show that a single DRI emerges per
sub-decision.

### 3.1 Scenario 1 — Adding a new tool

| Sub-decision                                              | DRI | Why (rule)                                      |
|-----------------------------------------------------------|-----|-------------------------------------------------|
| Author the tool's JSON schema and server implementation   | AE (R)  | Defines what the model does (row 5).        |
| Approve the tool for the registry                         | AE (A)  | Row 5 A.                                    |
| Add the tool to the per-step allowlist                    | CE (R)  | Appears in the envelope (row 6).            |
| Approve the allowlist change                              | CE (A)  | Row 6 A.                                    |
| Update the envelope template with usage hints             | CE (R)  | Row 1 — pure envelope.                      |
| Update outcome evals to cover the new tool                | AE (R)  | Behavior metric (row 11).                   |
| Register tool with MCP server and log cost                | Plat (R) | Infra (adjacent to row 4 / row 17).        |
| Sec review of tool's side-effects                         | Sec (C) | Consulted on rows 5, 6, 18.                 |

Each sub-decision has exactly one DRI. No row surfaces two Accountables.

### 3.2 Scenario 2 — Rotating the model to a cheaper one

| Sub-decision                                                       | DRI | Why (rule)                                      |
|--------------------------------------------------------------------|-----|-------------------------------------------------|
| Assess envelope impact (cache invalidation, system-prompt rewrite) | CE (A)  | Rows 1, 8 — what the model sees changes.    |
| Rewrite system prompt / tune cache breakpoints                     | CE (R)  | Row 1 / row 8 execution.                    |
| Assess control-loop impact (retry behavior, tool-call reliability) | AE (A)  | Rows 13-15 — what the model does changes.   |
| Adjust retry and backoff thresholds                                | AE (R)  | Row 15.                                     |
| Run context-quality eval gate                                      | CE (A)  | Row 10.                                     |
| Run outcome eval gate                                              | AE (A)  | Row 11.                                     |
| Execute the rollout (feature-flag, canary, rollback)               | Plat (A) | Row 19 A.                                  |
| Update cost dashboards                                             | Plat (R) | Row 17.                                    |

Both scenarios exit with a clean DRI per step and no cross-column
accountability collisions. If a scenario produces two As on one
sub-decision, the RACI is wrong — not the scenario.

## 4. Rubric / review checklist

Score each row 0-2; passing >= 14/20.

| Dimension                                            | 0                                      | 1                                        | 2                                                                            |
|------------------------------------------------------|----------------------------------------|------------------------------------------|------------------------------------------------------------------------------|
| RACI covers the required artifacts                   | <10 artifacts                          | 10-15 artifacts                          | >= 18 artifacts incl. injection-response and model rotation                   |
| Exactly one A per row                                | Multiple As on >=2 rows                | Multiple As on 1 row                     | Exactly one A on every row                                                   |
| CE/AE split uses a stated rule                       | Assignments feel ad-hoc                | Rule mentioned, inconsistently applied   | Rule stated, applied, and tie-breakers listed                                |
| Memory is CE, not AE                                 | Memory marked A=AE                     | Memory split without justification       | Memory A=CE with stated reason (envelope read)                               |
| Ambiguous cases resolved (not ducked)                | 0-1 ambiguous case addressed           | 2 addressed                              | 3+ ambiguous cases walked through with the rule                              |
| Org-size variation covered                           | Not mentioned                          | Mentioned in prose                       | Table showing startup / mid / enterprise shifts                              |
| Handshake doc present and bidirectional              | Missing or one-sided                   | Present, uneven                          | Both CE->AE and AE->CE sides specified with named fields                     |
| RACI survives Scenario 1 (new tool)                  | Produces 2 As or missing DRIs          | Produces 1 DRI but loose mapping         | Clean DRI per sub-decision, traced back to row                               |
| RACI survives Scenario 2 (model rotation)            | Produces 2 As or missing DRIs          | Produces 1 DRI but loose mapping         | Clean DRI per sub-decision, traced back to row                               |
| Security role sized correctly                        | Sec A on every security-adjacent row   | Sec A everywhere or nowhere              | Sec A on injection-response; C elsewhere                                     |

## 5. Common mistakes

- **One role owns everything.** If CE is A on >12 rows or AE is A on >10,
  the split has collapsed back into one role. Re-apply the see/do rule.
- **Both roles Accountable on the same row.** Classic RACI anti-pattern.
  If two roles must sign off, promote one to A and make the other R or
  C; split the row into two if the work really is two artifacts.
- **Memory marked AE.** Memory is a read into the envelope — it changes
  what the model sees. CE owns it in this framing (row 2). Confirmed by
  [[memory-tier-taxonomy-and-promotion-policy]] sitting in the CE track,
  not the AE track.
- **Tool allowlist marked AE.** Tools are AE, allowlists are CE. The
  tool exists before the step; the allowlist is a per-step envelope
  decision.
- **Security Accountable on every security-adjacent row.** Sec cannot be
  A on 5 rows without becoming a bottleneck. Keep Sec A on
  injection-incident (row 18) and C on envelope-boundary filters, tool
  definitions, and memory. If Sec is A on row 18, CE and AE are still R
  for envelope-side and loop-side mitigations respectively.
- **Caching strategy and caching infra collapsed into one row.** They
  have different owners — design (CE) vs. operation (Plat). Keep them
  as two rows (8 and 9).
- **Context and outcome evals collapsed into "evals".** They measure
  different things and are owned by different roles. Keep as two rows
  (10 and 11).
- **No handshake doc.** Without a day-one handshake, the two roles
  discover schema mismatches during integration — which is the most
  expensive place to discover them.
- **RACI lives in a wiki, not the repo.** A RACI that isn't version
  controlled drifts from the code. Check it in next to the agent code
  it governs.

## 6. References

- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The
  **Govern** function explicitly requires "roles, responsibilities,
  and lines of communication related to mapping, measuring, and
  managing AI risks" to be documented and assigned. The RACI in §2.1
  is the operational form of that requirement for an agent platform.
- MITRE ATLAS — `https://atlas.mitre.org/`. Prompt-injection and
  tool-abuse techniques (LLM Prompt Injection, LLM Jailbreak, LLM
  Plugin Compromise) have response surfaces in both the envelope and
  the control loop; row 18's two-R / one-A shape reflects that split.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  ML01 (Input Manipulation) maps to row 12 (envelope-boundary safety
  filters, CE owns); ML02 (Data Poisoning) maps to rows 2 and 4
  (memory and retrieval, CE A); ML09 (Output Integrity) maps to rows
  11 and 13 (outcome evals and graph, AE owns).
- Parent curriculum's `agentic-ai-engineer` track. The sibling track
  defines what the AE role produces end-to-end; this RACI is the
  interface between that track's artifacts and the CE track's
  envelope work. Use the two tracks together when staffing a project.
- In-module cross-links: [[per-step-envelope-design-for-one-workflow]]
  (ex-01) is the envelope artifact CE owns on row 1;
  [[cross-call-continuity-and-compaction-policy]] (ex-02) is row 3;
  [[subagent-handoff-contract-via-langgraph]] (ex-03) is row 7;
  [[read-cognition-and-manus-essays-and-annotate]] (ex-04) supplies
  the vocabulary ("context engineering is the practice of designing
  what the model sees") that justifies the see/do rule in §2.4.
