# Exercise 03 — Tool Result Formatting and Error Recovery — Solution

## 1. Solution overview

A tool call has two sides. One is the model's **request** — the tool definition from exercise-01. The other is what the host sends **back**: the tool-result turn. Everything the model knows about what happened downstream comes from that payload. If results are unstructured prose, errors are opaque strings, or large outputs are dumped verbatim, the model will hallucinate, loop, or waste the window.

This exercise produces:

- A **result envelope schema** that is provider-agnostic and renders cleanly into each provider's tool-result turn (OpenAI `role: "tool"`, Anthropic `tool_result` content block, Google Gemini `functionResponse`, MCP `CallToolResult`).
- A **typed error taxonomy** the model can act on: transient, invalid-args, not-found, unauthorized, rate-limited, size-overflow, upstream-dependency, internal.
- Deterministic **recovery policies** per error class: retry-with-backoff, re-plan, ask-the-user, abandon.
- A reference Python implementation, unit tests, and a worked trace of three failures and three recoveries.

The organising principle: a tool result is a **structured object the model reads**, not a print statement the server emits.

## 2. Worked answer / implementation

### 2.1 Design principles

1. **One shape, all paths.** Success and failure share the same envelope so the agent loop has one parser.
2. **Codes before prose.** Every outcome carries a stable machine code; prose is for human review, not for the model to pattern-match on.
3. **Retryability is explicit.** The server classifies whether the model should retry — the model is not asked to guess from an error message.
4. **Size is bounded at the source.** Payloads are truncated before they hit the window, with the truncation reported in the envelope so the model knows data was dropped.
5. **Side effects are idempotent.** Mutating tools accept an `idempotency_key` so a retry does not duplicate work.

### 2.2 Result envelope schema

```python
# result_envelope.py
from __future__ import annotations

from enum import Enum
from typing import Annotated, Any, Literal

from pydantic import BaseModel, ConfigDict, Field, StringConstraints, model_validator


NonEmpty = Annotated[str, StringConstraints(min_length=1, strip_whitespace=True)]


class ErrorClass(str, Enum):
    TRANSIENT       = "transient"         # network blip, timeout -> retry
    INVALID_ARGS    = "invalid_args"      # client-fixable; model should re-plan args
    NOT_FOUND       = "not_found"         # the entity does not exist; re-plan or ask user
    UNAUTHORIZED    = "unauthorized"      # auth problem; do not retry blindly
    RATE_LIMITED    = "rate_limited"      # back off; may retry with delay
    SIZE_OVERFLOW   = "size_overflow"     # requested payload exceeded caps; narrow the query
    UPSTREAM_DEP    = "upstream_dependency"# downstream service unhealthy; may retry
    INTERNAL        = "internal"          # server bug; do not retry


RETRYABLE: set[ErrorClass] = {
    ErrorClass.TRANSIENT,
    ErrorClass.RATE_LIMITED,
    ErrorClass.UPSTREAM_DEP,
}


class ToolError(BaseModel):
    model_config = ConfigDict(extra="forbid")
    code: ErrorClass
    message: NonEmpty = Field(..., max_length=500)
    details: dict[str, Any] | None = None    # bounded, serializable
    retry_after_ms: int | None = None        # populated for rate_limited / transient
    remediation: str | None = Field(None, max_length=500)  # model-readable hint


class Truncation(BaseModel):
    model_config = ConfigDict(extra="forbid")
    original_item_count: int | None = None
    returned_item_count: int | None = None
    original_bytes: int | None = None
    returned_bytes: int | None = None
    note: NonEmpty                           # e.g. "Returned top 10 by date; use start_date to narrow."


class ToolResult(BaseModel):
    """Provider-agnostic result envelope for one tool call."""
    model_config = ConfigDict(extra="forbid")

    status: Literal["ok", "error"]
    tool_name: Annotated[str, StringConstraints(pattern=r"^[a-z][a-z0-9_]{1,63}$")]
    data: Any | None = None                  # present iff status == "ok"
    error: ToolError | None = None           # present iff status == "error"
    truncation: Truncation | None = None     # set when the server trimmed payload
    retryable: bool = False
    idempotency_key: str | None = None       # echoed from the request
    duration_ms: int = Field(..., ge=0)
    schema_version: Literal["1.0"] = "1.0"

    @model_validator(mode="after")
    def _enforce_envelope_invariants(self) -> "ToolResult":
        if self.status == "ok":
            if self.data is None or self.error is not None:
                raise ValueError(
                    "status='ok' requires `data` to be set and `error` to be absent"
                )
            if self.retryable:
                raise ValueError("status='ok' must not be marked retryable")
        else:  # status == "error"
            if self.error is None or self.data is not None:
                raise ValueError(
                    "status='error' requires `error` to be set and `data` to be absent"
                )
            if self.truncation is not None:
                raise ValueError("`truncation` is only meaningful for status='ok'")
            if self.retryable != (self.error.code in RETRYABLE):
                raise ValueError(
                    "`retryable` must equal (error.code in RETRYABLE); "
                    "the server classifies retryability, not the field author"
                )
        return self
```

