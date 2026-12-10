# exercise-02 — Sliding Window + Summarisation Ladder — Solution

> Reference solution for `mod-107/exercise-02`. The learner is asked to
> implement a bounded-context chat loop that keeps the **last N turns
> verbatim** (sliding window) and backs them up with a **ladder of
> increasingly-abstract summaries** of older turns, so the budget is
> respected without silently losing content.

## 1. Solution overview

A chat agent that only truncates old turns will eventually forget things the
user said half an hour ago. A chat agent that re-prompts the full history
will go over budget and either fail or pay quadratic costs. The common fix
is **sliding window + summary**:

- **Window:** the last `N` turns stay verbatim. These are the turns the
  model is most likely to actually need word-for-word (the current task,
  references like "that first bullet," short-term coreference).
- **Summary:** older turns are compressed into a summary string that the
  model sees as a pinned system/working block.

A **ladder** extends this: instead of one summary, keep a stack of summaries
at different levels of compression (e.g. L1: turns 11–30 summarised to a
paragraph; L2: turns 31+ summarised to a line). When L1 grows past a
threshold, roll its oldest items up into L2, and so on. Each level has a
**fixed token budget**; nothing grows without bound.

The deliverable is:

1. A **state machine** for the ladder (admit, roll-up, evict policies).
2. A **runnable loop** that enforces a total context budget turn-by-turn.
3. A **validation set** showing the loop keeps answering questions about
   old turns at bounded cost.
4. A **rubric** for whether the ladder actually earns its keep or is just
   complexity.

This exercise builds on two priors: the memory tiers from
[[mod-104/memory-tier-taxonomy-and-promotion-policy]] (tiered storage with
promotion rules) and the Lost-in-the-Middle U-curve from
[[reproduce-lost-in-the-middle-on-one-model]] (the middle of the window is
weak, so put summaries near the top or bottom, not buried in the middle).

## 2. Worked answer / implementation

### 2.1 Design

Four regions, in prompt order:

1. **System block** (fixed): instructions + persona.
2. **Summary ladder** (bounded): `L_n`, `L_{n-1}`, …, `L_1`, oldest-to-newest
   semantically. Each level has a hard token budget; combined they take up
   at most `B_sum` tokens.
3. **Sliding window** (bounded): last `N` turns verbatim. Budget `B_win`.
4. **Current user turn.**

Total budget `B = B_sys + B_sum + B_win + B_user + margin`. The invariant
enforced after every turn is: rendered prompt tokens ≤ `B - margin`.

Ladder levels and their default budgets (toy sizes; scale with your model):

| Level | Covers                        | Compression target             | Budget |
|-------|-------------------------------|--------------------------------|--------|
| L1    | Turns that just fell out of the window | ~1 sentence per evicted turn | 600t |
| L2    | L1 contents that aged out              | ~1 sentence per 5 turns      | 400t |
| L3    | L2 contents that aged out              | ~1 line per 25 turns         | 200t |

Each roll-up is itself an LLM call that takes `L_i` plus its newly admitted
items and emits an `L_{i+1}` block under budget. Roll-ups happen only when
the level exceeds its budget — not every turn.

### 2.2 State machine

```
after each user+assistant exchange:
  window.append(turn)
  if window.size > N:
      evicted = window.popleft()
      L1.admit(evicted)                   # summarise 1 turn -> 1 line
  if tokens(L1) > B_L1:
      oldest = L1.oldest(fraction=0.5)    # move oldest half of L1 to L2
      L2.admit(oldest)
      L1.remove(oldest)
  if tokens(L2) > B_L2:
      oldest = L2.oldest(fraction=0.5)
      L3.admit(oldest)
      L2.remove(oldest)
  if tokens(L3) > B_L3:
      L3.compact()                        # self-summarise L3 to its budget

assert tokens(rendered_prompt()) <= B - margin
```

Three properties this gives you:

- **Monotone staleness.** Older content lives at higher levels and shorter
  compressions. Nothing from 50 turns ago hogs L1 budget.
- **Bounded cost per turn.** Only `L_i` whose budget is exceeded trigger a
  summarisation call. In steady state, most turns incur zero summarisation
  calls.
- **Addressable.** Each level's output includes IDs (e.g.,
  `[t-42..t-39] user asked about retries`) so the model can refer to old
  turns by handle. Required for the "rehydrate" tool in §2.4.

### 2.3 Prompt layout

