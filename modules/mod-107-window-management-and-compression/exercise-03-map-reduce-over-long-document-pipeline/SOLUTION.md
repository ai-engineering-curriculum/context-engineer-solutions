# exercise-03 — Map-Reduce Over a Long-Document Pipeline — Solution

> Reference solution for `mod-107/exercise-03`. The learner is asked to
> process a document that does not fit in a single prompt by splitting it
> into chunks, applying an operator per chunk (**map**), and combining the
> partial results (**reduce**) — delivering an answer that is faithful to
> the whole document while staying inside a fixed per-call token budget.

## 1. Solution overview

Map-reduce over text is the right pattern when:

- The source is a single long document (or a small set) that will not fit
  into one prompt, even with a long-context model.
- The task decomposes across chunks: summarisation, extraction, scoring,
  classification, or any operator where chunk-level partial answers can be
  merged.
- You want deterministic, inspectable intermediate state (chunk → partial
  answer → merged answer) rather than a single opaque long-context call.

The pattern has four stages and one honest decision point:

1. **Split** the document into chunks that respect structure (sections,
   paragraphs, code blocks), with overlap to avoid losing cross-chunk
   references.
2. **Map**: call the model once per chunk with a prompt that is *the same
   for every chunk* and asks for a structured partial answer.
3. **Reduce**: combine partial answers. For small fan-outs a single
   reduction call works; for large ones use a **tree-reduce** that merges
   pairs until one answer remains.
4. **Audit**: keep every intermediate artifact so the final answer is
   traceable to the chunk(s) that produced it.