Invariant (enforced by `_enforce_envelope_invariants`): `status == "ok"` iff `data is not None and error is None`; `status == "error"` iff `error is not None and data is None`. `retryable` is derived — for errors it equals `error.code in RETRYABLE`, and successes are never retryable. Truncation only applies to success envelopes.

### 2.3 The server side — formatting

```python
# format_result.py
import json
from typing import Any

from result_envelope import ToolResult, ToolError, Truncation, ErrorClass, RETRYABLE

MAX_BYTES = 8_000            # cap on the serialized `data` field
MAX_ITEMS = 20


def _truncate(items: list[Any]) -> tuple[list[Any], Truncation | None]:
    original = len(items)
    kept = items[:MAX_ITEMS]
    # Enforce byte cap after item cap:
    while kept and len(json.dumps(kept).encode()) > MAX_BYTES:
        kept.pop()
    if len(kept) < original:
        return kept, Truncation(
            original_item_count=original,
            returned_item_count=len(kept),
            note=f"Returned {len(kept)}/{original}. Narrow the query to see more.",
        )
    return kept, None


def ok_items(tool_name: str, items: list[Any], duration_ms: int, idem_key: str | None = None) -> ToolResult:
    trimmed, trunc = _truncate(items)
    return ToolResult(
        status="ok",
        tool_name=tool_name,
        data={"items": trimmed, "count": len(trimmed)},
        truncation=trunc,
        retryable=False,
        idempotency_key=idem_key,
        duration_ms=duration_ms,
    )


def ok_value(tool_name: str, value: Any, duration_ms: int, idem_key: str | None = None) -> ToolResult:
    return ToolResult(
        status="ok",
        tool_name=tool_name,
        data=value,
        retryable=False,
        idempotency_key=idem_key,
        duration_ms=duration_ms,
    )


def err(
    tool_name: str,
    code: ErrorClass,
    message: str,
    *,
    details: dict[str, Any] | None = None,
    retry_after_ms: int | None = None,
    remediation: str | None = None,
    duration_ms: int = 0,
    idem_key: str | None = None,
) -> ToolResult:
    return ToolResult(
        status="error",
        tool_name=tool_name,
        error=ToolError(
            code=code, message=message, details=details,
            retry_after_ms=retry_after_ms, remediation=remediation,
        ),
        retryable=code in RETRYABLE,
        idempotency_key=idem_key,
        duration_ms=duration_ms,
    )
```

### 2.4 Rendering into each provider's tool-result turn

The envelope is the wire format the **model** sees. Providers differ in where to put it:

**OpenAI** — new message with `role: "tool"`:

```python
def openai_tool_message(result: ToolResult, tool_call_id: str) -> dict:
    return {
        "role": "tool",
        "tool_call_id": tool_call_id,
        "content": result.model_dump_json(),
    }
```

**Anthropic** — a `user` message whose content is a `tool_result` block:

```python
def anthropic_tool_message(result: ToolResult, tool_use_id: str) -> dict:
    return {
        "role": "user",
        "content": [{
            "type": "tool_result",
            "tool_use_id": tool_use_id,
            "content": result.model_dump_json(),
            "is_error": result.status == "error",
        }],
    }
```

**Gemini** — a `user` message whose part is a `functionResponse`:

```python
def gemini_tool_message(result: ToolResult) -> dict:
    return {
        "role": "user",
        "parts": [{
            "functionResponse": {
                "name": result.tool_name,
                "response": result.model_dump(mode="json"),
            }
        }],
    }
```

