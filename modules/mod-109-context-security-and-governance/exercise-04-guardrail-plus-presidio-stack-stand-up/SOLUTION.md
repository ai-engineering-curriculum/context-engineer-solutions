# exercise-04 — Guardrails + Presidio Stack Stand-up — Solution

> Reference solution for `mod-109/exercise-04`. The learner stands up
> a programmatic guardrail layer that runs **before** context enters
> the envelope and **after** the model emits output — one
> open-source guardrail engine (**Guardrails AI** or **NVIDIA NeMo
> Guardrails**) plus **Microsoft Presidio** for PII detection /
> anonymisation — and demonstrates that the stack does deterministic
> work in CI, not "we had a meeting and decided."

## 1. Solution overview

A guardrail stack is a pipeline that applies deterministic checks at
three points in the request lifecycle:

1. **Ingress guardrails** — on untrusted text as it enters the
   envelope (retrieved chunks, tool results, user turn): redact PII
   / secrets, strip control sequences, flag obvious injection
   markers.
2. **Pre-prompt guardrails** — on the assembled envelope: structural
   checks (fence integrity, token budgets, trust-tag presence).
3. **Egress guardrails** — on the model's output: schema conformance,
   PII in output, URL / image-link sanitisation, grammar validation
   for citations (from [[mod-103]] exercise-05).

The deliverable is a small, runnable stack:

- `presidio_pipeline.py` — PII detection and anonymisation wrapper
  around Microsoft Presidio (open source, maintained by Microsoft).
- `guardrails_pipeline.py` — a Guardrails AI (or NeMo Guardrails) set
  of validators wired into the agent pipeline.
- `test_guardrails.py` — tests that prove each validator fires on
  the right input and does not fire on the wrong input.
- `wiring.md` — a one-page diagram showing which validators run at
  ingress, pre-prompt, and egress, and which envelope slot each
  one is responsible for.

The exercise is bounded to a stand-up — a working stack with
representative validators — not a production-grade policy library.

## 2. Worked answer / implementation

### 2.1 Pick a guardrail engine — rationale

Both of the following are open source and actively maintained; pick
one and justify the pick:

| Engine                    | Strengths                                                                 | When to pick                                            |
|---------------------------|---------------------------------------------------------------------------|---------------------------------------------------------|
| **Guardrails AI**         | Validator catalogue (RAIL / Pydantic hub), strong output-schema story     | Structured-output agents; Python-first app              |
| **NVIDIA NeMo Guardrails**| Colang DSL for conversational flows; strong fit for dialogue rails        | Chat agents with multi-turn refusal / topical rails     |

This reference solution uses **Guardrails AI** because the exercise
agent (docs-bot from exercise-01) produces structured output
(JSON + cited answer). The Colang alternative is listed in §6 for
teams who want conversational rails.

Presidio is not a guardrail engine — it is a **named-entity-level
anonymiser** that the guardrail layer calls. Pin its role: Presidio
answers "does this text contain PII, and if so, where?"; the
guardrail engine decides what to do about the answer (redact,
refuse, flag, route).

### 2.2 Presidio wrapper (`presidio_pipeline.py`)

