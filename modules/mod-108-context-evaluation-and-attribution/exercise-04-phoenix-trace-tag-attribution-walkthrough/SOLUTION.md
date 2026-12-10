# exercise-04 — Phoenix Trace-Tag Attribution Walkthrough — Solution

> Reference solution for `mod-108/exercise-04`. The learner instruments a
> small RAG app so that every span in Arize Phoenix carries enough tags
> to answer "which chunk, retriever, prompt revision, and model produced
> this answer" from one trace.

## 1. Solution overview

**Arize Phoenix** ([arize.com/docs/phoenix](https://arize.com/docs/phoenix/))
is an OSS LLM observability tool built on OpenTelemetry (OTel) and the
**OpenInference** semantic conventions
([openinference docs](https://arize-ai.github.io/openinference/)). The
tracing side is a Python/JS SDK that emits spans tagged with standard
LLM/retriever attributes; Phoenix hosts a local UI to browse them.

The exercise's goal is **attribution**: given a bad answer in production,
can you click one trace and see exactly which context was in the envelope,
which retriever returned it, which prompt version was in use, and which
model generated the response. This is what separates "we have traces" from
"we can debug a context regression."

The four tag dimensions required by the exercise, in order of how often
they are left out:

1. **Chunk identity** — each retrieved chunk tagged with a stable
   `chunk_id` that matches the citation grammar from
   [[citation-scaffold-design-and-eval]].
2. **Retriever version** — the exact retriever config (index name,
   model, rerank on/off, k) attached to the retrieval span.
3. **Envelope / prompt revision** — a git-sha or template-version tag
   on the LLM span so you can diff prompts across traces.
4. **Request routing** — a request-id, session-id, and user-id on the
   root span so the trace joins to your product logs.

The deliverable is a small FastAPI RAG endpoint, instrumented with the
Phoenix SDK, plus a walkthrough showing how to find the chunk that
caused a specific bad answer from the Phoenix UI.

## 2. Worked answer / implementation

### 2.1 Stack and span shape

OpenInference defines a set of **span kinds** that Phoenix groups and
colour-codes in the UI:

| Span kind      | Produced by                | Key attributes (OpenInference)                          |
|----------------|----------------------------|----------------------------------------------------------|
| `CHAIN`        | The request's root frame   | `input.value`, `output.value`, `session.id`, `user.id`   |
| `RETRIEVER`    | The retrieval step         | `retrieval.documents.{i}.document.{id,content,score}`    |
| `RERANKER`     | The reranker, if any       | `reranker.input_documents`, `reranker.output_documents`  |
| `LLM`          | The model call             | `llm.model_name`, `llm.prompt_template.*`, token counts  |
| `TOOL` / `EMBEDDING` | Tools / embedders    | Tool call args; embedding model + dims                   |

Phoenix renders the tree per-request; attribution works because each
span inherits the trace id and the root's tags.

### 2.2 Minimal instrumented app (`app.py`)

```python
"""Tiny RAG endpoint instrumented with OpenInference + Phoenix.

Boot Phoenix locally:    python -m phoenix.server.main serve
Then export this to it:  PHOENIX_COLLECTOR_ENDPOINT=http://localhost:6006/v1/traces
"""
from __future__ import annotations

import os
import uuid
from contextlib import contextmanager
from dataclasses import dataclass

from fastapi import FastAPI, Header
from pydantic import BaseModel

from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from openinference.semconv.trace import SpanAttributes, OpenInferenceSpanKindValues


# ----- Telemetry wiring ---------------------------------------------------

PROMPT_REV  = os.getenv("PROMPT_REV",  "unversioned")      # e.g. git sha
RETR_REV    = os.getenv("RETR_REV",    "hybrid-v3")
MODEL_NAME  = os.getenv("MODEL_NAME",  "gpt-4.1-mini-2025-04-14")

provider = TracerProvider()
provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter()))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("rag-app")


@contextmanager
def span(name: str, kind: str, **attrs):
    with tracer.start_as_current_span(name) as s:
        s.set_attribute(SpanAttributes.OPENINFERENCE_SPAN_KIND, kind)
        for k, v in attrs.items():
            s.set_attribute(k, v)
        yield s


# ----- Toy retriever + model (real ones plug in the same way) -------------

@dataclass
class Chunk:
    chunk_id: str
    text: str
    score: float


CORPUS = [
    Chunk("policy#refund#1", "Subscription downgrades are refundable within 30 days.", 0.0),
    Chunk("policy#refund#2", "After 30 days, downgrades are credit-only.",             0.0),
    Chunk("policy#tos#5",    "Refunds require an active account in good standing.",    0.0),
]


def retrieve(query: str, k: int = 2) -> list[Chunk]:
    # toy scoring: substring overlap
    scored = sorted(
        (Chunk(c.chunk_id, c.text, float(sum(w in c.text.lower() for w in query.lower().split()))) for c in CORPUS),
        key=lambda c: c.score, reverse=True,
    )
    return scored[:k]


def call_model(prompt: str) -> str:
    # replace with real provider call; return value is the answer string
    return "Yes — within 30 days [#policy#refund#1]."


# ----- Request handler ----------------------------------------------------

class AskIn(BaseModel):
    question: str


app = FastAPI()


@app.post("/ask")
def ask(body: AskIn,
        x_session_id: str | None = Header(default=None),
        x_user_id:    str | None = Header(default=None)):

    request_id = str(uuid.uuid4())

    with span(
        "ask",
        OpenInferenceSpanKindValues.CHAIN.value,
        **{
            SpanAttributes.INPUT_VALUE:  body.question,
            SpanAttributes.SESSION_ID:   x_session_id or "",
            SpanAttributes.USER_ID:      x_user_id or "",
            "app.request_id":            request_id,
            "app.prompt_revision":       PROMPT_REV,
            "app.retriever_revision":    RETR_REV,
        },
    ) as root:

        # ----- Retriever span --------------------------------------------
        with span(
            "retrieve",
            OpenInferenceSpanKindValues.RETRIEVER.value,
            **{SpanAttributes.INPUT_VALUE: body.question,
               "retriever.k": 2,
               "retriever.name": RETR_REV},
        ) as r:
            chunks = retrieve(body.question, k=2)
            for i, c in enumerate(chunks):
                r.set_attribute(f"retrieval.documents.{i}.document.id",      c.chunk_id)
                r.set_attribute(f"retrieval.documents.{i}.document.content", c.text)
                r.set_attribute(f"retrieval.documents.{i}.document.score",   c.score)

        # ----- LLM span --------------------------------------------------
        prompt = (
            "Answer only from <context>. Cite each claim with [#chunk_id].\n"
            "<context>\n"
            + "\n".join(f"[{c.chunk_id}] {c.text}" for c in chunks)
            + f"\n</context>\n\nQuestion: {body.question}\nAnswer:"
        )
        with span(
            "llm",
            OpenInferenceSpanKindValues.LLM.value,
            **{SpanAttributes.LLM_MODEL_NAME:              MODEL_NAME,
               SpanAttributes.LLM_PROMPT_TEMPLATE_VERSION: PROMPT_REV,
               SpanAttributes.LLM_PROMPT_TEMPLATE:         "answer-only-from-context@v?",
               SpanAttributes.INPUT_VALUE:                 prompt},
        ) as l:
            answer = call_model(prompt)
            l.set_attribute(SpanAttributes.OUTPUT_VALUE, answer)

        root.set_attribute(SpanAttributes.OUTPUT_VALUE, answer)

    return {"answer": answer, "request_id": request_id,
            "chunk_ids": [c.chunk_id for c in chunks]}
```

### 2.3 What each tag unlocks in Phoenix

| Tag                              | Where it lives           | What it answers in the UI                                      |
|----------------------------------|--------------------------|-----------------------------------------------------------------|
| `retrieval.documents.i.document.id` | Retriever span       | "Show me every trace that used chunk `policy#refund#1`"         |
| `retrieval.documents.i.document.score` | Retriever span    | Sort/filter traces by retriever score; find low-confidence hits |
| `llm.prompt_template.version`    | LLM span                 | "Show me every trace on prompt revision `abc123`"               |
| `llm.model_name`                 | LLM span                 | Compare behaviour across model versions over time               |
| `app.retriever_revision`         | Root (`CHAIN`) span      | Diff two retriever rollouts side-by-side                        |
| `session.id` / `user.id`         | Root span                | Join to product logs / user-complaint tickets                   |
| `app.request_id`                 | Root span                | Match a trace to a specific log line in your app                |

The `openinference.semconv` attribute keys matter: Phoenix's built-in
panels (retrieved documents viewer, prompt viewer, token-cost chart) only
light up for spans that use the standard keys. Your own tags
(`app.*`) show up in the Attributes drawer but not in the dedicated UI
panels.

### 2.4 Walkthrough — attributing a bad answer

The payoff is a 30-second debug flow a learner must demonstrate on a
real trace.

1. **Find the trace.** Reproduce the bad answer; copy the `request_id`
   from the response. In Phoenix, filter spans by
   `app.request_id = "<uuid>"`.
2. **Read the chain.** Click the root `ask` span. The UI shows the
   question (`input.value`) and the final answer (`output.value`), with
   `session.id` and the prompt/retriever revisions inline.
3. **Open the retriever.** The `retrieve` span renders a document table
   (because the attributes follow OpenInference). You can see chunk
   ids, scores, and the exact text that went into the envelope.
4. **Open the LLM span.** The rendered prompt is shown; the citation
   `[#policy#refund#1]` in the answer should line up with a chunk id
   you see in the retriever span. If it doesn't, the model
   hallucinated the id (common and attributable).
5. **Decide which tier to fix.**
   - Right chunk, wrong answer → envelope / prompt-revision problem.
   - Wrong chunk → retriever problem. Record the retriever revision
     and compare against a known-good trace.
   - Answer missing from the context → chunking or k problem; the
     retriever span's score may flag it.
6. **File the fix with the trace URL.** Phoenix issues each trace a
   permalink. Attach it to the bug.

This is the sequence the exercise's "walkthrough" deliverable must
make concrete — ideally with annotated screenshots of each step on a
real trace from the learner's instance.

## 3. Validation steps

1. **Phoenix sees the traces.** After `curl -X POST /ask`, the Phoenix
   UI at `http://localhost:6006` must show a 3-span tree
   (`ask` → `retrieve`, `llm`). If any span is missing, the span
   context manager is bypassing the tracer — check the imports and the
   `set_tracer_provider` call.
2. **Retriever documents panel renders.** The retriever span must
   display a documents table in the UI. If it shows attributes only
   as raw key/value, you used `retrieval.document.id` (singular)
   instead of the array form `retrieval.documents.{i}.document.id`.
3. **Prompt template version filterable.** In the UI,
   `llm.prompt_template.version = <sha>` must appear in the attribute
   filter dropdown. Run two requests with different `PROMPT_REV`
   env vars and confirm you can isolate each.
4. **Chunk-id round-trip.** For a request whose answer cites
   `[#policy#refund#1]`, that same id must be visible as
   `retrieval.documents.0.document.id` on the retriever span.
   Mismatch = citation grammar / retrieval id drift.
5. **Session join.** Send two requests with the same
   `X-Session-Id` header. The Phoenix sessions view should group them
   under one session. If sessions view is empty, `SESSION_ID`
   attribute key is wrong.
6. **PII check.** Open any span and confirm no raw PII is being
   written to `input.value`/`output.value` beyond what your data
   policy allows. OpenInference lets you redact; if you're logging
   whole user messages, redact or mask before export.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 10/14.

| Dimension                         | 0                                              | 1                                                | 2                                                                     |
|-----------------------------------|------------------------------------------------|--------------------------------------------------|-----------------------------------------------------------------------|
| Span kinds correct                | Everything is a generic span                   | CHAIN/LLM present                                | CHAIN, RETRIEVER, LLM all set via `OpenInferenceSpanKindValues`       |
| Retrieved docs instrumented       | Chunks logged as a single blob                 | Chunk ids present but not in array form          | `retrieval.documents.i.document.{id,content,score}` for every chunk   |
| Prompt revision captured          | No prompt versioning                           | Sha captured but not on LLM span                 | `llm.prompt_template.version` on every LLM span                       |
| Retriever revision captured       | Not recorded                                   | Captured once in a config file                   | Tag on root span; filterable in Phoenix                               |
| Routing (session/user/request id) | Not captured                                   | Request id only                                  | Session id, user id, and request id on root span                      |
| Walkthrough grounds in a real trace | Hypothetical scenario                        | Walkthrough on a synthetic request               | Walkthrough on a real trace with the permalink / screenshots          |
| Attribution outcome               | "The trace shows what happened"                | Identifies retriever vs. generator               | Names the tier at fault and the exact chunk id / prompt sha           |

## 5. Common mistakes

- **Using free-form attribute keys.** `my.chunk` won't light up the
  retrieved-documents panel. OpenInference's keys are specific — use
  them for the dimensions Phoenix knows about, and reserve `app.*`
  for your own.
- **Flattening chunks into one string.** Logging the whole context
  blob as `input.value` is useful but doesn't give you per-chunk
  filtering. Always set the documents array as well.
- **Forgetting to version the prompt.** Without
  `llm.prompt_template.version`, you cannot tell whether a regression
  was caused by a prompt edit vs. a model change. Tag every LLM span.
- **Instrumenting only the LLM call.** A retriever that doesn't emit
  its own span means you have to guess at scores and k from the LLM's
  input text. Always wrap the retriever.
- **Letting traces write raw PII.** Spans go to Phoenix (local is
  fine) but in production Phoenix is often cloud-hosted; redact user
  messages or avoid `input.value` as the full message.
- **No way to find a trace from a complaint.** If you cannot filter by
  `request_id` or `session.id`, the "attribution" pitch collapses. The
  attribution tags are what let the trace join to your product's
  support workflow.
- **Confusing Phoenix the eval runner with Phoenix the tracer.**
  Phoenix also hosts dataset-based evals; this exercise is about
  tracing/attribution. Evals belong to
  [[eval-gated-context-change-ci-job]].

## 6. References

- Arize Phoenix docs — https://arize.com/docs/phoenix/. Install, local
  server, UI tour, and the retrieved-documents panel.
- OpenInference spec — https://arize-ai.github.io/openinference/. The
  authoritative list of span kinds, attribute names, and the array
  convention for retrieved documents.
- OpenInference Python semconv —
  https://pypi.org/project/openinference-semconv/ — the `SpanAttributes`
  constants used in §2.2.
- OpenTelemetry SDK — https://opentelemetry.io/docs/languages/python/ —
  tracer provider / exporter wiring is upstream OTel, not Phoenix-specific.
- NIST AI Risk Management Framework —
  https://www.nist.gov/itl/ai-risk-management-framework. **Manage** →
  "Incident response" and **Measure** → "Monitoring and documentation"
  both require trace-level attribution; this exercise is the concrete
  realisation of those controls.
- OWASP Machine Learning Security Top 10 —
  https://owasp.org/www-project-machine-learning-security-top-10/. A
  properly tagged retrieval span is the forensic artefact for indirect
  prompt-injection incidents — you need chunk ids to know which source
  carried the payload.
- MITRE ATLAS — https://atlas.mitre.org/. Attribution tags on the
  retriever and LLM spans are what let you populate an ATLAS-style
  case study post-incident (which model, which data source, which
  stage of the pipeline).
