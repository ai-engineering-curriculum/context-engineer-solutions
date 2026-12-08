# Exercise 01 — Cross-Provider Envelope Shape Walkthrough — Solution

## 1. Solution overview

The envelope is the structured payload a context engineer hands to a model provider on every call. Providers converge on the same conceptual slots (system guidance, conversation turns, tool catalog, structured-output schema, caching hints, generation controls) but disagree on where those slots live inside the JSON body and how each one is named.

This walkthrough:

- Names the slots explicitly, provider-agnostically.
- Shows the same conversational turn serialized three ways — OpenAI Chat Completions, Anthropic Messages, Google Gemini `generateContent`.
- Maps every slot to its home in each shape so an engineer can port an envelope without re-deriving the wiring each time.
- Flags the places where "looks the same" is wrong (system message handling, image parts, tool-result turns, cache markers).

The goal is a **mental lookup table**, not a universal abstraction layer: when a bug or regression shows up in production, the engineer must be able to open any one provider's request body and point at each slot without guessing.

## 2. Worked answer / implementation

### 2.1 Provider-agnostic envelope slots

| Slot | Purpose |
|---|---|
| `system_guidance` | Persistent instructions, persona, policy. Not a user turn. |
| `conversation_turns` | Ordered user/assistant turns, including tool-result turns. |
| `tool_catalog` | Function/tool declarations the model may call. |
| `tool_choice` | Forced, auto, or disabled tool selection policy. |
| `structured_output` | JSON schema / response-format constraint on the final answer. |
| `attachments` | Non-text parts: images, audio, documents, inline data. |
| `cache_markers` | Hints telling the provider which prefix is cache-eligible. |
| `generation_controls` | Model id, temperature, max tokens, stop sequences, top-p. |
| `safety_controls` | Provider-specific safety / harm-category settings. |
| `metadata` | Request ids, user ids, trace tags for observability. |

### 2.2 The same call, three shapes

The scenario: a support assistant with one tool (`lookup_order`), a system prompt, one user message, and a JSON-mode final answer.

**OpenAI Chat Completions** (`POST /v1/chat/completions`):

```json
{
  "model": "gpt-4o-mini",
  "messages": [
    {"role": "system", "content": "You are a terse support agent."},
    {"role": "user", "content": "Where is order 42?"}
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "lookup_order",
        "description": "Return status for an order id.",
        "parameters": {
          "type": "object",
          "properties": {"order_id": {"type": "string"}},
          "required": ["order_id"]
        }
      }
    }
  ],
  "tool_choice": "auto",
  "response_format": {
    "type": "json_schema",
    "json_schema": {
      "name": "OrderStatus",
      "schema": {
        "type": "object",
        "properties": {
          "order_id": {"type": "string"},
          "status":   {"type": "string"}
        },
        "required": ["order_id", "status"],
        "additionalProperties": false
      },
      "strict": true
    }
  },
  "temperature": 0.2,
  "max_tokens": 400,
  "user": "trace-abc123"
}
```

**Anthropic Messages** (`POST /v1/messages`):

```json
{
  "model": "claude-sonnet-4-5",
  "system": "You are a terse support agent.",
  "messages": [
    {"role": "user", "content": [{"type": "text", "text": "Where is order 42?"}]}
  ],
  "tools": [
    {
      "name": "lookup_order",
      "description": "Return status for an order id.",
      "input_schema": {
        "type": "object",
        "properties": {"order_id": {"type": "string"}},
        "required": ["order_id"]
      }
    }
  ],
  "tool_choice": {"type": "auto"},
  "temperature": 0.2,
  "max_tokens": 400,
  "metadata": {"user_id": "trace-abc123"}
}
```

Notes on Anthropic shape:

- `system` is a **top-level field**, not a message role.
- Every message `content` is an array of typed parts (`text`, `image`, `tool_use`, `tool_result`), even when there is only one text part.
- Structured JSON output is typically enforced by declaring a single tool and setting `tool_choice: {"type": "tool", "name": "..."}`, or by validating the model's returned JSON client-side — Anthropic does not expose a `response_format` field in the public Messages API.
- Cache markers are expressed as `"cache_control": {"type": "ephemeral"}` on the content part that ends the cacheable prefix.

**Google Gemini** (`POST /v1beta/models/{model}:generateContent`):