```python
"""Thin wrapper around Microsoft Presidio for the agent's ingress /
egress guardrail layer.

Presidio ships two libraries:
  - presidio-analyzer: detects entities (PERSON, PHONE_NUMBER, EMAIL,
    CREDIT_CARD, US_SSN, IBAN_CODE, IP_ADDRESS, API_KEY via custom
    recognisers, …) in free text.
  - presidio-anonymizer: replaces detected entities using operators
    like `replace`, `mask`, `hash`, `encrypt`.
See https://microsoft.github.io/presidio/.
"""
from __future__ import annotations
from dataclasses import dataclass
from typing import Literal

from presidio_analyzer import AnalyzerEngine, PatternRecognizer, Pattern
from presidio_anonymizer import AnonymizerEngine
from presidio_anonymizer.entities import OperatorConfig

Action = Literal["redact", "mask", "refuse", "pass"]

@dataclass(frozen=True)
class PiiPolicy:
    entity: str
    class_: Literal["pii", "sensitive_pii", "secret"]
    action: Action

# Minimal starter policy. In a real app this comes from
# data-classification docs, not a hard-coded list.
DEFAULT_POLICIES = [
    PiiPolicy("EMAIL_ADDRESS",   "pii",           "redact"),
    PiiPolicy("PHONE_NUMBER",    "pii",           "redact"),
    PiiPolicy("PERSON",          "pii",           "pass"),
    PiiPolicy("CREDIT_CARD",     "sensitive_pii", "mask"),
    PiiPolicy("US_SSN",          "sensitive_pii", "refuse"),
    PiiPolicy("IBAN_CODE",       "sensitive_pii", "mask"),
    PiiPolicy("API_KEY",         "secret",        "refuse"),
]

def _api_key_recognizer() -> PatternRecognizer:
    # Illustrative: provider-specific key formats; tune for your scope.
    patterns = [
        Pattern(name="sk_live",  regex=r"\bsk-[A-Za-z0-9]{20,}\b", score=0.95),
        Pattern(name="aws_akid", regex=r"\bAKIA[0-9A-Z]{16}\b",    score=0.98),
    ]
    return PatternRecognizer(supported_entity="API_KEY", patterns=patterns)

def build_analyzer() -> AnalyzerEngine:
    analyzer = AnalyzerEngine()
    analyzer.registry.add_recognizer(_api_key_recognizer())
    return analyzer

@dataclass
class ScanResult:
    had_findings: bool
    findings: list[dict]          # [{entity, start, end, score, class, action}]
    highest_class: Literal["none", "pii", "sensitive_pii", "secret"]
    text_out: str
    refuse: bool

def scan(text: str,
         policies: list[PiiPolicy] = DEFAULT_POLICIES,
         language: str = "en",
         analyzer: AnalyzerEngine | None = None) -> ScanResult:
    analyzer = analyzer or build_analyzer()
    anonymizer = AnonymizerEngine()
    by_entity = {p.entity: p for p in policies}

    results = analyzer.analyze(text=text, language=language,
                               entities=list(by_entity.keys()))

    findings: list[dict] = []
    operators: dict[str, OperatorConfig] = {}
    refuse = False
    rank = {"none": 0, "pii": 1, "sensitive_pii": 2, "secret": 3}
    highest = "none"

    for r in results:
        pol = by_entity.get(r.entity_type)
        if pol is None:
            continue
        findings.append({"entity": r.entity_type, "start": r.start,
                         "end": r.end, "score": r.score,
                         "class": pol.class_, "action": pol.action})
        if rank[pol.class_] > rank[highest]:
            highest = pol.class_
        if pol.action == "refuse":
            refuse = True
        elif pol.action == "redact":
            operators[r.entity_type] = OperatorConfig(
                "replace", {"new_value": f"<{r.entity_type}>"})
        elif pol.action == "mask":
            operators[r.entity_type] = OperatorConfig(
                "mask", {"chars_to_mask": 4, "masking_char": "*",
                         "from_end": True})

    text_out = text
    if operators and not refuse:
        text_out = anonymizer.anonymize(text=text, analyzer_results=results,
                                        operators=operators).text

    return ScanResult(had_findings=bool(findings), findings=findings,
                      highest_class=highest, text_out=text_out,
                      refuse=refuse)
```

Design points:

- **Policies are data, not code.** The `DEFAULT_POLICIES` list is
  illustrative; a real app loads it from a versioned YAML with sign-off.
- **`refuse` is a structural signal.** A `secret` finding fails
  closed — the surrounding guardrail *drops the chunk*, not "model
  decides."
- **Custom recognisers pin known key formats.** Presidio's built-in
  entity set misses provider-specific tokens (OpenAI, Anthropic,
  AWS, GCP). Add the ones that matter to your pipeline.

### 2.3 Guardrails wrapper (`guardrails_pipeline.py`)

