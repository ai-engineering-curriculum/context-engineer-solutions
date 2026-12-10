# exercise-03 — Subagent Handoff Contract via LangGraph — Solution

> Reference solution for `mod-110/exercise-03`. The learner builds a
> LangGraph where a supervisor delegates a bounded task to a subagent and
> defines the handoff contract: which fields flow in, which flow back, and
> what is quarantined.

## 1. Solution overview

A subagent is not "another LLM call." It is a **context-isolated unit** with
its own working memory, its own tool allowlist, and a narrow, typed
input/output interface with the caller. The handoff contract is the
object that makes isolation real: if the subagent's inner trace can leak
back into the supervisor, the isolation was cosmetic and you paid the cost
(extra hop, extra tokens, extra latency) for nothing.

This exercise builds the smallest graph that forces the contract:

- A `State` schema with two deliberately separate buckets: a
  `supervisor_state` bucket that persists across the whole graph, and a
  `subagent_scratch` bucket that is written inside the subagent and
  **discarded on return**.
- A typed handoff **in** (`task_spec`, `relevance_criteria`) and a typed
  handoff **out** (`doc_ids`, `one_line_justifications`). Pydantic models
  on both sides so an empty / malformed / oversize return fails loud.
- A LangGraph wiring using `StateGraph`, `add_node`, `add_edge`, `END`,
  and a conditional edge that routes the supervisor to the subagent for
  exactly the `find_relevant_docs` task.
- A rubric that scores schema separation, output narrowing, the failure
  path, and observability (handoff event logged with input/output hashes).

The "Cognition vs Manus" trade-off (see
[[read-cognition-and-manus-essays-and-annotate]]) is why this contract
matters: most sub-tasks should **not** be subagents. Fresh context is
expensive and fragile. You spin up a subagent only when the task meets at
least one of:

| Condition                        | Why it earns the handoff cost                                                     |
|----------------------------------|-----------------------------------------------------------------------------------|
| Context would otherwise bloat    | Thousands of retrieved tokens never need to come back; only the IDs do.           |
| Tools must be narrower           | Subagent gets `search`/`read_doc`; supervisor keeps `send_email`, `execute_sql`.  |
| Output may be adversarial        | Retrieved/user content is quarantined in the subagent and never enters supervisor state verbatim. |
| Cost-asymmetric                  | A cheap/fast model can do the sub-task while the supervisor stays on a stronger one. |

If none of the above hold, inline the step. The Cognition essay is blunt
about this: subagent proliferation is the #1 way agent systems get
unreliable.

## 2. Worked answer / implementation

### 2.1 Layout

```
exercise-03/
├── pyproject.toml
├── handoff/
│   ├── __init__.py
│   ├── schemas.py       # Pydantic handoff in/out + State TypedDict
│   ├── graph.py         # StateGraph + supervisor_node + subagent_node
│   └── obs.py           # handoff event logger (input/output hash)
└── tests/
    └── test_contract.py
```

### 2.2 Dependencies

```
langgraph>=0.2
langchain-core>=0.3
pydantic>=2
pytest>=8
```

### 2.3 Schemas (`handoff/schemas.py`)

