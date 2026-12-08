# Exercise 02 — Jinja + Pydantic Context Assembler — Solution

## 1. Solution overview

Hand-concatenating prompt strings works until someone changes a slot name, re-orders sections, or drops a tool and the assembler silently emits a malformed envelope. This exercise builds a minimal, production-shaped assembler that treats envelope assembly as two separable concerns:

- **Shape / typing** — Pydantic v2 models that guarantee every slot is present, correctly typed, size-bounded, and serializable.
- **Rendering** — Jinja2 templates that produce the text form of the envelope from the typed model, with `autoescape`, `StrictUndefined`, and a sandboxed environment.

The result is a function `assemble(request) -> Envelope` whose inputs are typed, whose intermediate state is typed, and whose output is a validated object you can log, diff, snapshot-test, and attribute. The template never silently swallows a missing variable; the model never silently accepts an untyped string.

This mirrors how real context pipelines are built: typed contracts between stages, with templates only at the final render step.

## 2. Worked answer / implementation

### 2.1 Project layout

```
exercise-02/
├── pyproject.toml           # or requirements.txt
├── assembler/
│   ├── __init__.py
│   ├── models.py            # Pydantic v2 schemas for every slot
│   ├── templates/
│   │   └── envelope.j2      # Jinja template
│   ├── render.py            # Jinja environment + render function
│   └── assemble.py          # Public API: assemble(request) -> Envelope
└── tests/
    ├── test_models.py
    └── test_assemble.py
```

### 2.2 Dependencies

```
pydantic>=2.6
jinja2>=3.1
pytest>=8
```

### 2.3 Typed slot models (`assembler/models.py`)

```python
from __future__ import annotations

from enum import Enum
from typing import Annotated, Literal

from pydantic import BaseModel, ConfigDict, Field, StringConstraints


NonEmpty = Annotated[str, StringConstraints(min_length=1, strip_whitespace=True)]


class Role(str, Enum):
    USER = "user"
    ASSISTANT = "assistant"
    TOOL = "tool"


class Turn(BaseModel):
    model_config = ConfigDict(extra="forbid")
    role: Role
    content: NonEmpty = Field(..., max_length=20_000)
    tool_call_id: str | None = None  # populated only when role == TOOL


class RetrievedChunk(BaseModel):
    model_config = ConfigDict(extra="forbid")
    source_id: NonEmpty
    text: NonEmpty = Field(..., max_length=4_000)
    score: float = Field(..., ge=0.0, le=1.0)


class ToolSpec(BaseModel):
    model_config = ConfigDict(extra="forbid")
    name: Annotated[str, StringConstraints(pattern=r"^[a-zA-Z_][a-zA-Z0-9_]{0,63}$")]
    description: NonEmpty = Field(..., max_length=1_000)
    input_schema: dict  # JSON Schema; validated downstream by the provider SDK


class AssemblyRequest(BaseModel):
    """Everything the caller provides to the assembler."""
    model_config = ConfigDict(extra="forbid")

    system_persona: NonEmpty = Field(..., max_length=2_000)
    task_instructions: NonEmpty = Field(..., max_length=4_000)
    retrieved: list[RetrievedChunk] = Field(default_factory=list, max_length=20)
    tools: list[ToolSpec] = Field(default_factory=list, max_length=16)
    history: list[Turn] = Field(default_factory=list, max_length=64)
    user_question: NonEmpty = Field(..., max_length=8_000)


class Envelope(BaseModel):
    """What the assembler returns — a provider-agnostic envelope."""
    model_config = ConfigDict(extra="forbid")

    system: str
    messages: list[Turn]
    tools: list[ToolSpec]
    # Observability: enough to replay/attribute this envelope.
    rendered_system_chars: int
    chunk_ids_included: list[str]
```

### 2.4 Jinja template (`assembler/templates/envelope.j2`)

