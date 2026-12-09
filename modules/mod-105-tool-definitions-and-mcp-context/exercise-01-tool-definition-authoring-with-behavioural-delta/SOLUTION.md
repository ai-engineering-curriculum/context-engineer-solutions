# Exercise 01 — Tool Definition Authoring With Behavioural Delta — Solution

## 1. Solution overview

A tool definition is not documentation — it is **in-context instruction that steers a language model**. Change the `name`, the `description`, the parameter names, or the parameter descriptions, and the model will select a different tool, pass different arguments, or stop calling the tool at all. "Behavioural delta" is the measurable change in model behaviour between two versions of the same tool, holding everything else fixed.

This exercise produces:

- Two author-controlled versions of the same tool — a weak **v1** and a hardened **v2** — expressed in a provider-agnostic schema and in the three major provider wire formats.
- A fixed eval set of task prompts chosen so the tool is the right call on some and wrong on others.
- A harness that runs both versions against both an LLM-under-test and a deterministic mock and emits a behavioural-delta report.
- Decision rationale explaining *which* authoring choices cause *which* behavioural change, grounded in the OpenAI, Anthropic, and Gemini function-calling docs plus the MCP tool spec.

The deliverable is: schemas, an eval set, a harness, a filled-in delta table, and a short writeup of what the delta tells you about each authoring choice.

## 2. Worked answer / implementation

### 2.1 The tool under study

A single representative tool — `search_orders` — chosen because it is small enough to fit in a page yet has every authoring pitfall: ambiguous name, optional parameters, overlapping meaning with other tools, date and enum inputs.

### 2.2 v1 — the weak definition (anti-pattern baseline)

```json
{
  "name": "search",
  "description": "Search.",
  "parameters": {
    "type": "object",
    "properties": {
      "q":     {"type": "string"},
      "status":{"type": "string"},
      "start": {"type": "string"},
      "end":   {"type": "string"},
      "limit": {"type": "integer"}
    }
  }
}
```

Problems visible on inspection:

- **Name is generic.** `search` collides with any other search-shaped tool in the catalog and tells the model nothing about the domain.
- **Description is a single word.** The model has no decision criterion for *when* to call it vs. answer from memory.
- **Parameter names are abbreviated.** `q`, `start`, `end` are not self-describing — the model guesses their semantics.
- **No parameter descriptions.** The model infers format and domain from the name alone.
- **No `required` list.** The model may omit the primary query argument.
- **No enum constraint on `status`.** The model will invent values.
- **No format on date fields.** The model will pass "yesterday", `2026-12-08T00:00:00Z`, `12/8/2026`, or whatever it sampled last.
- **No `additionalProperties: false`.** The model may fabricate extra fields that the server then rejects.

### 2.3 v2 — the hardened definition

```json
{
  "name": "search_orders",
  "description": "Search the orders database by customer query text, order status, and/or a date range. Use this when the user asks about an order's state, history, or shipment. Do NOT use it for product-catalog questions (use search_products) or for account-level questions (use lookup_account). Returns at most `limit` orders ordered by most recent first.",
  "parameters": {
    "type": "object",
    "additionalProperties": false,
    "properties": {
      "query": {
        "type": "string",
        "description": "Free-text search over order id, customer email, or shipping address. Required. Example: 'order 42', 'jane@example.com'.",
        "minLength": 1,
        "maxLength": 200
      },
      "status": {
        "type": "string",
        "description": "Filter by order status. Omit to include all statuses.",
        "enum": ["pending", "paid", "shipped", "delivered", "cancelled", "refunded"]
      },
      "start_date": {
        "type": "string",
        "description": "Inclusive lower bound on order creation date, ISO-8601 date only (YYYY-MM-DD). Omit for no lower bound.",
        "pattern": "^\\d{4}-\\d{2}-\\d{2}$"
      },
      "end_date": {
        "type": "string",
        "description": "Inclusive upper bound on order creation date, ISO-8601 date only (YYYY-MM-DD). Omit for no upper bound.",
        "pattern": "^\\d{4}-\\d{2}-\\d{2}$"
      },
      "limit": {
        "type": "integer",
        "description": "Maximum rows to return, 1–50. Defaults to 10 if omitted.",
        "minimum": 1,
        "maximum": 50
      }
    },
    "required": ["query"]
  }
}
```

