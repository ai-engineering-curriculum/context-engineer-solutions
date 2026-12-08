# exercise-01 — Read Anthropic Context Engineering Essay And Annotate

> Reference solution for `mod-101/exercise-01`. The exercise asks the learner to
> read Anthropic's essay **"Effective context engineering for AI agents"** and
> produce structured annotations that a context engineer could use to shape
> their own practice.

## 1. Solution overview

The deliverable is a short annotation document (not a summary) tied to the
essay. A good annotation does three things:

1. Captures the **claim** the essay makes, in the author's own framing, so it
   can be checked later against evidence.
2. Marks the learner's **stance** — agree / disagree / depends — with a one
   line reason that could be falsified.
3. Produces at least one **translation** per claim: "what this would change in
   the next agent I design or review."

This solution demonstrates the format with eight canonical claims from the
essay, then provides the rubric a reviewer uses to grade a learner's
submission.

Reference URL for the essay:
`https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents`

Everything attributed below is paraphrased from that essay. Where a number or
specific internal-anthropic example would otherwise need to be invented, the
annotation stays at the level of qualitative claims that the essay itself
makes.

## 2. Implementation — worked annotation

Format per row:

- **Claim** — the essay's position, paraphrased.
- **Why it matters** — the downstream failure mode it's trying to prevent.
- **Stance** — agree / partial / disagree, plus a falsifiable reason.
- **Translation** — the single behavior this changes in my next build.

---

### Claim 1 — Context engineering supersedes prompt engineering as the primary discipline for agent work

- **Why it matters.** Prompt engineering frames the job as "write a good
  instruction string." Agents assemble prompts from retrieval, memory, tool
  results, and prior turns, so the engineering surface is the entire set of
  tokens that arrive at the model each step — not just the author-controlled
  prefix.
- **Stance.** Agree, with a scope note. For single-turn classifiers the
  distinction mostly collapses; for anything that loops with tools or
  retrieval, the essay's reframing is load-bearing.
- **Translation.** When reviewing a design doc, ask for the *context
  assembly* pipeline (what gets concatenated, in what order, from which
  sources), not just the prompt template.

### Claim 2 — Context is a finite resource with diminishing returns ("context rot")

- **Why it matters.** Teams default to "if the model is wrong, add more to
  the prompt." The essay warns that past a certain point more tokens
  degrade, not improve, behavior — attention spreads thinner and recall over
  the full window weakens.
- **Stance.** Agree. The mechanism is independently reported in the
  long-context literature (see exercise-03 ledger: "Lost in the Middle",
  needle-in-a-haystack evaluations).
- **Translation.** Every new slot I add to the envelope has to displace
  something or justify the marginal tokens on an eval, not just "seem
  useful."

### Claim 3 — Aim for the smallest possible set of high-signal tokens

- **Why it matters.** This is the essay's north-star heuristic. It reframes
  "good context" from *completeness* to *signal density*.
- **Stance.** Agree as a default, with a caveat: for safety-critical
  instructions (refusal rules, PII handling), redundancy is cheap insurance
  and should not be minimized away.
- **Translation.** Treat each context slot as if it had a token budget line
  item; track removals, not just additions.

### Claim 4 — System prompts should sit at the right "altitude"

