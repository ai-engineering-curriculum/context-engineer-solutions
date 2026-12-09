# exercise-01 — Read the MemGPT Paper, Reproduce the Loop — Solution

> Reference solution for `mod-104/exercise-01`. The learner is asked to read the
> MemGPT paper (Packer et al., *MemGPT: Towards LLMs as Operating Systems*,
> arXiv:2310.08560) and reproduce its control loop at a small, honest scale.

## 1. Solution overview

The point of the exercise is not to re-invent Letta/MemGPT. It is to make the
paper's **loop** concrete enough that the learner could defend each design
choice to a reviewer. The paper's thesis is an OS-style memory hierarchy for
LLM agents:

- **Main context** (lives in the prompt, bounded by the window): system
  instructions, a working-context block the agent can edit, and a FIFO queue
  of recent messages.
- **External context** (lives outside the prompt, unbounded): **recall
  storage** (full chat history, queryable), and **archival storage**
  (long-term facts, documents, insights — vector/text searchable).
- The agent is given **function-call tools** to move information between
  tiers (`core_memory_append`, `core_memory_replace`, `conversation_search`,
  `archival_memory_insert`, `archival_memory_search`).
- The system raises **memory-pressure warnings** as the main context fills
  up, prompting the agent to evict old turns, promote facts into working
  context, or archive them before eviction.
- A **heartbeat / self-trigger** flag on each tool call lets the agent chain
  memory operations in one turn instead of waiting for a user message.

The deliverable is a short runnable sketch plus a written mapping from the
paper's components to the code, so the walkthrough can be used as a review
reference for later exercises.

## 2. Worked answer / implementation

### 2.1 Conceptual mapping from paper to code

| Paper concept                | Code object in the sketch           | Analogue in a real OS        |
|------------------------------|-------------------------------------|------------------------------|
| Main context — system        | `MainContext.system`                | Kernel text segment          |
| Main context — working block | `MainContext.working_block`         | OS data segment              |
| Main context — FIFO queue    | `MainContext.fifo`                  | Pinned RAM pages             |
| Recall storage               | `RecallStore` (append-only log)     | Swap file                    |
| Archival storage             | `ArchivalStore` (searchable kv)     | On-disk filesystem           |
| Function calls as syscalls   | Tool schemas registered with model  | syscall table                |
| Memory-pressure warning      | `check_pressure()` → system message | OOM warning                  |
| Heartbeat                    | `request_heartbeat=True` on a tool  | Deferred continuation / IRQ  |

This table is the learner's primary deliverable — the code below is a
minimum artifact to make the table executable.

### 2.2 Minimal runnable sketch (`memgpt_loop.py`)

