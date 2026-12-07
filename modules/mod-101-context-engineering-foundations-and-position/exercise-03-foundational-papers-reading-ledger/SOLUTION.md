# exercise-03 — Foundational Papers Reading Ledger

> Reference solution for `mod-101/exercise-03`. The exercise asks the learner
> to start a durable *reading ledger* of foundational papers for context
> engineering, and to populate it with structured entries — not summaries.
> The ledger is the artifact that carries forward: entries added in later
> modules reuse the same schema.

## 1. Solution overview

A reading ledger for a context engineer answers four questions per paper:

1. **What does it claim?** (One sentence, in the author's framing.)
2. **Why does it matter to context work?** (The context-engineering lever
   it moves — envelope assembly, retrieval, long context, evals, memory,
   tool use, safety.)
3. **What does it change in my next design?** (Operational implication —
   the point of entering it in the ledger.)
4. **What's still open?** (A question I need other papers, evals, or
   production data to answer.)

This solution provides the ledger schema, a worked set of nine canonical
entries that would be in any context engineer's starter ledger, and a rubric
for scoring a learner's own entries.

> **Scope note.** The papers below are cited at claim level only. The
> ledger entries do not restate specific numeric results, since those vary
> by model and benchmark version and are not necessary to use the paper's
> finding in practice. Learners reading a paper *are* expected to record
> the specific result; this solution avoids doing so to prevent stale /
> incorrect numbers propagating.

## 2. Implementation — worked ledger

### 2.1 Schema

Each entry has the following fields:

- **Citation** — authors, year, title, venue if applicable, stable URL
  (arXiv or publisher). No DOI invented; if not known, left out.
- **Lever** — one of: *envelope assembly*, *retrieval*, *long-context /
  attention budget*, *in-context learning*, *reasoning / planning*, *tool
  use*, *memory*, *safety / injection*, *evals*.
- **Claim** — one sentence, paraphrased.
- **Why-for-context** — the mechanism that makes this a context-engineering
  concern, not just a model-research concern.
- **Operational implication** — one concrete behavior this changes in the
  next design or review.
- **Open question** — what this paper doesn't settle and the ledger needs
  another source for.
- **Stance / confidence** — agree / partial / depends, with a one-line
  reason.

### 2.2 Worked entries

---

**L-01 — Brown et al. (2020), "Language Models are Few-Shot Learners."**

- Citation: Brown, T., Mann, B., Ryder, N., et al. *Language Models are
  Few-Shot Learners.* NeurIPS 2020 / arXiv:2005.14165.
- Lever: in-context learning.
- Claim: Sufficiently large autoregressive language models perform tasks
  from a few in-context examples without weight updates.
- Why-for-context: establishes "context as program" — few-shot examples in
  the window are themselves the specification. Everything downstream
  (envelope composition, example curation) inherits from this.
- Operational implication: budget a section of the envelope for exemplars
  on tasks where the output format matters more than the base knowledge.
- Open question: how example *selection* affects behavior at modern scales
  — see L-07 (distraction) and the broader in-context learning literature.
- Stance: agree, foundational.

---

**L-02 — Lewis et al. (2020), "Retrieval-Augmented Generation for
Knowledge-Intensive NLP Tasks."**

- Citation: Lewis, P., Perez, E., Piktus, A., et al. *Retrieval-Augmented
  Generation for Knowledge-Intensive NLP Tasks.* NeurIPS 2020 /
  arXiv:2005.11401.
- Lever: retrieval.
- Claim: combining a dense retriever with a generative model (retrieve
  passages, condition generation on them) improves knowledge-intensive
  tasks over closed-book generation.
- Why-for-context: original name of the pattern that now dominates
  production. Every "put docs in the prompt" system descends from this
  framing.
- Operational implication: treat retrieval *as part of the envelope*, not
  as an upstream data step. Retrieval failures are context failures.
- Open question: how to evaluate retrieval *into* context, not just
  retrieval in isolation — see exercise-08 modules on attribution.
- Stance: agree, foundational.

---

**L-03 — Liu et al. (2023), "Lost in the Middle: How Language Models Use
Long Contexts."**

- Citation: Liu, N., Lin, K., Hewitt, J., et al. *Lost in the Middle: How
  Language Models Use Long Contexts.* TACL 2024 / arXiv:2307.03172.
- Lever: long-context / attention budget.
- Claim: model performance degrades when relevant information sits in the
  middle of a long input, with higher accuracy at the start and end — a U
  shaped positional bias.
- Why-for-context: empirical grounding for *ordering* decisions in
  envelope assembly. "Where" a slot sits is a design choice, not a
  formatting detail.
- Operational implication: put the task instruction and the most-critical
  retrieved passage at either end of the retrieved-content block, not
  buried in the middle. Measure the difference.
- Open question: how much of the finding generalizes to current frontier
  models with longer context windows — treat as "re-measure on your
  current model."
- Stance: agree, with scope — specific magnitudes vary by model/version,
  so use it as a prior, not a formula.