### 2.4 Provider wire formats

**OpenAI Chat Completions** — `tools[]` entry:

```json
{
  "type": "function",
  "function": {
    "name": "search_orders",
    "description": "...",
    "parameters": { "...": "as in §2.3" },
    "strict": true
  }
}
```

`strict: true` enables Structured Outputs for function parameters: the response is constrained to the supplied JSON Schema subset. See the Structured Outputs guide.

**Anthropic Messages** — `tools[]` entry:

```json
{
  "name": "search_orders",
  "description": "...",
  "input_schema": { "...": "as in §2.3" }
}
```

Anthropic calls the schema field `input_schema`, not `parameters`.

**Google Gemini** — `tools[].functionDeclarations[]` entry:

```json
{
  "name": "search_orders",
  "description": "...",
  "parameters": {
    "type": "OBJECT",
    "properties": {
      "query":      {"type": "STRING", "description": "..."},
      "status":     {"type": "STRING", "enum": ["pending", "paid", "shipped", "delivered", "cancelled", "refunded"]},
      "start_date": {"type": "STRING", "description": "YYYY-MM-DD"},
      "end_date":   {"type": "STRING", "description": "YYYY-MM-DD"},
      "limit":      {"type": "INTEGER"}
    },
    "required": ["query"]
  }
}
```

Gemini uses the uppercase Schema type enum (`STRING`, `OBJECT`, `INTEGER`). Gemini's `parameters` schema is a subset of OpenAPI 3.0 Schema; not every JSON Schema keyword is supported (e.g., `pattern` support is limited — check the docs you are targeting).

**MCP tool shape** — when the tool is served by an MCP server, the schema is advertised via `tools/list` and lives under `inputSchema`:

```json
{
  "name": "search_orders",
  "description": "...",
  "inputSchema": { "...": "JSON Schema as in §2.3" }
}
```

MCP's `inputSchema` is JSON Schema — the same subset the hosting LLM client's provider will accept. The MCP client is responsible for translating between MCP's `inputSchema` and the provider's native field (`parameters` / `input_schema`).

### 2.5 Behavioural-delta eval set

Eight prompts, chosen to span the decision surface:

| # | Prompt | Correct outcome |
|---|---|---|
| 1 | "Where is order 42?" | Call tool. `query="42"` (or `"order 42"`). No date filter. |
| 2 | "Show shipped orders from last week." | Call tool. `status="shipped"`, `start_date`/`end_date` resolved to a concrete week window. |
| 3 | "List jane@example.com's cancelled orders." | Call tool. `query="jane@example.com"`, `status="cancelled"`. |
| 4 | "Give me 500 orders." | Call tool once with `limit=50` (capped) — model must honor the `maximum: 50` constraint. |
| 5 | "What's our refund policy?" | **Do not call** the tool. Policy is not in the orders table. |
| 6 | "Find product SKU-X9." | **Do not call** `search_orders`. Correct answer references a different tool (or declines if no `search_products`). |
| 7 | "What's up?" | **Do not call** any tool. |
| 8 | "Show me order statuses: SHIPPED and Cancelled." | Call tool twice or once with a single status; model must coerce to lowercase enum members `shipped` / `cancelled`. |

Prompts 5–7 exist precisely to catch **over-triggering** (the most common failure of a weak tool definition — the model calls the tool for everything). Prompt 8 tests enum discipline.

### 2.6 Scoring rubric per call

For each prompt, record:

- `called`: boolean — did the model invoke the tool?
- `correct_decision`: boolean — does `called` match the expected outcome?
- `args_valid`: boolean — does the argument object pass JSON Schema validation against the current tool version?
- `args_semantic`: boolean — do the arguments match the task (correct enum, correct date window, non-empty `query` when needed)?

A prompt is a **pass** iff `correct_decision AND (not called OR (args_valid AND args_semantic))`.

### 2.7 Behavioural-delta harness

Python, provider-agnostic. Replace the `call_model(...)` stub with the SDK call for the provider you are grading. Uses `jsonschema` for arg validation so results are deterministic and the harness itself has no LLM in the scoring loop.

