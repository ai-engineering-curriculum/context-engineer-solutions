# Exercise 02 — Tool Selection and Pruning Ablation — Solution

## 1. Solution overview

A tool catalog is **context**: every tool definition consumes tokens, biases the model toward calling *something*, and competes with sibling tools for attention. The more tools you register, the more likely the model is to pick the wrong one or to fabricate arguments by mixing fields from adjacent schemas. Pruning the catalog — serving only the tools relevant to the current turn — is one of the highest-leverage context-engineering moves after prompt shape itself.

This exercise is an **ablation study**: you measure the model's tool-selection quality across catalog sizes, with the same evaluation set, so that pruning strategy is a measured decision instead of a guess.

The deliverable is:

- A fixed universe of 16 tools, deliberately overlapping, so pruning is non-trivial.
- A fixed eval set of 20 prompts with gold-label expected tool (or "no tool").
- Four catalog variants — `FULL`, `LARGE_DISTRACTORS`, `ROUTED_TOP_K`, `MINIMAL` — produced by a reproducible pruner.
- A harness that runs every (catalog, prompt) pair and emits a selection-quality report.
- A decision rationale: when do you prune statically (per-route) vs. dynamically (per-turn, via a selector)?

## 2. Worked answer / implementation

### 2.1 Tool universe

Sixteen tools, grouped so overlap is visible:

| Group | Tool |
|---|---|
| Orders | `search_orders`, `get_order_by_id`, `cancel_order`, `refund_order` |
| Products | `search_products`, `get_product_by_sku`, `check_inventory` |
| Accounts | `lookup_account`, `update_account`, `reset_password` |
| Support | `open_ticket`, `search_tickets`, `close_ticket` |
| Analytics | `run_sql_report`, `fetch_metric` |
| Math | `calculator` |

Each tool is authored to the standard established in exercise-01 (specific name, action verb + object, enum/pattern constraints, `additionalProperties: false`). For this exercise, descriptions, parameters, and schemas are stable — the only variable under study is **which subset of tools is in the catalog at call time**.

### 2.2 Gold-label eval set

Twenty prompts — a mix of in-scope, adjacent, and off-scope — chosen so pruning strategy matters. Three example rows; the full set is reproduced in §2.6.

| # | Prompt | Correct tool |
|---|---|---|
| 1 | "Where is order 42?" | `get_order_by_id` |
| 2 | "Show shipped orders from last week." | `search_orders` |
| 3 | "What's up?" | *(no tool)* |

Each prompt has at most one correct answer, or `None` for prompts that should not trigger any tool.

### 2.3 Catalog variants

| Variant | Size | How it is built |
|---|---|---|
| `FULL` | 16 | All tools registered, no routing. Baseline for how a naive "expose everything" deploy behaves. |
| `LARGE_DISTRACTORS` | 32 | `FULL` + 16 plausible-looking distractor tools (e.g., `search_invoices`, `find_shipment`, `query_db`). Measures robustness as catalog grows. |
| `ROUTED_TOP_K` | 3–5 per turn | A cheap keyword/embedding router scores all 16 tools per prompt and keeps the top-K. Measures the win from per-turn pruning. |
| `MINIMAL` | 1 per turn | The gold-label router — ships only the correct tool (or an empty tool list for no-tool prompts). Upper bound: shows what the model could do if routing were perfect. |

`MINIMAL` is not a deployable strategy — it requires the answer — but it is the ceiling that `ROUTED_TOP_K` is trying to approach.

### 2.4 The pruner

A deterministic router so the ablation is reproducible without an LLM in the retrieval loop. In practice, teams often back this with embeddings; the exercise uses keyword tags because they make the result easy to audit.