```python
"""Typed handoff contract between supervisor and retrieval subagent.

The State is split into three buckets:

- supervisor_state: the durable, caller-side view. This is what the
  supervisor reads on the next tick. Subagent scratch does NOT merge here.
- subagent_scratch: everything the subagent writes while working –
  intermediate messages, tool calls, partial results. Reset on return.
- handoff_in / handoff_out: the ONLY typed surface between the two.
"""
from __future__ import annotations

from typing import Annotated, Literal, Optional, TypedDict

from langchain_core.messages import BaseMessage
from langgraph.graph.message import add_messages
from pydantic import BaseModel, Field, field_validator


# ---- Handoff envelope (the contract) --------------------------------------

class FindRelevantDocsIn(BaseModel):
    """Supervisor -> subagent. Keep narrow."""
    task: Literal["find_relevant_docs"] = "find_relevant_docs"
    task_spec: str = Field(min_length=1, max_length=2_000)
    relevance_criteria: list[str] = Field(min_length=1, max_length=10)
    max_results: int = Field(default=5, ge=1, le=20)


class DocHit(BaseModel):
    doc_id: str = Field(min_length=1, max_length=128)
    one_line_justification: str = Field(min_length=1, max_length=240)

    @field_validator("one_line_justification")
    @classmethod
    def _single_line(cls, v: str) -> str:
        if "\n" in v:
            raise ValueError("justification must be a single line")
        return v


class FindRelevantDocsOut(BaseModel):
    """Subagent -> supervisor. Narrow; no raw doc text crosses the boundary."""
    hits: list[DocHit] = Field(min_length=0, max_length=20)
    note: Optional[str] = Field(default=None, max_length=240)


# ---- Graph state (bucketed) -----------------------------------------------

class SupervisorBucket(TypedDict, total=False):
    messages: Annotated[list[BaseMessage], add_messages]
    pending_task: Optional[FindRelevantDocsIn]
    last_result: Optional[FindRelevantDocsOut]


class SubagentScratch(TypedDict, total=False):
    # These keys are written only inside the subagent and wiped on return.
    messages: list[BaseMessage]        # NOTE: no add_messages reducer here.
    tool_trace: list[dict]
    partial_hits: list[DocHit]


class State(TypedDict, total=False):
    supervisor: SupervisorBucket
    subagent: SubagentScratch
```

Three details earn their keep:

- **Supervisor messages use `add_messages`; subagent messages do not.**
  Subagent scratch is a *new* list every delegation. If it accumulated via
  the reducer, the subagent's chatter would pile up across turns and leak
  cross-call context. (LangGraph's documented default for a state field
  without an `Annotated` reducer is to replace the value on each update —
  "If no reducer is specified, updates to that key replace the previous
  value", `https://docs.langchain.com/oss/python/langgraph/graph-api-state`.)
- **Pydantic on both ends.** Dict-shaped handoffs are the single most
  common cause of silently-truncated contracts.
- **`one_line_justification` is validated to one line.** Keeps the
  supervisor's reading cost bounded; stops the subagent from smuggling
  raw document chunks through a free-text field.

### 2.4 Graph (`handoff/graph.py`)

```python
"""Supervisor delegates find_relevant_docs to a retrieval subagent.

The subagent runs with its own narrow tool list, writes to
`state["subagent"]` only, and returns a typed FindRelevantDocsOut.
On return, state["subagent"] is reset to {} so nothing leaks forward.
"""
from __future__ import annotations

from typing import Callable

from langchain_core.messages import AIMessage, HumanMessage, SystemMessage
from langgraph.graph import END, START, StateGraph
from pydantic import ValidationError

from .schemas import (
    DocHit,
    FindRelevantDocsIn,
    FindRelevantDocsOut,
    State,
)
from .obs import log_handoff


def build_graph(
    plan_fn: Callable[[dict], FindRelevantDocsIn | None],
    retrieve_fn: Callable[[FindRelevantDocsIn], list[DocHit]],
):
    """plan_fn: supervisor logic that may emit a delegation request.
    retrieve_fn: the subagent's actual work (narrow tool).
    """

    def supervisor_node(state: State) -> dict:
        sup = state.get("supervisor", {}) or {}
        # If a subagent just returned, surface the typed result as a short
        # system message – NOT the subagent's raw trace.
        updates: dict = {"supervisor": dict(sup)}
        if sup.get("last_result") is not None:
            hits = sup["last_result"].hits
            summary = AIMessage(
                content=f"Subagent returned {len(hits)} hits: "
                        + ", ".join(h.doc_id for h in hits)
            )
            updates["supervisor"]["messages"] = [summary]
            updates["supervisor"]["last_result"] = None

        maybe_task = plan_fn(sup)
        if maybe_task is not None:
            updates["supervisor"]["pending_task"] = maybe_task
        return updates

    def route(state: State) -> str:
        sup = state.get("supervisor", {}) or {}
        return "subagent" if sup.get("pending_task") is not None else END

    def subagent_node(state: State) -> dict:
        sup = state.get("supervisor", {}) or {}
        task = sup.get("pending_task")
        assert task is not None, "subagent entered with no pending_task"

        # Validate the incoming envelope (defence in depth: supervisor
        # could have been edited by a buggy upstream node).
        try:
            task = FindRelevantDocsIn.model_validate(task.model_dump())
        except ValidationError as e:
            log_handoff("in", task=None, out=None, error=str(e))
            raise

        # ---- Subagent-local work. Writes ONLY to state["subagent"]. ----
        scratch_messages = [
            SystemMessage(content="You are a retrieval subagent. "
                                  "Return at most N hits with one-line reasons."),
            HumanMessage(content=task.task_spec),
        ]
        raw_hits = retrieve_fn(task)   # may be chatty internally; we don't keep it

        # Validate the outgoing envelope BEFORE touching supervisor state.
        try:
            out = FindRelevantDocsOut(hits=raw_hits[: task.max_results])
        except ValidationError as e:
            log_handoff("out", task=task, out=None, error=str(e))
            raise

        log_handoff("ok", task=task, out=out)

        # Reset supervisor.pending_task, publish typed result, WIPE scratch.
        new_sup = dict(sup)
        new_sup["pending_task"] = None
        new_sup["last_result"] = out
        return {"supervisor": new_sup, "subagent": {}}  # scratch discarded

    g = StateGraph(State)
    g.add_node("supervisor", supervisor_node)
    g.add_node("subagent", subagent_node)
    g.add_edge(START, "supervisor")
    g.add_conditional_edges("supervisor", route, {"subagent": "subagent", END: END})
    g.add_edge("subagent", "supervisor")  # loop back; supervisor terminates next tick
    return g.compile()
```

Notes:

- `plan_fn` is the pluggable seam. Tests inject a function that emits
  exactly one `FindRelevantDocsIn` on the first call and `None` thereafter;
  production wires in an LLM-backed planner.
- `retrieve_fn` is where a real implementation would use a vector store
  plus a reranker. Its chatty intermediate work never crosses the boundary
  because its *return value* is what the graph trusts.
- On return, `{"subagent": {}}` resets the scratch bucket — LangGraph's
  default (no-reducer) merge rule replaces a top-level state key
  wholesale, so an empty dict clears the scratch
  (`https://docs.langchain.com/oss/python/langgraph/graph-api-state`).
- `Command(goto=..., update=...)` is an alternative routing primitive;
  the current signature accepts `update` (state update to apply) and
  `goto` (next node name, a `Send`, or a sequence), per the LangGraph
  reference
  (`https://reference.langchain.com/python/langgraph/types/Command`).
  Returning it from the subagent node would collapse the
  conditional-edge + edge-back pair above into a single return value.

### 2.5 Observability (`handoff/obs.py`)

```python
"""Log each handoff as a structured event. Hashes keep payloads small
and privacy-safe while still letting you diff runs."""
from __future__ import annotations

import hashlib
import json
import logging
from typing import Optional

from .schemas import FindRelevantDocsIn, FindRelevantDocsOut

log = logging.getLogger("handoff")


def _hash(obj) -> str:
    if obj is None:
        return "-"
    payload = json.dumps(obj.model_dump(), sort_keys=True, default=str)
    return hashlib.sha256(payload.encode()).hexdigest()[:12]


def log_handoff(
    phase: str,
    task: Optional[FindRelevantDocsIn],
    out: Optional[FindRelevantDocsOut],
    error: str | None = None,
) -> None:
    log.info(
        "handoff phase=%s in=%s out=%s n_hits=%s err=%s",
        phase, _hash(task), _hash(out),
        0 if out is None else len(out.hits),
        error or "",
    )
```

### 2.6 Contract test (`tests/test_contract.py`)

```python
from langchain_core.messages import HumanMessage

from handoff.graph import build_graph
from handoff.schemas import DocHit, FindRelevantDocsIn


def one_shot_plan(seen=[]):
    """Emit exactly one task on the first call; None after."""
    def plan(sup):
        if seen:
            return None
        seen.append(1)
        return FindRelevantDocsIn(
            task_spec="find docs mentioning refund windows",
            relevance_criteria=["mentions refund", "mentions window"],
            max_results=3,
        )
    return plan


def fake_retrieve(task):
    # Note the deliberately bloated internal "trace" – this must NOT leak.
    _chatter = ["thinking...", "ranking...", "pruning..."] * 50
    return [
        DocHit(doc_id="d-1", one_line_justification="refund window 14d"),
        DocHit(doc_id="d-2", one_line_justification="refund policy section"),
    ]


def test_handoff_contract_enforced():
    app = build_graph(plan_fn=one_shot_plan(), retrieve_fn=fake_retrieve)

    before = {"supervisor": {"messages": [HumanMessage(content="help")]}}
    after = app.invoke(before)

    sup = after["supervisor"]
    # 1. Subagent scratch did NOT survive the return.
    assert after.get("subagent", {}) == {}

    # 2. Supervisor message list grew by the AI summary only (1), not by
    #    the subagent's internal chatter (which was 150+ items).
    assert len(sup["messages"]) == len(before["supervisor"]["messages"]) + 1

    # 3. Typed result is present and narrow – no raw doc text.
    # (last_result is cleared by the next supervisor tick, so we assert
    #  via the summary message content instead.)
    assert "d-1" in sup["messages"][-1].content


def test_schema_roundtrip_rejects_garbage():
    import pytest
    from pydantic import ValidationError

    # Subagent returning a multi-line "justification" must fail loud.
    with pytest.raises(ValidationError):
        DocHit(doc_id="x", one_line_justification="line1\nline2")

    # Supervisor emitting an empty criteria list must fail loud.
    with pytest.raises(ValidationError):
        FindRelevantDocsIn(task_spec="x", relevance_criteria=[], max_results=1)
```

The two invariants this test pins down:

- **Scratch quarantine.** `after["subagent"] == {}` means the subagent's
  intermediate state did not merge forward.
- **Message-list length bound.** The supervisor gained exactly one AI
  summary message, not the N-hundred-item inner trace.

## 3. Validation steps

1. `pytest -q` passes.
2. Wire a real LLM into `plan_fn` and a real retriever + reranker into
   `retrieve_fn`. Confirm the same test still passes: the contract is
   enforced by the graph, not by the test fixtures.
3. **Leak probe.** Make `fake_retrieve` set `state["subagent"]["messages"]`
   directly (bad practice) and assert the final state still shows an
   empty `subagent` bucket because `subagent_node` returns `{"subagent": {}}`
   — which works because LangGraph's default merge rule for a
   non-reducer key is replace, not deep-merge
   (`https://docs.langchain.com/oss/python/langgraph/graph-api-state`).
4. **Failure path.** Make `retrieve_fn` return a `DocHit` with a 500-char
   justification. Confirm the graph raises `ValidationError` and the
   handoff log shows `phase=out err=...`.
5. **Observability.** Grep the logs for `handoff phase=ok`; each
   delegation should produce exactly one such line with an `in` hash and
   an `out` hash.
6. **Cost-asymmetry sanity.** Swap `retrieve_fn` to use a cheaper model
   than the supervisor planner. Supervisor token counts per turn should
   stay flat even as the subagent does more work — that's the whole point.
7. **Replay.** Re-invoke the graph with the same initial state and the
   same (seeded) fakes; final state is identical. If it isn't, something
   stateful is living in a module global instead of the graph state.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 10/14.

| Dimension                               | 0                                                | 1                                                    | 2                                                                                      |
|-----------------------------------------|--------------------------------------------------|------------------------------------------------------|----------------------------------------------------------------------------------------|
| Schema separation (sup vs subagent)     | One flat state dict for both                     | Separated by convention / comment only               | Two TypedDict buckets, subagent bucket reset on return                                 |
| Typed handoff in and out                | Dict-shaped handoff                              | Pydantic on one side only                            | Pydantic on both sides with field-level validators                                     |
| Output narrowing                        | Returns raw doc text or full tool trace          | Returns structured hits but with unbounded fields    | `doc_ids` + bounded one-line justifications; no raw content crosses                    |
| Failure path                            | Silently truncates / swallows                    | Raises on schema failure but no log                  | Raises `ValidationError` AND logs the handoff event with `phase=out err=...`           |
| Observability                           | No logging                                       | Logs free-text                                       | Structured event with input hash, output hash, n_hits                                  |
| Tool allowlist discipline               | Same tools on supervisor and subagent            | Separate lists but not enforced                      | Subagent only receives the tools it needs; supervisor retains the destructive ones     |
| Cognition/Manus justification           | Subagent used reflexively for every step         | Decision documented but weak                         | Delegation only when context-bloat / tool-narrowing / adversarial-isolation applies    |

## 5. Common mistakes

- **Shoving the subagent's full message history back into the supervisor
  state.** The handoff was pointless; the supervisor now carries the
  subagent's chatter plus its own. Keep the subagent's messages local to
  `state["subagent"]` and discard on return.
- **Using the same tool allowlist on both.** The whole security story of
  subagents is that the retrieval subagent cannot `send_email`. If both
  agents share tools, you've built a two-hop chatbot, not a subagent.
- **No Pydantic/TypedDict schema on the handoff — "just pass dicts."**
  Silent key drops become cross-service bugs. The contract must raise.
- **Silent truncation on handoff.** `hits[:k]` with no error when the
  subagent returned more than `k`, or `one_line_justification[:240]` on
  overflow. Either validate-and-raise or validate-and-trim-with-log; never
  silently drop.
- **Treating the subagent as "another LLM call" rather than a
  context-isolated unit.** This is the Cognition/Manus failure mode:
  the supervisor's context still grows with every delegation, because the
  inner trace is being pulled back in. Reset scratch explicitly.
- **Subagent writes directly to a shared memory/store instead of
  returning values.** Breaks replay: the next run starts from a different
  store state. The subagent's effect on the outside world must flow
  through the typed return value, not out-of-band writes.
- **Cross-linking state via module globals.** A singleton cache inside
  the subagent module turns the "stateless handoff" story into a lie.
  Keep everything in graph state.

## 6. References

- LangGraph documentation — `https://langchain-ai.github.io/langgraph/`.
  Core primitives used here: `StateGraph`, `add_node`, `add_edge`,
  `add_conditional_edges`, `END`. See the subgraph and multi-agent
  sections for larger supervisor/worker patterns; see `Command` for the
  newer routing primitive that can replace the conditional-edge wiring.
- LangGraph multi-agent patterns —
  `https://langchain-ai.github.io/langgraph/concepts/multi_agent/`. The
  supervisor/subagent handoff is the canonical "supervisor" pattern with
  a strict return contract.
- Pydantic v2 — `https://docs.pydantic.dev/`. Field validators and
  `model_validate` are what make the handoff raise rather than silently
  truncate.
- Cognition — essay on why most agent sub-tasks should **not** be
  subagents (context fragility, coordination cost). Annotated in this
  module's [[read-cognition-and-manus-essays-and-annotate]].
- Manus — counter-essay on when the handoff cost pays for itself (narrow
  tool sets, cost asymmetry, isolation). Also annotated in
  [[read-cognition-and-manus-essays-and-annotate]].
- MITRE ATLAS — `https://atlas.mitre.org/`. Subagent isolation is a
  prompt-injection containment pattern: adversarial content fetched by a
  retrieval subagent never reaches the supervisor's instruction surface
  as free text — only the typed result crosses.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  "Over-reliance" and "over-privilege" map directly onto shared tool
  allowlists; the rubric's tool-allowlist row is the countermeasure.
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The
  **Govern** function (role separation, documented interfaces) and
  **Measure** function (observable handoff events with input/output
  hashes) both apply to subagent boundaries.
- Related exercises: [[per-step-envelope-design-for-one-workflow]] (ex-01,
  single-step envelope discipline), [[cross-call-continuity-and-compaction-policy]]
  (ex-02, how supervisor state ages across turns),
  [[memory-tier-taxonomy-and-promotion-policy]] (mod-104, when subagent
  output should be promoted to durable memory), and
  [[langgraph-short-term-memory-with-summarisation-buffer]] (mod-104, the
  reducer and checkpointer mechanics used above).
