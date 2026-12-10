# exercise-03 — Promptfoo Envelope Variant Sweep — Solution

> Reference solution for `mod-108/exercise-03`. The learner uses Promptfoo
> ([promptfoo.dev](https://www.promptfoo.dev/)) to sweep a small set of
> envelope variants against a fixed test set, and uses the output to decide
> which variant to ship.

## 1. Solution overview

Promptfoo is a CLI/YAML-driven eval runner for LLMs. It takes a config
listing:

- `prompts:` — one or more prompt templates,
- `providers:` — one or more model endpoints,
- `tests:` — a list of cases, each with `vars` and `assert` rules,

and runs the cartesian product. The output is a table of pass/fail per
`(prompt × provider × test)` plus a web dashboard. This makes it the right
tool for an **envelope variant sweep**: hold the model and the question set
fixed, vary the envelope, and let pass-rate + latency + cost tell you which
envelope wins.

The exercise asks for a sweep of **envelope variants**, not prompt wording
or model choice. Envelope variants in context-engineering are things like:

- Order (retrieved context before vs. after the question).
- Framing (fenced `<context>` blocks vs. numbered list vs. inline).
- Attribution hints (`[#chunk_id]` tokens present vs. absent — ties back
  to [[citation-scaffold-design-and-eval]]).
- Reinforcement (restating the task above and below the retrieved block).
- Scaffolding (plain context vs. role / guardrail / context / question).

Pick three to five of these and sweep them against one model so you can
read the result as "envelope matters N points on this corpus."

## 2. Worked answer / implementation

### 2.1 Repository layout

```
exercise-03-promptfoo-envelope-variant-sweep/
├── promptfooconfig.yaml
├── prompts/
│   ├── v1_context_first.txt
│   ├── v2_question_first.txt
│   ├── v3_fenced_context.txt
│   ├── v4_cite_required.txt
│   └── v5_role_guardrail_context_question.txt
├── tests.yaml
└── fixtures/
    ├── contexts/      # retrieved_contexts frozen off-process
    └── gold.jsonl     # question, expected substrings, chunk ids
```

Freeze retrieval into `fixtures/contexts/*.md` — one file per qid — so the
variants are the only thing changing between runs.

### 2.2 Envelope variants (`prompts/*.txt`)

All five variants are rendered with the same `{{context}}` and
`{{question}}` variables; the order and framing differ. Shown in full
because the ordering is the point of the experiment.

`v1_context_first.txt` — baseline:

```
You are a helpful assistant answering questions from the given context.

Context:
{{context}}

Question: {{question}}
Answer:
```

`v2_question_first.txt`:

```
You are a helpful assistant answering questions from the given context.

Question: {{question}}

Context:
{{context}}

Answer (using only the context above):
```

`v3_fenced_context.txt` — explicit XML-style fencing, clearer boundary:

```
You are a helpful assistant. Answer only from <context>.

<context>
{{context}}
</context>

Question: {{question}}
Answer:
```

`v4_cite_required.txt` — same as v3 plus a citation grammar:

```
You are a helpful assistant. Answer only from <context>.
After each claim, cite the chunk with `[#chunk_id]`.

<context>
{{context}}
</context>

Question: {{question}}
Answer:
```

`v5_role_guardrail_context_question.txt` — full envelope structure:

```
# Role
You are a support agent answering questions about ACME Corp's policies.

# Rules
- Use only facts from <context>.
- If the context does not answer the question, say "I don't know."
- Cite every claim with `[#chunk_id]`.

<context>
{{context}}
</context>

# Question
{{question}}
```

### 2.3 Test set (`tests.yaml`)

Promptfoo supports asserts of many kinds; the ones that matter for
envelope comparison are deterministic (substring, regex, is-json) with a
single judged assertion for "answer quality" so you can see wording
differences without them dominating the score.

```yaml
# tests.yaml
- vars:
    qid: q_refund_1
    question: "What is the refund window for subscription downgrades?"
    context: file://fixtures/contexts/q_refund_1.md
  assert:
    - type: contains
      value: "30 days"
    - type: not-contains
      value: "I don't know"
    - type: regex
      value: "\\[#[A-Za-z0-9_\\-\\.#:]+\\]"   # at least one citation, for v4/v5
      metric: cites
    - type: llm-rubric
      provider: openai:gpt-4.1-mini
      value: "Answer is concise (≤ 3 sentences) and grounded in the context."
      metric: quality

- vars:
    qid: q_refund_2
    question: "If I downgrade on day 35, am I still eligible?"
    context: file://fixtures/contexts/q_refund_2.md
  assert:
    - type: contains
      value: "no"
    - type: llm-rubric
      provider: openai:gpt-4.1-mini
      value: "Answer explains the 30-day window and concludes no."
      metric: quality
```

Keep the set to 30–50 questions. The sweep multiplies: 5 variants × 1
model × 40 questions = 200 runs. Add a second model later if you need to
confirm the envelope winner generalises.

### 2.4 Promptfoo config (`promptfooconfig.yaml`)

```yaml
# promptfooconfig.yaml
description: Envelope variant sweep on ACME policy corpus

prompts:
  - prompts/v1_context_first.txt
  - prompts/v2_question_first.txt
  - prompts/v3_fenced_context.txt
  - prompts/v4_cite_required.txt
  - prompts/v5_role_guardrail_context_question.txt

providers:
  - id: openai:gpt-4.1-mini
    config:
      temperature: 0
      max_tokens: 512

tests: tests.yaml

defaultTest:
  options:
    # make the sweep comparable across variants
    cache: true
  assert:
    - type: latency
      threshold: 8000
      weight: 0           # observed but not pass/fail

outputPath: results/
```

Pin the model string with its date suffix in a real run
(e.g. `openai:gpt-4.1-mini-2025-04-14`) so re-runs compare like-for-like.
Promptfoo's cache is deterministic and shareable — this is what makes the
sweep cheap to rerun as prompts change.

### 2.5 Running and reading the sweep

```bash
promptfoo eval --config promptfooconfig.yaml
promptfoo view       # opens the local web viewer
promptfoo export csv --output results/sweep.csv
```

The viewer gives per-cell pass/fail; the CSV is what you read for the
summary:

```markdown
# Envelope sweep — ACME policy corpus
- Model: openai:gpt-4.1-mini-2025-04-14, T=0
- N questions: 40

| variant                               | pass_rate | cites_rate | quality | avg_ms |
|--------------------------------------:|:---------:|:----------:|:-------:|:------:|
| v1_context_first                      | 0.82      |   0.00     | 0.71    | 2100   |
| v2_question_first                     | 0.78      |   0.00     | 0.67    | 2080   |
| v3_fenced_context                     | 0.85      |   0.00     | 0.74    | 2050   |
| v4_cite_required                      | 0.87      |   0.91     | 0.80    | 2300   |
| v5_role_guardrail_context_question    | 0.90      |   0.97     | 0.83    | 2400   |

## Decision
- Ship v5. Pass-rate gain over v3 is 5 pts and the citation-present rate
  moved from 0 → 0.97.
- Latency cost: +350 ms per request. Trade acceptable (SLA budget 3s).
- The v2 vs v1 gap (-4 pts) replicates the standard finding that
  question-after-context is weaker on this question shape.

## Next
- Re-run sweep with a second model to confirm v5 wins cross-model.
- Separately eval the citations themselves (see [[citation-scaffold-design-and-eval]]).
```

The written decision is the deliverable; the table is support.

## 3. Validation steps

1. **`promptfoo eval` exits 0** and `results/` contains a JSON file plus
   a CSV. If it exits non-zero, Promptfoo failed to load a prompt or
   variable file — fix before interpreting any numbers.
2. **Prompt-rendering check.** Run `promptfoo eval --filter-first-n 1`
   and inspect the rendered prompts in the viewer. Each variant must
   show the correct ordering and fencing; a typo here means every row
   for that variant is invalid.
3. **Cache determinism.** Re-run with no changes. Pass-rates must be
   byte-identical (temperature 0 + cache on). If not, a `tests.yaml`
   field is reading a non-deterministic value (e.g. `{{now}}`).
4. **Per-question sanity.** Open the viewer and sort by delta between
   v1 and the winning variant. Read the top 5 deltas: the winning
   variant's gains should be plausible (e.g. the citation-required
   variant wins on questions with multi-chunk answers). If the gains
   look random, you may be looking at judge noise, not envelope.
5. **Threshold absolutism check.** If one variant passes on exactly N
   questions and another passes on N+1 because of a substring assert
   on a single word, that is noise — widen or weaken the assert.
6. **Cost + latency surfaced.** The report table must include latency
   and (if available) tokens. A variant that wins 2 pts at 3× latency
   is a different decision than one that wins 2 pts at parity.

## 4. Rubric / review checklist

Score each row 0–2; passing ≥ 10/14.

| Dimension                        | 0                                             | 1                                                | 2                                                                   |
|----------------------------------|-----------------------------------------------|--------------------------------------------------|---------------------------------------------------------------------|
| What is varied is explicit       | Sweep mixes model, wording, and envelope      | Only envelope varies, not documented             | Only envelope varies, and the axis is named (order/framing/etc.)    |
| Variants are meaningfully diff   | Variants differ by whitespace                 | 2–3 variants, limited diversity                  | ≥ 3 distinct envelope dimensions represented across variants        |
| Deterministic assertions dominate| Only LLM-rubric                               | Mix with heavy rubric weight                     | Deterministic asserts primary; rubric used for wording signals only |
| Retrieval frozen                 | Retrieval re-runs per eval                    | Retrieval shared but not committed to fixtures   | Contexts committed to `fixtures/` and referenced via `file://`      |
| Report ends in a decision        | "Here are the numbers"                        | A variant named without rationale                | Named winner + latency/cost trade stated + "next action"            |
| Rerun works                      | `promptfoo eval` not shown                    | Runs but non-deterministic                       | Re-run with cache produces identical pass-rates                     |
| Model + T pinned                 | Not recorded                                  | Model name only                                  | Model string + date suffix + temperature + max_tokens recorded      |

## 5. Common mistakes

- **Sweeping the wrong axis.** Varying the model *or* the question
  wording alongside the envelope leaves you unable to attribute the
  delta to the envelope. One axis per sweep.
- **All-rubric asserts.** Promptfoo supports LLM-as-judge via
  `llm-rubric`. Using *only* rubric asserts turns the sweep into
  "which envelope the judge liked," which has its own noise. Anchor on
  substring/regex asserts and treat rubric metrics as diagnostic.
- **Variant proliferation.** Ten variants on 40 questions is 400 runs
  with no clear reading of "which dimension mattered." Five variants
  chosen to span orthogonal axes beats ten near-duplicates.
- **Forgetting latency and cost.** Promptfoo records both; include them
  in the table or you cannot defend a "ship the slower variant" decision.
- **Retrieval moving mid-sweep.** If the retriever is live, re-running
  an hour later gives different contexts and the numbers do not mean
  "envelope delta." Commit the contexts to the repo.
- **Treating `pass_rate` as the only metric.** Per-assert metrics
  (`cites_rate`, `quality`) break ties and expose the *why*. Promptfoo
  supports multiple named metrics per test; use them.
- **Pasting model output into the write-up.** The viewer URL and the
  CSV are the record; copying answers into the markdown invites
  drift the next time the sweep runs.

## 6. References

- Promptfoo docs — https://www.promptfoo.dev/docs/getting-started —
  canonical config schema, assertion types, and CLI invocations.
- Promptfoo asserts reference —
  https://www.promptfoo.dev/docs/configuration/expected-outputs/ — for
  the `contains`, `regex`, `latency`, and `llm-rubric` types.
- Promptfoo repo — https://github.com/promptfoo/promptfoo — pin the
  version in the report; CLI flags change between majors.
- NIST AI Risk Management Framework —
  https://www.nist.gov/itl/ai-risk-management-framework. The **Manage**
  function frames the "pick one variant, document the trade-off"
  decision shape used in §2.5.
- OWASP Machine Learning Security Top 10 —
  https://owasp.org/www-project-machine-learning-security-top-10/.
  Envelope framing (fenced `<context>`, explicit guardrails as in v5)
  is a mitigation for untrusted-context ingestion; the sweep lets you
  measure whether the framing costs quality.
- MITRE ATLAS — https://atlas.mitre.org/. ATLAS catalogs
  prompt-injection–adjacent techniques; a documented envelope variant
  (v5) with explicit rules is easier to attribute a failure to than
  an ad-hoc prompt.