**MCP** — server-side, a `CallToolResult`:

```python
def mcp_call_tool_result(result: ToolResult) -> dict:
    return {
        "content": [{"type": "text", "text": result.model_dump_json()}],
        "isError": result.status == "error",
        "structuredContent": result.model_dump(mode="json"),  # when the client supports it
    }
```

MCP defines a result object with `content[]` (an array of `TextContent` / `ImageContent` / etc.) plus an `isError` flag and an optional `structuredContent` field — see the MCP Tools specification.

### 2.5 The client side — recovery policy

```python
# recovery.py
from __future__ import annotations

import time
from dataclasses import dataclass
from typing import Callable

from result_envelope import ErrorClass, RETRYABLE, ToolResult


@dataclass
class Policy:
    max_retries: int = 3
    base_backoff_ms: int = 200
    max_backoff_ms: int = 5_000


class GiveUp(Exception):
    def __init__(self, result: ToolResult):
        self.result = result


def should_retry(result: ToolResult, attempt: int, policy: Policy) -> bool:
    if result.status == "ok":
        return False
    if attempt >= policy.max_retries:
        return False
    return (result.error is not None) and (result.error.code in RETRYABLE)


def backoff_ms(result: ToolResult, attempt: int, policy: Policy) -> int:
    hint = result.error.retry_after_ms if (result.error and result.error.retry_after_ms) else 0
    exp  = min(policy.max_backoff_ms, policy.base_backoff_ms * (2 ** attempt))
    return max(hint, exp)


def run_with_recovery(
    call: Callable[[], ToolResult],
    policy: Policy = Policy(),
    sleep: Callable[[float], None] = time.sleep,
) -> ToolResult:
    attempt = 0
    while True:
        result = call()
        if not should_retry(result, attempt, policy):
            return result
        sleep(backoff_ms(result, attempt, policy) / 1000.0)
        attempt += 1
```

### 2.6 How each error class is handled by the agent

The host's recovery policy handles transient classes automatically. The model sees the terminal result and decides what to do next for everything else.

| Error class | Handled by | Agent instruction baked into the model's system prompt |
|---|---|---|
| `transient`, `rate_limited`, `upstream_dependency` | Host retries with backoff; the model sees either a success or a final failure. | "Trust `retryable=false` as final." |
| `invalid_args` | Model re-plans the call with corrected arguments, guided by `error.remediation`. | "If you see `invalid_args`, read `remediation`, fix the arg named in `details.field`, and retry **once**." |
| `not_found` | Model decides between (a) trying a broader query, (b) asking the user to confirm, or (c) giving up. | "If you see `not_found` twice in a row on the same entity, stop and ask the user." |
| `unauthorized` | Model surfaces the failure to the user. Never retries. | "`unauthorized` means stop. Ask the user to re-authenticate." |
| `size_overflow` | Model narrows the query (dates, limit, filter). | "Add or tighten a filter and retry; do not ask for raw bytes." |
| `internal` | Model surfaces the failure. Never retries. | "Report `internal` to the user; do not retry on your own." |

This split — mechanical retries in the host, semantic re-planning by the model — is what keeps the agent loop bounded. Letting the model see every `transient` error makes it believe the service is broken and change behaviour; letting the host decide every `invalid_args` fix means the host has to understand tool semantics, which does not scale.

### 2.7 Three worked traces

**Trace A — size overflow → narrow query.** The model calls `search_orders` with no date filter. The server returns `ok` with a `truncation` block noting the result was capped at 20 of 1,400. On the next turn the model adds `start_date` and re-queries, this time receiving an untruncated set.

```json
{
  "status": "ok",
  "tool_name": "search_orders",
  "data": {"items": [...], "count": 20},
  "truncation": {"original_item_count": 1400, "returned_item_count": 20,
                 "note": "Returned 20/1400. Narrow the query to see more."},
  "retryable": false,
  "duration_ms": 112
}
```

**Trace B — rate limited → host retries.** The host sees `rate_limited` with `retry_after_ms: 800`. It sleeps 800 ms, retries, succeeds. The model only ever sees the final success.

**Trace C — invalid args → model re-plans.** The model passes `status: "SHIPPED"`. The server rejects:

```json
{
  "status": "error",
  "tool_name": "search_orders",
  "error": {
    "code": "invalid_args",
    "message": "status 'SHIPPED' not in enum",
    "details": {"field": "status", "allowed": ["pending","paid","shipped","delivered","cancelled","refunded"]},
    "remediation": "Pass a lowercase enum value from 'allowed'."
  },
  "retryable": false,
  "duration_ms": 4
}
```

The model's next turn uses `status: "shipped"` and the call succeeds.

### 2.8 Unit tests

```python
# tests/test_envelope.py
import pytest
from pydantic import ValidationError

from result_envelope import ErrorClass, RETRYABLE, ToolResult
from format_result import err, ok_items, ok_value


def test_ok_items_truncates_and_notes_it():
    big = list(range(1000))
    r = ok_items("search_orders", big, duration_ms=5)
    assert r.status == "ok"
    assert r.data["count"] <= 20
    assert r.truncation is not None
    assert r.truncation.original_item_count == 1000


def test_error_is_retryable_only_for_configured_classes():
    for code in ErrorClass:
        r = err("search_orders", code, "x", duration_ms=1)
        assert r.retryable == (code in RETRYABLE)


def test_status_invariant():
    with pytest.raises(ValidationError):
        ToolResult(status="ok", tool_name="x", error={"code": "internal", "message": "y"},
                   duration_ms=0)


def test_tool_name_shape():
    with pytest.raises(ValidationError):
        ok_value("Search Orders", {}, duration_ms=1)


def test_envelope_round_trips():
    r = err("search_orders", ErrorClass.INVALID_ARGS, "bad", duration_ms=1,
            details={"field": "status"}, remediation="use enum")
    assert ToolResult.model_validate_json(r.model_dump_json()) == r
```

```python
# tests/test_recovery.py
from result_envelope import ErrorClass
from format_result import err, ok_value
from recovery import run_with_recovery, Policy


class Dialer:
    def __init__(self, responses): self.responses = list(responses); self.calls = 0
    def __call__(self):
        self.calls += 1
        return self.responses.pop(0)


def test_rate_limited_recovers_within_budget():
    d = Dialer([
        err("t", ErrorClass.RATE_LIMITED, "slow down", retry_after_ms=10, duration_ms=1),
        err("t", ErrorClass.RATE_LIMITED, "slow down", retry_after_ms=10, duration_ms=1),
        ok_value("t", {"n": 1}, duration_ms=2),
    ])
    out = run_with_recovery(d, Policy(max_retries=5), sleep=lambda _s: None)
    assert out.status == "ok"
    assert d.calls == 3


def test_invalid_args_is_not_retried():
    d = Dialer([err("t", ErrorClass.INVALID_ARGS, "bad", duration_ms=1)])
    out = run_with_recovery(d, Policy(max_retries=5), sleep=lambda _s: None)
    assert out.status == "error"
    assert d.calls == 1


def test_exhausts_retries_and_returns_last_error():
    d = Dialer([err("t", ErrorClass.TRANSIENT, "x", duration_ms=1) for _ in range(5)])
    out = run_with_recovery(d, Policy(max_retries=3), sleep=lambda _s: None)
    assert out.status == "error"
    assert d.calls == 4   # initial + 3 retries
```

## 3. Validation steps

1. **Schema health.** `ToolResult.model_json_schema()` returns a valid JSON Schema with no `$ref` holes; include it in CI.
2. **Status invariant.** `ToolResult(status="ok", ...)` with both `data` and `error`, or with neither, raises `ValidationError`. Add a positive test for the invariant (§2.8).
3. **Retryable table.** For every `ErrorClass`, `err(...).retryable` matches the `RETRYABLE` set. No hard-coded booleans anywhere else.
4. **Provider rendering.** Each of the four `*_tool_message` adapters produces output that each provider's request-model type-check validates. Run against `openai.types`, `anthropic.types`, Google's generated types, and the MCP client's `CallToolResult` schema.
5. **Truncation visibility.** For a payload that trips `MAX_ITEMS` or `MAX_BYTES`, `Truncation` is set and `data.count` reflects what was actually returned — not the pre-truncation count.
6. **Recovery determinism.** `run_with_recovery` is tested with an injectable `sleep` so tests are fast and deterministic.
7. **Idempotency.** Mutating tools (cancel, refund, write) accept an `idempotency_key`; a replay with the same key returns the same `ToolResult` with the same `data`, not a second mutation. Covered by a server-side test.
8. **Model-facing contract.** The agent's system prompt documents the result-envelope shape, the error-class → action table from §2.6, and the fact that `retryable=false` is terminal. Review the prompt during code review — this is part of the contract.

