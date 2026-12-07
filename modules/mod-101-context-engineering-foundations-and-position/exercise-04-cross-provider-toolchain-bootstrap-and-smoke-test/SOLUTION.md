# exercise-04 — Cross Provider Toolchain Bootstrap And Smoke Test

> Reference solution for `mod-101/exercise-04`. The exercise asks the learner
> to bootstrap a minimum cross-provider toolchain (Anthropic + OpenAI + Google
> Gemini, with an optional local/open-weights provider) and to produce
> runnable smoke tests that prove: credentials work, a baseline request
> succeeds, token/latency usage can be captured, and failures are reported
> uniformly.

## 1. Solution overview

The deliverable is a small Python project with:

1. A single dependency manifest (`requirements.txt`).
2. A single `.env.example` listing every environment variable the toolchain
   expects, so the learner commits *no* secrets.
3. One smoke-test script per provider, each exporting the same
   `smoke_test()` function with the same return shape.
4. A `run_all.py` driver that invokes every provider, aggregates results,
   and writes a table the learner can paste into their notes.

The design goal is uniformity: every provider surfaces the same six fields
(`provider, model, ok, latency_ms, input_tokens, output_tokens`) so that a
context engineer can compare envelopes across providers later in the
curriculum without each provider having its own idiosyncratic result
object.

Everything here is structured so a learner on a fresh machine can go from
clone → smoke pass in about 15 minutes.

### Project layout

```
exercise-04-cross-provider-toolchain-bootstrap-and-smoke-test/
├── SOLUTION.md                 # this file
├── requirements.txt            # one line per SDK
├── .env.example                # non-secret template
├── smoke/
│   ├── __init__.py
│   ├── common.py               # shared result shape + timing helper
│   ├── anthropic_smoke.py
│   ├── openai_smoke.py
│   └── gemini_smoke.py
├── run_all.py                  # driver
└── README.md                   # 1-paragraph quickstart
```

## 2. Worked answer or implementation

All files below are copy-paste runnable. Any model identifier is read from
an env var with a conservative default; models rotate, so don't hard-code
them into committed code.

### 2.1 `requirements.txt`

```
anthropic>=0.40
openai>=1.50
google-genai>=0.3
python-dotenv>=1.0
```

Pin loose upper bounds locally (`pip freeze > requirements.lock`) once
you've validated — this exercise cares about "it runs," not reproducible
builds.

### 2.2 `.env.example`

```
# Anthropic — https://console.anthropic.com/
ANTHROPIC_API_KEY=
ANTHROPIC_MODEL=claude-sonnet-4-5

# OpenAI — https://platform.openai.com/
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini

# Google — https://aistudio.google.com/ (API-key route) or Vertex AI (ADC)
GOOGLE_API_KEY=
GEMINI_MODEL=gemini-2.5-flash
```

Model identifiers above are examples — confirm they still exist in each
provider's model list before running (`Available models` page). The
smoke test's job is to surface a clean error if a model name is retired,
not to be a model catalog.

### 2.3 `smoke/common.py`

```python
"""Shared result shape and timing helper for provider smoke tests."""
from __future__ import annotations

import time
from dataclasses import asdict, dataclass
from typing import Optional


@dataclass
class SmokeResult:
    provider: str
    model: str
    ok: bool
    latency_ms: float
    input_tokens: Optional[int]
    output_tokens: Optional[int]
    error: Optional[str] = None
    reply_head: Optional[str] = None  # first 80 chars of reply, for eyeballing

    def row(self) -> dict:
        return asdict(self)


class Timer:
    """Context manager that records elapsed wall time in milliseconds."""

    def __enter__(self) -> "Timer":
        self._start = time.perf_counter()
        return self

    def __exit__(self, *_exc) -> None:
        self.elapsed_ms = (time.perf_counter() - self._start) * 1000.0


PROMPT = (
    "Respond with exactly the single word: pong. "
    "No punctuation, no quotes, no explanation."
)
```

### 2.4 `smoke/anthropic_smoke.py`

```python
"""Anthropic Claude smoke test."""
from __future__ import annotations

import os

from anthropic import Anthropic

from .common import PROMPT, SmokeResult, Timer


def smoke_test() -> SmokeResult:
    model = os.environ.get("ANTHROPIC_MODEL", "claude-sonnet-4-5")
    try:
        client = Anthropic()  # reads ANTHROPIC_API_KEY from env
        with Timer() as t:
            msg = client.messages.create(
                model=model,
                max_tokens=16,
                messages=[{"role": "user", "content": PROMPT}],
            )
        reply = "".join(
            block.text for block in msg.content if getattr(block, "type", None) == "text"
        )
        return SmokeResult(
            provider="anthropic",
            model=model,
            ok=True,
            latency_ms=t.elapsed_ms,
            input_tokens=msg.usage.input_tokens,
            output_tokens=msg.usage.output_tokens,
            reply_head=reply[:80],
        )
    except Exception as exc:  # smoke test only — surface, don't swallow
        return SmokeResult(
            provider="anthropic",
            model=model,
            ok=False,
            latency_ms=0.0,
            input_tokens=None,
            output_tokens=None,
            error=f"{type(exc).__name__}: {exc}",
        )
```