```json
{
  "systemInstruction": {
    "parts": [{"text": "You are a terse support agent."}]
  },
  "contents": [
    {"role": "user", "parts": [{"text": "Where is order 42?"}]}
  ],
  "tools": [
    {
      "functionDeclarations": [
        {
          "name": "lookup_order",
          "description": "Return status for an order id.",
          "parameters": {
            "type": "OBJECT",
            "properties": {"order_id": {"type": "STRING"}},
            "required": ["order_id"]
          }
        }
      ]
    }
  ],
  "toolConfig": {"functionCallingConfig": {"mode": "AUTO"}},
  "generationConfig": {
    "temperature": 0.2,
    "maxOutputTokens": 400,
    "responseMimeType": "application/json",
    "responseSchema": {
      "type": "OBJECT",
      "properties": {
        "order_id": {"type": "STRING"},
        "status":   {"type": "STRING"}
      },
      "required": ["order_id", "status"]
    }
  }
}
```

Notes on Gemini shape:

- Roles are `user` / `model` (not `assistant`).
- Every turn has `parts`, and parts are typed (`text`, `inlineData`, `fileData`, `functionCall`, `functionResponse`).
- Schema type names are uppercase (`OBJECT`, `STRING`).
- Generation controls live inside `generationConfig`, not at the top level.

### 2.3 Cross-provider mapping

| Slot | OpenAI | Anthropic | Google Gemini |
|---|---|---|---|
| `system_guidance` | `messages[0]` with `role: "system"` | Top-level `system` string or array of blocks | Top-level `systemInstruction.parts[]` |
| `conversation_turns` | `messages[]`, roles `user`/`assistant`/`tool` | `messages[]`, roles `user`/`assistant`; content is typed parts | `contents[]`, roles `user`/`model`; typed parts |
| `tool_catalog` | `tools[].function` (JSON Schema `parameters`) | `tools[]` with `input_schema` | `tools[].functionDeclarations[]` with `parameters` |
| `tool_choice` | `tool_choice` ("auto"\|"none"\|"required"\|named) | `tool_choice: {"type": "auto"\|"any"\|"tool"}` | `toolConfig.functionCallingConfig.mode` |
| `structured_output` | `response_format` (`json_object` or `json_schema`) | Enforced via a tool + `tool_choice`, or client-side validation | `generationConfig.responseMimeType` + `responseSchema` |
| `attachments` (image) | `content` part `{type:"image_url", image_url:{...}}` | `content` part `{type:"image", source:{...}}` | `parts[].inlineData` or `parts[].fileData` |
| `tool_result` turns | `role: "tool"` message with matching `tool_call_id` | `role: "user"` message with `content: [{type:"tool_result", tool_use_id, content}]` | `role: "user"` message with `parts: [{functionResponse: {name, response}}]` |
| `cache_markers` | Automatic + opt-in on recent models (no explicit marker on legacy Chat Completions) | `cache_control: {"type":"ephemeral"}` on the last part of a cacheable prefix | Context caching via separate `cachedContents` resource, referenced per-call |
| `generation_controls` | Top-level (`temperature`, `max_tokens`, `top_p`, `stop`) | Top-level (`temperature`, `max_tokens`, `top_p`, `stop_sequences`) | Nested in `generationConfig` |
| `safety_controls` | Policy-only; no per-call harm toggles | No per-call harm toggles | `safetySettings[]` with category + threshold |
| `metadata` | `user` string, `metadata` on newer endpoints | `metadata.user_id` | Not a documented field — route via wrapper/trace headers |

### 2.4 Canonical traps

1. **System message is not a turn on Anthropic or Gemini.** Porting an OpenAI envelope by naively appending the system prompt as `messages[0]` with role `system` will silently degrade on both other providers — Anthropic will reject it (invalid role), and Gemini will coerce it into a user turn.
2. **Tool-result shape differs.** OpenAI uses a dedicated `role: "tool"`; Anthropic and Gemini both put tool results back into a user turn with a typed part. Round-trip test every tool before assuming equivalence.
3. **Images/binaries encode differently.** OpenAI accepts URL or base64 in `image_url`; Anthropic requires `source: {type: "base64"|"url", media_type, data}`; Gemini splits inline bytes (`inlineData`) from Files API references (`fileData`).
4. **Structured output on Anthropic is not a `response_format`.** The common pattern is a single declared tool whose `input_schema` is the desired output shape, combined with `tool_choice: {"type": "tool", "name": "..."}`.
5. **Caching is not one feature.** OpenAI caches automatically on supported models; Anthropic requires explicit `cache_control` markers; Gemini caches via a separate `cachedContents` resource that must be created first and referenced by name. Cost and latency numbers do **not** port across providers.

