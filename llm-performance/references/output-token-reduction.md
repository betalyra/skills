---
name: output-token-reduction
description: Cut NOT (output tokens) via compact schemas and brevity instructions. Output is the most expensive part of inference.
---

# Output Token Reduction

Output is the highest unit cost (2–4× input price) and the dominant contributor to total latency (autoregressive — cannot be parallelised). Cutting NOT scales linearly with response time.

## Rule: Compact every structured output schema

Short attribute names. Compact value representations. Expand to the domain schema in code.

```jsonc
// ❌ FORBIDDEN — verbose
{ "productName": "Widget Pro", "productCategory": "tools", "isAvailable": true, "priceUSD": 29.99 }

// ✅ REQUIRED — compact
{ "n": "Widget Pro", "c": "tools", "a": true, "p": 29.99 }
```

Compounding example: 5 tokens saved per item × 200 items = 1,000 fewer output tokens per response. ~10–15% lower streaming latency, $0.015 saved per request at Sonnet pricing.

### Required: Pair compact schemas with an expansion step

The model emits compact JSON; code maps to domain types.

```ts
type CompactProduct = { n: string; c: string; a: boolean; p: number };
type Product = { productName: string; productCategory: string; isAvailable: boolean; priceUSD: number };

const expand = (c: CompactProduct): Product => ({
  productName: c.n,
  productCategory: c.c,
  isAvailable: c.a,
  priceUSD: c.p,
});
```

Cost: microseconds. Savings: persist on every request.

### Schema compaction checklist

- **Short keys** — single letters or short codes where the model still produces them reliably
- **Flatten nesting** — every level adds brackets
- **Code enums** — `"status": "in_progress"` (3 tokens) → `"s": 1` with a code map (1 token)
- **Numbers over strings** — `"count": 42` not `"count": "42"`
- **ISO dates → unix timestamps** when human readability isn't required by the model
- **Booleans, not yes/no** — `true`/`false`, never `"yes"`/`"no"`

### Required: Verify with a tokenizer

Don't guess. [Hugging Face Tokenizer Playground](https://huggingface.co/spaces/Xenova/the-tokenizer-playground) shows token boundaries across model families.

Workflow: paste current schema → note token count → try shorter variants → confirm model still produces them reliably → deploy with expansion step.

## Rule: Instruct text output for brevity

LLMs default to verbose, conversational, "Sure! Here's..." preambles. Be explicit in the system prompt.

```
Answer in 1–2 sentences max.
No preamble, no filler, no "Sure! Here's...".
Skip summaries and recaps. Lead with the answer.
If a list, short bullet points, not paragraphs.
```

For tighter constraints, give upper bounds:

```
Maximum 200 characters. No formatting beyond plain text.
```

For shape-constrained tasks, specify the exact response:

```
Reply with EXACTLY one word: "yes" or "no". No explanation.
```

## Rule: Set max_tokens as a safety net, not a strategy

Hard ceiling at the API level for runaway prevention. **Do not rely on it for length control** — hitting the cap truncates mid-token and breaks JSON.

| Provider | Field |
|---|---|
| OpenAI | `max_completion_tokens` (newer) / `max_tokens` (legacy) |
| Anthropic | `max_tokens` |
| Gemini | `generationConfig.maxOutputTokens` |
| Groq | `max_tokens` |

Required on every streaming UI request. The cap bounds worst-case latency; the prompt instruction handles typical-case length.

## Required: Track NOT per request

| Provider | Field |
|---|---|
| OpenAI | `usage.completion_tokens` |
| Anthropic | `usage.output_tokens` |
| Gemini | `usageMetadata.candidatesTokenCount` |
| Groq | `usage.completion_tokens` |

Aggregate client-side. Sort prompts by p95 NOT and fix the worst offenders first.

## Anti-Patterns

```jsonc
// FORBIDDEN — verbose schema with no expansion step
{ "userIdentifierString": "...", "userFullDisplayName": "...", "isUserCurrentlyActive": true }

// FORBIDDEN — asking the model to output the same content twice
"Return the answer and then summarise it."

// FORBIDDEN — unbounded max_tokens on streaming UIs

// FORBIDDEN — letting the model pick the format
"Return the data in whatever format you prefer."

// FORBIDDEN — pretty-printed JSON keys
{ "user_first_name": "...", "user_last_name": "..." }  // → { "fn": "...", "ln": "..." }
```
