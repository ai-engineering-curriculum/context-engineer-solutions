# Exercise 03 — DSPy Signature-Based Assembly Rewrite — Solution

## 1. Solution overview

Exercise 02 built the assembler by hand: Pydantic defined the slots, Jinja rendered the system block, and a Python function stitched the envelope together. That design is *explicit* — every byte in the prompt is in version control.

DSPy inverts the balance. A **Signature** declares *what* the call does (typed inputs → typed outputs with natural-language descriptions); a **Module** declares *how* (the prompting strategy: `Predict`, `ChainOfThought`, `ReAct`); the DSPy compiler decides *what the prompt actually looks like*. The engineer stops owning the string and starts owning the contract.

This exercise rewrites the Exercise 02 assembler as a DSPy program. The focus is the **contract shift**:

- Where did the "template" go? (Into the DSPy adapter — gone from your repo.)
- Where does typing live? (On the Signature's `InputField` / `OutputField` annotations.)
- What do you lose? (Byte-level control of the prompt string, stable snapshots across DSPy versions.)
- What do you gain? (A compile-able program: `MIPROv2`, `BootstrapFewShot`, etc. can learn demos/instructions for you; swapping providers is a one-line config change.)

The solution shows the before/after side-by-side so the learner can see exactly which artifacts disappear.

## 2. Worked answer / implementation

### 2.1 Dependencies

```
dspy>=2.5
pydantic>=2.6
pytest>=8
```

DSPy ships its own LM configuration layer that wraps provider SDKs; you typically do not install `openai` / `anthropic` directly for DSPy-only work.

### 2.2 Signature — what the call does

```python
# program/signatures.py
from __future__ import annotations

from typing import List, Literal
import dspy
from pydantic import BaseModel, Field


class RetrievedChunk(BaseModel):
    source_id: str
    text: str = Field(..., max_length=4_000)
    score: float = Field(..., ge=0.0, le=1.0)


class AnswerWithCitations(BaseModel):
    answer: str = Field(..., description="The answer to the user's question.")
    cited_source_ids: List[str] = Field(
        default_factory=list,
        description="source_id values from retrieved context actually used in the answer.",
    )
    confidence: Literal["low", "medium", "high"]


class AnswerFromRetrieval(dspy.Signature):
    """Answer the user's question using ONLY the retrieved context. Cite sources by source_id.
    If the retrieved context does not contain the answer, say so and return an empty cited_source_ids list."""

    question: str = dspy.InputField(desc="The user's natural-language question.")
    retrieved: List[RetrievedChunk] = dspy.InputField(
        desc="Ranked retrieved chunks. Higher score means more relevant."
    )
    tools_available: List[str] = dspy.InputField(
        desc="Names of tools the downstream system may call; informational only."
    )
    result: AnswerWithCitations = dspy.OutputField(
        desc="Structured answer with explicit source citations."
    )
```

What changed from Exercise 02:

- **No Jinja template.** The docstring + `desc` strings on fields *are* the prompt specification.
- **No handwritten "Response rules" block.** The rule ("cite sources; say so if you can't answer") lives in the Signature docstring.
- **Typed output.** `AnswerWithCitations` is a Pydantic model; DSPy's typed adapter will enforce shape at parse time.

### 2.3 Module — the prompting strategy

```python
# program/module.py
import dspy

from .signatures import AnswerFromRetrieval


class CitedAnswerer(dspy.Module):
    """One-shot structured answerer with chain-of-thought.
    Swap to dspy.Predict for a lower-latency variant, or dspy.ReAct for tool use."""

    def __init__(self) -> None:
        super().__init__()
        self.answer = dspy.ChainOfThought(AnswerFromRetrieval)

    def forward(self, question, retrieved, tools_available):
        return self.answer(
            question=question,
            retrieved=retrieved,
            tools_available=tools_available,
        )
```

`ChainOfThought` is the only line in the whole program that decides *how* the model is prompted. Swapping it to `dspy.Predict` removes the rationale step without touching the Signature; swapping to `dspy.ReAct` wires in a tool loop.

### 2.4 Wiring + example call

```python
# program/run.py
import dspy

from .module import CitedAnswerer
from .signatures import RetrievedChunk


def configure(model: str = "openai/gpt-4o-mini") -> None:
    dspy.configure(lm=dspy.LM(model, temperature=0.2, max_tokens=400))


def ask(question: str, chunks: list[dict]) -> dict:
    retrieved = [RetrievedChunk(**c) for c in chunks]
    program = CitedAnswerer()
    pred = program(
        question=question,
        retrieved=retrieved,
        tools_available=["lookup_order"],
    )
    return pred.result.model_dump()


if __name__ == "__main__":
    configure()
    out = ask(
        "Where is order 42?",
        chunks=[{"source_id": "kb-7", "text": "Order 42 shipped on 2026-12-01.", "score": 0.91}],
    )
    print(out)
```

### 2.5 Side-by-side: what moved, what went away

| Artifact in Exercise 02 | Equivalent in DSPy | Notes |
|---|---|---|
| `envelope.j2` Jinja template | Signature docstring + `desc` strings | The DSPy adapter renders the actual envelope at call time. Not pinned in your repo. |
| `render_system()` with `StrictUndefined` | DSPy typed adapter | Missing fields raise at Signature instantiation, not render. |
| `AssemblyRequest` Pydantic model | Signature's `InputField`s (typed) | Pydantic models on fields still work and are validated. |
| `Envelope` output object | `dspy.Prediction` with typed `result` | `result` is a Pydantic model; parsed from LM output by DSPy. |
| Response-rules block ("cite sources, say so if you can't") | Signature docstring | Behavioral rules move into the Signature description. |
| Snapshot test on rendered system block | Snapshot test on `pred.result.model_dump_json()` **plus** a pinned DSPy version | DSPy upgrades can change the emitted prompt; you can no longer snapshot bytes-of-prompt safely. Snapshot the *output*, not the *envelope*. |
| Manual tool catalog | `dspy.Tool` + `dspy.ReAct` (if you want tool calls) | Here we only pass tool names as informational input; actual tool calling requires `ReAct`. |

### 2.6 Compilation — what you unlock

The payoff for giving up byte-level prompt control is compilation. A short demo:

```python
# program/compile.py
import dspy

from .module import CitedAnswerer
from .signatures import RetrievedChunk


def exact_match(example, pred, trace=None) -> bool:
    return pred.result.answer.strip().lower() == example.gold_answer.strip().lower()


def compile_program(trainset):
    optimizer = dspy.BootstrapFewShot(metric=exact_match, max_bootstrapped_demos=4)
    student = CitedAnswerer()
    return optimizer.compile(student=student, trainset=trainset)
```

`trainset` is a list of `dspy.Example(question=..., retrieved=..., tools_available=..., gold_answer=...)`. The optimizer generates few-shot demos automatically; you commit the compiled program (or its saved state via `program.save("...json")`), not the prompt.

## 3. Validation steps

1. **Static checks.**
   - `python -c "from program.signatures import AnswerFromRetrieval; print(AnswerFromRetrieval.signature)"` prints the declared signature. No errors on import means the typed fields are wired correctly.
   - `mypy program/` (strict) passes.

2. **Smoke test with a stub LM.** DSPy lets you install a dummy LM for tests so unit tests do not require network or API keys:

   ```python
   # tests/test_module.py
   import dspy
   from program.module import CitedAnswerer
   from program.signatures import RetrievedChunk

   def test_cited_answerer_runs_with_stub_lm():
       dspy.configure(lm=dspy.LM("openai/gpt-4o-mini", api_base="http://unused", api_key="unused"))
       # Use dspy.utils.DummyLM or monkeypatch LM calls with canned outputs.
       # ...
   ```

   The point is: the test exercises Signature → Module → typed output parsing without hitting a real provider.

3. **Typed-output enforcement test.** Feed the module a canned LM response that violates the `AnswerWithCitations` schema (e.g., `confidence: "very high"`). DSPy's typed adapter should either retry (bounded) or raise. The test asserts the raise and inspects the failure mode.

4. **Snapshot the output contract, not the prompt.** Commit a `tests/fixtures/output_snapshot.json`. Changes to the Signature docstring, the module's prompting strategy, or DSPy itself are expected to shift the prompt bytes but must not shift the *shape* of `pred.result`.

5. **Pin DSPy.** `dspy == <exact-version>` in requirements. Document the exact version used at compile time; re-compiling after upgrading DSPy is treated as a code change.

## 4. Rubric / review checklist

| Criterion | Weight | Passing bar |
|---|---|---|
| Signature declares typed inputs and a typed Pydantic output | 15% | Every `InputField` has a `desc`; `OutputField` is a Pydantic model, not a string. |
| Behavioral rules live in the Signature docstring, not in a Python prompt-string literal | 10% | No `f"You are..."` literals in the module code. |
| Module composes one strategy (`Predict` / `ChainOfThought` / `ReAct`) | 10% | Strategy choice is justified in a 1-2 line comment above the module class. |
| DSPy LM is configured centrally, not inline | 10% | `dspy.configure(lm=...)` once in a `configure()` function or app setup; no `dspy.LM(...)` calls scattered through module code. |
| Side-by-side mapping (DSPy vs. hand-rolled assembler) | 15% | Table from §2.5 (or equivalent) answers "what went away and where did it go." |
| Snapshot/golden strategy is correct for DSPy | 15% | Snapshot is on the **output** object (`pred.result`), not on the rendered prompt bytes. DSPy version is pinned. |
| Typed-output enforcement test | 10% | At least one test shows that malformed LM output surfaces as a typed failure, not silent wrong data. |
| Compilation path is at least sketched | 15% | A `compile.py` or equivalent shows `BootstrapFewShot` or `MIPROv2` with a metric; does not need to be run to pass. |

Threshold: **80%** to pass. Below 65% is a re-do — if the DSPy module still contains handwritten prompt strings or ignores typed outputs, the whole point of the rewrite is missed.

## 5. Common mistakes

- Treating `dspy.Predict` as a "prompt template." It is a *module*, not a template; its prompt is produced by the adapter at call time.
- Writing a long natural-language instruction inside the module's `forward()` ("Here is the user's question: {question}..."). All instruction lives in the Signature docstring and field `desc`s.
- Returning a raw string from `OutputField` and then re-parsing it with Pydantic manually. Let DSPy do it by typing the output field as a Pydantic model.
- Snapshotting the bytes of the DSPy-rendered prompt. Those bytes are not part of your contract; they can change when you upgrade DSPy.
- Pinning DSPy to `>=X.Y` instead of `==X.Y.Z` on a compiled program. Compilation output is version-specific.
- Forgetting that `ChainOfThought` adds a rationale field to the output; downstream code that expects only `result` must either ignore the rationale or explicitly log it.
- Calling the LM directly inside tests. Use a stub LM so tests are deterministic and offline.

## 6. References

- DSPy project — <https://github.com/stanfordnlp/dspy> (Signatures, Modules, optimizers).
- DSPy documentation — <https://dspy.ai/> (typed Signatures, `dspy.LM` configuration, `BootstrapFewShot`, `MIPROv2`).
- Pydantic v2 — <https://docs.pydantic.dev/latest/> (typed output enforcement).
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework>. DSPy compilation outputs are an artifact that **Manage** and **Measure** functions must track: pin the version, commit the compiled program, treat optimizer re-runs as model changes.
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>. Even with DSPy owning the envelope, retrieved context must still be fenced (handled here by passing `retrieved` as structured `RetrievedChunk` objects, each carrying its `source_id`).
- MITRE ATLAS — <https://atlas.mitre.org/>. Techniques against prompt engineering apply to the *compiled* DSPy prompt just as they do to a handwritten one; adversarial testing is not optional because the framework hid the bytes.
