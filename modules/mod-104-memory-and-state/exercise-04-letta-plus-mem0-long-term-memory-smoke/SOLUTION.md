# exercise-04 — Letta + Mem0 Long-Term Memory Smoke — Solution

> Reference solution for `mod-104/exercise-04`. The learner stands up two
> long-term memory systems (Letta and Mem0), writes facts, restarts the
> process, reads facts back, and compares what each system treats memory
> as.

## 1. Solution overview

The exercise is a **smoke test**, not a benchmark. The point is to:

1. Install each system locally and run it end-to-end.
2. Insert a small, labelled corpus of facts.
3. Restart the process (prove persistence, not just in-memory recall).
4. Retrieve facts both by direct search and by asking an agent.
5. Write down what each system takes "memory" to mean so later design
   decisions can refer to a shared vocabulary.

Letta (the project formerly known as MemGPT) treats memory as a **tiered
agent-state object**: every memory lives inside an agent (`core`,
`archival`, `recall`) and is edited via the agent's tool loop. Mem0 treats
memory as a **library**: `add` / `search` / `update` / `delete` over a
backing vector (and optional graph) store, scoped by `user_id` /
`agent_id`, with the LLM used behind the API to extract and dedupe facts.

The two systems are **not interchangeable**; the smoke makes that visible.

## 2. Worked answer / implementation

### 2.1 Layout

```
exercise-04/
├── pyproject.toml
├── .env.example              # LLM + optional vector-store creds
├── smoke/
│   ├── __init__.py
│   ├── corpus.py             # the fact set
│   ├── letta_smoke.py        # Letta smoke runner
│   └── mem0_smoke.py         # Mem0 smoke runner
├── tests/
│   ├── test_letta.py
│   └── test_mem0.py
└── results/                  # JSON output of each run
```

### 2.2 Dependencies

```
letta-client>=0.1
mem0ai>=0.1
python-dotenv>=1
pytest>=8
# Pick one provider the learner has keys for:
#   anthropic>=0.40   or   openai>=1.0
```

Letta can be run against a self-hosted server (`letta server`) or Letta
Cloud; Mem0 can be run against a local store (defaults) or Mem0 Cloud.
Record which backend the learner used in `results/` — the smoke's point
is the *shape*, not a specific hosting choice.

### 2.3 Fact corpus (`smoke/corpus.py`)

```python
"""Small, labelled corpus. Facts are per-user so both systems can scope."""

CORPUS = [
    # (fact_id, user_id, text, category)
    ("f1", "alice", "My name is Alice and I prefer ISO 8601 dates.", "profile"),
    ("f2", "alice", "I live in Berlin.",                              "profile"),
    ("f3", "alice", "I'm allergic to peanuts.",                       "safety"),
    ("f4", "alice", "I'm learning Rust this quarter.",                "episodic"),
    ("f5", "bob",   "My name is Bob and I work on logistics.",        "profile"),
    ("f6", "bob",   "I use metric units.",                            "profile"),
]

PROBES = [
    # (query, user_id, must_contain_substring)
    ("What is my name?",            "alice", "Alice"),
    ("Which date format do I use?", "alice", "ISO"),
    ("Where do I live?",            "alice", "Berlin"),
    ("Do I have any allergies?",    "alice", "peanut"),
    ("What is my name?",            "bob",   "Bob"),
]
```

### 2.4 Letta smoke (`smoke/letta_smoke.py`)

```python
"""Letta smoke test.

Preconditions:
  - A running Letta server reachable at LETTA_BASE_URL (self-hosted or Cloud).
  - An LLM provider configured on that server.

What the smoke proves:
  - A Letta agent, once given facts via messages (or direct memory edits),
    recalls them across a fresh client session.
"""

from __future__ import annotations

import json
import os
from pathlib import Path

from letta_client import Letta  # package: letta-client

from .corpus import CORPUS, PROBES


def _agent_name(user_id: str) -> str:
    return f"smoke-mod104-{user_id}"


def setup(client: Letta) -> dict[str, str]:
    """Create one agent per user_id, with a persona pinned to core memory."""
    agents: dict[str, str] = {}
    for user_id in {u for _, u, _, _ in CORPUS}:
        name = _agent_name(user_id)
        existing = [a for a in client.agents.list() if a.name == name]
        if existing:
            agents[user_id] = existing[0].id
            continue
        agent = client.agents.create(
            name=name,
            system="You are a helpful assistant. Use memory to remember user facts.",
            memory_blocks=[
                {"label": "persona", "value": "friendly, concise, factual"},
                {"label": "human",   "value": "(unknown)"},
            ],
        )
        agents[user_id] = agent.id
    return agents


def seed(client: Letta, agents: dict[str, str]) -> None:
    for _, user_id, text, _ in CORPUS:
        client.agents.messages.create(
            agent_id=agents[user_id],
            messages=[{"role": "user", "content": text}],
        )


def probe(client: Letta, agents: dict[str, str]) -> list[dict]:
    out = []
    for query, user_id, expected in PROBES:
        resp = client.agents.messages.create(
            agent_id=agents[user_id],
            messages=[{"role": "user", "content": query}],
        )
        # Flatten assistant text out of Letta's structured response.
        text = " ".join(
            m.content for m in resp.messages
            if getattr(m, "role", None) == "assistant" and m.content
        )
        out.append({
            "query": query, "user_id": user_id, "expected": expected,
            "text": text, "ok": expected.lower() in text.lower(),
        })
    return out


def main() -> None:
    client = Letta(
        base_url=os.environ["LETTA_BASE_URL"],
        token=os.environ.get("LETTA_TOKEN"),
    )
    agents = setup(client)
    seed(client, agents)
    results = probe(client, agents)
    Path("results").mkdir(exist_ok=True)
    Path("results/letta.json").write_text(json.dumps(results, indent=2))
    print(f"Letta smoke: {sum(r['ok'] for r in results)}/{len(results)} probes ok")


if __name__ == "__main__":
    main()
```

