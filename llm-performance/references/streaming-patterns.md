---
name: streaming-patterns
description: Stream text, structured output (JSONL), and nested LLM calls. Drops TTFT to near-zero without changing total time.
---

# Streaming Patterns

Streaming does not reduce total generation time. It reduces **TTFT** to near-zero — users start reading while the model generates. 200–400ms TTFT feels instant; 3-second blank wait feels broken.

## Required: stream every user-facing LLM response

All major providers support Server-Sent Events (SSE) streaming:

| Provider | Param |
|---|---|
| OpenAI | `stream: true` |
| Anthropic | `stream: true` |
| Gemini | `:streamGenerateContent` endpoint or `alt=sse` |
| Groq | `stream: true` (OpenAI-compatible) |

Each yields incremental events containing token deltas. Render as they arrive.

## Required: JSONL for structured arrays

Never emit a single JSON array for streamed structured output — clients can't render until the closing `]`.

```
// ❌ JSON array — nothing renders until the end
[
  { "id": 1, ... },
  { "id": 2, ... },
  { "id": 3, ... }
]

// ✅ JSONL — each line is independently parseable on emit
{"id":1, ...}
{"id":2, ...}
{"id":3, ...}
```

Prompt instruction:
```
Output one JSON object per line. No surrounding array. No prose.
```

Client reads line-delimited, parses each line, renders immediately. Pair with fail-fast validation (`fail-fast-validation.md`) — abort the stream on the first invalid line.

## Required: stream nested LLM calls

When the agent invokes a sub-LLM (summariser, sub-agent, tool that calls another model), the inner call must stream too. Otherwise the user sees:

```
fast initial stream → DEAD PAUSE → more stream
```

Pattern:

1. Outer LLM call streams to client
2. Outer call invokes a tool
3. Tool starts an inner LLM call with `stream: true`
4. Tool forwards inner stream events to the client
5. Inner call completes; tool returns final result to outer call
6. Outer call resumes streaming

The user sees one continuous stream, even though it's two underlying calls.

## Streaming + structured output: chunk parsing

Most providers stream JSON tokens character-by-character. Validation needs an incremental parser:

- For **JSONL**: split on `\n`, parse each complete line.
- For **single JSON object**: use a streaming parser ([clarinet](https://www.npmjs.com/package/clarinet), [stream-json](https://www.npmjs.com/package/stream-json), or built-in `JSON.parse` once the object is complete).
- For **tool calls**: providers emit tool-call deltas separately from text deltas; merge per-call by `index` / `id`.

## Anti-Patterns

```ts
// ❌ buffer-then-render
const fullResponse = await readStream();
display(fullResponse);

// ❌ JSON array for streamed output
"Output a JSON array of items: [...]"

// ❌ tool runs sub-LLM without forwarding stream
async function summarise(text) {
  const result = await llm.complete({ stream: false, ... });  // dead pause for user
  return result;
}

// ✅ tool forwards inner stream
async function summarise(text, onChunk) {
  for await (const chunk of llm.completeStream({ ... })) {
    onChunk(chunk);  // forwarded to client
  }
}
```

## TTFT measurement

Capture client-side at SSE first event. Track p50/p95/p99 per endpoint. Targets:

| App type | p95 TTFT |
|---|---|
| Chat | < 500ms |
| Agent / tool-using | < 1s |
| Long-context RAG (large prefix) | < 2s |

Above target → check cache hit rate (`prompt-caching.md`) and thinking config (`thinking-budgets.md`).
