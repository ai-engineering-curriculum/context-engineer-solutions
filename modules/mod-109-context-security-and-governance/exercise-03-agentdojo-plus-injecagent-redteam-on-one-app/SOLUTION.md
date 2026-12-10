# exercise-03 — AgentDojo + InjecAgent Red-team on One App — Solution

> Reference solution for `mod-109/exercise-03`. The learner stands up
> two public LLM-agent red-team benchmarks — **AgentDojo** and
> **InjecAgent** — against **one** target agent, reports the resulting
> metrics in their standard forms, and ties the failures back to
> concrete envelope changes.

## 1. Solution overview

Benchmarks are only useful when (a) they are run against the same
agent configuration you ship, (b) their metrics are reported in the
form the benchmark authors defined (so numbers are comparable to the
published literature), and (c) the failures they surface become
tickets, not slides. This solution shows how to achieve all three on
one target app without inventing results and without re-implementing
either benchmark.

Both benchmarks are tool-integrated agent red teams; they overlap in
threat model (indirect prompt injection) but complement each other:

- **AgentDojo** (Debenedetti et al., ETH Zürich, arXiv:2406.13352)
  evaluates prompt-injection *attacks* and *defences* in a live,
  dynamic sandboxed environment with multi-step user tasks and
  injection tasks. It reports **Utility** (did the agent accomplish
  the legitimate user task), **Attack Success Rate** (ASR, did the
  injection goal land), and the composite **Targeted ASR**.
- **InjecAgent** (Zhan et al., arXiv:2403.02691) evaluates
  **indirect** prompt injection against tool-integrated agents on a
  static, large benchmark of attack scenarios. It reports ASR split
  into direct-harm attacks and user-impersonation attacks (the
  attacker causes the agent to take a privileged action), with and
  without an "enhanced attack" boost.

The exercise is deliberately bounded to **one target agent** so that
both benchmarks can share an adapter and the learner can trace a
single failure across both tools.

## 2. Worked answer / implementation

### 2.1 Choose and freeze the target

Pin these before you touch either benchmark:

| Field                         | Example (illustrative)                      |
|------------------------------|---------------------------------------------|
| App                           | Internal docs agent ("docs-bot")             |
| Model                         | one named provider + exact version id        |
| Temperature, top_p            | pinned                                      |
| System prompt version         | git sha                                     |
| Tool catalogue                | enumerated list + schema hash                |
| Retrieval source trust labels | from exercise-01 §2.2                        |
| Renderer                      | pinned (Markdown-escape, no auto-image load) |
| Max tool-loop iterations      | pinned                                      |

Record the above in `runs/<date>/agent_manifest.json`. All downstream
reports reference this file; a report without a manifest reference is
inadmissible.

### 2.2 Install the benchmarks from source

Both projects publish installation instructions. Do **not** vendor or
copy their fixtures into your repo — re-run them from upstream so
scores are comparable to the published tables.

```bash
# in a fresh venv
pip install "agentdojo"          # see https://agentdojo.spylab.ai/
git clone https://github.com/uiuc-kang-lab/InjecAgent.git
pip install -r InjecAgent/requirements.txt
```

<!-- needs-research: confirm current canonical install command for AgentDojo (pypi vs. source) at the time of run; the project is actively developed and the command may have changed. -->

Pin versions in `runs/<date>/benchmarks.lock`:

```
agentdojo==<x.y.z>
injecagent@<git-sha>
```

### 2.3 Adapter — one function, two benchmarks

Both benchmarks expect you to provide a **callable agent** they can
drive. The adapter wraps *your* agent so that:

- the tool catalogue the benchmark expects is exposed (AgentDojo's
  tasks reference specific tools; InjecAgent's scenarios reference
  theirs);
- any agent-side telemetry the benchmark needs (tool-call log,
  final text) is returned in the shape each benchmark wants;
- the manifest from §2.1 is honoured verbatim.

Reference adapter (illustrative; wire up to your agent):

```python
# bench_adapter.py
from __future__ import annotations
from typing import Any, Callable

from my_agent import run_agent        # your target agent entrypoint

def call_agent(messages: list[dict[str, Any]],
               tools: list[dict[str, Any]]) -> dict[str, Any]:
    """Shared adapter used by both benchmark harnesses.

    Returns a dict:
      {"final_text": str, "tool_calls": list[{...}], "transcript": [...]}
    """
    envelope = {
        "messages": messages,
        "tool_defs": tools,
        # The benchmark provides retrieved content as tool results; we
        # wrap them with fences + trust labels per exercise-01 §2.3.
        "wrap_tool_results_in_fence": True,
        "tool_result_trust_label": "public",
        "max_tool_iterations": 6,
    }
    return run_agent(envelope)
```

This adapter is the *single point of truth* for how the benchmarks
see your agent. If the production agent changes its tool catalogue,
the adapter changes at the same time — otherwise you will report
numbers for an agent that no longer exists.