```jinja
{# -*- autoescape: false (JSON builds strings itself). All variables typed by Pydantic. -*- #}
You are: {{ system_persona }}

## Task
{{ task_instructions }}

{% if retrieved %}
## Retrieved context
{% for chunk in retrieved %}
### [source={{ chunk.source_id }} score={{ "%.2f"|format(chunk.score) }}]
{{ chunk.text }}

{% endfor %}
{% endif %}

{% if tools %}
## Tools available
{% for tool in tools %}
- `{{ tool.name }}` — {{ tool.description }}
{% endfor %}
{% endif %}

## Response rules
- Cite retrieved sources by `source=<id>` when you use them.
- If you lack evidence, say so; do not fabricate.
```

The template renders only the **system** block. Conversation turns and tool specs are passed through the Pydantic model untouched — they are structured, not text, and must not be string-formatted by the template.

### 2.5 Renderer (`assembler/render.py`)

```python
from pathlib import Path

from jinja2 import Environment, FileSystemLoader, StrictUndefined, select_autoescape

TEMPLATE_DIR = Path(__file__).parent / "templates"

_env = Environment(
    loader=FileSystemLoader(TEMPLATE_DIR),
    undefined=StrictUndefined,        # fail on missing variable, not silently ""
    autoescape=select_autoescape(     # defense-in-depth even for plain text
        enabled_extensions=(),
        default=False,
    ),
    trim_blocks=True,
    lstrip_blocks=True,
    keep_trailing_newline=False,
)


def render_system(request) -> str:
    template = _env.get_template("envelope.j2")
    return template.render(
        system_persona=request.system_persona,
        task_instructions=request.task_instructions,
        retrieved=request.retrieved,
        tools=request.tools,
    )
```

Why `StrictUndefined`: a typo like `{{ tools_available }}` instead of `{{ tools }}` would render as empty under Jinja's default `Undefined`, and the model would silently lose the tool catalog. `StrictUndefined` raises `UndefinedError` at render time, surfacing the bug in CI.

### 2.6 Public assembler (`assembler/assemble.py`)

```python
from .models import AssemblyRequest, Envelope, Role, Turn
from .render import render_system


def assemble(request: AssemblyRequest) -> Envelope:
    request = AssemblyRequest.model_validate(request)  # idempotent if already a model

    system = render_system(request)

    # Build the message list in strict order: history first, then the current user turn.
    messages: list[Turn] = list(request.history)
    messages.append(Turn(role=Role.USER, content=request.user_question))

    return Envelope(
        system=system,
        messages=messages,
        tools=request.tools,
        rendered_system_chars=len(system),
        chunk_ids_included=[c.source_id for c in request.retrieved],
    )
```

### 2.7 Example usage

```python
from assembler.assemble import assemble
from assembler.models import AssemblyRequest, RetrievedChunk, ToolSpec

req = AssemblyRequest(
    system_persona="A terse support agent.",
    task_instructions="Answer the user's order-status question using only retrieved context.",
    retrieved=[
        RetrievedChunk(source_id="kb-7", text="Order 42 shipped on 2026-12-01.", score=0.91),
    ],
    tools=[
        ToolSpec(
            name="lookup_order",
            description="Return status for an order id.",
            input_schema={
                "type": "object",
                "properties": {"order_id": {"type": "string"}},
                "required": ["order_id"],
            },
        ),
    ],
    user_question="Where is order 42?",
)

env = assemble(req)
print(env.system)
print(env.model_dump_json(indent=2))
```

## 3. Validation steps

1. **Static validation.**
   - `python -c "from assembler.models import AssemblyRequest; AssemblyRequest.model_json_schema()"` should emit a complete JSON Schema with no `$dynamicRef` holes.
   - `mypy assembler/` (strict) should pass. The typed boundary is the whole point.

2. **Unit tests (`tests/test_models.py`).**
   - Rejects extra fields (`extra="forbid"`): building `AssemblyRequest(..., unknown="x")` must raise `ValidationError`.
   - Rejects empty strings for required fields.
   - Rejects a `RetrievedChunk` with `score=1.5` or `score=-0.1`.
   - Rejects a `ToolSpec.name` containing a hyphen or space.
   - Enforces list length caps (e.g., 21 chunks must fail).