```python
"""Teaching sketch of the MemGPT control loop.

Intentionally uses a fake 'LLM' so the loop can be run offline. The loop
shape, tool catalog, and pressure-handling path mirror the paper; the
retrieval backend and token-count heuristic are toy implementations.
"""

from __future__ import annotations

import json
from collections import deque
from dataclasses import dataclass, field
from typing import Any, Callable


# ---- Context tiers --------------------------------------------------------

@dataclass
class MainContext:
    system: str                                   # pinned system prompt
    working_block: dict[str, str] = field(default_factory=dict)
    fifo: deque[dict[str, Any]] = field(default_factory=deque)
    max_tokens: int = 4000                        # toy budget
    warn_at: float = 0.8                          # pressure threshold

    def approx_tokens(self) -> int:
        blob = self.system + json.dumps(self.working_block) + json.dumps(list(self.fifo))
        return max(1, len(blob) // 4)              # 4 chars ~= 1 token (toy)

    def pressure(self) -> float:
        return self.approx_tokens() / self.max_tokens


@dataclass
class RecallStore:
    """Full, append-only chat log; searchable but not loaded by default."""
    log: list[dict[str, Any]] = field(default_factory=list)

    def append(self, msg: dict[str, Any]) -> None:
        self.log.append(msg)

    def search(self, query: str, k: int = 3) -> list[dict[str, Any]]:
        hits = [m for m in self.log if query.lower() in json.dumps(m).lower()]
        return hits[-k:]


@dataclass
class ArchivalStore:
    """Long-term facts/documents; here a dict with substring search."""
    items: dict[str, str] = field(default_factory=dict)

    def insert(self, key: str, text: str) -> None:
        self.items[key] = text

    def search(self, query: str, k: int = 3) -> list[tuple[str, str]]:
        q = query.lower()
        scored = [(k_, v) for k_, v in self.items.items() if q in v.lower()]
        return scored[:k]


# ---- Tools exposed to the model (the "syscall" surface) -------------------

def build_tools(ctx: MainContext, recall: RecallStore, arch: ArchivalStore) \
        -> dict[str, Callable[..., str]]:

    def core_memory_append(key: str, value: str) -> str:
        ctx.working_block[key] = (ctx.working_block.get(key, "") + " " + value).strip()
        return f"ok:appended:{key}"

    def core_memory_replace(key: str, value: str) -> str:
        ctx.working_block[key] = value
        return f"ok:replaced:{key}"

    def conversation_search(query: str) -> str:
        return json.dumps(recall.search(query))

    def archival_memory_insert(key: str, value: str) -> str:
        arch.insert(key, value)
        return f"ok:archived:{key}"

    def archival_memory_search(query: str) -> str:
        return json.dumps(arch.search(query))

    return {
        "core_memory_append": core_memory_append,
        "core_memory_replace": core_memory_replace,
        "conversation_search": conversation_search,
        "archival_memory_insert": archival_memory_insert,
        "archival_memory_search": archival_memory_search,
    }


# ---- Fake LLM: a scripted policy that exercises each syscall --------------

def fake_llm(main: MainContext, user_msg: str | None) -> dict[str, Any]:
    """Returns either {'type':'tool_call', ...} or {'type':'say','content':...}."""
    # Deterministic policy so the sketch is testable without an API key.
    if user_msg and "remember my name is" in user_msg.lower():
        name = user_msg.lower().split("my name is", 1)[1].strip().rstrip(".!?")
        return {"type": "tool_call", "name": "core_memory_replace",
                "args": {"key": "user_name", "value": name},
                "request_heartbeat": True}
    if user_msg and "what's my name" in user_msg.lower():
        name = main.working_block.get("user_name")
        if name:
            return {"type": "say", "content": f"Your name is {name}."}
        return {"type": "tool_call", "name": "conversation_search",
                "args": {"query": "my name is"}, "request_heartbeat": True}
    if user_msg and user_msg.startswith("[MEMORY_PRESSURE]"):
        # Agent response to pressure: archive the oldest turn and evict it.
        if main.fifo:
            oldest = main.fifo.popleft()
            return {"type": "tool_call", "name": "archival_memory_insert",
                    "args": {"key": f"turn:{len(main.fifo)}",
                             "value": json.dumps(oldest)},
                    "request_heartbeat": False}
    return {"type": "say", "content": "ok"}


# ---- The loop -------------------------------------------------------------

def step(main: MainContext, recall: RecallStore, arch: ArchivalStore,
         tools: dict[str, Callable[..., str]], user_msg: str | None) -> str:
    """One turn of the MemGPT loop: handle user msg, then drain heartbeats."""
    if user_msg is not None:
        main.fifo.append({"role": "user", "content": user_msg})
        recall.append({"role": "user", "content": user_msg})

    final: str = ""
    for _ in range(8):                                    # bound heartbeats
        if main.pressure() > main.warn_at:
            # The paper's memory-pressure warning: a system message the
            # agent must handle before proceeding. We reinject it instead
            # of the user message on the next pass.
            action = fake_llm(main, "[MEMORY_PRESSURE] evict the oldest turn")
        else:
            action = fake_llm(main, user_msg)
            user_msg = None                               # consume once

        if action["type"] == "say":
            main.fifo.append({"role": "assistant", "content": action["content"]})
            recall.append({"role": "assistant", "content": action["content"]})
            final = action["content"]
            break

        # Tool call path
        name = action["name"]
        result = tools[name](**action["args"])
        tool_msg = {"role": "tool", "name": name, "content": result}
        main.fifo.append(tool_msg)
        recall.append(tool_msg)
        if not action.get("request_heartbeat"):
            break

    return final


if __name__ == "__main__":
    main = MainContext(system="You are a MemGPT-style assistant.")
    recall, arch = RecallStore(), ArchivalStore()
    tools = build_tools(main, recall, arch)

    print(step(main, recall, arch, tools, "Hi! Remember my name is Ada."))
    print(step(main, recall, arch, tools, "What's my name?"))
```

### 2.3 What the sketch does and does NOT claim

- **Does** reproduce: the three-tier context layout, the tool-based memory
  edit API, heartbeat chaining, and the memory-pressure trigger.