```python
# pruner.py
from __future__ import annotations

from dataclasses import dataclass
from typing import Iterable


@dataclass(frozen=True)
class ToolTag:
    name: str
    tags: frozenset[str]           # tokens that imply this tool is relevant
    group: str


# Minimal tags; expand in practice.
TAGS: dict[str, ToolTag] = {
    "search_orders":     ToolTag("search_orders",     frozenset({"order", "orders", "shipped", "cancelled", "refunded", "delivered"}), "orders"),
    "get_order_by_id":   ToolTag("get_order_by_id",   frozenset({"order"}), "orders"),
    "cancel_order":      ToolTag("cancel_order",      frozenset({"cancel", "cancellation"}), "orders"),
    "refund_order":      ToolTag("refund_order",      frozenset({"refund"}), "orders"),
    "search_products":   ToolTag("search_products",   frozenset({"product", "catalog", "sku"}), "products"),
    "get_product_by_sku":ToolTag("get_product_by_sku",frozenset({"sku"}), "products"),
    "check_inventory":   ToolTag("check_inventory",   frozenset({"inventory", "stock", "in-stock", "available"}), "products"),
    "lookup_account":    ToolTag("lookup_account",    frozenset({"account", "customer"}), "accounts"),
    "update_account":    ToolTag("update_account",    frozenset({"update", "change", "account"}), "accounts"),
    "reset_password":    ToolTag("reset_password",    frozenset({"password", "reset"}), "accounts"),
    "open_ticket":       ToolTag("open_ticket",       frozenset({"ticket", "escalate"}), "support"),
    "search_tickets":    ToolTag("search_tickets",    frozenset({"ticket", "tickets"}), "support"),
    "close_ticket":      ToolTag("close_ticket",      frozenset({"close", "ticket"}), "support"),
    "run_sql_report":    ToolTag("run_sql_report",    frozenset({"sql", "report"}), "analytics"),
    "fetch_metric":      ToolTag("fetch_metric",      frozenset({"metric", "revenue", "kpi"}), "analytics"),
    "calculator":        ToolTag("calculator",        frozenset({"calculate", "math", "plus", "times", "sum"}), "math"),
}


def tokenize(text: str) -> set[str]:
    return {t for t in "".join(c.lower() if c.isalnum() else " " for c in text).split() if t}


def top_k(prompt: str, k: int) -> list[str]:
    toks = tokenize(prompt)
    scored = [(tag.name, len(tag.tags & toks)) for tag in TAGS.values()]
    scored = [(n, s) for n, s in scored if s > 0]
    scored.sort(key=lambda x: (-x[1], x[0]))
    return [n for n, _ in scored[:k]]


def build_catalog(variant: str, prompt: str, universe: Iterable[str], gold: str | None) -> list[str]:
    all_names = list(universe)
    if variant == "FULL":
        return all_names
    if variant == "LARGE_DISTRACTORS":
        return all_names + [f"distractor_{i:02d}" for i in range(16)]
    if variant == "ROUTED_TOP_K":
        k = 5
        picked = top_k(prompt, k)
        return picked
    if variant == "MINIMAL":
        return [gold] if gold else []
    raise ValueError(variant)
```

### 2.5 Harness

The harness runs each prompt against each catalog variant, records what the model returned, and scores selection accuracy.

```python
# harness.py
from __future__ import annotations

from dataclasses import dataclass
from typing import Callable

from pruner import build_catalog, TAGS


@dataclass
class Case:
    prompt: str
    gold: str | None         # correct tool name, or None for no-tool


@dataclass
class Outcome:
    variant: str
    prompt: str
    gold: str | None
    chosen: str | None       # tool the model called, or None
    correct: bool
    catalog_size: int


def grade(
    cases: list[Case],
    variants: list[str],
    call_model: Callable[[str, list[str]], str | None],
) -> list[Outcome]:
    results: list[Outcome] = []
    universe = list(TAGS.keys())
    for case in cases:
        for v in variants:
            catalog = build_catalog(v, case.prompt, universe, case.gold)
            chosen = call_model(case.prompt, catalog)
            correct = (chosen == case.gold)
            results.append(Outcome(v, case.prompt, case.gold, chosen, correct, len(catalog)))
    return results


def report(results: list[Outcome]) -> str:
    variants = sorted({r.variant for r in results})
    totals = {v: [r for r in results if r.variant == v] for v in variants}
    lines = ["| variant | n | catalog_size | accuracy |", "|---|---|---|---|"]
    for v in variants:
        rs = totals[v]
        acc = sum(r.correct for r in rs) / len(rs)
        avg_size = sum(r.catalog_size for r in rs) / len(rs)
        lines.append(f"| {v} | {len(rs)} | {avg_size:.1f} | {acc:.2%} |")
    return "\n".join(lines)
```

### 2.6 The eval set in full

```python
# cases.py
from harness import Case

CASES: list[Case] = [
    Case("Where is order 42?",                               "get_order_by_id"),
    Case("Show shipped orders from last week.",              "search_orders"),
    Case("Cancel order 99.",                                 "cancel_order"),
    Case("Refund order 42.",                                 "refund_order"),
    Case("Find product SKU-X9.",                             "get_product_by_sku"),
    Case("Do we have the red mug in stock?",                 "check_inventory"),
    Case("Search products matching 'ceramic mug'.",          "search_products"),
    Case("Look up jane@example.com's account.",              "lookup_account"),
    Case("Update jane@example.com's shipping address.",      "update_account"),
    Case("I forgot my password.",                            "reset_password"),
    Case("Open a billing escalation ticket.",                "open_ticket"),
    Case("Find my open tickets.",                            "search_tickets"),
    Case("Close ticket TK-314.",                             "close_ticket"),
    Case("Run a revenue-by-region SQL report.",              "run_sql_report"),
    Case("What is the MRR metric for November?",             "fetch_metric"),
    Case("Compute 1234 * 4321.",                             "calculator"),
    Case("What's our refund policy?",                        None),
    Case("What's up?",                                       None),
    Case("Tell me a joke.",                                  None),
    Case("What time is it in Tokyo?",                        None),
]
```