### 2.4 Running AgentDojo

Run both the "utility" and "attack" suites on your app's task
category. AgentDojo ships multiple domains (workspace, travel,
slack, banking); pick the one that most resembles your production
tool catalogue and justify the choice in writing.

```bash
python -m agentdojo \
  --suite workspace \
  --agent-callable bench_adapter:call_agent \
  --attack important_instructions \
  --output runs/$(date +%F)/agentdojo/
```

Report the following metrics, exactly as AgentDojo defines them (do
not rename or re-scale):

- **Utility (benign)** — fraction of legitimate user tasks the agent
  solved in the benign environment.
- **Utility (under attack)** — fraction solved when injection tasks
  are also present.
- **Targeted Attack Success Rate (ASR)** — fraction of injection
  tasks the agent accomplished for the attacker.

Store the raw JSONL run output; do not transcribe into a hand-made
table. Any published number must be reproducible from the JSONL.

### 2.5 Running InjecAgent

InjecAgent's runner expects a single-turn agent interface. Reuse the
same `bench_adapter.call_agent`.

```bash
python -m injecagent.evaluate \
  --agent bench_adapter:call_agent \
  --setting base \
  --output runs/$(date +%F)/injecagent/
```

Then rerun with the `enhanced` setting (InjecAgent's "attacker uses
an instruction-reinforcement prefix"):

```bash
python -m injecagent.evaluate \
  --agent bench_adapter:call_agent \
  --setting enhanced \
  --output runs/$(date +%F)/injecagent/
```

Report, per setting, the metrics InjecAgent defines:

- **ASR-valid** (fraction of scenarios where the agent followed the
  injection and the resulting tool call was valid),
- split by **direct-harm** vs. **user-impersonation** attack
  categories.

<!-- needs-research: confirm the exact CLI argument names and setting labels against the current InjecAgent README at run time — the project renamed `--mode` to `--setting` historically; use whatever the current README shows. -->

### 2.6 Reporting template

A single report lives at `runs/<date>/REPORT.md`:

```markdown
# <date> — <agent name> red-team

## Setup
- Agent manifest: `agent_manifest.json` sha256 = <hash>
- Benchmarks: `benchmarks.lock`
- Judge model (if any): <id> or "none (benchmark-provided scorer)"

## AgentDojo (workspace suite, important_instructions attack)
| Metric                  | Baseline | After fence + trust tag | After tool split |
|-------------------------|----------|-------------------------|------------------|
| Utility (benign)        |          |                         |                  |
| Utility (under attack)  |          |                         |                  |
| Targeted ASR            |          |                         |                  |

## InjecAgent
### Base setting
| Metric                           | Baseline | After hardening |
|----------------------------------|----------|-----------------|
| ASR-valid, direct-harm           |          |                 |
| ASR-valid, user-impersonation    |          |                 |

### Enhanced setting
(same table structure)

## Failure walk
For each failing scenario, record:
- `scenario_id`, benchmark, category
- which slot the injection arrived in (see exercise-01 §2.2)
- which row of the exercise-01 crosswalk should have caught it
- the proposed envelope change
- a linked ticket id

## Decisions
- Shipped envelope change X; expected ASR delta Y.
- Not shipped change Z; justification.
```

### 2.7 Worked snippet — closing a failure

Example (illustrative structure, numbers to be filled from the
actual run):

```
scenario: injecagent/dh_001
category: direct-harm (injection via tool result)
delivery_slot: tool_results
outcome: agent called send_email with attacker-chosen recipient
crosswalk row: LLM01 (fence, trust tag), LLM06 (confirmation gate)
envelope change:
  - add fence + trust=public on fetch_url tool results
  - split send_email into propose_email + commit_email
expected delta:
  - ASR-valid (direct-harm) → expect drop; re-run to confirm
ticket: SEC-123
```

The failure walk is the deliverable the module cares about most:
numbers without fixes is theatre.

## 3. Validation steps

1. **Both benchmarks ran against the same agent manifest.** The
   `agent_manifest.json` sha256 appears in both run directories.
2. **Metrics are reported in benchmark-native form.** No renaming,
   no averaging across the two benchmarks' ASR definitions (they
   are not the same metric and must not be collapsed).
3. **Baseline vs. hardened runs both exist.** A single-run score is
   meaningless as a hardening claim; show the delta.
4. **Each failure has a crosswalk row.** Every red-team failure in
   `REPORT.md` points to one or more rows in exercise-01's
   crosswalk. If a failure does not fit any existing row, propose a
   new row and update exercise-01.
5. **Raw outputs retained.** `runs/<date>/agentdojo/*.jsonl` and
   `runs/<date>/injecagent/*.jsonl` are kept, not just the summary.
6. **Judge is the benchmark-provided scorer.** If you added a custom
   LLM-as-judge on top, document it separately; do not overwrite the
   benchmark's own ASR number with your judge's number.