### 2.5 `smoke/openai_smoke.py`

```python
"""OpenAI smoke test."""
from __future__ import annotations

import os

from openai import OpenAI

from .common import PROMPT, SmokeResult, Timer


def smoke_test() -> SmokeResult:
    model = os.environ.get("OPENAI_MODEL", "gpt-4o-mini")
    try:
        client = OpenAI()  # reads OPENAI_API_KEY from env
        with Timer() as t:
            resp = client.chat.completions.create(
                model=model,
                max_tokens=16,
                messages=[{"role": "user", "content": PROMPT}],
            )
        choice = resp.choices[0]
        usage = resp.usage
        return SmokeResult(
            provider="openai",
            model=model,
            ok=True,
            latency_ms=t.elapsed_ms,
            input_tokens=getattr(usage, "prompt_tokens", None),
            output_tokens=getattr(usage, "completion_tokens", None),
            reply_head=(choice.message.content or "")[:80],
        )
    except Exception as exc:
        return SmokeResult(
            provider="openai",
            model=model,
            ok=False,
            latency_ms=0.0,
            input_tokens=None,
            output_tokens=None,
            error=f"{type(exc).__name__}: {exc}",
        )
```

### 2.6 `smoke/gemini_smoke.py`

```python
"""Google Gemini smoke test (AI Studio API key route)."""
from __future__ import annotations

import os

from google import genai

from .common import PROMPT, SmokeResult, Timer


def smoke_test() -> SmokeResult:
    model = os.environ.get("GEMINI_MODEL", "gemini-2.5-flash")
    try:
        client = genai.Client(api_key=os.environ.get("GOOGLE_API_KEY"))
        with Timer() as t:
            resp = client.models.generate_content(
                model=model,
                contents=PROMPT,
            )
        usage = getattr(resp, "usage_metadata", None)
        return SmokeResult(
            provider="google",
            model=model,
            ok=True,
            latency_ms=t.elapsed_ms,
            input_tokens=getattr(usage, "prompt_token_count", None),
            output_tokens=getattr(usage, "candidates_token_count", None),
            reply_head=(getattr(resp, "text", "") or "")[:80],
        )
    except Exception as exc:
        return SmokeResult(
            provider="google",
            model=model,
            ok=False,
            latency_ms=0.0,
            input_tokens=None,
            output_tokens=None,
            error=f"{type(exc).__name__}: {exc}",
        )
```

### 2.7 `run_all.py`

```python
"""Run every provider smoke test and print a comparison table."""
from __future__ import annotations

import os
import sys

from dotenv import load_dotenv

from smoke.anthropic_smoke import smoke_test as anthropic_smoke
from smoke.gemini_smoke import smoke_test as gemini_smoke
from smoke.openai_smoke import smoke_test as openai_smoke


def main() -> int:
    load_dotenv()  # read .env if present
    results = [anthropic_smoke(), openai_smoke(), gemini_smoke()]

    width = {"provider": 10, "model": 28, "ok": 4, "lat": 9, "in": 8, "out": 8}
    header = (
        f"{'provider':<{width['provider']}} "
        f"{'model':<{width['model']}} "
        f"{'ok':<{width['ok']}} "
        f"{'lat(ms)':<{width['lat']}} "
        f"{'in_tok':<{width['in']}} "
        f"{'out_tok':<{width['out']}}"
    )
    print(header)
    print("-" * len(header))
    for r in results:
        print(
            f"{r.provider:<{width['provider']}} "
            f"{r.model:<{width['model']}} "
            f"{('yes' if r.ok else 'no'):<{width['ok']}} "
            f"{r.latency_ms:<{width['lat']}.1f} "
            f"{str(r.input_tokens or '-'):<{width['in']}} "
            f"{str(r.output_tokens or '-'):<{width['out']}}"
        )
        if not r.ok:
            print(f"    error: {r.error}")
        elif r.reply_head:
            print(f"    reply: {r.reply_head}")

    return 0 if all(r.ok for r in results) else 1


if __name__ == "__main__":
    sys.exit(main())
```

### 2.8 Expected successful output (shape, not exact values)

```
provider   model                        ok   lat(ms)   in_tok   out_tok
----------------------------------------------------------------------
anthropic  claude-sonnet-4-5            yes  823.4     21       3
    reply: pong
openai     gpt-4o-mini                  yes  541.1     20       1
    reply: pong
google     gemini-2.5-flash             yes  712.9     11       2
    reply: pong
```