## 4. Rubric / review checklist

| Criterion | Weight | Passing bar |
|---|---|---|
| Single envelope shape for success and failure | 15% | `ToolResult` covers both; validators enforce the `ok`/`error` invariant. |
| Machine-readable error taxonomy | 15% | Enum with ≥ 7 classes; `RETRYABLE` subset explicit; never a free-text-only error. |
| Size-bounded payloads with truncation reported | 10% | `Truncation` object populated whenever a cap triggers; model is told what was dropped. |
| Idempotency hook present for mutating tools | 10% | `idempotency_key` accepted and echoed; server-side dedup test. |
| Renders into OpenAI / Anthropic / Gemini / MCP | 15% | Four adapters; each produces a payload that passes the corresponding request-model validator. |
| Host-side recovery is bounded and deterministic | 10% | `max_retries`, exponential backoff capped, honors `retry_after_ms`, injectable sleep. |
| Error-class → agent action table | 10% | At least six rows; covers retryable, re-plan, ask-the-user, and abandon paths. |
| Unit tests for envelope + recovery | 10% | §2.8 or equivalent; coverage includes invariant, retryability, retry exhaustion. |
| No invented metrics; references official specs | 5% | All claims about provider shapes cite provider docs; MCP shape cites the MCP spec. |

Threshold: **80%**. Submissions that encode error state in free-text strings or omit the retryability flag fail outright — the model has no reliable way to act on a free-text error.

## 5. Common mistakes

- Returning `{"error": "something went wrong"}`. The model will pattern-match on the prose and either loop or lie. Errors must carry a code.
- Making `retryable` a function of the model's interpretation. The server owns retry classification — the model should treat `retryable=false` as final.
- Letting the host retry `invalid_args`. That hides a model bug behind latency. `invalid_args` must bubble to the model so it re-plans.
- Dumping unbounded payloads. A 400 KB JSON blob stuffed into `tool_result` crowds the window and ruins caching. Enforce `MAX_ITEMS` and `MAX_BYTES` at the source, report `Truncation`.
- Omitting `idempotency_key` on mutating tools. A retry then performs the write twice; the user sees a duplicate refund, cancellation, or ticket.
- Mixing the result envelope with provider-specific shape. The envelope is one object; adapters translate per-provider. If you cannot reproduce the same envelope on all four providers, the abstraction has leaked.
- Treating MCP's `isError` as the single source of truth and leaving the structured envelope out. MCP clients may or may not surface `structuredContent`; always include the JSON envelope in `content` so the model can read it.
- Forgetting that Anthropic's `tool_result` block lives inside a `user` message, not a special `tool` role — otherwise Anthropic rejects the request.

## 6. References

- OpenAI function calling guide — <https://platform.openai.com/docs/guides/function-calling> (shape of `role: "tool"` messages, `tool_call_id`).
- Anthropic tool use — <https://docs.anthropic.com/en/docs/build-with-claude/tool-use> (`tool_result` content block, `is_error`, `tool_use_id`).
- Google Gemini function calling — <https://ai.google.dev/gemini-api/docs/function-calling> (`functionResponse` part shape).
- Model Context Protocol — Tools specification — <https://modelcontextprotocol.io/specification/server/tools> (`CallToolResult`, `content[]`, `isError`, `structuredContent`).
- Model Context Protocol — Base protocol — <https://modelcontextprotocol.io/specification> (error model, lifecycle).
- JSON Schema Draft 2020-12 — <https://json-schema.org/> (validator guarantees for envelope conformance).
- OWASP Top 10 for LLM Applications — <https://genai.owasp.org/llm-top-10/> (LLM07 Insecure Plugin Design; untrusted tool output as an injection surface — a hardened envelope is a mitigation).
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>.
- MITRE ATLAS — <https://atlas.mitre.org/> (techniques targeting LLM-backed systems via tool outputs).
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework> (structured tool outputs with error classes support the **Measure** and **Manage** functions: incidents are classifiable, auditable, and recoverable).