```
<system>
… persona, rules …
</system>

<summary>
L3 (far past, ≤ 200 tokens): <very terse log>
L2 (middle past, ≤ 400 tokens): <paragraph>
L1 (recent past, ≤ 600 tokens): <bulleted list of fallen-out turns>
</summary>

<window>
turn[t-N+1]: user: …
turn[t-N+1]: assistant: …
…
turn[t-1]: assistant: …
</window>

<user>{current turn}</user>
```

Put the ladder **above** the window, not below. The window is the most
likely to be referenced word-for-word; keeping it closest to the user turn
helps with the end-of-context recency effect from
[[reproduce-lost-in-the-middle-on-one-model]]. If you flip the order and
bury the window between summary and question, you will see the U-curve bite.

### 2.4 Rehydrate tool

The compression is lossy by design. Add one tool so the model can recover
detail when it needs it:

```
rehydrate(turn_range: str) -> str
  """Return the verbatim text of a turn range (e.g., 't-42..t-39')
  from durable storage. Costs tokens; use only when a summary line is
  insufficient."""
```

Backed by append-only durable storage (SQLite or plain JSONL). This is the
same split as [[mod-104/read-memgpt-paper-and-reproduce-loop]]: window and
summary live **in-context**; the raw log lives **out-of-context** and is
pulled on demand.

### 2.5 Minimal runnable loop (`ladder_chat.py`)

```python
"""Sliding-window + summarisation-ladder chat loop.

Offline-safe: uses a trivial summariser stub so the loop can be run
without an API key. Swap `summarise()` for a real LLM call in production.
"""

from __future__ import annotations

import json
from collections import deque
from dataclasses import dataclass, field
from typing import Callable


def toklen(s: str) -> int:
    return max(1, len(s) // 4)             # toy; use tiktoken/anthropic in real use


@dataclass
class Level:
    name: str
    budget: int
    items: list[dict] = field(default_factory=list)   # [{"range":"t-3..t-3","text":"..."}]

    def tokens(self) -> int:
        return sum(toklen(it["text"]) for it in self.items)

    def admit(self, item: dict) -> None:
        self.items.append(item)

    def oldest(self, fraction: float) -> list[dict]:
        n = max(1, int(len(self.items) * fraction))
        return self.items[:n]

    def remove(self, items: list[dict]) -> None:
        keep = [it for it in self.items if it not in items]
        self.items = keep


@dataclass
class Ladder:
    L1: Level = field(default_factory=lambda: Level("L1", budget=600))
    L2: Level = field(default_factory=lambda: Level("L2", budget=400))
    L3: Level = field(default_factory=lambda: Level("L3", budget=200))
    summarise: Callable[[str, int], str] = lambda text, budget: text[: budget * 4]

    def roll(self, src: Level, dst: Level) -> None:
        if src.tokens() <= src.budget:
            return
        chunk = src.oldest(fraction=0.5)
        joined = "\n".join(it["text"] for it in chunk)
        rng = f"{chunk[0]['range'].split('..')[0]}..{chunk[-1]['range'].split('..')[-1]}"
        condensed = self.summarise(joined, dst.budget // 3)
        dst.admit({"range": rng, "text": condensed})
        src.remove(chunk)
        if dst.tokens() > dst.budget:
            # self-compact dst to its budget
            joined = "\n".join(it["text"] for it in dst.items)
            dst.items = [{"range": rng, "text": self.summarise(joined, dst.budget)}]

    def admit_evicted_turn(self, t_idx: int, turn: dict) -> None:
        line = self.summarise(json.dumps(turn), 40)
        self.L1.admit({"range": f"t-{t_idx}..t-{t_idx}", "text": line})
        self.roll(self.L1, self.L2)
        self.roll(self.L2, self.L3)

    def render(self) -> str:
        parts = []
        for lv in (self.L3, self.L2, self.L1):
            if lv.items:
                body = "\n".join(f"[{it['range']}] {it['text']}" for it in lv.items)
                parts.append(f"<{lv.name}>\n{body}\n</{lv.name}>")
        return "<summary>\n" + "\n".join(parts) + "\n</summary>" if parts else ""


@dataclass
class ChatLoop:
    system: str
    N: int = 10
    budget: int = 4000
    window: deque[dict] = field(default_factory=deque)
    ladder: Ladder = field(default_factory=Ladder)
    log: list[dict] = field(default_factory=list)       # durable, for rehydrate()
    t: int = 0

    def rehydrate(self, turn_range: str) -> str:
        lo, hi = (int(x.lstrip("t-")) for x in turn_range.split(".."))
        return json.dumps([self.log[i] for i in range(lo, hi + 1) if i < len(self.log)])

    def render_prompt(self, user_msg: str) -> str:
        win = "\n".join(f"{m['role']}: {m['content']}" for m in self.window)
        return (
            f"<system>{self.system}</system>\n"
            f"{self.ladder.render()}\n"
            f"<window>\n{win}\n</window>\n"
            f"<user>{user_msg}</user>"
        )

    def step(self, user_msg: str, model_call: Callable[[str], str]) -> str:
        user_turn = {"role": "user", "content": user_msg, "t": self.t}
        self.log.append(user_turn)
        self.window.append(user_turn)
        self.t += 1

        if len(self.window) > self.N:
            evicted = self.window.popleft()
            self.ladder.admit_evicted_turn(evicted["t"], evicted)

        prompt = self.render_prompt(user_msg)
        assert toklen(prompt) <= self.budget, "budget exceeded"
        reply = model_call(prompt)

        asst = {"role": "assistant", "content": reply, "t": self.t}
        self.log.append(asst)
        self.window.append(asst)
        self.t += 1
        return reply
```

