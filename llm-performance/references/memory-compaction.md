---
name: memory-compaction
description: Summarise conversation history every turn, async, with a fast model. Cuts NIT and ACL across multi-turn sessions.
---

# Memory Compaction

A 6-turn conversation easily reaches 1,000+ tokens of history, most of it redundant. Without compaction, history grows monotonically — every new turn pays for every prior turn.

## Required: compact after every turn

Pattern:

1. User sends turn N
2. Assistant responds (streamed to user)
3. **Async** (non-blocking on user): summarise turns 1..N with a fast cheap model
4. Replace stored history with the summary
5. Turn N+1 uses the compacted history as context

Compaction must be async — it cannot be in the user's critical path.

## Required: preserve essential state

Lossy summarisation that drops these silently degrades quality. The compaction prompt must explicitly preserve:

- **User goals** — what the user is trying to accomplish
- **Active constraints** — "must be in TypeScript", "deploy by Friday"
- **Referenced entities** — IDs, names, file paths, URLs the user mentioned
- **Unresolved tasks** — anything the assistant promised but hasn't completed
- **Stated preferences** — coding style, response format, tone

## Compaction prompt template

```
Summarise this conversation in <300 words, preserving:
- The user's goal
- Active constraints and requirements
- All entity IDs, names, paths, URLs mentioned
- Tasks the assistant has promised but not completed
- Stated user preferences

Drop:
- Pleasantries, acknowledgements, "thanks"
- Verbose explanations the assistant gave (unless still relevant)
- Tool call results that have been superseded
- Restated user requests

Output a compact narrative summary, not a transcript.
```

Run with a fast model (Haiku, Gemini Flash, GPT mini). The compaction quality matters more than speed — but speed matters too because compaction blocks subsequent turns from starting if the user fires fast.

## Required: truncate tool results aggressively

Tool results are usually the worst offenders in growing context. A search tool returning 20 items × 5KB = 100KB of context, of which the model used 1 item.

Strategies:

- After the tool result is consumed, replace with a one-line reference: `"called searchProducts → returned 'Widget Pro'"`
- For RAG retrievals, drop chunks not cited in the assistant's answer
- For computation results, keep the answer, drop the work

## Cache miss tradeoff

Compaction rewrites the history → invalidates the prompt cache prefix on the new history.

This is almost always a net win:

- Compacted history is small → cache miss cost is small
- Without compaction, context grows monotonically → eventually too large to cache anyway
- Cache rewarms on the next turn after compaction
- NIT savings on all subsequent turns dwarf the one-turn cache miss

See `prompt-caching.md` for the full tradeoff.

## Provider built-ins

Some providers offer compaction-as-a-service:

- [Anthropic compaction API](https://platform.claude.com/docs/en/build-with-claude/compaction)
- [Anthropic session memory cookbook](https://platform.claude.com/cookbook/misc-session-memory-compaction)

These follow the same pattern but offload the implementation.

## ACL targets

Track average context length across requests:

| App type | Target ACL |
|---|---|
| Single-turn classification | < 1k |
| Short multi-turn chat | 2–5k |
| Long agent session with tools | 5–15k |
| RAG with large stable context | 10–30k |

Growing ACL → compaction not aggressive enough.

## Anti-Patterns

```ts
// ❌ blocking compaction in the request path
async function turn(message) {
  const summary = await compact(history);  // user waits for this
  return await llm.complete({ history: summary, message });
}

// ✅ async compaction
async function turn(message) {
  const response = await llm.complete({ history, message });
  queueMicrotask(() => compactAsync(history.concat([message, response])));
  return response;
}

// ❌ compaction with frontier model (slow + expensive)
const summary = await opus.complete({ ... compact this conversation ... });

// ❌ compaction prompt without preserving entities
"Summarise this conversation."  // → drops user IDs, filenames, etc.

// ❌ keeping full tool results in history forever
history.push({ role: "tool", content: hugeRawApiResponse });
```