The honest decision point is: **should you be using map-reduce at all?**
If the task needs global coherence (e.g., "is this contract internally
consistent?"), chunk-level partial answers lose the signal. Prefer a
long-context single-shot in that case, and use map-reduce for its strength:
extractive, additive, or scoring tasks where partial answers compose.

The deliverable is a runnable pipeline plus a short evaluation that
compares map-reduce against a long-context single-shot on the same
document, so the choice is informed.

## 2. Worked answer / implementation

### 2.1 Design — splitting, overlap, and budgets

Picking chunk size:

- Let `C` be the chunk token budget (prompt + chunk + room for the partial
  answer). A good starting point is `C = (model_max − prompt_overhead −
  answer_target) / 1`.
- Overlap `o` is chosen so that a single sentence cannot be cut in half.
  `o = 10–15% of chunk_size` is a reasonable default; for structured text,
  prefer splitting on structural boundaries (headings, paragraph breaks)
  instead of fixed tokens.
- Keep a **chunk manifest** mapping chunk-id → (char-span, token-count,
  heading-path). Everything downstream references chunk-ids, not raw
  offsets, so traces survive re-chunking.

Budgeting the reduce step:

- With fan-out `k = ceil(doc_tokens / (C − overhead))`, the reduce prompt
  must fit all partial answers. If `k × answer_target > reduce_max`,
  switch to **tree-reduce**: group partials into bundles of size `b`,
  reduce each bundle, then reduce the reduced outputs. Depth is
  `ceil(log_b k)`.

### 2.2 Operators (the map prompt is the same for every chunk)

Three common operators and their map/reduce shapes:

| Operator        | Map prompt returns                         | Reduce prompt                                           |
|-----------------|---------------------------------------------|---------------------------------------------------------|
| Summarise       | Bulleted facts + chunk-id                   | Merge bullets; dedupe near-duplicates; preserve chunk-ids |
| Extract         | List of structured records (with chunk-id)  | Union records; drop exact dupes; reconcile conflicts     |
| Score           | A number + justification                    | Weighted mean (weights = chunk tokens); report variance  |

The map prompt must be **chunk-agnostic** (no "this is chunk 3 of 7")
unless you specifically want the model to reason about position — mentioning
position gives the model an excuse to hedge differently across chunks and
breaks determinism.

### 2.3 Minimal runnable pipeline (`mapreduce.py`)

```python
"""Map-reduce pipeline for long-document tasks.

Deterministic chunker + pluggable operator. Keeps a manifest and every
intermediate artifact for audit.
"""

from __future__ import annotations

import hashlib
import json
import math
from dataclasses import dataclass, field
from pathlib import Path
from typing import Callable


def toklen(s: str) -> int:
    return max(1, len(s) // 4)         # toy; replace with tiktoken/anthropic


@dataclass(frozen=True)
class Chunk:
    chunk_id: str                      # stable hash of (char_start, char_end, text_hash)
    char_start: int
    char_end: int
    text: str
    heading_path: tuple[str, ...]      # ('Introduction', 'Scope')


def split_structured(
    doc: str, headings: list[tuple[str, int]], target_tokens: int, overlap_frac: float = 0.1
) -> list[Chunk]:
    """Split by heading boundaries first, then by token budget within sections.

    `headings` is a pre-parsed list of (heading_text, char_offset).
    """
    chunks: list[Chunk] = []
    overlap = int(target_tokens * overlap_frac)
    boundaries = [h[1] for h in headings] + [len(doc)]
    for i in range(len(boundaries) - 1):
        section_start, section_end = boundaries[i], boundaries[i + 1]
        heading = tuple(h[0] for h in headings[: i + 1])
        section = doc[section_start:section_end]
        cursor = 0
        while cursor < len(section):
            # Consume up to target_tokens worth of characters, backing off to
            # the last paragraph break.
            est_chars = target_tokens * 4
            end = min(len(section), cursor + est_chars)
            if end < len(section):
                nl = section.rfind("\n\n", cursor, end)
                if nl > cursor + est_chars // 2:
                    end = nl
            text = section[cursor:end]
            abs_start, abs_end = section_start + cursor, section_start + end
            h = hashlib.sha256(f"{abs_start}:{abs_end}:{text}".encode()).hexdigest()[:12]
            chunks.append(Chunk(h, abs_start, abs_end, text, heading))
            cursor = end - overlap * 4 if end < len(section) else end
    return chunks


@dataclass
class Artifact:
    chunk_id: str
    partial: dict
    prompt_tokens: int
    answer_tokens: int


def map_phase(
    chunks: list[Chunk], operator_prompt: str, model_call: Callable[[str], str]
) -> list[Artifact]:
    arts: list[Artifact] = []
    for ch in chunks:
        prompt = operator_prompt.format(chunk_id=ch.chunk_id,
                                        heading="/".join(ch.heading_path),
                                        text=ch.text)
        out = model_call(prompt)
        try:
            partial = json.loads(out)
        except json.JSONDecodeError:
            partial = {"error": "parse_fail", "raw": out}
        arts.append(Artifact(ch.chunk_id, partial, toklen(prompt), toklen(out)))
    return arts


def tree_reduce(
    arts: list[Artifact], reduce_prompt: str, model_call: Callable[[str], str],
    bundle_size: int = 8,
) -> dict:
    layer: list[dict] = [a.partial for a in arts]
    depth = 0
    while len(layer) > 1:
        next_layer: list[dict] = []
        for i in range(0, len(layer), bundle_size):
            bundle = layer[i : i + bundle_size]
            prompt = reduce_prompt.format(partials=json.dumps(bundle, ensure_ascii=False))
            out = model_call(prompt)
            try:
                merged = json.loads(out)
            except json.JSONDecodeError:
                merged = {"error": "parse_fail", "raw": out}
            next_layer.append(merged)
        layer = next_layer
        depth += 1
    final = layer[0] if layer else {}
    final["_meta"] = {"reduce_depth": depth, "n_partials": len(arts)}
    return final


def run(
    doc_path: Path, headings: list[tuple[str, int]],
    operator_prompt: str, reduce_prompt: str,
    model_call: Callable[[str], str], chunk_tokens: int = 2000,
) -> dict:
    doc = doc_path.read_text()
    chunks = split_structured(doc, headings, chunk_tokens)
    arts = map_phase(chunks, operator_prompt, model_call)
    merged = tree_reduce(arts, reduce_prompt, model_call)
    return {
        "chunks": [{"chunk_id": c.chunk_id, "span": [c.char_start, c.char_end],
                    "heading": "/".join(c.heading_path), "tokens": toklen(c.text)}
                   for c in chunks],
        "partials": [{"chunk_id": a.chunk_id, "partial": a.partial,
                      "prompt_tokens": a.prompt_tokens,
                      "answer_tokens": a.answer_tokens} for a in arts],
        "final": merged,
    }
```

### 2.4 Operator prompts (summarise example)

```
Map prompt:
<system>
You are summarising a single section of a longer document. Return JSON:
{"facts": [{"text": "...", "chunk_id": "<id>", "heading": "<path>"}]}
Rules: one fact per bullet; verbatim quotes if ≤ 15 words; otherwise paraphrase.
Only use content from the provided section. Do not invent cross-references.
</system>

Section: {heading}
Chunk ID: {chunk_id}

<content>
{text}
</content>
```

```
Reduce prompt:
<system>
You will be given multiple partial fact lists from sections of the same
document. Merge into a single list:
- Drop exact-duplicate facts.
- For near-duplicates, keep the one with the earliest chunk_id in document order.
- Keep every surviving fact's chunk_id so the source is traceable.
- Do not add facts not present in the input.
Return JSON: {"facts": [...]}.
</system>

<partials>
{partials}
</partials>
```

### 2.5 Evaluation — map-reduce vs. long-context single-shot

Build two pipelines on the same document and the same question set:

- **MR**: the §2.3 pipeline.
- **LC**: a single prompt that places the whole document (or as much as
  fits) in context and asks the same question.

On a labelled eval set of 50+ questions grounded in the document, report:

| Metric               | MR          | LC          | Notes                                                   |
|----------------------|-------------|-------------|---------------------------------------------------------|
| Correctness          | f1 / em     | f1 / em     | Same judge; same gold.                                   |
| Coverage             | #chunks cited vs #gold-containing chunks | n/a | MR should cite the right chunks.             |
| Latency (wall)       | fan-out × map_latency + reduce_depth × reduce_latency | single call | MR can parallelise map; LC can't.    |
| Tokens (prompt+out)  | sum across all calls | one call | MR usually higher total tokens; may be cheaper per call. |
| Failure modes        | "chunk op parse-fail" count | "truncation" or "context overflow" | Different failure shapes; log both. |

The point is not to crown one; it is to document which task the learner's
document falls into. Extractive and additive tasks (fact extraction, long-
document summary, per-section scoring) tend to favour MR. Tasks requiring
global coherence (contract consistency, arc-of-narrative questions) tend to
favour LC when it fits.

### 2.6 Determinism and audit

- Chunk boundaries are deterministic from (doc content, chunker config,
  headings). Re-running must produce byte-identical chunks and chunk-ids.
- Model calls are logged with the exact prompt and response; a replay mode
  reads from cache keyed by (chunk-id, prompt-hash).
- The final answer must be reproducible from the stored artifacts without
  calling the model again — the audit trail is the ground truth for
  review.

## 3. Validation steps

1. **Chunker determinism.** Run `split_structured` twice on the same inputs
   and assert the chunk-id tuple is identical. A shift in overlap or
   heading parsing is a silent failure; a test catches it.
2. **Coverage lower bound.** Sum of `chunk.text` lengths (minus overlap)
   must equal `len(doc)` ± overlap. If the chunker drops content, the
   reduce has nothing to merge from that region.
3. **Partial schema check.** Every map output must either parse under the
   operator's schema or be tagged `error: parse_fail`. Parse-fail rate
   above a small threshold (e.g., 2%) is an operator-prompt bug, not a
   model failure.
4. **Traceability.** Every claim in the final answer must carry a
   `chunk_id` that appears in the manifest. A claim without a chunk-id is
   either a reduce hallucination or a bug.
5. **Reduce depth logged.** `_meta.reduce_depth` is persisted. For a 100-
   chunk run with `bundle_size=8`, depth should be 2 (`ceil(log_8 100)`).
   If depth is 0 while fan-out is high, the reduce was truncated.
6. **MR vs LC comparison exists.** On at least one document, both
   pipelines were run and the per-task winner is identified. A map-reduce
   pipeline without this comparison is a "we had this hammer" artifact.
7. **Replay works offline.** With model calls disabled, the pipeline
   reconstructs the final answer from cached artifacts.
8. **Chunk-ids in map prompt are referenced in map output.** The operator
   is expected to echo the chunk-id in each record. Enforce it in the
   schema.

## 4. Rubric / review checklist

Score 0–2 per row; passing ≥ 16/22.

| Dimension                       | 0                                    | 1                                 | 2                                                              |
|---------------------------------|--------------------------------------|-----------------------------------|----------------------------------------------------------------|
| Structural chunking             | Fixed token split only               | Token split with overlap          | Heading-aware with overlap + manifest + stable chunk-ids       |
| Map prompt is chunk-agnostic    | Prompt mentions chunk position       | Mentions index, not neighbours    | No cross-chunk assumptions; same prompt verbatim per chunk     |
| Reduce strategy                 | One-shot reduce, no fallback         | Linear reduce                     | Tree-reduce with explicit bundle size + depth                  |
| Traceability                    | Final answer has no citations        | Some citations                    | Every final claim carries chunk-id traceable to manifest       |
| MR-vs-LC comparison             | Not run                              | Run on one task, no winner stated | Run on labelled set; per-task winner stated with evidence      |
| Determinism                     | Non-deterministic chunking           | Deterministic chunking, loose cache | Deterministic chunking + prompt-hashed cache + replay mode     |
| Failure modes documented        | None listed                          | Parse-fail only                   | Parse-fail + truncation + conflict-resolution path             |
| Operator schema enforced        | Free-form output                     | JSON requested, not validated     | JSON schema validated; parse-fail counted + surfaced           |
| Evaluation includes cost        | Correctness only                     | Correctness + latency             | Correctness + latency + total tokens + failure counts          |
| Honest "when not to use" note   | Missing                              | One-liner                         | Clear §2.5-style criteria linking task shape to pattern choice |
| Governance                      | Not addressed                        | Mentions provenance               | Maps chunk manifest to NIST Govern 1.2 + Measure 2.9           |

## 5. Common mistakes

- **Chunking on pure token count.** Splitting mid-sentence or mid-table
  destroys the local signal. Split on structure, use overlap to catch
  cross-boundary references.
- **Letting the model know its chunk index.** "You are reading chunk 3 of
  7" invites the model to pretend it saw the others and infer global
  structure. Keep the map prompt stateless.
- **Linear reduce with many partials.** A single reduce call over 100
  partials will truncate silently. Tree-reduce scales; a linear reduce
  doesn't.
- **Dropping chunk-ids in the reduce.** The whole point of the pattern is
  traceability. Without chunk-ids, you cannot distinguish "the document
  says X" from "the model inferred X from a bundle."
- **No determinism contract on the chunker.** If the chunker is sensitive
  to timestamps or random seeds, cache keys drift and replay breaks.
- **Comparing MR to LC on the wrong task.** On a global-coherence task,
  MR will look bad; on an extractive task, LC may look wasteful. The
  comparison is only informative when the task is in-scope for both.
- **Ignoring near-duplicates in the reduce.** Overlap is why duplicates
  exist. Dedupe on (text ∧ chunk_id) in the reducer, not by hand after.
- **Treating parse-fail as a model problem.** Parse failures are almost
  always prompt problems (ambiguous schema, example disagreement,
  trailing commentary). Fix the prompt, don't retry with more tokens.
- **Compressing untrusted content in the map step.** Each map call runs
  arbitrary document text through a summariser. A map prompt without
  trust-fencing lets injected instructions survive into the partial.

## 6. References

- NIST AI Risk Management Framework —
  <https://www.nist.gov/itl/ai-risk-management-framework>. **Govern** 1.2
  and **Measure** 2.9 require that outputs be traceable to the artefacts
  they were produced from. The chunk manifest + chunk-ids-in-final-answer
  in §2.3 and §2.6 are the operational version of that requirement.
- OWASP Machine Learning Security Top 10 —
  <https://owasp.org/www-project-machine-learning-security-top-10/>. ML02
  (Data Poisoning) and ML06 (Insecure Output Handling) motivate the
  "trust-fence the chunk in the map prompt" rule in §5 and the
  parse-fail counter in §3.
- MITRE ATLAS — <https://atlas.mitre.org/>. Prompt-injection against
  external content is the attack map-reduce most readily amplifies — each
  chunk is a separate model call, so an attacker needs to poison only one
  section to reach the final answer.
- Liu, Lin, Hewitt et al. *Lost in the Middle…* arXiv:2307.03172. The
  justification for map-reduce when the document would otherwise occupy
  the model's "forgotten middle"; cross-reference
  [[reproduce-lost-in-the-middle-on-one-model]].

Companion exercises:
[[sliding-window-plus-summarisation-ladder]] is the chat analogue of the
reduce step — summaries across *turns* rather than across *chunks*.
[[llmlingua-compression-cost-quality-ablation]] measures an alternative to
chunking: compress-then-single-shot. Compare MR, LC, and compressed-LC on
the same task before picking one.