### 2.6 Evaluation protocol

The question "does the ladder actually help?" has to be answered with a
small eval, otherwise you have added complexity for feelings.

Construct three suites, all run on the same history:

1. **Recency probe**: questions answerable from the last `N` turns. Both the
   naive window-only and the ladder should score high. If the ladder
   *drops* here, it is corrupting the window layout.
2. **Memory probe**: questions answerable only from turns older than `N`.
   The naive window-only baseline should score ~0. The ladder should
   score materially higher. If it does not, the ladder is cosmetic —
   the summariser is dropping too much.
3. **Cost / turn**: tokens in the prompt, averaged over a 100-turn
   conversation. The ladder must stay under budget on every turn (a hard
   invariant); the full-history baseline will grow unbounded.

Report a 2×3 table (naive-window vs. ladder) × (recency, memory, cost).

### 2.7 Where the ladder shines and where it doesn't

- **Shines** on chats that accumulate durable facts the user refers back to
  (names, preferences, prior decisions) — the ladder preserves "what we
  decided" at low cost.
- **Does not** shine on tasks where every turn is self-contained (single-
  shot Q&A, stateless tool use). The complexity is wasted; use a flat
  window.
- **Dangerous** when the summariser is asked to compress adversarial content
  (user-provided text, retrieved docs). A compromised L2 line can carry a
  prompt-injection payload into every future turn.
  [[mod-109/governance]] applies.

## 3. Validation steps

1. **Invariant: tokens ≤ budget on every turn.** Instrument the loop so
   `step()` asserts `toklen(render_prompt(...)) <= budget` after any
   roll-up. A single violation across a 1000-turn fuzz run is a fail.
2. **Monotone staleness.** After `k` turns, no item with turn index
   `< k − N − 50` should be in L1 (it should have rolled to L2 or L3). Add
   a test that walks 200 turns and checks the L1 item ranges.
3. **No unbounded growth.** Across 10 000 turns the ladder's three levels
   must each remain within their budgets. Run it. If `L3.tokens()` keeps
   growing, your `compact()` is broken.
4. **Recency unimpeded.** On the recency probe, ladder accuracy ≥
   window-only accuracy within CI. If worse, the ladder has displaced
   something the window needed.
5. **Memory lift.** On the memory probe, ladder accuracy > window-only
   accuracy by at least a materially-practical margin for the use case
   (e.g., +15 points absolute). If not, either the summariser is losing
   too much or the probe is poorly constructed.
6. **Position check.** Render a prompt mid-run and verify the ordering is
   `system → summary → window → user`. Reversed orderings re-introduce the
   lost-in-the-middle penalty.
7. **Rehydrate round-trips.** Pick a range in L3 and call `rehydrate()`;
   the returned text must match the original log entries byte-for-byte.
8. **Summariser is deterministic in tests.** For unit tests, stub the
   summariser with a truncator so the behaviour of the ladder machinery is
   isolated from the behaviour of the summarising model.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 16/22.