---

**L-04 — Wei et al. (2022), "Chain-of-Thought Prompting Elicits Reasoning
in Large Language Models."**

- Citation: Wei, J., Wang, X., Schuurmans, D., et al. *Chain-of-Thought
  Prompting Elicits Reasoning in Large Language Models.* NeurIPS 2022 /
  arXiv:2201.11903.
- Lever: in-context learning / reasoning.
- Claim: prompting the model to produce intermediate reasoning steps
  before the answer improves performance on multi-step problems.
- Why-for-context: shows the *output shape* the model is asked to produce
  is itself a context lever, not just a formatting choice.
- Operational implication: when designing structured outputs, decide
  explicitly whether to allocate tokens for a reasoning section vs.
  jumping to the final field.
- Open question: when CoT in the prompt is strictly better than a model's
  native "thinking" mode (varies by provider / model).
- Stance: agree, with the caveat that modern reasoning-trained models
  change the trade-off — re-evaluate rather than assume.

---

**L-05 — Yao et al. (2023), "ReAct: Synergizing Reasoning and Acting in
Language Models."**

- Citation: Yao, S., Zhao, J., Yu, D., et al. *ReAct: Synergizing Reasoning
  and Acting in Language Models.* ICLR 2023 / arXiv:2210.03629.
- Lever: tool use / reasoning.
- Claim: interleaving reasoning traces with tool actions outperforms
  reasoning-only or acting-only on multi-step benchmarks.
- Why-for-context: establishes the agent pattern where tool results
  re-enter the context window. Every call iteration *is* a context edit.
- Operational implication: budget for tool-result tokens separately from
  user-input tokens; design compaction policy for long tool traces.
- Open question: how much of the gain is from the pattern vs. from the
  improved tool-following of newer models — re-evaluate.
- Stance: agree, scoped to multi-step tasks.

---

**L-06 — Gao et al. (2023), "Retrieval-Augmented Generation for Large
Language Models: A Survey."**

- Citation: Gao, Y., Xiong, Y., Gao, X., et al. *Retrieval-Augmented
  Generation for Large Language Models: A Survey.* arXiv:2312.10997.
- Lever: retrieval.
- Claim: taxonomy of RAG into *naive*, *advanced* (pre- and post-retrieval
  processing), and *modular* (orchestrated multi-component pipelines).
- Why-for-context: the taxonomy *is* the context-engineering decision
  tree. Where on it you sit determines what the envelope looks like.
- Operational implication: when designing a retrieval system, locate it on
  the taxonomy before writing code — if you're "naive" when the problem
  needs "modular," you'll add components reactively and build a mess.
- Open question: which taxonomy node the specific product belongs on —
  ledger alone can't answer; exercise-05 slot inventory feeds this.
- Stance: agree as a scaffolding; not a protocol.

---

**L-07 — Shi et al. (2023), "Large Language Models Can Be Easily
Distracted by Irrelevant Context."**

- Citation: Shi, F., Chen, X., Misra, K., et al. *Large Language Models
  Can Be Easily Distracted by Irrelevant Context.* ICML 2023 /
  arXiv:2302.00093.
- Lever: envelope assembly / evals.
- Claim: adding plausibly-related-but-irrelevant information to the prompt
  degrades model accuracy on arithmetic and reasoning tasks.
- Why-for-context: direct empirical support for the Anthropic essay's
  "smallest possible high-signal set" heuristic — not just elegance,
  measurable degradation.
- Operational implication: retrieval *precision* matters more than recall
  for reasoning tasks; evaluate "distractor-injected" variants in regression
  evals.
- Open question: how distraction tolerance scales with model generation —
  re-measure on your current model.
- Stance: agree.

---

**L-08 — Press et al. (2023), "Measuring and Narrowing the Compositionality
Gap in Language Models" (Self-Ask).**

- Citation: Press, O., Zhang, M., Min, S., Schmidt, L., Smith, N., Lewis,
  M. *Measuring and Narrowing the Compositionality Gap in Language Models.*
  Findings of EMNLP 2023 / arXiv:2210.03350.
- Lever: reasoning / planning.
- Claim: models often know the components of a multi-hop question but fail
  to compose them; decomposition via *self-ask* (the model asks and
  answers sub-questions in the prompt) narrows the gap.
- Why-for-context: motivates *sub-question slots* inside the envelope,
  not just "the question" and "the context."
- Operational implication: for multi-hop QA systems, allocate envelope
  structure for intermediate sub-questions and sub-answers; use these as
  retrieval queries instead of the raw user question.
- Open question: when the self-ask tax (tokens, latency) beats the
  accuracy win at scale.
- Stance: agree, scoped to multi-hop tasks.

---

**L-09 — Greg Kamradt, "Needle in a Haystack" (benchmark, not peer
reviewed).**