- **Why it matters.** Too specific (hard-coded if/else ladders) and the
  prompt breaks at every new edge case. Too vague ("be helpful and
  accurate") and the model has nothing concrete to ground on. The essay
  advocates for an intermediate level: clear principles, concrete
  operational boundaries, minimal procedural detail.
- **Stance.** Agree, but note this is the hardest claim to operationalize —
  altitude is judged by eval, not by inspection.
- **Translation.** Pair every system-prompt change with at least one eval
  that would catch the next edge case drifting out of scope.

### Claim 5 — Tools should be minimal, orthogonal, and robustly named

- **Why it matters.** Overlapping or near-duplicate tools produce ambiguous
  tool-selection signal; vague tool names/descriptions push the model into
  guessing. The essay frames tools as part of the context (their
  descriptions are tokens that shape behavior).
- **Stance.** Agree. This generalizes to MCP servers: exporting ten
  near-identical "search" tools is a context-engineering regression.
- **Translation.** In tool catalogs, run a pairwise "can a human tell these
  apart from name + description alone?" check before shipping.

### Claim 6 — Few-shot examples should be diverse and canonical, not exhaustive

- **Why it matters.** Learners overfit to "paste the five most recent
  support tickets." The essay argues examples should *span* the behavior
  surface, and each example should be a model of the ideal response, not
  a historical artifact.
- **Stance.** Agree. The evidence base for in-context learning is well
  established; curation beats volume in all reported settings.
- **Translation.** Maintain a small, intentionally-curated example bank;
  don't auto-sample from logs without review.

### Claim 7 — Prefer just-in-time retrieval over pre-loading everything

- **Why it matters.** Pre-loading large knowledge dumps burns window and
  pays for context rot. Just-in-time retrieval (the agent asks for what it
  needs, when it needs it) keeps the window small and the signal local.
- **Stance.** Agree for broad knowledge bases. Pre-loading is still correct
  for small, always-relevant context (role, non-negotiable policies).
- **Translation.** Default retrieval mode is "agent-initiated" (tool call);
  only elevate a document to "always-on" with explicit justification.

### Claim 8 — Long-horizon agents need compaction, structured notes, and sub-agent context isolation

- **Why it matters.** Any agent that runs for many turns will overflow its
  window if nothing is dropped. The essay names three complementary
  techniques: *compaction* (summarize older turns), *structured
  note-taking* (write intermediate state out of the window), *sub-agents*
  (delegate so the parent never sees the child's trace).
- **Stance.** Agree. These three together are the architectural pattern for
  "agent that outlives a single context window."
- **Translation.** For any agent planned to run >~20 steps, choose one of
  the three up front. Don't retrofit after you hit the window ceiling.

---

## 3. Validation steps

A learner's annotation is "done" when all of these pass:

1. **Coverage.** At least 6 distinct claims from the essay are annotated.
   Claims are not just the section headings — if a section contains two
   distinct arguments, each gets its own row.
2. **Faithfulness.** Each paraphrase can be mapped back to a passage in the
   essay (reviewer spot-checks 2–3 rows). No claim is invented, inflated, or
   stripped of a qualifier the essay included.
3. **Stance.** Every row carries a stance, *and* the stance has a reason that
   could in principle be checked (an eval, a paper, a prior incident) — not
   just "I like it."
4. **Translation.** Every row ends with a concrete, behavioral change. "I
   will think about X more" fails; "I will add X to my design checklist"
   passes.
5. **No invented numbers.** If the essay doesn't quantify a claim, the
   annotation doesn't either.

## 4. Rubric or review checklist

Score each row on a 0–2 scale on each dimension; max 10 points per row.

| Dimension      | 0                              | 1                                 | 2                                                   |
|----------------|--------------------------------|-----------------------------------|-----------------------------------------------------|
| Paraphrase     | Misreads or rewrites the claim | Accurate but lossy                | Accurate and preserves qualifiers                   |
| Why-it-matters | Missing                        | Generic ("it's useful")           | Names the specific failure mode prevented           |
| Stance         | Missing or unfalsifiable       | Present but reason is restated    | Reason references an eval, paper, or prior incident |
| Translation    | Aspirational                   | Behavioral but vague              | Concrete change to a named artifact or review step  |
| Scoping        | Overclaims / universalizes     | Partial scope note                | States where the claim does *and* doesn't apply     |

Pass threshold: ≥7/10 on each annotated row, ≥6 rows total.

## 5. Common mistakes

- **Summary instead of annotation.** Learner restates the essay in order
  without adding a stance or translation. The point of the exercise is to
  *pressure-test* the essay, not to mirror it.
- **Universal agreement.** If every stance is "agree," the learner hasn't
  found the essay's edges. Reviewers should push back and ask for at least
  one "partial" or "depends."
- **Inventing metrics.** "Context rot kicks in around 40k tokens." The
  essay does not commit to a specific threshold and the learner shouldn't
  either. Flag such claims with a `TODO:verify` comment instead, pointing
  at the specific source that would be needed to ground the number.
- **Treating tools and retrieval as separate topics from context.** A
  frequent miss: the essay's framing is that *tools, retrieval results,
  memory, and system prompt are all context*. Annotations that treat them
  as adjacent concerns miss the thesis.
- **Translation by exhortation.** "I'll be more disciplined about context."
  Fails the rubric — no named artifact or review step changes.

## 6. References

- Anthropic. *Effective context engineering for AI agents.* Anthropic
  Engineering blog.
  `https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents`
- Downstream alignment with industry risk frameworks:
  - OWASP Machine Learning Security Top 10 —
    `https://owasp.org/www-project-machine-learning-security-top-10/` —
    (relevant when annotating claims about tool exposure and retrieval
    boundaries).
  - MITRE ATLAS — `https://atlas.mitre.org/` — (relevant when annotating
    claims about untrusted content being pulled into context).
  - NIST AI RMF — `https://www.nist.gov/itl/ai-risk-management-framework` —
    (relevant when translating "altitude" claims into governance language
    for cross-functional review).

Companion exercises in this module (exercise-03 reading ledger,
exercise-05 slot inventory) consume the translations produced here.