## 3. Validation steps

To grade or self-check this walkthrough:

1. **Spec coherence.** For every slot in §2.1, the mapping table in §2.3 must name the exact JSON path on all three providers (or explicitly note "not supported").
2. **Executability.** Each of the three example payloads in §2.2 must be a syntactically valid JSON document and pass the respective provider SDK's request-model validation locally (e.g., `openai.types.chat.ChatCompletionCreateParams`, `anthropic.types.MessageCreateParams`, Gemini request types). Executing against the live API is not required; schema validation is.
3. **Round-trip test.** Starting from any one of the three payloads, a learner should be able to produce the other two with no additional information beyond §2.3. A grader confirms by reconstructing the missing two and diffing against §2.2.
4. **Trap coverage.** The five traps in §2.4 must each be reproducible — i.e., the learner can show an incorrect port that triggers the trap, and a corrected port that resolves it.
5. **Source citations.** Every non-trivial claim must cite an official provider doc. No undocumented metrics (latency, cache-hit %, cost) may be asserted.

## 4. Rubric / review checklist

| Criterion | Weight | Passing bar |
|---|---|---|
| Slot inventory is complete and provider-agnostic | 15% | All 10 slots from §2.1 are named and defined in the learner's own words. |
| OpenAI payload is correct and runnable | 15% | Valid against `openai` Python SDK request types; roles, tool, `response_format` all correct. |
| Anthropic payload is correct and runnable | 15% | `system` is top-level; content is typed parts; tool uses `input_schema`; structured output path is called out (tool-forcing or client-side validation). |
| Gemini payload is correct and runnable | 15% | `systemInstruction`, `contents` with `user`/`model` roles, `functionDeclarations`, `generationConfig` all present. |
| Cross-provider mapping table | 20% | All rows filled; tool-result and attachment rows are correct — these are the two most commonly fumbled. |
| Traps + anti-patterns called out with evidence | 10% | At least four of the five traps in §2.4 are demonstrated. |
| Sources cited; no invented facts | 10% | Every empirical claim cites an official doc. |

Threshold: **80%** to pass. Below 65% is a re-do — the whole exercise is about the mapping table, so a weak table fails regardless of how good the prose is.

## 5. Common mistakes

- Treating `system` as a message role on all three providers (works only on OpenAI).
- Copying an OpenAI `response_format` block into an Anthropic request and expecting enforcement.
- Confusing Anthropic `tool_use`/`tool_result` content blocks with OpenAI's `role: "tool"` message turn.
- Omitting `cache_control` markers on Anthropic and then reporting "caching doesn't work."
- Using lowercase JSON Schema types (`"string"`) in Gemini `responseSchema` — Gemini expects the uppercase enum (`"STRING"`).
- Collapsing `attachments` into a prose "there's an image" sentence instead of a typed content part.
- Asserting latency / cost / cache-hit numbers without a source — invent-the-metric is the most common failure mode on this exercise.

## 6. References

- OpenAI Chat Completions API — <https://platform.openai.com/docs/api-reference/chat> (authoritative shape of `messages[]`, `tools[]`, `tool_choice`, `response_format`).
- OpenAI Structured Outputs guide — <https://platform.openai.com/docs/guides/structured-outputs> (strict-mode JSON Schema subset).
- OpenAI prompt caching — <https://platform.openai.com/docs/guides/prompt-caching> (automatic prefix caching behavior).
- Anthropic Messages API — <https://docs.anthropic.com/en/api/messages> (top-level `system`, typed content blocks, `tool_choice`).
- Anthropic tool use / tool-forcing — <https://docs.anthropic.com/en/docs/build-with-claude/tool-use> (how to force structured output via a declared tool).
- Anthropic prompt caching — <https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching> (explicit `cache_control` markers).
- Google Gemini `generateContent` — <https://ai.google.dev/api/generate-content> (contents/parts, roles `user`/`model`, `generationConfig`).
- Google Gemini structured output — <https://ai.google.dev/gemini-api/docs/structured-output> (`responseSchema`, `responseMimeType`).
- Google Gemini context caching — <https://ai.google.dev/gemini-api/docs/caching> (separate `cachedContents` resource).
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework> (envelope engineering is a **Map** and **Measure** activity: identifying what context the model is given and what evidence is retained for audit).
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/> (envelope shape is the attack surface for prompt injection and output handling).
- MITRE ATLAS — <https://atlas.mitre.org/> (techniques against LLM-backed systems are documented against the envelope the model sees, not the UI the user sees).