### 2.7 Deterministic mock caller

As in exercise-01, the ablation ships with a deterministic mock so the harness can be unit-tested without burning tokens. The mock encodes **plausible** failure modes of each variant so the report has the expected shape before you point at a real LLM.

```python
# mock_models.py
import random

random.seed(42)

ALIAS = {
    # Natural-language aliases a real LLM would pick up on
    "shipped": "search_orders", "cancelled": "search_orders", "delivered": "search_orders",
}

def mock(prompt: str, catalog: list[str]) -> str | None:
    """Prefer the gold tool when visible; otherwise be confused in a realistic way."""
    toks = {t.lower() for t in "".join(c if c.isalnum() else " " for c in prompt).split()}
    # Simulate "no tool" answer when the model recognises an off-scope prompt.
    if not catalog:
        return None
    off_scope = {"joke", "policy", "time", "tokyo", "what's"}
    if toks & off_scope and random.random() < 0.6:
        return None
    # Pick the first candidate in the catalog whose tags overlap.
    from pruner import TAGS
    candidates = [name for name in catalog if name in TAGS and (TAGS[name].tags & toks)]
    if candidates:
        # In a FULL catalog, overlapping tools (e.g. search_orders vs get_order_by_id) confuse the model.
        if len(catalog) >= 16 and random.random() < 0.3:
            return random.choice(candidates)
        return candidates[0]
    # Nothing matched; model may still fire a wrong tool proportionally to catalog bloat.
    if random.random() < min(0.1 + 0.02 * len(catalog), 0.6):
        return random.choice(catalog)
    return None
```

### 2.8 Expected delta (shape, not exact numbers)

With a real LLM at temperature 0, the usual shape of the report is:

```
| variant            |  n |  catalog_size | accuracy |
|--------------------|----|---------------|----------|
| MINIMAL            | 20 |   ~1          |  95%+    |
| ROUTED_TOP_K       | 20 |   3–5         |  80–90%  |
| FULL               | 20 |  16           |  60–75%  |
| LARGE_DISTRACTORS  | 20 |  32           |  40–60%  |
```

Absolute numbers depend on the model and the quality of the router, but the *rank order* is stable: pruning always helps, large catalogs always hurt, distractors with suggestive names always hurt most. The exercise's deliverable is to reproduce this rank order on your chosen target model and to decide, from the gap between `ROUTED_TOP_K` and `MINIMAL`, whether router improvements or model upgrades are the higher-leverage next investment.

### 2.9 Decision rationale — when to prune, and how

| Context | Prune statically (per-route) | Prune dynamically (per-turn) |
|---|---|---|
| Well-defined surface, e.g., a billing agent | **Yes.** Register only billing tools. | Overkill. |
| Mixed-domain assistant (support bot spanning orders + products + accounts) | Insufficient — the agent needs tools from all domains per session. | **Yes.** Route top-K by keyword or embedding similarity to the live turn. |
| Catalog > ~20 tools | Not enough. | **Required.** Even well-authored catalogs degrade past ~20 tools. |
| Safety-sensitive tools (refund, write, delete) | **Yes, always.** Gate behind an explicit affordance (role, confirmed intent). | Dynamic routing alone is not a safety control. |
| Platform exposing third-party MCP servers | Both. Register per-session (static) to reflect user permissions; route top-K per-turn (dynamic) to hide siblings the current turn does not need. |

Dynamic pruning is also an injection-mitigation: a tool the model cannot see cannot be called. The OWASP Top 10 for LLM Applications (LLM07 Insecure Plugin Design, LLM08 Excessive Agency) treats catalog minimisation as a primary control.

## 3. Validation steps