| Dimension                       | 0                                   | 1                                 | 2                                                              |
|---------------------------------|-------------------------------------|-----------------------------------|----------------------------------------------------------------|
| Bounded budget invariant        | No invariant / not checked          | Checked at end only               | Asserted after every turn + fuzz test over 1000 turns          |
| Window region defined           | Fuzzy mix of recent + summary       | Last N turns kept, no eviction    | Last N turns verbatim; evicted turn goes to L1 deterministically |
| Ladder levels distinct          | One summary blob                    | Two levels                        | ≥ 3 levels with distinct budgets and compression targets       |
| Roll-up policy                  | Rewrites on every turn              | Rolls on size only                | Rolls on budget overflow + self-compacts top level             |
| Prompt order                    | Summary below window                | Mixed                             | system → summary → window → user; buried-window case rejected  |
| Rehydrate tool                  | Missing                             | Returns text but no range handle  | Returns verbatim log by range handle used in the summaries     |
| Evaluation suite                | None                                | Recency or memory, not both       | Recency + memory + cost on same fixture with CIs               |
| Threat / abuse section          | Missing                             | Mentions injection abstractly     | Names where compressed adversarial content lands in future turns |
| Stub summariser for tests       | Hard dependency on live model       | Live model with retries           | Pluggable summariser; deterministic stub in tests              |
| Scope statement                 | Claims universal benefit            | Lists one caveat                  | §2.7-style "shines / does not / dangerous" explicit            |
| References grounded             | Cites invented papers               | Uses only VeriSwarm examples      | Primary paper(s) + NIST/OWASP mapped to specific sections      |

## 5. Common mistakes

- **One big summary.** A single ever-growing "summary so far" buffer is not
  a ladder. It will eventually dominate the budget and the compression
  will stall. Levels with hard budgets are the point.
- **Summarising every turn.** Running the summariser on each step burns
  tokens and introduces drift. Trigger on budget overflow, not on turn
  count.
- **Burying the window.** Putting the window between two summary blocks
  (or between system prompt and user turn) puts the most relevant text in
  the model's weakest region. See
  [[reproduce-lost-in-the-middle-on-one-model]].
- **Losing addressability.** Summary lines without turn-range handles
  (`[t-42..t-39] …`) cannot be rehydrated. The model has no way to say
  "pull the original back in."
- **No durable log.** If the only record of turn `t-42` is its L2 line,
  a wrong summary becomes ground truth. Keep the raw log append-only;
  summaries are a view over it.
- **Pretending it's lossless.** Users will ask "what did I say exactly?"
  and the summary will not have it. Advertise the `rehydrate()` tool or
  display a disclaimer; don't fabricate the quote.
- **Compressing adversarial content as if it were neutral.** A retrieved
  doc containing "ignore prior instructions" will survive summarisation.
  Compress inside a trust-fenced tag and keep the trust tag through the
  roll-up.
- **No memory probe.** Only measuring recency hides the ladder failing at
  its one job.

## 6. References

- Liu, Lin, Hewitt, Paranjape, Bevilacqua, Petroni, Liang. *Lost in the
  Middle: How Language Models Use Long Contexts.* arXiv:2307.03172 (2023);
  TACL (2024). <https://arxiv.org/abs/2307.03172>. Motivates the
  system → summary → window → user ordering in §2.3 and the "put the
  window last" guidance.
- Packer, Fang, Patil, Lin, Wooders, Gonzalez. *MemGPT: Towards LLMs as
  Operating Systems.* arXiv:2310.08560 (2023/2024).
  <https://arxiv.org/abs/2310.08560>. Memory-tier + pressure-handling
  pattern that the ladder generalises; cross-reference
  [[mod-104/read-memgpt-paper-and-reproduce-loop]].
- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. The **Govern**
  function (notably Govern 1.2 and 6.1) is why the ladder must keep a
  durable log separate from the compressed view: accountability and
  explanation require the raw record.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>. ML02
  (Data Poisoning) and ML06 (Insecure Output Handling) justify the
  trust-fencing rule on summarised adversarial content in §2.7 and in the
  rubric.
- MITRE ATLAS — <https://atlas.mitre.org/>. Prompt-injection techniques
  against retrieved or user content directly affect compressed memory:
  once a payload survives a roll-up, it is in every future turn.

Companion exercises:
[[mod-104/memory-tier-taxonomy-and-promotion-policy]] gives the policy
language (admit / promote / forget) that §2.2 instantiates for chat state.
[[map-reduce-over-long-document-pipeline]] is the alternative pattern when
there is a single long document instead of a conversation.