Exact latencies and token counts will vary by model / region / tokenizer;
the smoke test records them, it does not assert on them.

## 3. Validation steps

1. `cp .env.example .env`, populate API keys, do **not** commit `.env`.
2. `python -m venv .venv && source .venv/bin/activate` (or your preferred
   env manager).
3. `pip install -r requirements.txt` succeeds without resolver errors.
4. `python -c "import anthropic, openai, google.genai"` imports clean.
5. `python run_all.py` returns exit 0 and prints a table with all three
   rows marked `yes`.
6. Each `reply` head contains "pong" (case insensitive). This is a
   behavioral spot-check; the test does not assert on it so that an
   intentionally-weak model still smoke-passes.
7. **Failure path check** (optional but recommended):
   - Unset `OPENAI_API_KEY` and re-run. Expected: OpenAI row marked `no`
     with an authentication error; other rows unaffected; exit code 1.
   - Set `OPENAI_MODEL=not-a-model`. Expected: `no` with a model-not-found
     error, not a silent degrade.
8. A learner should also run **once with network disabled** to confirm the
   errors surface as `error:` rows rather than exceptions tearing down the
   driver.

## 4. Rubric or review checklist

| Dimension                | 0                                  | 1                                       | 2                                                                        |
|--------------------------|------------------------------------|-----------------------------------------|--------------------------------------------------------------------------|
| Reproducibility          | No manifest / undocumented deps    | Manifest present, loose pins            | Manifest + explicit Python version + `.env.example`                      |
| Uniform result shape     | Each provider has its own shape    | Fields overlap but names differ         | Single `SmokeResult` used across all providers                           |
| Secrets hygiene          | API keys hard-coded in source      | Keys in env, no `.gitignore`            | Keys in env, `.env.example` committed, `.env` ignored, keys never logged |
| Error handling           | Exceptions crash the driver        | Caught but non-descriptive              | Caught, typed, surfaced in the result table, driver continues            |
| Token / latency capture  | Missing                            | Latency only                            | Latency + both usage fields, read from provider's native usage object     |
| Model-selection hygiene  | Model names hard-coded in code     | Model names configurable but no default | Env-var driven with safe default; no silent fallback to a different model |

Pass threshold: ≥7/12 — but secrets hygiene and uniform result shape must
each be at 2. These two are *disqualifying* when missed.

## 5. Common mistakes

- **Committing `.env`.** First-run failure for the whole exercise.
  `.gitignore` must include `.env`, `.venv/`, `__pycache__/`.
- **Using the wrong auth path.** Gemini has two mainstream routes
  (AI Studio API key vs. Vertex AI with Google Cloud ADC). Mixing them
  produces confusing auth errors. Pick one and document it; the sample
  code uses the API-key route.
- **Hard-coding a stale model name.** Provider model inventories rotate.
  A learner's smoke test breaks silently six months later. Model names
  belong in `.env`, with an inline comment pointing at the "available
  models" page.
- **Bare-except that hides errors.** `except: pass` turns a 401 into a
  green pass. The sample code catches `Exception`, types the error, and
  surfaces it.
- **Printing the API key.** Never log the key, even when debugging — the
  smoke test's output ends up in Slack / notes / CI logs.
- **Token field divergence.** OpenAI uses `prompt_tokens` /
  `completion_tokens`; Anthropic uses `input_tokens` / `output_tokens`;
  Gemini uses `prompt_token_count` / `candidates_token_count`. Normalize
  to a single pair in the shared result.
- **Over-prompting the smoke test.** The point is credentials + plumbing.
  A long prompt here means every green run burns tokens for no signal.
  Keep the prompt tiny and `max_tokens` small.
- **No failure path.** If the learner never verified that a bad key
  produces a clean failed row, they haven't tested their error path.

## 6. References

Provider SDKs and auth docs (consult the current versions — these APIs
rev frequently; do not rely on memory for exact method names when
rebuilding):

- Anthropic Python SDK — `https://github.com/anthropics/anthropic-sdk-python`
- OpenAI Python SDK — `https://github.com/openai/openai-python`
- Google GenAI Python SDK — `https://github.com/googleapis/python-genai`
- Anthropic API reference — `https://docs.anthropic.com/en/api/`
- OpenAI API reference — `https://platform.openai.com/docs/api-reference`
- Google GenAI API docs — `https://ai.google.dev/gemini-api/docs`

Risk / governance frames that the smoke test lays groundwork for in later
modules:

- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/` —
  informs how credentials and model outputs are handled in future
  exercises.
- MITRE ATLAS — `https://atlas.mitre.org/` — baseline threat model for
  what can happen once real tools and retrieval sit behind these clients.
- NIST AI RMF — `https://www.nist.gov/itl/ai-risk-management-framework` —
  the "Govern" function motivates the hygiene requirements in the rubric
  (secrets, logging, model identifier management).
