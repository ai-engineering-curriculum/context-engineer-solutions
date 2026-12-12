# exercise-01 — Instrument One App With OTel GenAI Conventions — Solution

> Reference solution for `mod-111/exercise-01`. The learner's job is to
> take a small chat/RAG app and instrument it against the **official
> OpenTelemetry Semantic Conventions for GenAI** (`gen_ai.*`), export
> through OTLP to a real collector, and verify that span names,
> attributes, and opt-in message events all match the upstream spec.

## 1. Solution overview

The upstream authority is the OpenTelemetry Semantic Conventions for
GenAI at
[opentelemetry.io/docs/specs/semconv/gen-ai/](https://opentelemetry.io/docs/specs/semconv/gen-ai/),
maintained by the OTel semconv working group in the `gen_ai.*`
namespace. The spec is explicitly marked **in Development /
experimental** — attribute names and event shapes can change between
releases — so this solution pins the versions it was validated
against and the learner is expected to flag the same in their README.

OTel GenAI is the vendor-neutral baseline. **OpenInference** (used in
[[phoenix-trace-tag-attribution-walkthrough]]) is Arize's extended
superset covering retriever / reranker / agent kinds more aggressively;
the two should not be mixed on the same span (see §5). This exercise
is strictly the upstream `gen_ai.*` path.

The exercise has four concrete outputs:

1. A minimal Python app (`app.py`) that calls one chat/completion
   endpoint with hand-wired OTel spans. Auto-instrumentation from
   `opentelemetry-python-contrib` is an acceptable substitute; the
   manual version is kept here so the attribute mapping is visible.
2. A span whose **name** follows `{gen_ai.operation.name} {gen_ai.request.model}`
   and whose **kind** is `CLIENT`.
3. Request attributes (model, temperature, top_p, max_tokens, stop
   sequences, seed), usage attributes (input/output tokens), and
   `gen_ai.response.*` on return.
4. An opt-in event capture path gated by
   `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT`, plus a
   separate redaction toggle that keeps the span skeleton but drops
   message bodies.

Reproducibility of a specific run (seed, deterministic sampling,
bit-for-bit replay) is out of scope and belongs to
[[trace-shape-for-exact-reproducibility]].

## 2. Worked answer / implementation

### 2.1 Pinned versions

The code below was validated against:

- Python `3.11`
- `opentelemetry-api == 1.27.0`
- `opentelemetry-sdk == 1.27.0`
- `opentelemetry-exporter-otlp-proto-http == 1.27.0`
- `opentelemetry-semantic-conventions == 0.48b0` (ships the `gen_ai`
  attribute constants in `opentelemetry.semconv._incubating.attributes.gen_ai_attributes`)
- `anthropic == 0.39.0` as the model SDK; swap for `openai` or any
  other with no change to the `gen_ai.*` attributes.
- Model: `claude-sonnet-4-5` (placeholder — pin whatever you actually
  call; the model id is part of the span name).

As of semconv `0.67b1` (late 2026) the `gen_ai.*` registry still carries
"Development" status and the Python constants remain under
`opentelemetry.semconv._incubating.attributes.gen_ai_attributes`; expect
import paths to change if/when the namespace graduates. See
<https://github.com/open-telemetry/semantic-conventions-genai>.

### 2.2 Span shape required by the spec

A client-side call to a model is one span with:

| Group              | Fields                                                                                              |
|--------------------|-----------------------------------------------------------------------------------------------------|
| Required           | kind `CLIENT`; name `{gen_ai.operation.name} {gen_ai.request.model}`; `gen_ai.system` (provider id e.g. `anthropic`, `openai`, `vertex_ai`); `gen_ai.operation.name` (`chat`, `text_completion`, `embeddings`, `generate_content`); `gen_ai.request.model` |
| Request params     | `gen_ai.request.{temperature, top_p, top_k, max_tokens, presence_penalty, frequency_penalty, stop_sequences, seed}` — set only if actually sent |
| Response           | `gen_ai.response.{model, id, finish_reasons}`                                                        |
| Usage              | `gen_ai.usage.{input_tokens, output_tokens}`                                                         |
| Conversation       | `gen_ai.conversation.id` — stable across turns of one conversation                                   |

Message content is **not** attributes; it rides on **span events** named
`gen_ai.system.message`, `gen_ai.user.message`, `gen_ai.assistant.message`,
`gen_ai.tool.message`, and `gen_ai.choice`. These are opt-in: the spec
defines `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT`
(`true`/`false`) and instrumentations must check it before emitting
content bodies.

### 2.3 Minimal instrumented app (`app.py`)

```python
"""Minimal chat app instrumented with OTel GenAI semantic conventions.

Boot an OTLP collector locally first, e.g. the official contrib image:
    docker run --rm -p 4318:4318 otel/opentelemetry-collector-contrib:0.112.0

Then run:
    OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318 \\
    OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=false \\
    ANTHROPIC_API_KEY=... python app.py "Hello"
"""
from __future__ import annotations

import os
import sys
import uuid
from contextlib import contextmanager

from anthropic import Anthropic
from opentelemetry import trace
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.trace import SpanKind


# Semconv keys (pinned to semconv 0.48b0 incubating). In production,
# import these from opentelemetry.semconv._incubating.attributes.gen_ai_attributes
# instead of hard-coding strings; they are inlined here for legibility.
A = type("A", (), dict(
    SYS="gen_ai.system", OP="gen_ai.operation.name",
    REQ_MODEL="gen_ai.request.model",
    REQ_TEMP="gen_ai.request.temperature", REQ_TOP_P="gen_ai.request.top_p",
    REQ_MAX="gen_ai.request.max_tokens", REQ_STOPS="gen_ai.request.stop_sequences",
    REQ_SEED="gen_ai.request.seed",
    RES_MODEL="gen_ai.response.model", RES_ID="gen_ai.response.id",
    RES_FINISH="gen_ai.response.finish_reasons",
    IN_TOK="gen_ai.usage.input_tokens", OUT_TOK="gen_ai.usage.output_tokens",
    CONV_ID="gen_ai.conversation.id",
))


# ----- Telemetry wiring ---------------------------------------------------

def _bool_env(name: str, default: bool = False) -> bool:
    return os.getenv(name, str(default)).strip().lower() in {"1", "true", "yes"}


CAPTURE_CONTENT = _bool_env("OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT")
REDACT_CONTENT  = _bool_env("APP_REDACT_CONTENT", default=True)

# Note: service.name is NOT gen_ai.system. service.name identifies *your*
# app; gen_ai.system identifies the model provider.
resource = Resource.create({"service.name": os.getenv("OTEL_SERVICE_NAME", "chat-app")})
provider = TracerProvider(resource=resource)
provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter()))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("chat-app")


@contextmanager
def chat_span(request_model: str, system: str = "anthropic"):
    """Open a CLIENT span named per spec: '{operation} {model}'."""
    name = f"chat {request_model}"
    with tracer.start_as_current_span(name, kind=SpanKind.CLIENT) as s:
        s.set_attribute(A.SYS, system)
        s.set_attribute(A.OP, "chat")
        s.set_attribute(A.REQ_MODEL, request_model)
        yield s


def _add_message_event(span, role: str, content: str) -> None:
    """Emit a gen_ai.{role}.message event IF content capture is on."""
    if not CAPTURE_CONTENT:
        return
    body = "[redacted]" if REDACT_CONTENT else content
    span.add_event(
        name=f"gen_ai.{role}.message",
        attributes={"gen_ai.system": "anthropic", "content": body},
    )


# ----- The actual call ----------------------------------------------------

MODEL      = os.getenv("MODEL",      "claude-sonnet-4-5")
TEMP       = float(os.getenv("TEMP",       "0.2"))
TOP_P      = float(os.getenv("TOP_P",      "1.0"))
MAX_TOKENS = int(os.getenv("MAX_TOKENS",   "512"))
STOPS      = [s for s in os.getenv("STOPS", "").split("|") if s]
SEED       = os.getenv("SEED")
CONV_ID    = os.getenv("CONVERSATION_ID") or str(uuid.uuid4())


def ask(user_msg: str) -> str:
    client = Anthropic()
    with chat_span(MODEL) as s:
        # Request attributes
        s.set_attribute(A.REQ_TEMP, TEMP)
        s.set_attribute(A.REQ_TOP_P, TOP_P)
        s.set_attribute(A.REQ_MAX, MAX_TOKENS)
        if STOPS:
            s.set_attribute(A.REQ_STOPS, STOPS)
        if SEED is not None:
            s.set_attribute(A.REQ_SEED, int(SEED))
        s.set_attribute(A.CONV_ID, CONV_ID)

        # Opt-in message events
        _add_message_event(s, "user", user_msg)

        resp = client.messages.create(
            model=MODEL,
            max_tokens=MAX_TOKENS,
            temperature=TEMP,
            top_p=TOP_P,
            stop_sequences=STOPS or None,
            messages=[{"role": "user", "content": user_msg}],
        )

        answer = "".join(b.text for b in resp.content if getattr(b, "type", "") == "text")

        # Response attributes
        s.set_attribute(A.RES_MODEL, resp.model)
        s.set_attribute(A.RES_ID, resp.id)
        s.set_attribute(A.RES_FINISH, [resp.stop_reason or "stop"])
        s.set_attribute(A.IN_TOK,  resp.usage.input_tokens)
        s.set_attribute(A.OUT_TOK, resp.usage.output_tokens)

        _add_message_event(s, "assistant", answer)
        return answer


if __name__ == "__main__":
    print(ask(" ".join(sys.argv[1:]) or "Say hi in one short sentence."))
```

The same shape works with the OTel contrib auto-instrumentations
(`opentelemetry-instrumentation-openai-v2`,
`opentelemetry-instrumentation-vertexai`, etc.). Prefer those in
production so you inherit upstream spec fixes for free; the manual
version above exists to make the attribute contract legible.

### 2.4 Redaction toggle

Two orthogonal switches, both honoured in `_add_message_event`:

- `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` — the spec's
  own gate. When `false`, no `gen_ai.*.message` or `gen_ai.choice`
  events are emitted at all.
- `APP_REDACT_CONTENT` — an app-local switch. When `true` **and**
  capture is on, the event is still emitted (so you have the span
  skeleton for ordering/counting) but the `content` body is replaced
  with `[redacted]`. This is the "I need the trace shape but not the
  words" mode for shared environments.

The spec is deliberately conservative here: capture defaults to
**off** because message bodies are frequently PII.

### 2.5 OTel GenAI vs. OpenInference

OTel GenAI (`gen_ai.*`) is upstream, vendor-neutral, and intentionally
narrow — chat/completions, embeddings, and generic tool calls.
OpenInference (`openinference.*`) is Arize's superset, covering
retriever document arrays, reranker in/out, and agent span kinds in
much more detail, and is what Phoenix's UI renders against. Either
one is fine — they just do not belong on the same span. If you need
retriever-document instrumentation today, you have two options: emit
OpenInference on the retriever span and `gen_ai.*` on the model span
(two different spans, no mixing), or go all-OpenInference.
[[phoenix-trace-tag-attribution-walkthrough]] walks through the
OpenInference variant.

## 3. Validation steps

1. **Collector receives a span.** Run the OTel collector contrib
   image with a `logging`/`debug` exporter and confirm one span per
   call lands. Stdout-only validation via `ConsoleSpanExporter` does
   **not** count — the rubric requires the OTLP path.
2. **Span kind is `CLIENT`.** The span must render with kind
   `SPAN_KIND_CLIENT`; `INTERNAL` means `SpanKind.CLIENT` was not
   passed to `start_as_current_span`.
3. **Span name matches `{operation} {model}`.** For `claude-sonnet-4-5`
   the name must be exactly `chat claude-sonnet-4-5` — not
   `anthropic.messages.create`, not `ask`, not `chat`.
4. **Required request attributes present.** `gen_ai.system`,
   `gen_ai.operation.name`, and `gen_ai.request.model` on every span;
   optional params only when actually sent.
5. **Usage tokens on response.** `gen_ai.usage.input_tokens` and
   `gen_ai.usage.output_tokens` set once the call returns. Missing
   usage breaks any cost dashboard built on these spans.
6. **Capture gate behaves.** With
   `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=false`, zero
   `gen_ai.*.message` events. With `true` + `APP_REDACT_CONTENT=true`,
   events exist but `content` is `[redacted]`. With `true` + redaction
   off, raw content present. Verify all three.
7. **Conversation id propagates.** Two requests in one process with
   the same `CONVERSATION_ID` carry the same `gen_ai.conversation.id`.
   Across process restarts the id must come from the caller, not be
   regenerated.
8. **Experimental flag in the README.** The README states that
   `gen_ai.*` is in Development status and pins the exact semconv
   version it was built against.

## 4. Rubric / review checklist

Score each row 0–2; passing >= 10/14.

| Dimension                                   | 0                                             | 1                                            | 2                                                                            |
|---------------------------------------------|-----------------------------------------------|----------------------------------------------|------------------------------------------------------------------------------|
| Span kind + name correctness                | Default kind, free-form name                  | CLIENT kind but name is handler-named        | `CLIENT` kind and name is `{gen_ai.operation.name} {gen_ai.request.model}`   |
| Required `gen_ai.request.*` present         | Model name only                               | Model + one or two params                    | `gen_ai.system`, `operation.name`, `request.model`, plus every param sent    |
| Usage tokens on response                    | Not recorded                                  | One of input/output recorded                 | Both `gen_ai.usage.input_tokens` and `output_tokens` on every span           |
| Opt-in message capture gated by env         | Always on, or always off                      | Gated but ignores the spec env var name      | Gated by `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` exactly        |
| Redaction demonstrated                      | No redaction path                             | Redacts content but drops the whole event    | Skeleton event remains; `content` body replaced; both modes verified         |
| Validated against a real collector         | Only `ConsoleSpanExporter` / stdout           | OTLP configured but not shown receiving       | OTLP export observed in a collector or backend, screenshot or log attached   |
| Honest flag of experimental status         | No mention                                    | Mentions "beta" vaguely                      | README names semconv version and the Development / experimental status      |

## 5. Common mistakes

- **Mixing `gen_ai.*` and `openinference.*` on the same span.** Pick
  one convention per span. Mixed keys confuse UI panels in both
  Phoenix and generic OTel backends, and tools that key off
  `gen_ai.system` ignore OpenInference-only spans. If you need both,
  emit two separate spans.
- **Hard-coded span name instead of `{operation} {model}`.** Names
  like `anthropic_call`, `llm`, or `ask` defeat the spec's grouping
  rules; tail-sampling and per-model filtering expect the canonical
  name.
- **Logging message content on by default.** The spec defaults
  capture to off because user messages are frequently PII. Flip the
  env var on consciously per-environment, and prefer
  skeleton-plus-redaction outside dev.
- **Forgetting usage attributes.** Without
  `gen_ai.usage.input_tokens` and `output_tokens`, cost dashboards,
  rate-limit alerts, and prompt-bloat regression analysis silently
  break. Always set both from the provider's response, not
  estimated client-side.
- **Using `service.name` as `gen_ai.system`.** `service.name` is a
  Resource attribute identifying *your* app. `gen_ai.system` is the
  model provider (`anthropic`, `openai`, `vertex_ai`, ...). Not
  interchangeable.
- **Not propagating `gen_ai.conversation.id` across turns.**
  Regenerating the id per process or per request collapses every
  multi-turn conversation into disconnected single spans. The id
  must come from the caller's session.
- **Shipping with experimental semconv without flagging it.** The
  `gen_ai.*` namespace is in Development; attribute names and event
  shapes can change. Pin the semconv version, note the status in the
  README, and re-run the validation steps on upgrade.

## 6. References

- OpenTelemetry Semantic Conventions for GenAI —
  https://opentelemetry.io/docs/specs/semconv/gen-ai/. The upstream
  authority for the `gen_ai.*` namespace, span naming rule, event
  names, and the content-capture env var; every attribute key in
  this solution is defined there.
- NIST AI Risk Management Framework —
  https://www.nist.gov/itl/ai-risk-management-framework. The
  **Measure** function calls for documentation and monitoring of AI
  systems in operation; spec-compliant GenAI spans are the
  machine-readable form of that documentation.
- OWASP Machine Learning Security Top 10 —
  https://owasp.org/www-project-machine-learning-security-top-10/.
  Standardised telemetry with usage counts, finish reasons, and
  conversation ids is the forensic substrate you reach for during
  prompt-injection or model-abuse incident response.
- MITRE ATLAS — https://atlas.mitre.org/. Attribution of a specific
  adversary interaction to a specific model, provider, and
  conversation depends on the fields defined by the GenAI semconv
  being actually present on your spans.