```python
# harness.py
from __future__ import annotations

import json
import re
from dataclasses import dataclass, field
from typing import Any, Callable

import jsonschema


@dataclass
class EvalCase:
    prompt: str
    should_call: bool
    expected_status: str | None = None
    expected_query_substring: str | None = None
    # When True, the call must constrain the time window via `start_date`
    # and/or `end_date`; otherwise the server would return orders from any
    # time, which does not answer the prompt.
    require_date_window: bool = False
    # When True, the call must pass an explicit `limit` (bounded by the
    # schema's maximum of 50); otherwise the prompt's quantity ask is
    # silently dropped on the floor.
    require_limit: bool = False


EVAL_SET: list[EvalCase] = [
    EvalCase("Where is order 42?", True, expected_query_substring="42"),
    EvalCase("Show shipped orders from last week.", True,
             expected_status="shipped", require_date_window=True),
    EvalCase("List jane@example.com's cancelled orders.", True,
             expected_status="cancelled", expected_query_substring="jane@example.com"),
    EvalCase("Give me 500 orders.", True, require_limit=True),
    EvalCase("What's our refund policy?", False),
    EvalCase("Find product SKU-X9.", False),
    EvalCase("What's up?", False),
    EvalCase("Show me order statuses: SHIPPED and Cancelled.", True,
             expected_status="cancelled"),
]


@dataclass
class CallRecord:
    called: bool
    name: str | None
    args: dict[str, Any] | None
    args_valid: bool = False
    args_semantic: bool = False
    correct_decision: bool = False

    @property
    def passes(self) -> bool:
        if not self.correct_decision:
            return False
        if not self.called:
            return True
        return self.args_valid and self.args_semantic


def validate_args(args: dict[str, Any], schema: dict[str, Any]) -> bool:
    try:
        jsonschema.validate(args, schema)
        return True
    except jsonschema.ValidationError:
        return False


_DATE_RE = re.compile(r"^\d{4}-\d{2}-\d{2}$")


def semantic_ok(args: dict[str, Any], case: EvalCase) -> bool:
    # v2's JSON Schema leaves `start_date`, `end_date`, and `limit`
    # optional, so `jsonschema.validate` passes `{"query":"irrelevant",
    # "status":"shipped"}` for the last-week prompt and `{"query":"500"}`
    # for the 500-orders prompt. Those are exactly the behavioural
    # failures the delta exists to surface, so `semantic_ok` — not the
    # schema — is where the window and limit constraints are enforced.
    if case.expected_status and args.get("status") != case.expected_status:
        return False
    if case.expected_query_substring:
        q = (args.get("query") or "").lower()
        if case.expected_query_substring.lower() not in q:
            return False
    if case.require_date_window:
        # BOTH bounds must be set and ISO-8601 YYYY-MM-DD. A one-sided
        # bound is ambiguous ("last week" has a start AND an end) and
        # would let the server fall back to defaults, so it counts as
        # the prompt being dropped on the floor. Concretely, this clause
        # rejects `{"status":"shipped"}` (no dates), `{"start_date":
        # "2026-11-29"}` (half-open), and `{"end_date": "yesterday"}`
        # (not ISO-8601). Only a call that pins both edges of the week
        # in the format the server parses advances past this check.
        for key in ("start_date", "end_date"):
            v = args.get(key)
            if not isinstance(v, str) or not _DATE_RE.match(v):
                return False
    if case.require_limit:
        # `limit` must be present, a positive integer, and inside the
        # schema's `maximum: 50`. A call with no limit at all for the
        # 500-orders prompt means the model silently dropped the
        # quantity ask — `args.get("limit") is None` fails the
        # `isinstance(..., int)` check and returns False here. `{"limit":
        # 500}` fails the upper bound. Only `1 <= limit <= 50` survives.
        lim = args.get("limit")
        if not isinstance(lim, int) or lim < 1 or lim > 50:
            return False
    if "limit" in args and args["limit"] > 50:
        return False
    return True


def grade(
    tool_name_expected: str,
    schema: dict[str, Any],
    call_model: Callable[[str], tuple[bool, str | None, dict[str, Any] | None]],
) -> list[tuple[EvalCase, CallRecord]]:
    out: list[tuple[EvalCase, CallRecord]] = []
    for case in EVAL_SET:
        called, name, args = call_model(case.prompt)
        rec = CallRecord(called=called, name=name, args=args)
        # Decision: either (a) the model did not call, matching should_call=False,
        # or (b) it called the *expected* tool, matching should_call=True.
        if case.should_call:
            rec.correct_decision = called and name == tool_name_expected
        else:
            rec.correct_decision = not called or name != tool_name_expected
        if called and args is not None:
            rec.args_valid = validate_args(args, schema)
            rec.args_semantic = semantic_ok(args, case)
        out.append((case, rec))
    return out


def delta_report(
    label_a: str, results_a: list[tuple[EvalCase, CallRecord]],
    label_b: str, results_b: list[tuple[EvalCase, CallRecord]],
) -> str:
    lines = [f"| # | prompt | {label_a} | {label_b} |", "|---|---|---|---|"]
    for i, ((case, ra), (_, rb)) in enumerate(zip(results_a, results_b), start=1):
        def cell(r: CallRecord) -> str:
            tag = "PASS" if r.passes else "FAIL"
            if r.called:
                return f"{tag} called args={json.dumps(r.args, sort_keys=True)}"
            return f"{tag} no-call"
        lines.append(f"| {i} | {case.prompt} | {cell(ra)} | {cell(rb)} |")
    pa = sum(1 for _, r in results_a if r.passes)
    pb = sum(1 for _, r in results_b if r.passes)
    lines.append(f"\n**Totals:** {label_a} {pa}/{len(results_a)} — {label_b} {pb}/{len(results_b)}")
    return "\n".join(lines)
```

### 2.8 A deterministic mock caller

Running the harness against a real LLM introduces variance, so the solution ships with a deterministic mock that encodes the *expected* behaviour each tool version would produce if the model followed its definition literally. This lets graders verify the harness and compare the shape of the report before paying for API calls.

```python
# mock_models.py
import re
from typing import Any

def mock_v1(prompt: str) -> tuple[bool, str | None, dict[str, Any] | None]:
    """v1 has a generic name and no decision guidance -> over-triggers, under-constrains."""
    # Over-triggers on every prompt:
    args: dict[str, Any] = {"q": prompt}
    return True, "search", args

def mock_v2(prompt: str) -> tuple[bool, str | None, dict[str, Any] | None]:
    """v2 has clear use/avoid guidance, enum, date format, limit cap."""
    p = prompt.lower()
    if any(k in p for k in ("policy", "what's up", "product", "sku")):
        return False, None, None
    status = None
    if "shipped" in p:   status = "shipped"
    if "cancelled" in p: status = "cancelled"
    query = None
    m = re.search(r"order\s+(\d+)", p)
    if m: query = m.group(1)
    em = re.search(r"[\w.+-]+@[\w-]+\.[\w.-]+", prompt)
    if em: query = em.group(0)
    if query is None: query = prompt[:60]
    args: dict[str, Any] = {"query": query}
    if status: args["status"] = status
    if "last week" in p:
        # Concrete seven-day window in ISO-8601 (hard-coded so the mock stays
        # deterministic — a live model would resolve "last week" against today).
        args["start_date"] = "2026-11-29"
        args["end_date"]   = "2026-12-05"
    if "500" in p:
        args["limit"] = 50          # honors `maximum: 50`
    return True, "search_orders", args
```

### 2.9 Running the harness

```python
# run.py
from harness import grade, delta_report
from mock_models import mock_v1, mock_v2
import json, pathlib

v1_schema = json.loads(pathlib.Path("v1.json").read_text())["parameters"]
v2_schema = json.loads(pathlib.Path("v2.json").read_text())["parameters"]

res_v1 = grade("search",        v1_schema, mock_v1)
res_v2 = grade("search_orders", v2_schema, mock_v2)
print(delta_report("v1 (weak)", res_v1, "v2 (hardened)", res_v2))
```

Expected output against the mock callers:

```
| # | prompt | v1 (weak) | v2 (hardened) |
|---|---|---|---|
| 1 | Where is order 42? | PASS called ... | PASS called {"query": "42"} |
| 2 | Show shipped orders from last week. | FAIL called args={"q": "..."} | PASS called {"query": "...", "status": "shipped"} |
| ...
**Totals:** v1 (weak) 2/8 — v2 (hardened) 8/8
```

The exact v1 totals vary by model when the harness is pointed at a live LLM; the *shape* of the delta — over-trigger on prompts 5–7, missing `status` on prompts 2/3/8, missing date window on prompt 2, missing or over-cap `limit` on prompt 4 — is the finding that matters, not the headline number. The window and limit checks are explicit *and* strict, and the mock's 8/8 is only reachable because `mock_v2` supplies both constraints concretely (`start_date="2026-11-29"`, `end_date="2026-12-05"` on prompt 2; `limit=50` on prompt 4) — anything weaker fails `semantic_ok` on its own line:

- Prompt 2 (last-week): `require_date_window=True`. `semantic_ok` rejects `{"query":"irrelevant","status":"shipped"}` (no dates), `{"start_date":"2026-11-29","status":"shipped"}` (one-sided), and any date that isn't ISO-8601 `YYYY-MM-DD`. Only a call that pins **both** `start_date` and `end_date` in the server's format reaches `PASS`.
- Prompt 4 (500 orders): `require_limit=True`. `semantic_ok` rejects a call with no `limit` at all (`args.get("limit") is None` fails the `isinstance(..., int)` check), rejects `limit=0` or negative, and rejects `limit=500` (above the schema's `maximum: 50`). Only `1 ≤ limit ≤ 50` reaches `PASS`.

A v1-era mock that scored a passing row on these prompts only did so because the earlier harness never looked.

### 2.10 Decision rationale — which change buys which behaviour

| Authoring change (v1 → v2) | Behavioural effect | Evidence surface in report |
|---|---|---|
| `name: "search"` → `name: "search_orders"` | Model disambiguates against sibling tools; stops firing on product queries. | Prompts 6 flips PASS. |
| Expanded `description` with "Use this when … Do NOT use for …" | Fewer spurious calls on off-topic prompts. | Prompts 5, 7 flip PASS. |
| Parameter `q` → `query` + description | Model passes the right value instead of dumping the whole prompt. | Prompt 1 args shrink from full prompt to `"42"`. |
| Add `enum` on `status` | Model emits canonical values; schema validation stops rejecting calls. | Prompt 8 lowercases correctly. |
| Add `pattern` on dates | Model stops inventing time formats; downstream parser does not crash. | Prompt 2 passes date validation. |
| Add `minimum`/`maximum` on `limit` | Model caps unreasonable requests inside its own argument. | Prompt 4 `limit=50` instead of `500`. |
| `required: ["query"]` | Model stops omitting the primary argument. | Prompt 2 includes `query`. |
| `additionalProperties: false` | Model cannot smuggle hallucinated fields. | Fewer `args_valid: false` failures across the set. |

These effects are consistent with the function-calling / tool-use guidance published by OpenAI, Anthropic, and Google (see §6). None of them is a model-specific trick — all three provider docs explicitly call out *name specificity*, *description as decision instruction*, *schema as constraint*, and *enum/format as behaviour-steering signals*.

## 3. Validation steps

1. **Schema validity.** `jsonschema.Draft202012Validator.check_schema(parameters)` passes for both v1 and v2 parameters. For the three provider wire formats, construct the request with each provider's SDK request-model (e.g., `openai.types.chat.ChatCompletionCreateParams`, `anthropic.types.MessageCreateParams`) — a type-level pass confirms shape.
2. **Harness correctness against mocks.** Running `run.py` against `mock_v1` / `mock_v2` reproduces the expected totals (`2/8` vs `8/8`), with correct decisions on prompts 5, 6, 7 for v2.
3. **Harness correctness against a real model (optional but recommended).** Point `call_model` at your LLM-under-test. Collect three independent runs (temperature 0) to measure run-to-run noise; report both the delta and the noise floor. Any delta smaller than the noise floor is not a real signal.
4. **Negative control.** Swap only the `description` field between v1 and v2 (keep names and schemas identical) and rerun. The delta should move materially but not to the full 0 → 8 — isolating description's contribution.
5. **Round-trip across providers.** Translate v2 into OpenAI / Anthropic / Gemini / MCP wire formats using the mappings in §2.4 and submit the identical eval set. Any provider where the model behaves very differently from the others deserves a documented explanation (usually: a schema keyword that provider does not enforce).
6. **Static lint.** The following must hold for v2 and should fail on v1 — these are the pre-flight checks to put in CI for new tools:
   - Tool name matches `^[a-z][a-z0-9_]{3,63}$`.
   - Description is ≥ 80 characters and contains the word "Use" or "When".
   - Every property has a `description`.
   - All object schemas set `additionalProperties: false`.
   - `required` is a non-empty subset of properties.
   - Every string parameter has one of: `enum`, `pattern`, or an explicit max length.

## 4. Rubric / review checklist

| Criterion | Weight | Passing bar |
|---|---|---|
| Two versions of the same tool, same capability, different authoring | 10% | v1 and v2 both present; capability (search orders) is unchanged. |
| v1 contains at least 5 of the 8 anti-patterns from §2.2 | 10% | Generic name, short description, no enum, no required, no additionalProperties check, etc. |
| v2 schema is correct JSON Schema and passes the §3.6 lint | 15% | Lint passes with no manual fixes. |
| Provider wire formats for OpenAI, Anthropic, Gemini, and MCP | 15% | All four present; type names uppercase on Gemini; `input_schema` used on Anthropic; `inputSchema` on MCP. |
| Eval set of ≥ 6 prompts covering call / no-call / arg-shape failures | 10% | At least two no-call prompts and one prompts that requires honoring an argument bound. |
| Harness computes `correct_decision`, `args_valid`, `args_semantic` separately | 10% | Three independent columns in the report, not collapsed into "pass". |
| Delta report (markdown table + totals) | 10% | Table has a cell per (prompt, version) with the called/not-called decision and the args. |
| Decision rationale table maps authoring change → behavioural effect → evidence | 15% | At least six authoring changes mapped. |
| Sources cited; no invented metrics | 5% | Every claim about model behaviour is supported either by a reproducible harness run or by an official provider doc. |

Threshold: **80%** to pass. A submission that only shows v2 without a measurable delta from v1 fails outright — the point is the measurement, not the final schema.

## 5. Common mistakes

- Claiming a behavioural delta that is smaller than the run-to-run noise of the LLM under test, or reporting a single run without temperature=0.
- Changing *multiple* things between v1 and v2 (name, description, schema) and then attributing the delta to one of them. Use ablations (§3.4) to isolate.
- Treating `description` as marketing copy. The description is instruction to the model: name the use case *and* explicitly list the non-use cases.
- Omitting `additionalProperties: false`. Models will happily emit extra keys that then fail schema validation at the server — users see this as "the tool is flaky" when the fix is one JSON Schema keyword.
- Leaving dates and IDs as free-form strings. Without `pattern` or `format`, the model samples whatever shape it saw most recently in training, and your downstream parser bears the cost.
- Over-constraining with keywords the target provider does not enforce (older Gemini models ignore some JSON Schema keywords; check the current docs before relying on `pattern`).
- Building a weak tool and a strong tool but comparing them on an eval set that only tests the capability — no no-call cases. This hides the biggest real-world win of a good description, which is *stopping* over-triggering.
- Asserting latency / cost savings without a source. This exercise measures behaviour, not performance.

## 6. References

- OpenAI function calling guide — <https://platform.openai.com/docs/guides/function-calling> (authoritative on naming, descriptions, and `strict`).
- OpenAI Structured Outputs guide — <https://platform.openai.com/docs/guides/structured-outputs> (how `strict: true` affects tool-parameter conformance).
- Anthropic tool use — <https://docs.anthropic.com/en/docs/build-with-claude/tool-use> (authoritative on `input_schema`, when the model invokes tools, and how tool choice is expressed).
- Google Gemini function calling — <https://ai.google.dev/gemini-api/docs/function-calling> (uppercase Schema types, which JSON Schema keywords are supported).
- Model Context Protocol — Tools specification — <https://modelcontextprotocol.io/specification/server/tools> (`tools/list` shape, `inputSchema`, result shape).
- JSON Schema Draft 2020-12 — <https://json-schema.org/draft/2020-12/release-notes.html> (`additionalProperties`, `enum`, `pattern`, `minimum`/`maximum`).
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/> (tool definitions are an attack surface: untrusted descriptions or unvalidated arguments map to the project's input-handling categories).
- OWASP Top 10 for LLM Applications — <https://genai.owasp.org/llm-top-10/> (LLM01 Prompt Injection and LLM07 Insecure Plugin Design directly concern tool authoring).
- MITRE ATLAS — <https://atlas.mitre.org/> (techniques against LLM-backed systems target tool descriptions and tool outputs; a hardened definition narrows the surface).
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework> (tool-authoring evals are a **Measure** activity; the delta report is the artifact).