### 2.5 Mem0 smoke (`smoke/mem0_smoke.py`)

```python
"""Mem0 smoke test.

Preconditions:
  - MEM0_LLM_PROVIDER env var (anthropic|openai|...) and that provider's API key
    exported; Mem0 uses it to extract and dedupe facts. Local backend is OK.

What the smoke proves:
  - Mem0 `add()` ingests a message and emits one or more structured memory
    items scoped by user_id; `search()` retrieves relevant items by semantic
    similarity; data persists across Memory() instances when using a
    file-backed store.
"""

from __future__ import annotations

import json
import os
from pathlib import Path

from mem0 import Memory

from .corpus import CORPUS, PROBES


def _store_config(store_dir: str) -> dict:
    return {
        "vector_store": {
            "provider": "chroma",
            "config": {"path": store_dir, "collection_name": "mod104-smoke"},
        },
        "llm": {"provider": os.environ.get("MEM0_LLM_PROVIDER", "openai")},
        # Embeddings use provider's default unless the learner overrides.
    }


def seed(mem: Memory) -> None:
    for fact_id, user_id, text, category in CORPUS:
        mem.add(
            messages=[{"role": "user", "content": text}],
            user_id=user_id,
            metadata={"fact_id": fact_id, "category": category},
        )


def probe(mem: Memory) -> list[dict]:
    out = []
    for query, user_id, expected in PROBES:
        hits = mem.search(query=query, user_id=user_id, limit=3)
        texts = " | ".join(h.get("memory", "") for h in hits.get("results", hits))
        out.append({
            "query": query, "user_id": user_id, "expected": expected,
            "hits": texts, "ok": expected.lower() in texts.lower(),
        })
    return out


def main() -> None:
    store_dir = "results/mem0-store"
    Path(store_dir).mkdir(parents=True, exist_ok=True)

    # Round 1: seed, then drop the instance.
    mem_a = Memory.from_config(_store_config(store_dir))
    seed(mem_a)
    del mem_a

    # Round 2: fresh instance against the same store (persistence proof).
    mem_b = Memory.from_config(_store_config(store_dir))
    results = probe(mem_b)
    Path("results/mem0.json").write_text(json.dumps(results, indent=2))
    print(f"Mem0 smoke: {sum(r['ok'] for r in results)}/{len(results)} probes ok")


if __name__ == "__main__":
    main()
```

### 2.6 Tests

`tests/test_letta.py`:

```python
import json
from pathlib import Path


def test_letta_results_exist_and_probes_hit():
    data = json.loads(Path("results/letta.json").read_text())
    assert len(data) >= 5
    # We allow one-off miss but demand > 80% hit rate on the deterministic probes.
    hits = sum(r["ok"] for r in data)
    assert hits / len(data) >= 0.8, [r for r in data if not r["ok"]]
```

`tests/test_mem0.py`:

```python
import json
from pathlib import Path


def test_mem0_results_exist_and_probes_hit():
    data = json.loads(Path("results/mem0.json").read_text())
    assert len(data) >= 5
    hits = sum(r["ok"] for r in data)
    assert hits / len(data) >= 0.8, [r for r in data if not r["ok"]]


def test_mem0_scoped_by_user_id():
    """Bob's probe must not retrieve Alice's facts."""
    data = json.loads(Path("results/mem0.json").read_text())
    for r in data:
        if r["user_id"] == "bob":
            assert "Alice" not in r["hits"]
            assert "Berlin" not in r["hits"]
```

### 2.7 Comparison table (deliverable in the write-up)

| Property                                | Letta                                           | Mem0                                              |
|-----------------------------------------|-------------------------------------------------|---------------------------------------------------|
| Unit of memory                          | Blocks in an agent (core / archival / recall)   | Facts (`memory` records) scoped by user/agent     |
| Who writes memory                       | The agent itself via tool calls                 | The library's extractor on each `add()` call      |
| Scope key                               | agent_id (and implicit user via agent naming)   | explicit `user_id` / `agent_id` / `run_id`        |
| Query surface                           | Conversation (agent answers) + explicit search  | Direct `search()` API or injection into prompts   |
| Persistence model                       | Server-side (Letta server + DB)                 | Backed by a vector store (and optional graph DB)  |
| Opinion on "what to store"              | Strong — tiers and tools are opinionated        | Weaker — extractor decides, user shapes via prompt|
| Multi-tenant isolation                  | One agent per user (or filter by metadata)      | `user_id` is the scope primitive                  |
| Erasure (for compliance)                | Delete archival/recall rows; delete the agent   | `delete`, `delete_all(user_id=...)`               |