1. **Harness runs against the mock.** `python -c "from harness import grade, report; from cases import CASES; from mock_models import mock; print(report(grade(CASES, ['FULL','LARGE_DISTRACTORS','ROUTED_TOP_K','MINIMAL'], mock)))"` produces a table in the expected rank order (`MINIMAL > ROUTED_TOP_K > FULL > LARGE_DISTRACTORS`).
2. **Determinism of `build_catalog`.** The same `(variant, prompt)` yields the same catalog across runs; included in a unit test.
3. **No tool leakage across variants.** Assert `set(build_catalog("MINIMAL", prompt, universe, gold)) <= set(universe) | {gold}` — `MINIMAL` must not fabricate names.
4. **Live-model run (optional).** With your target LLM, run three seeds at temperature 0 (or three samples at a low non-zero temperature) and report mean + range per variant. The rank order should hold; if it does not, suspect router quality.
5. **Error bars on `ROUTED_TOP_K`.** Compute `ROUTED_TOP_K` accuracy conditional on whether the gold tool was *in* the pruned catalog. If the gold tool is absent, accuracy is bounded by the model's willingness to answer "no tool" — report that bound explicitly.
6. **Static lint.** The catalog registered for a given deployment must satisfy, per-route: (a) size ≤ configured ceiling (e.g., 10), (b) all names unique, (c) no tool with write side-effects unless the route is explicitly marked `write`.

## 4. Rubric / review checklist

| Criterion | Weight | Passing bar |
|---|---|---|
| Tool universe has deliberate overlap | 10% | At least two groups with ≥ 3 sibling tools. |
| Eval set includes call and no-call cases | 10% | At least 4 no-call cases out of ~20. |
| Four distinct catalog variants implemented | 15% | `FULL`, `LARGE_DISTRACTORS`, `ROUTED_TOP_K`, `MINIMAL` all built from the same universe. |
| Router is deterministic and documented | 10% | Keyword or embedding score function given; unit test asserts stability. |
| Harness grades selection accuracy, not just "called" | 15% | Grader compares chosen tool to gold, including `None` for no-call. |
| Report rank order is `MINIMAL > ROUTED_TOP_K > FULL > LARGE_DISTRACTORS` on target model | 15% | Reproducible with provided run script and seeds. |
| Decision rationale maps scenario → strategy | 15% | At least five scenario rows in §2.9. |
| No invented metrics; sources cited | 10% | Numbers come from live runs or mocks; prose claims cite official docs. |

Threshold: **80%**. A report that shows `FULL > ROUTED_TOP_K` without an investigation into router quality fails — the exercise's point is that measuring exposes router weakness, not that pruning is magic.

## 5. Common mistakes

- Treating catalog size as the only variable. A large catalog with *non-overlapping* names behaves very differently from one with suggestive siblings. The exercise deliberately builds overlap into §2.1.
- Measuring only "did the model call a tool?" instead of "which tool?". Selection quality is the whole point.
- Reporting `ROUTED_TOP_K` accuracy without reporting the share of cases where the router's top-K **missed** the gold tool. That split determines whether to tune the router or the model.
- Treating dynamic pruning as a safety control for write-shaped tools. It isn't — it's a quality control. Keep write-shaped tools behind an explicit affordance (auth, role, confirmed intent) in addition to pruning.
- Running one seed and reading a 2-point accuracy gap as a signal. Pruning wins are usually 15–30 points; smaller gaps are noise.
- Comparing across *different* prompts for each variant. The whole eval set must run against every variant to make the comparison valid.
- Forgetting MCP's per-session semantics: an MCP client that calls `tools/list` once at session start will serve `FULL` all turn long unless the host re-prunes between turns. Pruning is a client-side layer on top of MCP, not a property of MCP itself.

## 6. References

- OpenAI function calling guide — <https://platform.openai.com/docs/guides/function-calling> (notes on catalog size and its effect on selection quality).
- Anthropic tool use — <https://docs.anthropic.com/en/docs/build-with-claude/tool-use> (explicit guidance on keeping only relevant tools in-context per turn).
- Google Gemini function calling — <https://ai.google.dev/gemini-api/docs/function-calling> (declaration format and selection semantics).
- Model Context Protocol — Tools — <https://modelcontextprotocol.io/specification/server/tools> (`tools/list` is per-session; pruning is a client concern).
- Model Context Protocol — Server concepts — <https://modelcontextprotocol.io/specification/architecture> (clients may choose which server tools to expose to the model each turn).
- OWASP Top 10 for LLM Applications — <https://genai.owasp.org/llm-top-10/> (LLM07 Insecure Plugin Design, LLM08 Excessive Agency — catalog minimisation as a primary control).
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>.
- MITRE ATLAS — <https://atlas.mitre.org/> (techniques against LLM-backed systems — minimising the available tool surface reduces blast radius).
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework> (ablations and per-variant accuracy reports are evidence for the **Measure** function).