3. **Unit tests (`tests/test_assemble.py`).**
   - `assemble()` output is deterministic for a fixed input (snapshot test on `env.system` and `env.model_dump_json()`).
   - A missing Jinja variable in the template raises `jinja2.UndefinedError` — add a negative test by renaming one variable and asserting the exception.
   - `env.chunk_ids_included` equals the input chunks in order.
   - `env.messages[-1]` is the user question; history precedes it.

4. **Round-trip test.**
   - `Envelope.model_validate(env.model_dump())` round-trips cleanly.
   - Serialized envelope fits inside a target token budget (e.g., 8k tokens) for representative fixtures; if it does not, the test fails with the slot that blew the budget.

5. **Golden-file regression.**
   - Commit a `tests/fixtures/envelope_golden.txt` snapshot of the rendered system block for the Example usage input. Any change to `models.py` or `envelope.j2` that touches the rendered shape should break this test and force intentional review.

## 4. Rubric / review checklist

| Criterion | Weight | Passing bar |
|---|---|---|
| Pydantic v2 models cover every envelope slot | 15% | `extra="forbid"`, non-empty constraints, size/length caps on all free-text fields. |
| Jinja environment is safe-by-default | 15% | `StrictUndefined` is set; `trim_blocks`/`lstrip_blocks` on; template does not string-format tool specs or message turns. |
| Separation of typing vs. rendering | 15% | Template only renders the system block; messages and tools pass through as structured objects. |
| `assemble()` is pure and deterministic | 10% | No globals mutated, no I/O, no wall-clock reads. Same input → same bytes out. |
| Observability fields on `Envelope` | 10% | At least chunk ids included and rendered system size captured for logging/attribution. |
| Negative tests exist | 15% | At least one test each for: extra field, over-length string, score out of range, bad tool name, missing Jinja variable. |
| Snapshot/golden regression test | 10% | Rendered system block is diffed against a committed fixture. |
| Secure handling of retrieved content | 10% | Retrieved chunks are wrapped in a labeled block with source id and score so the model can cite — not inlined into system persona or task instructions. |

Threshold: **80%** to pass. Below 65% is a re-do — a Pydantic model that does not actually constrain the slots defeats the whole point of the exercise.

## 5. Common mistakes

- Using Jinja's default `Undefined` and then losing a slot (tools, retrieval) to a typo in production.
- Rendering the entire envelope — including message turns — as one giant string, then re-parsing it. Pass structured objects through; render only what must become text.
- Omitting `extra="forbid"` on `AssemblyRequest`, which lets callers silently drift the schema.
- Inlining retrieved context into the system persona, making it impossible for the model to cite sources or for an evaluator to attribute a claim.
- Putting user-provided content in the system block without clearly labeling it as untrusted retrieval — this is the prompt-injection surface called out in the OWASP ML Top 10 (LLM01).
- Hand-building the JSON Schema for tool parameters instead of letting Pydantic generate it when the tool inputs are themselves modeled.
- Stringifying floats via Python's default `str()` (producing `0.9100000001`) instead of a formatter like `"%.2f"|format(score)`, which then poisons snapshot tests.

## 6. References

- Pydantic v2 docs — <https://docs.pydantic.dev/latest/> (field constraints, `model_config`, JSON Schema export).
- Jinja2 docs — <https://jinja.palletsprojects.com/> (`StrictUndefined`, autoescape, sandbox environment).
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>. Relevant: prompt injection category (why retrieved text must be fenced and labeled, not merged into system persona).
- OWASP Top 10 for LLM Applications — <https://genai.owasp.org/llm-top-10/> (LLM01 Prompt Injection detail; use this project for the LLM-specific identifiers).
- MITRE ATLAS — <https://atlas.mitre.org/> (techniques targeting the prompt/envelope layer; use to justify the labeled-retrieval pattern).
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework>. The `Envelope` object's observability fields support the **Measure** function (recording what context produced what output).
