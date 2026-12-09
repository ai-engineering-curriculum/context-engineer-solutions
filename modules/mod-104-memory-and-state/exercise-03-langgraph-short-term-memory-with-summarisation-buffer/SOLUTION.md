# exercise-03 — LangGraph Short-Term Memory with Summarisation Buffer — Solution

> Reference solution for `mod-104/exercise-03`. The learner builds a
> LangGraph agent that uses a summarisation buffer for short-term memory:
> recent turns live verbatim; older turns are compressed into a rolling
> summary that stays in the state.

## 1. Solution overview

Short-term memory inside a graph has two competing requirements:

- **Fidelity near the user.** The last several turns need to be verbatim so
  the model can resolve co-reference, callbacks, and corrections.
- **Durability under budget.** Older turns need to be *present* (so facts
  mentioned earlier don't fall out of context) but *compressed* (so the
  window doesn't grow unbounded).

LangGraph's state model supports both directly: a `MessagesState`-shaped
graph with the `add_messages` reducer carries the verbatim tail, and a
separate `summary` field on the state carries the rolling compression.
A dedicated `summarize` node condenses the oldest messages when the tail
exceeds a budget, and then **removes** the condensed messages from state
so they don't double-count. LangGraph's `RemoveMessage` is the primitive
for that removal.

The deliverable is a small, testable graph + two deterministic test
scenarios that prove the buffer is doing work.

## 2. Worked answer / implementation

### 2.1 Layout

```
exercise-03/
├── pyproject.toml
├── summary_buffer/
│   ├── __init__.py
│   ├── graph.py          # the graph definition
│   └── summarizer.py     # pluggable summarizer (fake + real)
└── tests/
    ├── test_buffer.py
    └── test_persistence.py
```

### 2.2 Dependencies

```
langgraph>=0.2
langchain-core>=0.3
pytest>=8
# Optional: an LLM provider SDK (anthropic, openai, ...). Tests use the fake summarizer.
```

### 2.3 Graph with summary buffer (`summary_buffer/graph.py`)

```python
"""LangGraph short-term memory graph with a rolling summarisation buffer.

State:
  messages: BaseMessage[]  – verbatim tail (via add_messages reducer)
  summary:  str            – rolling summary of older turns (opaque to tools)

Flow: user turn → chat → (if tail too long) summarize → END
"""

from __future__ import annotations

from typing import Annotated, Callable, TypedDict

from langchain_core.messages import (
    AIMessage,
    BaseMessage,
    HumanMessage,
    RemoveMessage,
    SystemMessage,
)
from langgraph.checkpoint.memory import MemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.graph.message import add_messages


class State(TypedDict):
    messages: Annotated[list[BaseMessage], add_messages]
    summary: str


# Tail budget: keep the most recent `KEEP` messages verbatim; everything
# older is eligible for summarisation.
KEEP = 6
# Trigger: summarise when the tail would exceed this many messages.
TRIGGER = 10


def build_graph(
    chat_fn: Callable[[list[BaseMessage]], AIMessage],
    summarize_fn: Callable[[list[BaseMessage], str], str],
    checkpointer=None,
):
    """Return a compiled LangGraph.

    chat_fn:      takes [SystemMessage(summary?)] + tail -> AIMessage
    summarize_fn: takes (messages_to_fold, prior_summary) -> new_summary
    """

    def chat(state: State) -> dict:
        prelude: list[BaseMessage] = []
        if state.get("summary"):
            prelude.append(SystemMessage(
                content=f"Prior conversation summary:\n{state['summary']}"
            ))
        reply = chat_fn(prelude + state["messages"])
        return {"messages": [reply]}

    def should_summarize(state: State) -> str:
        return "summarize" if len(state["messages"]) > TRIGGER else END

    def summarize(state: State) -> dict:
        messages = state["messages"]
        if len(messages) <= KEEP:
            return {}
        fold = messages[:-KEEP]            # oldest N; summarise these
        new_summary = summarize_fn(fold, state.get("summary", ""))
        # Return RemoveMessage entries so the reducer drops the folded turns,
        # plus the updated summary field.
        removals = [RemoveMessage(id=m.id) for m in fold if m.id is not None]
        return {"messages": removals, "summary": new_summary}

    g = StateGraph(State)
    g.add_node("chat", chat)
    g.add_node("summarize", summarize)
    g.add_edge(START, "chat")
    g.add_conditional_edges("chat", should_summarize, {"summarize": "summarize", END: END})
    g.add_edge("summarize", END)
    return g.compile(checkpointer=checkpointer or MemorySaver())
```

### 2.4 Summariser (`summary_buffer/summarizer.py`)

```python
"""Two summariser implementations:

- `fake_summarizer`: deterministic concatenation used in tests.
- `llm_summarizer_factory`: wraps a chat model (e.g., ChatAnthropic) to
  produce a structured summary with explicit sections.
"""

from __future__ import annotations

from typing import Callable

from langchain_core.messages import BaseMessage, HumanMessage, SystemMessage


_SUMMARY_SYSTEM = (
    "You are summarising prior turns of a conversation so a downstream "
    "agent can continue coherently. Preserve: user name/role/preferences, "
    "decisions made, open questions, and factual commitments. Discard: "
    "verbatim pleasantries. Output at most 10 bullet points under the "
    "headings Facts, Decisions, Open. Do not invent facts not in the turns."
)


def fake_summarizer(fold: list[BaseMessage], prior_summary: str) -> str:
    bullets = [f"- {m.type}: {m.content[:80]}" for m in fold]
    lines = ["Facts:"] + bullets
    if prior_summary:
        lines.insert(0, f"(prior) {prior_summary[:200]}")
    return "\n".join(lines)


def llm_summarizer_factory(chat_model) -> Callable[[list[BaseMessage], str], str]:
    """`chat_model` is any LangChain chat model exposing .invoke([messages])."""

    def summarize(fold: list[BaseMessage], prior_summary: str) -> str:
        transcript = "\n".join(f"{m.type.upper()}: {m.content}" for m in fold)
        prompt = [
            SystemMessage(content=_SUMMARY_SYSTEM),
            HumanMessage(content=(
                f"Prior summary (may be empty):\n{prior_summary}\n\n"
                f"New turns to fold in:\n{transcript}"
            )),
        ]
        out = chat_model.invoke(prompt)
        return out.content if hasattr(out, "content") else str(out)

    return summarize
```

### 2.5 Tests

`tests/test_buffer.py`:

```python
from langchain_core.messages import AIMessage, HumanMessage
from summary_buffer.graph import build_graph, KEEP, TRIGGER
from summary_buffer.summarizer import fake_summarizer


def echo_chat(messages):
    # Deterministic "model": echoes the last human turn.
    last = next((m for m in reversed(messages) if m.type == "human"), None)
    return AIMessage(content=f"ack: {last.content if last else ''}", id=f"ai-{len(messages)}")


def test_tail_kept_below_trigger():
    app = build_graph(chat_fn=echo_chat, summarize_fn=fake_summarizer)
    cfg = {"configurable": {"thread_id": "t1"}}
    state = {"messages": [], "summary": ""}
    for i in range(3):
        state = app.invoke({"messages": [HumanMessage(content=f"msg {i}", id=f"h{i}")]}, cfg)
    assert state["summary"] == ""
    assert len(state["messages"]) == 6  # 3 human + 3 ai replies


def test_summary_fires_when_trigger_hit():
    app = build_graph(chat_fn=echo_chat, summarize_fn=fake_summarizer)
    cfg = {"configurable": {"thread_id": "t2"}}
    state = {"messages": [], "summary": ""}
    # 7 turns -> 14 messages -> exceeds TRIGGER=10; summarise must fire.
    for i in range(7):
        state = app.invoke({"messages": [HumanMessage(content=f"msg {i}", id=f"h{i}")]}, cfg)
    assert state["summary"] != ""
    assert len(state["messages"]) <= KEEP + 2   # +2 for the latest turn pair
```

`tests/test_persistence.py`:

```python
from langchain_core.messages import AIMessage, HumanMessage
from langgraph.checkpoint.memory import MemorySaver
from summary_buffer.graph import build_graph
from summary_buffer.summarizer import fake_summarizer


def echo_chat(messages):
    last = next((m for m in reversed(messages) if m.type == "human"), None)
    return AIMessage(content=f"ack: {last.content}", id=f"ai-{len(messages)}")


def test_thread_isolation_and_resume():
    cp = MemorySaver()
    app = build_graph(chat_fn=echo_chat, summarize_fn=fake_summarizer, checkpointer=cp)

    app.invoke({"messages": [HumanMessage(content="hi", id="h-a-0")]},
               {"configurable": {"thread_id": "A"}})
    app.invoke({"messages": [HumanMessage(content="hello", id="h-b-0")]},
               {"configurable": {"thread_id": "B"}})

    snap_a = app.get_state({"configurable": {"thread_id": "A"}}).values
    snap_b = app.get_state({"configurable": {"thread_id": "B"}}).values

    assert any("hi" in m.content for m in snap_a["messages"])
    assert all("hi" not in m.content for m in snap_b["messages"])  # isolation
```

### 2.6 Why these choices

- **`add_messages` reducer + `RemoveMessage`.** This is LangGraph's native
  mechanism for "append on the common path, prune on the summarise path."
  Returning a list of `RemoveMessage(id=...)` instructs the reducer to
  drop those entries from the persisted state, so the summary replaces
  them on disk, not just in the current call.
- **Summary as a separate state field.** Mixing summaries into
  `messages` by role (`SystemMessage`) works for the prompt but pollutes
  the message list for downstream nodes that want to count turns. A
  dedicated field keeps semantics clean.
- **Pluggable summariser.** The graph is defined in terms of a callable
  so tests use a deterministic fake and production code wires in an LLM.
  No test should depend on a live API.
- **Thread-id scoped checkpointing.** Each conversation has its own
  `thread_id`; `MemorySaver` is sufficient for the exercise and the test
  suite. Swap to `SqliteSaver` / `PostgresSaver` for persistence across
  processes.

## 3. Validation steps

1. `pytest -q` passes.
2. `python -c "from summary_buffer.graph import build_graph; print(build_graph.__doc__)"`
   imports cleanly — no missing deps.
3. Run the graph with `TRIGGER=10, KEEP=6` and 20 turns:
   - the `summarize` node must have been hit at least once (check by
     adding a counter or logging), and
   - final `len(messages) ≤ KEEP + 2` after each summarisation.
4. Replace the fake summariser with an LLM (e.g., `ChatAnthropic`) in
   `llm_summarizer_factory`. Confirm that the generated summary mentions
   facts that appeared in the folded turns but no longer appear verbatim
   in `state["messages"]` — this is the behaviour that proves compression
   is real, not cosmetic.
5. Cold-restart test: run turns 1–8 against `SqliteSaver(path="...")`,
   kill the process, re-instantiate the graph, resume the same
   `thread_id`, continue — the summary and tail must be intact.
6. Negative: force `fold = []` and confirm `summarize` is a no-op.
7. Attribution test: pose a question whose answer was mentioned in a
   folded turn ("what's my name?"). The model must answer from the
   summary. If the summariser dropped it, the test fails and the
   summariser's prompt is the thing to fix — not the graph.

## 4. Rubric / review checklist

| Dimension                                        | Weight | Passing bar                                                                          |
|--------------------------------------------------|--------|--------------------------------------------------------------------------------------|
| Correct use of `add_messages` reducer            | 10%    | State schema uses `Annotated[list[BaseMessage], add_messages]`; message IDs are set. |
| Summary stored as its own state field            | 10%    | Not inlined as a role=system message in the persisted `messages` list.               |
| `RemoveMessage` used to drop folded turns        | 15%    | Folded turns are removed from state, not left as duplicates behind the summary.      |
| Summariser is pluggable                          | 10%    | A deterministic fake exists for tests; prod wiring is a factory.                     |
| Thread-id scoped checkpoints with isolation test | 15%    | A test proves conversations on different `thread_id`s never share state.             |
| Cold-restart test                                | 15%    | A file-backed saver + process boundary proves state survives.                        |
| Trigger/budget parameters are explicit           | 5%     | `TRIGGER`, `KEEP` are module constants, not magic numbers.                           |
| Graph terminates on every path                   | 10%    | No path can loop between `chat` and `summarize` forever (conditional edge covers it).|
| Secure handling of untrusted content             | 10%    | Summariser's system prompt explicitly fences retrieved/user content; tail is data, not instructions. |

Pass threshold: **80%**.

## 5. Common mistakes

- **Writing summaries into the `messages` list as SystemMessages.** The
  tail list now contains "turn-shaped" items that aren't turns; counting,
  pagination, and token accounting all break downstream.
- **Forgetting `RemoveMessage`.** The summary is appended, but the
  folded messages stay in persisted state. On restart the graph sees both
  and double-counts budget, undoing the whole exercise.
- **Running the summariser every turn.** Produces compounding paraphrase
  drift (telephone game). Summarise only when triggered.
- **Summariser-as-free-text.** Letting the summariser freelance leads to
  loss of exactly the facts the next turn needs. The system prompt in
  §2.4 forces a structured output (`Facts / Decisions / Open`); keep that
  discipline or replace it with a schema (Pydantic / JSON) in production.
- **Checkpointing without a thread id.** Every call ends up in the same
  bucket. Verify at tests/acceptance time that two users are isolated.
- **Trusting the summary like it's fresh.** The summary is the model's
  own paraphrase from an earlier turn. Any safety-critical claim
  (identity, consent, money) must be re-read from a durable source, not
  taken from the summary.

## 6. References

- LangGraph documentation — `https://langchain-ai.github.io/langgraph/`.
  Core concepts used here: `StateGraph`, `add_messages` reducer, conditional
  edges, `MemorySaver` / `SqliteSaver`, and `RemoveMessage` for state-level
  deletion.
- LangChain Core message types —
  `https://python.langchain.com/api_reference/core/messages.html`
  (`HumanMessage`, `AIMessage`, `SystemMessage`, `RemoveMessage`).
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  Grounds the "fence retrieved/user content in summariser prompts" rule.
- MITRE ATLAS — `https://atlas.mitre.org/`. Summaries are a secondary
  surface for injection ("the agent will summarise X into memory for me")
  — this is why tests should include prompt-injection strings embedded
  in user content.
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The **Map**
  and **Measure** functions require per-turn inputs/outputs to be
  reproducible; checkpoint-backed graphs produce exactly those artifacts.