- Citation: Kamradt, G. *Needle in a Haystack — Pressure Testing LLMs.*
  Repo + public write-up.
  URL: `https://github.com/gkamradt/LLMTest_NeedleInAHaystack` (confirm
  this is still the canonical repo when adding to a shared ledger; the
  benchmark has been widely reproduced across forks).
- Lever: long-context / evals.
- Claim: evaluates whether a model can retrieve a planted "needle" fact at
  arbitrary depths in a long context — exposes the practical difference
  between advertised context length and usable context length.
- Why-for-context: canonical pre-ship test to run against a model + prompt
  shape before trusting a long-context design.
- Operational implication: run this against your envelope *as it would be
  assembled in production*, with your retrieval ordering, not a synthetic
  flat string. Set a pass bar before enabling long-context features.
- Open question: whether passing needle-in-haystack generalizes to
  reasoning-over-haystack — it does not, consistently.
- Stance: agree as a lower bound; failing it is disqualifying, passing it
  is insufficient.

---

### 2.3 Suggested growth plan

A ledger is useful only if it grows. Recommend one entry per week in the
first quarter, slowing to one per month. Candidates to add next:

- Memory for agents (a current survey; cite when selected).
- Prompt caching mechanics (provider docs; see exercise-04 for which to
  bootstrap).
- Prompt-injection taxonomies cross-referenced with MITRE ATLAS and OWASP
  ML Top 10.
- Structured output / constrained decoding literature.
- Evaluation frameworks for faithfulness and attribution.

Each new entry uses the same schema.

## 3. Validation steps

A learner's ledger is "done" when:

1. **At least 8 entries** are populated and each fills all seven schema
   fields — no "TBD," no empty stance.
2. **Levers are diverse.** At least five of the nine levers listed in the
   schema are represented. A ledger entirely about retrieval fails this
   check.
3. **Operational implications are concrete.** Each entry ends with a
   behavior change tied to a named artifact (eval, assembly code,
   retrieval contract, review step).
4. **Open questions are real questions.** "Is this good?" fails. "Does
   this still hold at 1M-token windows?" passes.
5. **Citations are stable and non-invented.** arXiv IDs, publisher URLs,
   or GitHub repos only. Blog posts are permitted but marked as such.
6. **Numerics not invented.** If a specific percentage, benchmark number,
   or model version isn't verified, it's either paraphrased qualitatively
   or flagged with a `TODO:verify` comment that names the source the
   learner still has to confirm.

## 4. Rubric or review checklist

Score each entry on a 0–2 scale on each dimension; max 10 per entry.

| Dimension                    | 0                               | 1                                        | 2                                                      |
|------------------------------|---------------------------------|------------------------------------------|--------------------------------------------------------|
| Citation                     | Missing / wrong                 | Correct but incomplete                   | Stable URL + authors + venue                           |
| Claim                        | Restates abstract               | Accurate but lossy                       | Accurate, preserves qualifiers, one sentence           |
| Why-for-context              | Generic ("it's useful")         | Names a context lever                    | Names a lever *and* the mechanism                      |
| Operational implication      | Aspirational                    | Behavioral but vague                     | Change to a named artifact / review step               |
| Open question / confidence   | Missing or softballed           | Present but not falsifiable              | Specific, falsifiable, routes to another entry or eval |

Pass threshold: ≥7/10 per entry on average; ≥8 entries; ≥5 distinct
levers covered.

## 5. Common mistakes

- **Summaries instead of ledger entries.** Learners paste abstracts. The
  ledger is useless without the operational implication column.
- **Citation bloat.** 40 papers at depth-0. Prefer 8 well-worked entries
  to 40 shallow ones; the ledger is a working tool.
- **Monoculture.** Everything is a RAG paper. The role spans retrieval,
  long context, memory, tools, safety, and evals — the ledger should
  too.
- **Numeric invention.** "This paper showed a 37% accuracy gain." Unless
  the learner verified that number in the paper for a specific setting,
  it should be removed or qualified. Mark uncertain claims with a
  `TODO:verify` comment that names the specific source to confirm.
- **Confusing benchmark with proof.** Especially for needle-in-a-haystack
  — passing it is a lower bound, not evidence the long-context design
  works end to end.
- **Dead ledger.** No "open question" column. The ledger stops growing
  because nothing points to the next entry.

## 6. References

Primary entries are cited inline in §2.2. Framework references that
contextualize the reading program:

- OWASP Machine Learning Security Top 10 —
  `https://owasp.org/www-project-machine-learning-security-top-10/` —
  seed source for the *safety / injection* lever as the ledger grows.
- MITRE ATLAS — `https://atlas.mitre.org/` — adversary-technique
  catalog cross-referenced from *safety / injection* entries.
- NIST AI Risk Management Framework —
  `https://www.nist.gov/itl/ai-risk-management-framework` — used when
  translating a ledger entry's "operational implication" into governance
  language for cross-functional review.
- Anthropic. *Effective context engineering for AI agents.* —
  `https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents`
  — the essay from exercise-01 serves as the practitioner frame many
  ledger entries are read against.