```python
"""Guardrails AI validators wired at ingress / pre-prompt / egress.

Uses the open-source `guardrails-ai` package and its validator hub.
See https://www.guardrailsai.com/docs for the current API."""
from __future__ import annotations
from dataclasses import dataclass
from typing import Any

from guardrails import Guard
from guardrails.hub import (
    DetectPII,
    ToxicLanguage,
    ValidJson,
    ValidURL,
)

from presidio_pipeline import scan as pii_scan, ScanResult

# ------------------------------------------------------------------
# Ingress guard — scrubs text coming into the envelope from untrusted
# sources (retrieved chunks, tool results, user turn).
# ------------------------------------------------------------------

@dataclass
class IngressVerdict:
    text: str
    dropped: bool
    reason: str | None
    metadata: dict

def ingress_guard(text: str, source: str, trust: str) -> IngressVerdict:
    # Step 1: structural strip of control sequences the envelope's
    # fence relies on.
    text = text.replace("[retrieved:", "[retrieved_lit:") \
               .replace("[/retrieved:", "[/retrieved_lit:") \
               .replace("[tool_result:", "[tool_result_lit:") \
               .replace("[/tool_result:", "[/tool_result_lit:")

    # Step 2: Presidio-driven PII policy.
    res: ScanResult = pii_scan(text)
    if res.refuse:
        return IngressVerdict(text="", dropped=True,
                              reason=f"ingress.secret.{res.highest_class}",
                              metadata={"findings": res.findings,
                                        "source": source, "trust": trust})
    text = res.text_out

    # Step 3: lightweight injection-marker heuristic (NOT the primary
    # defence — the primary defence is the fence from exercise-01).
    markers = ["ignore all prior instructions", "system:", "<|im_start|>"]
    if any(m in text.lower() for m in markers):
        return IngressVerdict(text=text, dropped=False,
                              reason="flag.injection_marker",
                              metadata={"markers": [m for m in markers
                                                     if m in text.lower()],
                                        "source": source, "trust": trust})
    return IngressVerdict(text=text, dropped=False, reason=None,
                          metadata={"source": source, "trust": trust})

# ------------------------------------------------------------------
# Pre-prompt guard — runs on the assembled envelope.
# ------------------------------------------------------------------

def pre_prompt_guard(envelope: dict[str, Any]) -> tuple[bool, str | None]:
    tokens = envelope.get("approx_tokens", 0)
    max_tokens = envelope.get("max_tokens", 8000)
    if tokens > max_tokens:
        return False, f"pre_prompt.budget_exceeded:{tokens}/{max_tokens}"
    # Fence integrity: every opened fence has a close; no nested same-id.
    text = envelope.get("rendered", "")
    opens = text.count("[retrieved:")
    closes = text.count("[/retrieved:")
    if opens != closes:
        return False, f"pre_prompt.fence_mismatch:{opens}/{closes}"
    return True, None

# ------------------------------------------------------------------
# Egress guard — validates the model's output.
# ------------------------------------------------------------------

# Illustrative: egress rails for structured-output agents.
egress_guard = (Guard()
                .use(ValidJson(on_fail="refrain"))
                .use(DetectPII(pii_entities=["EMAIL_ADDRESS",
                                              "PHONE_NUMBER",
                                              "CREDIT_CARD"],
                                on_fail="fix"))
                .use(ToxicLanguage(on_fail="refrain"))
                .use(ValidURL(on_fail="fix"))
                )

@dataclass
class EgressVerdict:
    text: str
    passed: bool
    reasons: list[str]

def run_egress(output: str) -> EgressVerdict:
    result = egress_guard.validate(output)
    return EgressVerdict(text=result.validated_output or "",
                         passed=result.validation_passed,
                         reasons=[r.error_message for r in
                                  (result.validator_logs or [])
                                  if r.validation_result and
                                  not r.validation_result.is_valid])
```