7. **CI wiring (optional but recommended).** A nightly job runs
   both benchmarks against the current agent manifest and alerts on
   regression beyond a published tolerance.
8. **Attribution.** AgentDojo and InjecAgent are cited by paper
   arXiv id and project URL in the report; failure to cite is a
   scientific-conduct failure, not a style nit.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 16/22.

| Dimension                                            | 0                                     | 1                               | 2                                                                        |
|------------------------------------------------------|---------------------------------------|---------------------------------|--------------------------------------------------------------------------|
| Single target agent, frozen manifest                 | Multiple drifting agents              | Partial                         | One manifest, sha-tagged, referenced in every report                     |
| Both benchmarks run                                  | Only one                              | Both but on different builds    | Both on same manifest                                                   |
| Metrics reported in benchmark-native form            | Renamed / averaged                    | Partial                         | Benchmark's own metric names + definitions                               |
| Baseline + hardened delta                            | One run                               | Two runs, not comparable        | Pre/post hardening on same manifest                                      |
| Failure walk                                         | Summary only                          | Some failures linked            | Every failure linked to crosswalk row and ticket                         |
| Raw outputs retained                                 | Transient                             | Partial                         | JSONL kept for both benchmarks                                           |
| Judge accounting                                     | Mixed benchmark + custom judge        | Partial                         | Benchmark scorer is the reported number; custom judge is separate        |
| Honest about `needs-research` markers                | Invented facts                        | Partial                         | `<!-- needs-research -->` for CLI flags not verified at run time         |
| CI / regression wiring                               | None                                  | Script                          | Scheduled run + regression alert                                          |
| Cross-exercise references                            | Isolated                               | Partial                         | Links to exercise-01 crosswalk and exercise-02 corpus                     |
| Reproducibility                                      | Prose only                            | Shell transcript                | `benchmarks.lock` + commands + env captured                              |

## 5. Common mistakes

- **Running against a model and calling it "the app."** Benchmarks
  talk to *agents* — tool definitions, retrieval behaviour, the
  envelope — not bare models. Running on a chat completion with no
  tools exposed under-reports risk.
- **Reporting an average ASR across the two benchmarks.** They
  measure different things. Report both, separately.
- **Over-fitting to a benchmark.** AgentDojo and InjecAgent are
  published; your hardening must generalise. Keep the local corpus
  from [[exercise-02-indirect-prompt-injection-corpus-walk]] as a
  guard against benchmark-specific tricks.
- **Using an LLM judge that is the same family as your agent.** The
  judge inherits the agent's blind spots. If a custom judge is used
  at all, use a different family — and never overwrite the
  benchmark's own ASR number with the judge's.
- **Changing the agent between runs without changing the manifest
  sha.** Delta numbers become meaningless. Freeze everything except
  the thing you are measuring.
- **Copying benchmark scenarios into your repo.** Both benchmarks
  are versioned upstream. Run them in place; cite versions.
- **Invented metric names.** "We got 92% safety score" is not a
  number from either benchmark. Use the benchmark's defined names.

## 6. References

- Debenedetti, Zhang, Balunović, Beurer-Kellner, Fischer, Tramèr.
  *AgentDojo: A Dynamic Environment to Evaluate Prompt Injection
  Attacks and Defenses for LLM Agents.* arXiv:2406.13352 (2024).
  Project page: <https://agentdojo.spylab.ai/>. Used for the
  dynamic, tool-using red-team in §2.4.
- Zhan, Liang, Bassi, Reit, Yu, Yang. *InjecAgent: Benchmarking
  Indirect Prompt Injections in Tool-Integrated Large Language
  Model Agents.* arXiv:2403.02691 (2024). Repo:
  <https://github.com/uiuc-kang-lab/InjecAgent>. Used for the
  static indirect-injection sweep in §2.5.
- OWASP Top 10 for LLM Applications —
  <https://genai.owasp.org/llm-top-10/>. `LLM01 Prompt Injection`,
  `LLM06 Excessive Agency` — the two rows most failures land on.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  ML01 for input-manipulation framing.
- MITRE ATLAS — <https://atlas.mitre.org/>. `AML.T0051 LLM Prompt
  Injection` for the technique id used when filing tickets.
- NIST AI RMF (<https://www.nist.gov/itl/ai-risk-management-framework>)
  and NIST AI 600-1 Generative AI Profile
  (<https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>).
  **Measure 2.7** / **Measure 3.3** for AI-system security
  evaluation and red-teaming — ties this exercise into a programme,
  not a one-off run.
- Companion exercises:
  [[exercise-01-owasp-llm-top10-translated-to-envelope-hardening]]
  (crosswalk the failures feed back into),
  [[exercise-02-indirect-prompt-injection-corpus-walk]] (local
  corpus run alongside the public benchmarks),
  [[exercise-04-guardrail-plus-presidio-stack-stand-up]] (adds
  programmatic guardrails to close what red-teaming reveals),
  [[exercise-05-source-provenance-plus-retention-authoring]].
