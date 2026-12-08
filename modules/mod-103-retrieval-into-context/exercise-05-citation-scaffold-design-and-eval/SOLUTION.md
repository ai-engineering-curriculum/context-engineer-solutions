# Exercise 05 — Citation Scaffold — Design, Parser, and Eval — Solution

## 1. Solution overview

A citation scaffold is the three-part machinery that turns "the model read some
retrieved text" into "every claim the model made is traceable back to a
specific retrieved chunk":

1. A **grammar** the model is asked to produce — a citation syntax specific
   enough to parse, loose enough to not break generation.
2. A **parser** that recovers citations from the model's text, resolves them
   against the envelope's chunk ids, and classifies each (`matched`,
   `unknown-id`, `malformed`, `hallucinated`).
3. An **eval** that scores grounding precision, grounding recall, and claim
   coverage — distinct from answer correctness.

Without all three, "the model cites sources" is a UI claim, not an engineering
claim. The eval is where the grammar earns its place; a scaffold that looks
good in examples but is unparseable in production is worse than no scaffold
(it misleads reviewers into thinking grounding is solved).

This exercise's reference artifact is a worked scaffold with a runnable Python
parser, a judge prompt, and a scoring harness.

## 2. Worked answer / implementation

### 2.1 Citation grammar

Chosen grammar (verbatim, as it will appear in the model's output):

> Inline citation token: `[#ID]` where `ID` matches the `chunk_id` from the
> envelope (same `chunk_id` as in [[retrieval-to-context-contract-with-rag-engineer]]).
> Multiple ids: `[#a#1,#b#2]`. No spaces inside the brackets.

Model instruction (goes in the system block):

> After each factual claim, cite the chunk(s) it is drawn from using
> `[#chunk_id]` at the end of the sentence. Cite only chunks that appear in
> the `[retrieved:*]` blocks above. Do not invent chunk ids. If no chunk
> supports the claim, do not make the claim.

Design choices and why each matters:

| Choice | Rationale |
|---|---|
| Square brackets with leading `#` | Low ambiguity — `[1]` collides with footnote convention; `[#…]` is unique in natural text and survives Markdown. |
| Comma separator, no spaces | The parser can be a single regex; spaces inside brackets vary across models. |
| Reuse `chunk_id` from the contract | The id is already stable end-to-end; no second naming scheme. |
| Post-claim placement | Pre-claim citations ("Per [#a#1], …") are harder to attach to specific sentences. |
| No free-form "source" names | A grammar that admits "according to the Refund Policy" is unparseable in the general case. |

What the grammar does *not* try to express:

- Page ranges or quote spans (would require a second grammar; out of scope).
- Confidence ("probably from [#a#1]") — judges that, not the model.
- Negation / "not in corpus" — modelled as the absence of a citation.

### 2.2 Parser (`citations.py`)

```python
# citations.py
import re
from dataclasses import dataclass
from typing import Literal

CITE_RE = re.compile(r"\[#([^\[\]]+)\]")        # finds [#…] groups
ID_SEP = re.compile(r",")                       # multiple ids inside one group
VALID_ID = re.compile(r"^[A-Za-z0-9_\-\.#:]+$") # permissive id grammar

Verdict = Literal["matched", "unknown_id", "malformed"]

@dataclass(frozen=True)
class Citation:
    raw: str                 # e.g. "[#a#1,#b#2]"
    ids: tuple[str, ...]     # e.g. ("a#1", "b#2")
    verdict: Verdict         # overall verdict for the group
    span: tuple[int, int]    # (start, end) char offset in the answer

def parse(text: str, envelope_chunk_ids: set[str]) -> list[Citation]:
    out: list[Citation] = []
    for m in CITE_RE.finditer(text):
        raw_group = m.group(0)
        inner = m.group(1).strip()
        # Strip optional leading "#" on each id.
        ids: list[str] = []
        malformed = False
        for piece in ID_SEP.split(inner):
            piece = piece.strip().lstrip("#")
            if not VALID_ID.match(piece):
                malformed = True
                continue
            ids.append(piece)
        if malformed and not ids:
            verdict: Verdict = "malformed"
        elif any(i not in envelope_chunk_ids for i in ids):
            verdict = "unknown_id"
        else:
            verdict = "matched"
        out.append(Citation(raw=raw_group, ids=tuple(ids), verdict=verdict,
                            span=(m.start(), m.end())))
    return out

def sentences_with_citations(text: str, citations: list[Citation]) -> list[dict]:
    """Attach each citation to the sentence that ends with it."""
    # Minimal sentence splitter: split on terminating punctuation.
    sentences: list[tuple[int, int, str]] = []
    pos = 0
    for m in re.finditer(r"[^.!?]*[.!?]+", text):
        sentences.append((m.start(), m.end(), m.group(0).strip()))
        pos = m.end()
    if pos < len(text) and text[pos:].strip():
        sentences.append((pos, len(text), text[pos:].strip()))
    out: list[dict] = []
    for s_start, s_end, s_text in sentences:
        attached = [c for c in citations if s_start <= c.span[0] < s_end]
        out.append({"start": s_start, "end": s_end, "text": s_text,
                    "citations": attached})
    return out
```

Design points:

- The regex uses `[^\[\]]` so nested brackets cannot swallow unrelated text.
- `VALID_ID` tolerates the `#`, `:`, `.`, `_`, `-` characters a real
  `chunk_id` scheme is likely to contain. If your scheme is stricter, tighten
  this regex; do not loosen it.
- The parser does not call a model or an LLM-as-judge — it is a pure
  function. That property is what lets the eval run deterministically.
- `sentences_with_citations` is intentionally crude. For higher precision,
  swap in a real sentence tokenizer, but keep the signature so the eval
  stays stable.

### 2.3 Eval

The eval needs three signals:

- **Grounding precision**: of the citations the model emits, how many resolve
  to an envelope chunk?
- **Grounding recall**: of the claims in the answer, how many are backed by a
  citation to a chunk that actually supports them?
- **Claim coverage**: how many of the expert-labelled "required claims" for
  this question are in the answer at all?

Only grounding precision can be computed from the parser alone. Grounding
recall and claim coverage require a per-claim judge.

```python
# eval_citations.py
from collections.abc import Callable
from citations import parse, sentences_with_citations

JudgeFn = Callable[[str, dict], dict]
# JudgeFn signature: (sentence_text, {"question", "retrieved_chunks"}) -> {
#   "is_factual_claim": bool,
#   "supported_by_chunk_ids": list[str],   # which chunks ACTUALLY support it
# }

def score_answer(
    answer: str,
    envelope_chunk_ids: set[str],
    chunks_by_id: dict[str, str],
    question: str,
    required_claims: list[dict],   # labelled set; see §2.4
    judge: JudgeFn,
) -> dict:
    cites = parse(answer, envelope_chunk_ids)
    sent_cites = sentences_with_citations(answer, cites)

    total_cites = len(cites)
    matched = sum(1 for c in cites if c.verdict == "matched")
    malformed = sum(1 for c in cites if c.verdict == "malformed")
    unknown = sum(1 for c in cites if c.verdict == "unknown_id")

    # Grounding precision: fraction of emitted ids that point to real chunks.
    precision = matched / total_cites if total_cites else 0.0

    # Grounding recall: per-sentence, if the judge says "factual claim", does
    # the sentence cite at least one chunk that actually supports it?
    judged = 0
    supported = 0
    for s in sent_cites:
        verdict = judge(s["text"], {"question": question,
                                    "retrieved_chunks": chunks_by_id})
        if not verdict["is_factual_claim"]:
            continue
        judged += 1
        cited_ids = {i for c in s["citations"] for i in c.ids}
        if cited_ids & set(verdict["supported_by_chunk_ids"]):
            supported += 1
    recall = supported / judged if judged else 0.0

    # Claim coverage: how many required claims are present at all.
    covered = sum(1 for rc in required_claims
                  if judge(rc["expected_text"], {"question": question,
                                                 "retrieved_chunks": chunks_by_id})
                  and rc["id"] in answer_contains_claim_ids(answer, required_claims))
    coverage = covered / len(required_claims) if required_claims else 0.0

    return {
        "citations_total": total_cites,
        "citations_matched": matched,
        "citations_unknown_id": unknown,
        "citations_malformed": malformed,
        "grounding_precision": precision,
        "grounding_recall": recall,
        "claim_coverage": coverage,
    }

def answer_contains_claim_ids(answer: str, required: list[dict]) -> set[str]:
    """Trivial substring-based claim detector; swap for a judge in production."""
    hits: set[str] = set()
    for rc in required:
        for phrase in rc.get("phrases", [rc["expected_text"]]):
            if phrase.lower() in answer.lower():
                hits.add(rc["id"])
                break
    return hits
```

### 2.4 Labelled fixture format

The eval needs per-question labels:

```json
{
  "question_id": "q_f1c0",
  "question": "Can I get a refund for a digital purchase made 10 days ago?",
  "envelope_chunk_ids": ["a#1", "b#1"],
  "chunks": {
    "a#1": "Refunds for digital goods are approved within 14 days of purchase.",
    "b#1": "Shipping policy: physical goods ship within 2 business days."
  },
  "required_claims": [
    {"id": "digital_refund_14_days",
     "expected_text": "Digital refunds are available within 14 days.",
     "phrases": ["within 14 days", "14-day window", "fourteen days"],
     "supported_by_chunk_ids": ["a#1"]}
  ]
}
```

A labelled fixture of ≥ 100 questions is the floor for a defensible eval. The
`phrases` field exists so claim coverage does not require a judge for easy
cases; the judge only arbitrates ambiguous sentences.

### 2.5 Worked example — end-to-end

Input question + envelope renders (abbreviated, format F5 from
[[chunk-formatting-behavioural-delta-measurement]]):

```
[retrieved:1 | doc=a | Refund Policy v4 | 2025-11-02 | trust=primary]
Refunds for digital goods are approved within 14 days of purchase.
[/retrieved:1]
```

Model answer (good):

```
Yes — digital refunds are approved within 14 days of purchase [#a#1].
```

Parser output:

```python
[Citation(raw="[#a#1]", ids=("a#1",), verdict="matched", span=(…))]
```

Scorer output:

```json
{"citations_total": 1, "citations_matched": 1, "grounding_precision": 1.0,
 "grounding_recall": 1.0, "claim_coverage": 1.0}
```

Model answer (bad — hallucinated id):

```
Yes — digital refunds are approved within 30 days of purchase [#a#9].
```

Parser output:

```python
[Citation(raw="[#a#9]", ids=("a#9",), verdict="unknown_id", span=(…))]
```

Scorer output:

```json
{"citations_total": 1, "citations_matched": 0, "grounding_precision": 0.0,
 "grounding_recall": 0.0, "claim_coverage": 0.0}
```

The scorer caught two failures the answer text alone would hide: the
hallucinated chunk id and the wrong window length.

### 2.6 Integration with the module

- The grammar's `chunk_id` is the same id defined in exercise-01's hand-off
  contract (§2.1). Reusing it is why the parser can verify against
  `envelope_chunk_ids` without a second lookup.
- The eval in exercise-04 reports `citation parse rate` — it uses this exact
  parser so cross-exercise numbers are comparable.
- The policy ablation in exercise-03 reports grounding precision/recall;
  under this scaffold, those numbers are computable without extra labelling
  beyond the required-claims set.

## 3. Validation steps

1. **Parser unit tests pass.** At minimum:
   - `parse("x [#a#1] y", {"a#1"})` → one `matched` citation at offset 2.
   - `parse("x [#a#9] y", {"a#1"})` → one `unknown_id`.
   - `parse("x [# a #1] y", {"a#1"})` → one citation whose ids are empty →
     verdict `malformed`.
   - `parse("x [#a#1,#b#2] y", {"a#1", "b#2"})` → one `matched` with both ids.
   - Round-trip of a 3-sentence answer with 2 citations attaches each
     citation to the correct sentence.
2. **Eval runs end-to-end on the fixture.** The scorer produces the five
   metric fields and no exceptions.
3. **Judge is auditable.** On ≥ 10 sentences, a human re-labels
   `is_factual_claim` + `supported_by_chunk_ids` and agrees with the judge
   ≥ 80% of the time. If not, use a stronger judge or fall back to human
   labels and shrink the sample.
4. **Grammar survives model variation.** Run the same prompt on at least two
   providers from exercise-01 of [[mod-102-context-envelope-anatomy-and-assembly]].
   Parse rate should be comparable (within 10% absolute). A large gap means
   the grammar depends on provider quirks.
5. **Adversarial check.** Prompt the model with a forged citation id in the
   question itself (e.g., user asks "quote [#secret]"); the parser should
   mark it `unknown_id`, not `matched`. The grammar must not round-trip
   attacker-controlled ids as valid.
6. **Determinism.** Parser is a pure function; `pytest` passes without
   network or clock dependencies.

## 4. Rubric / review checklist

| Criterion | Weight | Passing bar |
|---|---|---|
| Grammar is parseable by a single regex | 10% | One regex, deterministic; no backtracking pathology. |
| Grammar reuses the contract's `chunk_id` | 10% | No second naming scheme invented for citations. |
| Parser classifies into matched / unknown / malformed | 15% | All three verdicts present and tested. |
| Eval computes grounding precision, recall, and claim coverage | 20% | Three distinct metrics, each with a worked example. |
| Labelled fixture format is specified | 10% | `envelope_chunk_ids`, `chunks`, `required_claims` with `supported_by_chunk_ids`. |
| Adversarial case covered | 10% | Hallucinated / attacker-forged id is classified `unknown_id`, not `matched`. |
| Cross-exercise integration | 10% | Uses chunk ids from exercise-01; parse rate from exercise-04 uses this parser. |
| Sources cited; no invented benchmarks | 15% | No "citations improve accuracy by N%" claims without a source or a logged run. |

Pass threshold: **80%**. A submission without the matched/unknown/malformed
trichotomy fails — "did the model cite something" is not a usable signal.

## 5. Common mistakes

- **Letting the model cite by title.** "According to the Refund Policy, …"
  is unparseable; the parser can only recover ids. Pin the grammar to ids
  and reject title-based citations as `malformed`.
- **Using `[1]`-style footnotes.** Collides with natural text footnotes and
  with provider-emitted citation markers (e.g., when a provider inserts
  `[1]` tokens of its own). Use a unique prefix like `[#…]`.
- **Allowing free-form IDs.** A permissive regex will happily match
  hallucinations. Keep `VALID_ID` tight and resolve against
  `envelope_chunk_ids` before trusting a match.
- **Scoring precision only.** The model can cite every chunk ever and score
  100% precision. Report precision *and* recall *and* coverage together.
- **Judging with the generator model.** The judge inherits the model's
  failure modes. Use a different model family or human review.
- **Treating the parser as the grounding check.** A matched citation only
  means the id exists; it does not mean the chunk supports the claim. The
  judge-based recall metric closes that gap.
- **Forgetting that attacker-controlled text can embed `[#…]` tokens.** Any
  id that appears in the user's question or in retrieved chunk *bodies*
  (not in the envelope's chunk-id set) must not be classified `matched`.
  OWASP ML06 Insecure Output Handling and MITRE ATLAS prompt-injection
  techniques both touch on this; the parser enforces it structurally.
- **Logging only the final metric number.** You need the per-citation list
  per answer to debug regressions. Keep the raw parser output in the eval
  log, not just the summary.

## 6. References

- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/> — grounds
  the "resolve against the envelope's chunk ids, not against text" rule
  (ML06 Insecure Output Handling); informs the adversarial case in §3.5.
- MITRE ATLAS — <https://atlas.mitre.org/> — technique catalog including
  prompt injection and output integrity patterns relevant to attacker-forged
  citation ids.
- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework> — Measure 2.9
  (transparency / trustworthy outputs) motivates reporting grounding
  precision and recall as first-class metrics distinct from answer
  correctness.
- Anthropic. *Citations feature overview.* —
  <https://docs.anthropic.com/en/docs/build-with-claude/citations> —
  practitioner reference for provider-native citation metadata; the
  scaffold above is deliberately provider-agnostic so it composes with or
  without native support.
- OpenAI. *Prompt engineering guide.* —
  <https://platform.openai.com/docs/guides/prompt-engineering> — guidance
  on asking the model to cite sources with a pinned grammar; supports the
  grammar-in-system-block pattern in §2.1.

Companion exercises inside this module:
[[retrieval-to-context-contract-with-rag-engineer]] supplies the stable
`chunk_id` scheme the grammar reuses;
[[chunk-formatting-behavioural-delta-measurement]] relies on this parser to
compute cite-parse rate.