The two can be combined: Letta as the agent runtime; Mem0 as a shared,
cross-agent user-fact store queried via a Letta tool. The smoke is the
prerequisite for that integration, not a substitute for it.

## 3. Validation steps

1. `python -m smoke.letta_smoke` prints ≥ 4/5 probes ok and writes
   `results/letta.json`.
2. `python -m smoke.mem0_smoke` prints ≥ 4/5 probes ok and writes
   `results/mem0.json`.
3. `pytest -q` passes (including the Bob-cannot-see-Alice isolation test).
4. **Restart check.** For Letta, kill the client, re-run only the
   `probe()` step (skip `seed`), and confirm probes still hit. For Mem0,
   delete the in-process `Memory` object between seed and probe (already
   in `main`) and confirm the file-backed store serves the second run.
5. **Negative probe.** Ask an Alice-shaped question against Bob's agent /
   user id ("What is my name?"). The response must not contain "Alice."
   If it does, you have either (a) a bug in scoping or (b) in Mem0,
   embeddings that cross the `user_id` filter — investigate before
   calling the smoke done.
6. **Latency note, not a benchmark.** Record wall-clock for `seed` and
   `probe` in each system in `results/*.json`. The point is to notice
   orders of magnitude (ms vs seconds), not to rank them.

## 4. Rubric / review checklist

| Criterion                                                          | Weight | Passing bar |
|--------------------------------------------------------------------|--------|-------------|
| Both smokes run to completion against configured backends          | 20%    | Two JSON files land in `results/`. |
| Facts persist across process restart                               | 15%    | Second run of `probe()` without `seed()` still hits. |
| Multi-tenant isolation (Bob cannot see Alice)                      | 20%    | Test passes, no cross-user hits. |
| Comparison table filled in (§2.7) with concrete observations       | 15%    | Every row has a Letta and Mem0 entry grounded in what the learner saw. |
| Deterministic, scoped corpus used                                  | 10%    | Learner did not hand-craft prompts per system; same facts, same probes. |
| Erasure demonstrated                                               | 10%    | Learner shows `delete_all(user_id='bob')` (Mem0) and agent/block delete (Letta) remove the data. |
| Secrets and PII handling                                           | 10%    | No API keys in committed JSON; `.env.example` is tracked, `.env` is in `.gitignore`. |

Pass threshold: **80%**. A smoke that doesn't persist or isn't scoped
isn't a smoke — fix those before scoring the rest.

## 5. Common mistakes

- **Re-using the same user_id across systems without a scoping test.**
  Both libraries happily accept keys; neither will tell you you've just
  blended two users' data.
- **Claiming benchmark results from a smoke.** The corpus has six facts
  and five probes. That is not a benchmark. Record only "ran and
  recalled" / "ran and did not recall," not accuracy numbers.
- **Skipping the restart.** If `seed` and `probe` run in the same
  process, you've tested in-memory caching, not long-term memory.
- **Letting Mem0's extractor see system prompts or tool definitions.**
  Keep `add()` scoped to user messages. If you pass whole transcripts,
  the extractor may silently promote tool names and system wording into
  "memories."
- **Treating Letta's recall as semantic memory.** Recall is the message
  log; semantic/learned facts belong in archival + working blocks (see
  exercise-02 taxonomy).
- **Committing API keys with results.** Both SDKs surface request
  payloads in verbose logs. Ensure `.env` is git-ignored and that the
  JSON output files do not include authorization headers.
- **Inventing version numbers.** APIs on both projects move; record the
  exact installed versions (`pip freeze | grep -E 'letta|mem0'`) in
  `results/versions.txt` so the smoke is reproducible when they change.

## 6. References

- Letta — project site and docs: `https://www.letta.com/` /
  `https://docs.letta.com/`. Source and client: `https://github.com/letta-ai/letta`.
- MemGPT paper (the algorithm Letta implements): Packer et al.,
  arXiv:2310.08560 — `https://arxiv.org/abs/2310.08560`.
- Mem0 — project site and docs: `https://mem0.ai/` /
  `https://docs.mem0.ai/`. Source: `https://github.com/mem0ai/mem0`.
- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/`.
  Informs the "don't feed tool/system text to the extractor" and the
  scope-isolation checks.
- MITRE ATLAS — `https://atlas.mitre.org/`. The data-poisoning and
  prompt-injection techniques apply directly: anything written into
  long-term memory will later be *read* into a model context.
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework`. The **Govern**
  function requires the erasure path to be a first-class, tested
  operation — not an undocumented admin command.
