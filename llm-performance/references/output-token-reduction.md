---
name: output-token-reduction
description: Reduce output tokens (#OT) — the dominant cost and latency lever. Compact structured-output schemas when generating lots of data, instruct brevity for free-form text, cap max-tokens as a safety net. Use when reviewing slow LLM call sites or writing new ones that emit many items. Conservative on existing apps — schema and prompt changes are behavior-changing; ask first.
---

# Output Token Reduction

## Contents
- When to apply (mode + workload)
- Compact structured-output schemas
- Instruct text output for brevity
- Cap max-tokens as a safety net
- Track output tokens (#OT)
- Greenfield vs existing app
- Gotchas
- Anti-patterns

Output tokens (#OT) are the highest unit cost (typically 2–4× input price) and the dominant contributor to total latency — autoregressive generation cannot be parallelised. Reducing #OT scales linearly with response time.

## When to apply

The cost-benefit changes by **what's being generated** and the **mode** the agent is in.

### By workload shape

| Workload | Apply schema compaction? |
|---|---|
| Sustained data generation (streamed arrays, batches, long lists of items) | **Yes** — savings compound across items |
| Single-item structured output (one record per request) | **No** — savings are noise; not worth the migration cost |
| Free-form text answers | **N/A** — use brevity instructions instead |

### By mode

- **Writing new code** (creating a new LLM call site): apply best practices upfront *only if* the call generates lots of data. Don't compact a one-off.
- **Reviewing existing code** (user reports performance issues, or asks for review): audit existing call sites, identify ones generating lots of data, propose changes with a migration plan. Code reading alone is enough — running or measuring the app may not be feasible.

## Compact structured-output schemas

When the LLM emits many items, every key character is paid per item.

```jsonc
// ❌ Verbose — every item carries the cost
{ "productName": "Widget Pro", "productCategory": "tools", "isAvailable": true, "priceUSD": 29.99 }

// ✅ Compact
{ "n": "Widget Pro", "c": "tools", "a": true, "p": 29.99 }
```

The model emits compact JSON; application code maps the compact shape back to the domain shape. The mapping is trivial and idiom-specific to the codebase (a `Schema.transform` in Effect, a constructor in plain TS, a Zod transform, etc.) — write it where the rest of the schema layer lives.

### Schema compaction checklist

- **Short keys** — single letters or short codes
- **Flatten nesting** — every level adds brackets
- **Code enums** — `"status": "in_progress"` (3 tokens) → `"s": 1` with a code map (1 token)
- **Numbers, not stringified numbers** — `"count": 42`, never `"count": "42"`
- **Unix timestamps over ISO dates** when human readability isn't required by the model
- **Booleans, not yes/no** — `true`/`false`, never `"yes"`/`"no"`

### Lock in the format with a few-shot example

Models follow concrete examples more reliably than abstract instructions. Embed 1–2 examples of the compact shape in the system prompt so the model pattern-matches:

```
Output format:
{"n":"<product name>","c":"<category>","a":<bool>,"p":<price>}
{"n":"<product name>","c":"<category>","a":<bool>,"p":<price>}

One JSON object per line. Match this shape exactly. No prose.
```

Use placeholders (`<product name>`) rather than realistic values in the example — otherwise the model may copy the example values verbatim into output.

### Verify with a tokenizer if available

Don't guess at savings. Paste the candidate schema into the [Hugging Face Tokenizer Playground](https://huggingface.co/spaces/Xenova/the-tokenizer-playground) (or use the tokenizer your SDK exposes), check the count, try shorter variants. Confirm the model still produces them reliably before deploying.

## Instruct text output for brevity

LLMs default to verbose, conversational, "Sure! Here's..." preambles. Be explicit in the system prompt:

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

**Place the brevity instruction at the end of the system prompt.** Recency tends to make the constraint more reliable than the same instruction at the start.

## Cap max-tokens as a safety net

Set the max-output-tokens cap parameter exposed by your SDK. The exact field name varies (Vercel AI SDK, Tanstack AI, Effect AI, or a direct provider client each call it slightly differently — `max_tokens`, `max_completion_tokens`, `maxOutputTokens`). Use what your SDK exposes.

**Use the cap as a runaway safety net, not a length-control strategy.** Hitting the cap truncates mid-token and breaks JSON. The brevity instruction handles typical-case length; the cap bounds worst-case latency.

Cap loose enough not to truncate normal responses; tight enough to bound worst-case latency.

## Track output tokens (#OT)

Every provider response includes the output token count in its usage object — exact field name varies by SDK. Log it per request to your observability stack.

Aggregate client-side. Sort prompts by p95 #OT. Fix the worst offenders first.

This is **safe-additive** — read-only observability, no behavior change. Apply directly when reviewing performance.

## Greenfield vs existing app

| Action | Greenfield | Existing app |
|---|---|---|
| Compact schema for a new lots-of-data call site | Apply directly | — |
| Compact schema for an existing lots-of-data call site | — | **Ask first** — renames break consumers |
| Add brevity instruction to a new system prompt | Apply directly | — |
| Add brevity instruction to an existing system prompt | — | **Ask first** — UX may expect long answers |
| Set max-tokens cap on a new call | Apply with sane default | — |
| Set max-tokens cap on an existing uncapped call | — | **Ask first** — could truncate normal responses |
| Add #OT logging | Apply directly + mention | Apply directly + mention |

## Gotchas

- **`max_tokens` truncates mid-token.** A tight cap on a streaming response leaves you with malformed JSON and broken UI. Always pair a cap with structured-output validation that handles partial responses gracefully (see `fail-fast-validation.md`).
- **Compact schemas are a contract change.** Any downstream consumer (test fixtures, analytics, audit logs, retry queues that store the LLM response verbatim) that depends on the old key names breaks silently when keys change. Ship a migration, not a swap.
- **Thinking tokens (#TT) are usually counted separately from #OT.** A model with thinking enabled may produce thousands of #TT before the first visible token — and depending on the provider, the max-tokens cap applies to either the visible output only or the combined budget. Read the SDK docs for which budget the cap actually constrains.
- **Few-shot examples leak into output.** If your few-shot example uses real-looking product names or values, the model may produce those names verbatim instead of the user's actual data. Use placeholders in examples (`"n":"<product name>"`) when the values would otherwise be too suggestive.
- **Pretty-printed JSON in the rendered UI ≠ what the model emitted.** Some SDKs/loggers re-emit JSON with whitespace and indentation. The model's compact emission saves tokens during generation; the SDK's display formatting is irrelevant to cost. Don't confuse rendered output with what was generated.

## Anti-patterns

```
❌ Verbose schema for streamed structured output
   { "userIdentifierString": "...", "userFullDisplayName": "...", "isUserCurrentlyActive": true }

❌ Compacting an existing schema without a migration plan
   (downstream consumers break silently)

❌ Compacting a single-item output
   (savings are noise — not worth the migration)

❌ Asking the model to output the same content twice
   "Return the answer and then summarise it."  // Pick one.

❌ Unbounded max-tokens on a streaming UI
   (one runaway response locks the UI for 30+ seconds)

❌ Using max-tokens as a length-control strategy
   (truncates mid-token, breaks JSON)

❌ Letting the model pick the format
   "Return the data in whatever format you prefer."  // It will pick the most verbose one.

❌ Few-shot example with realistic values that the model copies verbatim
```