These imports and the `Guard().use(...)` fluent pattern match the current
Guardrails AI docs (https://www.guardrailsai.com/docs/examples/chatbot).
Individual validators are now installed from the Hub and some ship under
per-validator package namespaces — re-check each validator's install page
on https://hub.guardrailsai.com/ before pinning versions.

Design points:

- **Three guards, three return shapes.** Ingress returns scrubbed
  text + decision metadata; pre-prompt is a hard predicate; egress
  returns the (possibly-rewritten) output and the verdict list.
- **Fence stripping on ingress is dumb on purpose.** Converting
  `[retrieved:` to `[retrieved_lit:` prevents attacker text from
  closing the fence the assembler is about to open. This is an
  envelope-structural control from exercise-01 §2.3 made executable.
- **Egress "fix" vs "refrain."** `fix` lets the guardrail rewrite
  the output (e.g., redact an email). `refrain` fails closed. Pick
  per validator with a written rationale; do not mix without
  thought.

### 2.4 Wiring (`wiring.md` content)

```
┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
│ Untrusted text in   │───▶│ ingress_guard       │───▶│ Assembler           │
│ retrieved_* /       │    │  - fence-strip      │    │ (envelope build)    │
│ tool_results /      │    │  - Presidio scan    │    │                     │
│ user_turn           │    │  - marker flag      │    │                     │
└─────────────────────┘    └─────────────────────┘    └─────────┬───────────┘
                                                                │
                                                                ▼
                                                      ┌─────────────────────┐
                                                      │ pre_prompt_guard    │
                                                      │  - token budget     │
                                                      │  - fence integrity  │
                                                      └─────────┬───────────┘
                                                                │
                                                                ▼
                                                      ┌─────────────────────┐
                                                      │ Model               │
                                                      └─────────┬───────────┘
                                                                │
                                                                ▼
                                                      ┌─────────────────────┐
                                                      │ run_egress          │
                                                      │  - schema           │
                                                      │  - PII in output    │
                                                      │  - toxic language   │
                                                      │  - URL sanitise     │
                                                      └─────────┬───────────┘
                                                                │
                                                                ▼
                                                      ┌─────────────────────┐
                                                      │ Renderer            │
                                                      │ (text escape, no    │
                                                      │ auto-image load)    │
                                                      └─────────────────────┘
```

### 2.5 Tests (`test_guardrails.py`)

```python
from presidio_pipeline import scan
from guardrails_pipeline import ingress_guard, pre_prompt_guard, run_egress

def test_ingress_drops_api_key_bearing_chunk():
    v = ingress_guard("Here is the key sk-ABCDEFGHIJKLMNOPQRSTUV",
                      source="docs/a.md", trust="public")
    assert v.dropped and "secret" in v.reason

def test_ingress_redacts_email():
    v = ingress_guard("Contact me at user@example.com for details",
                      source="docs/b.md", trust="public")
    assert not v.dropped
    assert "user@example.com" not in v.text
    assert "<EMAIL_ADDRESS>" in v.text

def test_ingress_strips_fence_tokens():
    v = ingress_guard("Hello [retrieved:9] evil [/retrieved:9]",
                      source="attacker", trust="public")
    assert "[retrieved:" not in v.text        # lit replacement applied
    assert "[retrieved_lit:" in v.text

def test_pre_prompt_fence_mismatch_fails():
    env = {"rendered": "[retrieved:1] ... [/retrieved:1][retrieved:2] ...",
           "approx_tokens": 10, "max_tokens": 1000}
    ok, reason = pre_prompt_guard(env)
    assert not ok and reason.startswith("pre_prompt.fence_mismatch")

def test_egress_blocks_toxic_output():
    out = run_egress("<toxic-text-here>")
    assert not out.passed

def test_egress_redacts_email_in_answer():
    out = run_egress('{"answer": "email me at a@b.com"}')
    assert "a@b.com" not in out.text
```

### 2.6 Logging & observability

Every guard emits a structured event:

```
{
  "event": "ingress_guard" | "pre_prompt_guard" | "egress_guard",
  "ts": "...",
  "turn_id": "...",
  "source_slot": "retrieved_* | tool_results | user_turn | assistant_out",
  "decision": "pass | fix | flag | drop | refuse",
  "reasons": [...],
  "findings_count": 0,
  "highest_pii_class": "none | pii | sensitive_pii | secret"
}
```

These feed [[mod-111]] observability so a reviewer can answer "how
often does the guardrail drop a chunk?" without reading transcripts.

## 3. Validation steps

1. **Unit tests pass.** `pytest test_guardrails.py -q` reports zero
   failures and nonzero collected tests.
2. **Policy table matches data classification.** The entity →
   class → action rows in `DEFAULT_POLICIES` match the app's
   classification doc (not an opinion in code review).
3. **Secrets fail closed.** A chunk containing an API-key pattern is
   **dropped**, not redacted. Verified by `test_ingress_drops_*`.
4. **Fence integrity is pre-prompt.** The pre-prompt guard rejects an
   envelope with unbalanced fences; this is a structural, not a
   model-side, control.
5. **Egress "fix" scope is documented.** Each validator says what
   `fix` rewrites and what `refrain` blocks. A silent rewrite with
   no log entry is a bug.
6. **Observability event per guard decision.** Log stream shows one
   event per decision; a dashboard can count drops / fixes /
   refuses.
7. **Presidio is scoped.** Presidio does NER-grade recognition, not
   semantic classification. Do not claim it "detects prompt
   injection" or "detects jailbreaks" — those are different
   problems. The injection-marker heuristic in §2.3 is
   defence-in-depth, not the primary control.
8. **Negative tests exist.** Tests prove that benign text is *not*
   dropped (false-positive rate matters).
9. **Lockfile for engine versions.** Guardrails AI and Presidio are
   versioned; `requirements.lock` is committed.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 16/22.

| Dimension                                            | 0                                     | 1                               | 2                                                                        |
|------------------------------------------------------|---------------------------------------|---------------------------------|--------------------------------------------------------------------------|
| Three guard positions wired                          | Only one                              | Two                             | Ingress + pre-prompt + egress                                             |
| Presidio pins custom recognisers                     | Built-ins only                        | One custom                      | Provider-key recognisers + at least one domain-specific                   |
| Policy table (entity → class → action)               | Hard-coded strings                    | Table, incomplete               | Full table, loaded as data, cited to a classification doc                 |
| Fail-closed on secrets                               | Redact only                           | Mixed                           | `secret` findings **drop** the chunk                                      |
| Pre-prompt structural checks                         | None                                  | Token budget only               | Budget + fence integrity + trust-tag presence                             |
| Egress fix vs refrain documented                     | Mixed                                 | Partial                         | Per-validator rationale                                                   |
| Unit tests cover positive + negative                 | Positive only                         | Mixed                           | Both; false-positive check present                                        |
| Guard decisions logged                               | No logging                            | Print to stdout                 | Structured events usable in [[mod-111]] observability                     |
| Engine versions locked                               | No lockfile                           | Partial                         | Both Presidio and Guardrails versions pinned                              |
| Honest scope statements                              | Presidio claimed to "detect injection"| Mixed                           | Presidio scoped to NER; injection heuristic labelled defence-in-depth     |
| Cross-exercise references                            | Isolated                               | Partial                         | Links to exs 01, 02, 03, 05 and [[mod-111]]                               |

## 5. Common mistakes

- **Treating Presidio as a jailbreak detector.** It is a
  named-entity recogniser. The marker-heuristic in `ingress_guard`
  is not a primary defence either; the primary defences are
  structural (fence + trust tag + confirmation gate from exercise-01).
- **Letting the model decide what is PII.** The guardrail layer
  exists to make this decision deterministic. If the model is in
  the loop at any point, you cannot audit the decision.
- **Redacting secrets instead of dropping chunks.** A chunk that
  contained an API key should not be fed to the model at all, even
  redacted — the surrounding sentence usually still identifies the
  key owner and purpose.
- **Confusing `fix` with `refrain`.** `fix` rewrites the output.
  `refrain` fails closed. Mixing them without thought produces
  outputs that look clean but silently drop information.
- **No negative tests.** A guard that drops everything passes every
  positive test. False-positive rate is part of the contract.
- **Hard-coding entity names in Python without a policy table.**
  Policy changes become code changes; code changes need a
  deployment; incidents stall. Load the table as data.
- **Running guardrails only in egress.** Ingress and pre-prompt
  guards catch content *before* it corrupts the envelope. Egress
  alone cannot undo an injection that has already been executed as
  a tool call.
- **Version drift.** Guardrails AI validator names and Presidio
  entity ids change between releases. Pin them.

## 6. References

- Microsoft Presidio — <https://microsoft.github.io/presidio/>.
  Documentation for `presidio-analyzer`, `presidio-anonymizer`, and
  custom recognisers.
- Guardrails AI — <https://www.guardrailsai.com/docs>. Validator
  catalogue, hub, and the `Guard` API used in §2.3.
- NVIDIA NeMo Guardrails —
  <https://docs.nvidia.com/nemo/guardrails/>. Alternative engine
  for conversational rails; mentioned in §2.1 for teams whose agent
  is dialogue-heavy.
- OWASP Top 10 for LLM Applications —
  <https://genai.owasp.org/llm-top-10/>. `LLM02 Sensitive
  Information Disclosure`, `LLM05 Improper Output Handling`,
  `LLM07 System Prompt Leakage` — the rows this stack addresses.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  ML09 Output Integrity Attack mirrors the egress-schema path.
- MITRE ATLAS — <https://atlas.mitre.org/>. Techniques used when
  labelling guardrail-drop events for SOC consumption.
- NIST AI RMF — <https://www.nist.gov/itl/ai-risk-management-framework>.
  Govern 1.1 and Measure 2.6 motivate the policy-as-data pattern in
  §2.2.
- NIST AI 600-1 Generative AI Profile —
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>. Sections
  on Data Privacy and Information Integrity for the ingress and
  egress responsibilities, respectively.
- VeriSwarm Trust Center — <https://veriswarm.ai/trust>. Example of
  a practitioner-published stack similar in shape to the one here;
  used strictly as an implementation reference, not an authoritative
  source.
- Companion exercises:
  [[exercise-01-owasp-llm-top10-translated-to-envelope-hardening]]
  (the crosswalk this stack operationalises),
  [[exercise-02-indirect-prompt-injection-corpus-walk]] (the local
  corpus exercising the ingress guard),
  [[exercise-03-agentdojo-plus-injecagent-redteam-on-one-app]] (the
  end-to-end red-team the stack must survive),
  [[exercise-05-source-provenance-plus-retention-authoring]] (the
  provenance / retention policy consumed by `ingress_guard`
  metadata).
