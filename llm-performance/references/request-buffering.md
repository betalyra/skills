---
name: request-buffering
description: Buffer rapid-fire user input (IDE-like UIs). Cancel in-flight when superseded. Use tool-call boundaries as checkpoints.
---

# Request Buffering

**Scope: IDE copilots, real-time editors, rapidly-changing UIs only.** Not for chat or transactional flows.

In rapid-input UIs, users fire multiple inputs per second. Naive handling either drops requests or runs them sequentially — both bad.

## Required pattern

1. **Buffer** incoming requests in a queue
2. **Debounce** — wait briefly (e.g. 100–300ms) for input to stabilise
3. **Coalesce** — merge buffered requests into one LLM call where possible
4. **Cancel + restart** — if a new request supersedes the in-flight one, abort the in-flight generation

```ts
let inFlight: AbortController | null = null;
let pending: NodeJS.Timeout | null = null;

function onUserInput(input: Input) {
  // debounce
  if (pending) clearTimeout(pending);
  pending = setTimeout(() => fire(input), 200);
}

async function fire(input: Input) {
  // cancel previous in-flight
  if (inFlight) inFlight.abort();
  inFlight = new AbortController();

  try {
    await llm.completeStream({ ..., signal: inFlight.signal });
  } catch (err) {
    if (err.name === "AbortError") return;  // expected
    throw err;
  }
}
```

## Cancellation semantics

| Provider | Cancellation |
|---|---|
| OpenAI | `signal: AbortSignal` on fetch |
| Anthropic | `signal: AbortSignal` on SDK / fetch |
| Gemini | Close the SSE connection |
| Groq | `signal: AbortSignal` (OpenAI-compatible) |

Cancelling does not refund tokens already generated, but stops further generation immediately. For long-running responses on rapidly-superseded requests, this saves significant time and budget.

## Advanced: tool-call boundaries as checkpoints

Each tool call pauses generation while the runtime executes the tool. That pause is a natural checkpoint — peek at the request queue:

```ts
async function executeTool(call: ToolCall) {
  // before starting tool work, check queue
  if (queue.hasNewerRequest()) {
    inFlight.abort();
    return;  // never returns — caller's stream is aborted
  }

  return runTool(call);
}
```

This is the pattern Cursor uses. It lets long agent runs stay responsive to user updates without the user having to manually cancel.

## Coalescing: when to merge vs cancel

| User pattern | Action |
|---|---|
| User types more characters mid-response (autocomplete, edit) | Cancel + restart with new input |
| User edits the same area while previous is still running | Cancel + restart |
| User sends related but additive query | Coalesce: include both in one prompt |
| User jumps to a different file/area | Cancel + restart (previous result obsolete) |

Coalescing is harder than cancellation — it requires deciding when two inputs are "compatible" enough to merge. Default to cancel + restart unless coalescing is obviously safe.

## Required: debounce window tuning

Too short → fires on every keystroke, mostly cancelled.
Too long → user feels lag.

| UX | Debounce |
|---|---|
| Inline autocomplete (after every keystroke pause) | 100–200ms |
| On-demand suggestions (user pauses typing) | 300–500ms |
| Slash-command / explicit invocation | 0 (no debounce) |

## When NOT to apply

- **Chat applications** — users fire one message at a time; just stream the response
- **Transactional flows** — user fills form, submits once
- **Background agents** — no rapid input

Applying buffering to these adds complexity for no benefit. Skip.

## Anti-Patterns

```ts
// ❌ no cancellation — old responses arrive after newer requests
async function onUserInput(input) {
  return await llm.complete({ ... });  // accumulates outdated streams
}

// ❌ no debounce — fires on every keystroke
input.addEventListener("input", () => fire(input.value));

// ❌ cancelling without abort signal — call continues server-side
controller.abort();
// ... but the SDK call doesn't accept the signal — provider keeps generating

// ❌ unbounded queue
queue.push(input);  // queue grows forever; no eviction policy

// ❌ coalescing incompatible requests
const merged = `${prev}\n${next}`;  // semantic conflict — model is confused
```
