---
name: fail-fast-validation
description: Validate every streamed structured chunk on arrival. On failure, abort the stream, append the error, retry. Faster than buffer-then-validate.
---

# Fail Fast and Retry

When generating structured output to drive a UI, the LLM can produce invalid data that breaks rendering. Two strategies:

1. **Buffer-then-validate** — wait for full response, parse, validate, retry on failure
2. **Stream-validate** — validate each chunk on arrival, abort + retry on first failure

Stream-validate is always faster. The moment a chunk is invalid, generating more is wasted.

## Required: validate per chunk during streaming

Pattern (works for JSONL — preferred — and any chunked structured output):

```ts
const schema = ItemSchema;
const stream = await llm.completeStream({ ... });

try {
  for await (const line of readLines(stream)) {
    const parsed = JSON.parse(line);
    const result = schema.safeParse(parsed);

    if (!result.success) {
      stream.abort();
      throw new ValidationError(line, result.error);
    }

    emit(result.data);  // render to UI
  }
} catch (err) {
  if (err instanceof ValidationError) {
    return retry(err);
  }
  throw err;
}
```

Key actions on validation failure:

1. **Abort the stream** — `stream.abort()` or equivalent. Stops generation, frees the provider quota.
2. **Capture the error** — the invalid chunk + the schema violation
3. **Retry with feedback** (next section)

## Required: append the error to the prompt on retry

Don't just retry blindly — the model will likely produce the same broken output. Tell it what failed:

```ts
async function retry(err) {
  const followup = [
    ...originalMessages,
    { role: "assistant", content: err.partialOutput },  // what it had emitted
    { role: "user", content: `That output is invalid: ${err.message}\n\nProduce valid output matching the schema.` },
  ];

  return llm.completeStream({ messages: followup, ... });
}
```

This gives the model:
- The exact failing output
- The validation error message
- An imperative to fix it

Models recover well from this — second-attempt success rate is typically > 90% for schema violations.

## Required: bound retry attempts

Hard limit on retries. Without it, a persistently-failing prompt loops forever.

```ts
async function withRetry(fn, maxAttempts = 3) {
  for (let i = 0; i < maxAttempts; i++) {
    try { return await fn(); }
    catch (err) {
      if (i === maxAttempts - 1) throw err;
      // append error to prompt for next attempt
    }
  }
}
```

After N failures: surface the error to the user, log for analysis, don't keep burning tokens.

## Why not just use provider-side structured output?

Most providers support strict JSON mode / response schemas:

| Provider | Mechanism |
|---|---|
| OpenAI | `response_format: { type: "json_schema", json_schema: {...} }` |
| Anthropic | Tool-use with strict input schema, prefilled `<output>` |
| Gemini | `responseSchema` in `generationConfig` |

These reduce invalid output, but don't eliminate it — and they don't cover JSONL streaming or domain-level constraints (e.g. "the `productId` must reference an existing product"). Combine: use structured output mode + per-chunk validation. Provider mode catches syntax errors; your validation catches semantic errors.

## Latency math

For an N-chunk response where the M-th chunk is invalid:

- **Buffer-then-validate**: wait for all N chunks (~N × per-chunk time), then retry from scratch
- **Stream-validate**: wait for M chunks, abort, retry from scratch

Stream-validate is always faster by `(N - M) × per-chunk time`. For long arrays where the failure is in the first quarter of items, this is dominant.

## Anti-Patterns

```ts
// ❌ buffer the full response, parse at the end
const text = await readFullStream();
const parsed = JSON.parse(text);
const validated = schema.parse(parsed);

// ❌ retry without telling the model what failed
catch (err) {
  return llm.completeStream({ messages: originalMessages });  // same prompt → same failure
}

// ❌ unbounded retries
while (true) { try { ... } catch { continue; } }

// ❌ continuing the stream after a validation failure
if (!result.success) {
  console.warn("invalid item, skipping");
  continue;  // wasted tokens, broken downstream rendering
}

// ❌ validating only at chunk boundaries the provider chose, not your schema's
// (e.g. waiting for a full top-level JSON object when you're streaming JSONL)
```