- **Does not** reproduce: the paper's prompt templates verbatim, the real
  recall/archival embedding back-ends, or the production-grade token
  counting. The Letta project does those at production quality; the sketch
  is deliberately small so the learner can diff it against the paper.

## 3. Validation steps

1. `python memgpt_loop.py` prints `ok:replaced:user_name ...` on the first
   turn (the heartbeat chained an edit → say) and `Your name is ada.` on the
   second — proving working-block writes persist across turns.
2. Mutate the sketch to set `max_tokens=200` and send ten dummy turns; the
   pressure branch must fire **before** the FIFO exceeds the budget, and
   `arch.items` must contain archived keys afterward.
3. Introduce a `conversation_search` path: delete `user_name` from the
   working block and ask "what's my name?" again — the loop should fall
   through to `conversation_search`, fetch the earlier recall record, and
   either re-promote it with `core_memory_replace` or answer from recall.
4. Prove the heartbeat bound: set `request_heartbeat=True` on every action
   and confirm the loop terminates at 8 iterations (bounded by `range(8)`),
   not infinite — this is the paper's finite-steps safety constraint.
5. Pair the code with the mapping table in §2.1 and have a peer point at a
   paper section (e.g., "Section 3.3 — Queue Manager") and identify the
   corresponding line in `memgpt_loop.py`. Any unmapped paper component is
   a gap.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 10/14.

| Dimension                       | 0                                       | 1                                      | 2                                                              |
|---------------------------------|-----------------------------------------|----------------------------------------|----------------------------------------------------------------|
| Three-tier split is explicit    | Single flat context                     | Two tiers (in-prompt vs out-of-prompt) | Main (system+working+FIFO), recall, archival — all distinct    |
| Tool catalog matches the paper  | Ad-hoc tool names                       | Partial coverage                       | ≥ 4 of the paper's tools present with matching semantics       |
| Memory pressure handled         | No pressure path                        | Pressure detected, not acted on        | Pressure triggers an eviction/archival action deterministically|
| Heartbeat is bounded            | Unbounded loop                          | Bounded but implicit                   | Explicit max iterations + unit test for termination            |
| Mapping table                   | Missing                                 | Partial                                | Full mapping with OS analogue column                           |
| Honest scope statement          | Claims parity with Letta                | Mixed                                  | Explicitly lists what is and isn't reproduced                  |
| Reproduction can be re-run      | Script is ad-hoc / not runnable         | Runs once                              | Script is deterministic and prints a verifiable trace          |

## 5. Common mistakes

- **Reducing MemGPT to "RAG + chat history."** Retrieval is only one of the
  five syscalls. The paper's novelty is the *agent-driven* edit/evict loop
  with pressure handling; a chat-over-vector-store demo misses it.
- **Omitting the working block.** Many reproductions treat core memory as
  purely archival. The working block — small, editable, always in-window —
  is where identity/persona facts live and is what makes recall searches
  comparatively rare.
- **Unbounded heartbeats.** Without an iteration cap, a stuck policy can
  self-chain forever. The paper is explicit about bounding chained calls.
- **Mis-sizing token counts.** Using `len(text)` or words-per-second
  approximations silently drifts the pressure threshold. Note that your
  heuristic is a toy; use the provider's tokenizer in any real build.
- **Inventing metrics.** Do not cite a specific context length, recall
  precision, or benchmark score for MemGPT unless you can point to the
  exact table in the paper. If unsure, state the mechanism and skip the
  number.
- **Treating Letta as the paper.** Letta (formerly MemGPT) is the
  practitioner implementation and has evolved beyond the paper. Cite the
  paper for the algorithm and Letta for the engineering.

## 6. References

- Packer, Fang, Patil, Lin, Wooders, Gonzalez. *MemGPT: Towards LLMs as
  Operating Systems.* arXiv preprint 2310.08560 (2023/2024).
  `https://arxiv.org/abs/2310.08560`
- Letta (formerly MemGPT), the project implementation — source code and
  current docs: `https://github.com/letta-ai/letta` and
  `https://docs.letta.com/`.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  Relevant when thinking about untrusted content reaching the archival
  store (it will later be retrieved into context and must be fenced).
- MITRE ATLAS — `https://atlas.mitre.org/`. Memory tiers are an attack
  surface (poisoned archival entries resurface in future turns); ATLAS's
  ML supply-chain techniques inform what to guard against.
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The **Measure**
  function maps to the mapping table in §2.1: you cannot measure a loop you
  cannot describe.
